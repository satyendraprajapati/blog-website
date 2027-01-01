---
title: "Native CSS Nesting: Writing Scoped Styles Without Sass in Your Vite + React Blog"
date: "2027-01-01"
tags: ["web-development", "css", "beginner"]
excerpt: "Modern browsers now nest selectors the way Sass always did, which means the one custom CSS file a Tailwind-based blog still needs doesn't require a preprocessor anymore."
---

Tailwind handles almost every style on a component you wrote yourself, but it can't reach inside content you don't control — specifically, the HTML that `react-markdown` renders from a post's Markdown body. That's usually the one place a data-analysis blog still has hand-written CSS, and it used to mean reaching for Sass just to nest a few selectors. Native CSS nesting, now supported in every evergreen browser, removes that dependency.

**1. It needs no install and no build-step change.** Write nested CSS directly in `src/index.css` (or wherever your Tailwind directives live) and Vite ships it as-is — no `postcss-nesting` plugin, no `.scss` extension, no Sass compiler in your `package.json`. The browser itself understands the syntax.

**2. A nested selector styles descendants just like Sass did.** This is the exact case a Markdown-rendered post body needs — styling tables and code blocks that live inside `.prose` without writing out the full selector chain by hand:

```css
.prose {
  & table {
    width: 100%;
    border-collapse: collapse;
  }

  & th,
  & td {
    border: 1px solid var(--color-border);
    padding: 0.5rem 0.75rem;
  }

  & code {
    background: var(--color-code-bg);
    border-radius: 0.25rem;
  }
}
```

**3. Use `&` explicitly for anything that isn't a plain descendant.** Leaving off `&` works for simple descendant selectors, but pseudo-classes, pseudo-elements, and compound selectors need it to attach directly instead of adding a space: `&:hover`, `&::marker`, and `&.is-active` all compile differently than `:hover` on its own nested line would.

**4. Media queries nest too, right where the rule lives.** Instead of a separate `@media` block far away from the selector it affects, you can nest the query inside the rule itself:

```css
.post-body {
  font-size: 1rem;

  @media (min-width: 768px) {
    font-size: 1.0625rem;
  }
}
```

This keeps a component's responsive behavior next to its base styles instead of scattered across the file.

**5. Watch specificity when nesting fights with Tailwind.** A nested selector compiles to the full chain (`.prose table` rather than just `table`), which raises its specificity compared to a flat rule. If a Tailwind utility class on the same element stops winning, it's usually because the nested CSS rule became more specific than expected — not because Tailwind itself changed behavior.

**6. Reserve nesting for what Tailwind genuinely can't touch.** It's tempting to start nesting everything once the syntax is free, but any element you render yourself should still get Tailwind classes directly. Nesting earns its place specifically for markup that comes from outside your control — `react-markdown` output, third-party embed widgets, or anything injected as raw HTML.

**7. Check your actual browser support window before relying on it.** Native CSS nesting landed across Chrome, Firefox, Safari, and Edge within the last couple of years, which covers the overwhelming majority of blog traffic. If analytics show meaningful traffic from genuinely old browsers, `postcss-nesting` is a drop-in Vite plugin that compiles the same syntax down for compatibility — but most personal blogs can skip it entirely in 2027.

The payoff isn't dramatic — it's one less dependency and one less reason to context-switch into Sass syntax for a handful of rules. For the small amount of custom CSS a Tailwind-based blog actually needs, that's enough.
