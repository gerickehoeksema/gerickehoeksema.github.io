---
title: "Writing my own static site builder in C#: Specification and Pipeline patterns"
description: "How this site is built: a small .NET 10 console app that uses the Specification pattern to decide what gets published and a Pipeline to run the build, with tests that prove drafts never ship."
lede: "This site is built by a small C# console app that I wrote for it. Two classic patterns do most of the work: the Specification pattern decides what gets published, and a Pipeline runs the build one step at a time. Here's how they fit together, and why I picked them."
kicker: Architecture
icon: code
date: 2026-12-31
lens: [work]
visibility: public
keywords: ["C#", ".NET", "design patterns", "specification pattern", "pipeline pattern", "static site", "GitHub Pages"]
---

My profile site started as hand-written HTML. That works until you want more control over what is shown and when: an article that isn't finished yet, a project that should appear on a certain date, a link that is reachable but not listed.

The repository is public, and the site is served by GitHub Pages. That ruled out the easy trick of hiding things with JavaScript. If a draft is in the page and only hidden in the browser, it still ships to every visitor. **Real control means filtering at build time**, so a draft never reaches the deployed site at all.

GitHub Pages comes with Jekyll, but that means Ruby and Liquid templates, which is not my stack. I spend my days in C# and .NET, so I wrote a small static site builder in .NET 10 instead. It's a console app in the same repository, and every piece of it is code I can read, test and change.

## The shape of the build

Content lives in a `content/` folder. Prose is Markdown and lists are JSON: the profile, the header buttons, skills, certifications, projects, education and articles. The hand-written layout stays in `index.html`, with marked regions the builder fills in.

```text
content/*.json, content/articles/*.md ─┐
                                       ├─▶ build/SiteBuilder ─▶ dist/  (the finished site)
index.html, styles.css, images/, ... ──┘
```

GitHub Actions runs the tests, runs the builder, and deploys `dist/` to GitHub Pages. Only `main` deploys, and the site is rebuilt every night.

## One visibility contract for every kind of content

The first decision was to give every piece of content the same small contract. A project, a header button and an article all carry the same visibility fields, so the rules that decide what gets published don't need to know what kind of thing they're looking at.

```csharp
public enum Visibility
{
    Public,   // rendered and listed
    Unlisted, // rendered, reachable by direct link, but never listed or added to the sitemap
    Draft,    // never written to the output, except in a local preview build
}

public abstract record ContentItem
{
    public required string Id { get; init; }

    [JsonPropertyName("lens")]
    public IReadOnlyList<Lens> Lenses { get; init; } = [Lens.Work];

    public Visibility Visibility { get; init; } = Visibility.Public;

    /// <summary>Optional scheduled reveal: hidden until this date.</summary>
    public DateOnly? PublishFrom { get; init; }

    public bool Featured { get; init; }
}
```

Every list item and every article is a `record` that inherits from `ContentItem`. The profile itself is a plain record, since there's only one and it's always shown. Records suit this well: content is read once and never changed, and `init` properties with `required` make a missing field a compile error in the code that builds them.

## The Specification pattern: one rule, one class

The Specification pattern puts a single business rule in its own small object with one question: does this item satisfy me? Rules can then be combined with `And`, `Or` and `Not` without anyone writing a long `if` statement.

The interface is as small as it gets:

```csharp
public interface ISpecification<in T>
{
    bool IsSatisfiedBy(T item);
}
```

Each visibility rule is one class that answers one question:

```csharp
/// <summary>Drafts are never published.</summary>
public sealed class NotDraft : ISpecification<ContentItem>
{
    public bool IsSatisfiedBy(ContentItem item) => item.Visibility != Visibility.Draft;
}

/// <summary>Scheduled items appear on or after their publishFrom date.</summary>
public sealed class PublishedBy(DateOnly today) : ISpecification<ContentItem>
{
    public bool IsSatisfiedBy(ContentItem item) => item.PublishFrom is null || item.PublishFrom <= today;
}

/// <summary>Unlisted items are reachable by link but stay out of lists and the sitemap.</summary>
public sealed class Unlisted : ISpecification<ContentItem>
{
    public bool IsSatisfiedBy(ContentItem item) => item.Visibility == Visibility.Unlisted;
}
```

Composition is a handful of extension methods. Each one wraps the two rules in a new specification, so the result is still an `ISpecification<T>` and can be combined again:

```csharp
public static class Specification
{
    public static ISpecification<T> And<T>(this ISpecification<T> left, ISpecification<T> right) =>
        new Lambda<T>(x => left.IsSatisfiedBy(x) && right.IsSatisfiedBy(x));

    public static ISpecification<T> Or<T>(this ISpecification<T> left, ISpecification<T> right) =>
        new Lambda<T>(x => left.IsSatisfiedBy(x) || right.IsSatisfiedBy(x));

    public static ISpecification<T> Not<T>(this ISpecification<T> spec) =>
        new Lambda<T>(x => !spec.IsSatisfiedBy(x));

    public static ISpecification<T> All<T>() => new Lambda<T>(_ => true);

    private sealed class Lambda<T>(Func<T, bool> predicate) : ISpecification<T>
    {
        public bool IsSatisfiedBy(T item) => predicate(item);
    }
}
```

The build only ever asks two questions of an item, and a small `VisibilityPolicy` record names them:

```csharp
public sealed record VisibilityPolicy(DateOnly Today, bool Preview)
{
    /// <summary>Is the item written to the output at all?</summary>
    public ISpecification<ContentItem> Rendered => Preview
        ? Specification.All<ContentItem>()
        : new NotDraft().And(new PublishedBy(Today));

    /// <summary>Does the item appear in lists, on the home page and in the sitemap?</summary>
    public ISpecification<ContentItem> Listed => Rendered.And(new Unlisted().Not());
}
```

That reads almost like the requirement: an item is rendered if it isn't a draft and its date has come, and it's listed if it's rendered and not unlisted.

### Why a specification and not a few `if` statements

For four rules, a method with a few `if` statements would work. I still prefer specifications here, for three reasons:

- **Each rule can be tested on its own.** `PublishedBy` has a test that only checks dates. When a rule breaks, the failing test names it.
- **The policy is one place.** Nothing else in the builder decides what is visible. A step that renders projects never needs to remember that drafts exist.
- **Preview mode swaps a rule, not the code.** For a local preview I want drafts and scheduled items rendered too. That's `Specification.All<ContentItem>()` in place of the real rule, and every step downstream behaves the same.

There's also a `Lens` rule (`InLens`), ready for a planned switch between the work and life sides of the site. Adding it to the policy later will be one more `.And(...)`.

One trade-off is worth naming. In a service backed by a database I'd build specifications on `Expression<Func<T, bool>>`, so EF Core can turn them into SQL. Here everything is filtered in memory after the content is loaded, so a plain `Func<T, bool>` keeps it simpler.

## The Pipeline pattern: the build as a list of steps

The second pattern is a pipeline. The build is a list of small steps, and each one does one job and passes shared state to the next.

```csharp
/// <summary>One stage of the build. New stages slot in without touching the others.</summary>
public interface IBuildStep
{
    string Name { get; }

    void Execute(BuildContext context);
}

/// <summary>Runs the steps in order (Pipeline pattern).</summary>
public sealed class BuildPipeline(IEnumerable<IBuildStep> steps)
{
    private readonly IReadOnlyList<IBuildStep> _steps = steps.ToList();

    /// <summary>The standard site build.</summary>
    public static BuildPipeline Default() => new(
    [
        new Steps.LoadContentStep(),
        new Steps.ApplyVisibilityStep(),
        new Steps.PublishGuardStep(),
        new Steps.CheckLocalLinksStep(),
        new Steps.CopyStaticFilesStep(),
        new Steps.RenderArticlesStep(),
        new Steps.RenderHomeStep(),
        new Steps.WriteSitemapStep(),
    ]);

    public BuildContext Run(BuildOptions options, Action<string>? log = null)
    {
        var context = new BuildContext(options, log ?? (_ => { }));
        foreach (var step in _steps)
        {
            context.Log($"> {step.Name}");
            step.Execute(context);
        }

        return context;
    }
}
```

The `BuildContext` is the state that travels down the pipeline: the options, the loaded content, and the filtered lists that later steps use. Each property's comment says which step sets it, so it's clear where data comes from.

If you've written ASP.NET Core middleware this will look familiar, but it's deliberately simpler. Middleware gets a `next` delegate and can decide whether to call it. A build has no reason to skip ahead, so the steps are just a list run in order. The only way out early is a `BuildException`, which `Program.cs` reports as a clean message without a stack trace.

### Filter once, so nothing can forget

The step I'm happiest with is `ApplyVisibilityStep`. It runs the policy over every kind of content once and stores the results on the context:

```csharp
public sealed class ApplyVisibilityStep : IBuildStep
{
    public string Name => "Apply visibility rules";

    public void Execute(BuildContext context)
    {
        var policy = context.Options.Policy;

        context.RenderedArticles = Filter(context.Content.Articles, policy.Rendered);
        context.ListedArticles = Filter(context.Content.Articles, policy.Listed);
        context.ListedLinks = Filter(context.Content.Links, policy.Listed);
        // ... the same for skills, competencies, education and certifications
        context.ListedProjects = Filter(context.Content.Projects, policy.Listed);
    }

    private static IReadOnlyList<T> Filter<T>(IEnumerable<T> items, ISpecification<ContentItem> spec) where T : ContentItem =>
        items.Where(spec.IsSatisfiedBy).ToList();
}
```

Every step after this one reads `ListedProjects` or `RenderedArticles`, never the raw content. A rendering step can't forget to check for drafts, because it never sees them.

### Why a pipeline

- **Each step has one reason to change.** Copying files, rendering articles and writing the sitemap are separate classes, each small enough to read in one go.
- **New steps slot in.** The sitemap was one new class and one new line in `Default()`. The same goes for steps I have planned, like image optimisation or stripping location data from photos.
- **The guards are just steps.** Checks that stop a bad build sit in the same list as the steps that do the work, so they run on every build, locally and in CI.

## Guards: making mistakes fail the build

A builder that can publish things should be strict about it. Three guards do most of that work.

**Strict parsing.** JSON is read with `UnmappedMemberHandling.Disallow`, so an unknown field is an error. That matters more than it sounds. Without it, a typo like `"visiblity": "draft"` would be ignored, the item would fall back to the default of `Public`, and a draft would go live. With it, the build fails and names the file.

```csharp
private static readonly JsonSerializerOptions Json = new()
{
    PropertyNamingPolicy = JsonNamingPolicy.CamelCase,
    UnmappedMemberHandling = JsonUnmappedMemberHandling.Disallow,
    ReadCommentHandling = JsonCommentHandling.Skip,
    AllowTrailingCommas = true,
    Converters =
    {
        new JsonStringEnumConverter(JsonNamingPolicy.CamelCase, allowIntegerValues: false),
    },
};
```

`allowIntegerValues: false` closes a smaller gap: `"visibility": 2` won't quietly mean something. Article front matter is YAML, and it gets the same treatment, with dates parsed in `yyyy-MM-dd` only and enum values checked against the names that exist.

**The publish guard.** While I draft an article, details I still have to fill in are marked with `<mark class="todo">`. `PublishGuardStep` refuses to build if a published article still has one, so a half-finished article can't go live by accident.

**Local links.** `CheckLocalLinksStep` fails the build if a certificate points at a PDF that isn't in the repository, so a renamed file is a failed build rather than a broken link on the live site.

## Templates as C# raw strings

There's no template engine. Each content type has a small template written as a C# raw string literal, for example the header buttons:

```csharp
public static string LinkButton(ProfileLink link)
{
    var cssClass = link.Primary ? "btn btn-primary"
        : link.Brand is null ? "btn btn-social"
        : $"btn btn-social brand-{link.Brand}";
    var newTab = Links.OpensInNewTab(link.Url);
    var target = newTab ? """ target="_blank" rel="noopener noreferrer" """.TrimEnd() : "";
    var note = newTab ? NewTabNote() : "";

    return $"""<a href="{E(Links.Href(link.Url))}"{target} class="{E(cssClass)}">{Icon(link.Icon)}{E(link.Label)}{note}</a>""";
}
```

Raw strings let me write HTML with its quotes intact, and a typo in a property name is a compile error rather than an empty spot on the page. Every value goes through a small `E()` helper that escapes the five HTML special characters. `NewTabNote()` adds the hidden "(opens in a new tab)" text that screen readers announce, so accessibility is part of the template and not something to remember on each page.

The rendered HTML goes into the marked regions of `index.html`, between comments like `<!-- build:projects -->` and `<!-- /build:projects -->`. The markers stay in the output, so the page can be rebuilt any number of times.

## Tests that prove drafts never ship

The tests are where the patterns pay off. The visibility rules are tested as plain objects, and the policy has one table that covers every combination:

```csharp
[Theory]
//          visibility           scheduled preview  rendered listed
[InlineData(Visibility.Public,   false,    false,   true,    true)]
[InlineData(Visibility.Unlisted, false,    false,   true,    false)]
[InlineData(Visibility.Draft,    false,    false,   false,   false)]
[InlineData(Visibility.Public,   true,     false,   false,   false)]
[InlineData(Visibility.Draft,    false,    true,    true,    true)]
[InlineData(Visibility.Public,   true,     true,    true,    true)]
[InlineData(Visibility.Unlisted, false,    true,    true,    false)]
public void Policy_decides_what_is_rendered_and_listed(Visibility visibility, bool scheduled, bool preview, bool rendered, bool listed)
{
    var policy = new VisibilityPolicy(Today, preview);
    var item = Item(visibility, scheduled ? Today.AddDays(10) : null);

    Assert.Equal(rendered, policy.Rendered.IsSatisfiedBy(item));
    Assert.Equal(listed, policy.Listed.IsSatisfiedBy(item));
}
```

Because the whole build is one `BuildPipeline.Default().Run(...)` call, the end-to-end tests run the real pipeline against a throwaway site in a temp folder. This is the test I care about most:

```csharp
[Fact]
public void A_draft_is_never_written_to_the_output()
{
    using var site = new TestSite()
        .WithArticle("secret-draft", TestSite.FrontMatter("Top secret draft", "draft"), "Unfinished thoughts.");

    site.Build();

    Assert.False(Directory.Exists(Path.Combine(site.Dist, "articles", "secret-draft")));
    Assert.DoesNotContain("Top secret draft", site.AllOutputText());
    Assert.DoesNotContain("secret-draft", site.AllOutputText());
    Assert.DoesNotContain("Unfinished thoughts", site.AllOutputText());
}
```

It doesn't only check that the article page is missing. It searches every file in the output for the title, the folder name and the body, so a draft can't leak through the article list, the sitemap or anywhere else.

CI adds one last belt-and-braces check after the build: it fails if `class="todo"` appears anywhere in `dist/`.

## Scheduling without a server

`publishFrom` dates need a build on or after that day to appear. The workflow has a nightly schedule, so `main` is rebuilt every night and a scheduled article goes live without anyone pushing a commit. The builder takes a `--today` option too, so I can check locally what the site will look like on a future date.

## What's next

The same two patterns carry the plans I have for the site. Pulling in my Strava rides, chess.com rating and Goodreads shelf will be new pipeline steps, with each source behind its own provider class (Strategy and Adapter), so swapping one source for another is one new class. A lens switch between the work and life sides of the site will use the `InLens` specification that already exists.

None of this needed a framework. Two well-known patterns, about 1,500 lines of C# and a solid set of tests give me a site where I decide what is published and when, and where a mistake fails the build instead of reaching the live site.

The code is on [GitHub](https://github.com/gerickehoeksema/gerickehoeksema.github.io), in `build/SiteBuilder`.
