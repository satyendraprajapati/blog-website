---
title: "Semantic HTML for Data Analysts: Markup That Screen Readers and Google Can Actually Understand"
date: "2026-12-09"
tags: ["web-development", "accessibility", "seo"]
excerpt: "If your portfolio site's JSX is built out of nested divs with class names doing all the work, both search engines and screen readers are guessing at its structure -- a handful of the right tags fixes that for free."
---

If you came to React from Excel and Power BI rather than from a web design background, it's easy to build every page out of `<div>` elements and let Tailwind classes handle the look. The page renders correctly, so it feels done. The problem is that a `<div>` tells a browser, a screen reader, or a search engine crawler nothing about what that chunk of content *is* -- and a few specific tags exist purely to answer that question.

**1. Reach for `<header>`, `<nav>`, `<main>`, and `<footer>` instead of generic wrappers.** These are "landmark" elements -- screen reader users can jump directly between them with a single keystroke, the way sighted visitors skim a page visually. A layout built entirely from `<div className="header">` and `<div className="nav">` looks identical on screen but gives a screen reader nothing to jump to.

```jsx
<header>
  <nav>{/* site links */}</nav>
</header>
<main>
  <article>{/* post content */}</article>
</main>
<footer>{/* copyright, links */}</footer>
```

**2. Use `<article>` for anything that stands alone.** A blog post, a single project card in a portfolio grid, and a comment are all content that makes sense read in isolation -- that's exactly what `<article>` signals. A tag or category listing page, by contrast, is a collection of related items, which is what `<section>` is for.

**3. Keep your heading levels in order, with no skipping.** A post page should have one `<h1>` (the title), then `<h2>` for major sections, `<h3>` for subsections under those -- never jumping from `<h1>` straight to `<h3>` because it happened to look the right size. Screen reader users frequently navigate a page by heading level alone, the way you'd skim a table of contents, and a broken hierarchy makes that navigation misleading rather than just ugly.

**4. Use a real `<button>` for anything clickable that isn't a link.** A theme toggle or a "copy code" button built as a styled `<div onClick={...}>` isn't keyboard-focusable and isn't announced as a button by assistive tech unless you bolt on `tabIndex`, `role="button"`, and a keydown handler yourself. A native `<button>` gets all of that -- focus, Enter/Space activation, and the right accessibility role -- with zero extra code.

**5. Reserve `<a>` for things that navigate, and give it a real `href`.** A link styled to look like a button but wired up with `onClick` and no `href` can't be opened in a new tab, can't be middle-clicked, and isn't recognized by a crawler as a link to follow. If it changes the URL or takes the user to another page, it should be an `<a>` (or React Router's `<Link>`, which renders one); if it performs an action on the current page, it should be a `<button>`.

**6. Describe images with meaningful alt text, and mark decorative ones empty.** A dashboard screenshot's `alt` should describe what it shows ("bar chart of monthly revenue by region"), not repeat the filename. A purely decorative icon next to a heading should get `alt=""` so screen readers skip over it instead of reading out noise.

None of this changes how your site looks. What changes is whether a screen reader user can navigate it at all, and whether Google's crawler can tell your post's title from its sidebar -- both of which come from the same handful of tag choices, applied consistently across your layout.
