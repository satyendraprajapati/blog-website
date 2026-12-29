---
title: "Styling Markdown Content with Tailwind's Typography Plugin So You're Not Hand-Styling Every Element"
date: "2026-12-29"
tags: ["web-development", "tailwind", "markdown"]
excerpt: "Tailwind's utility-first approach fights you the moment react-markdown renders raw <h2>, <ul>, and <blockquote> tags with no classes attached — the official typography plugin fixes that with one class instead of dozens of manual overrides."
---

If you've wired up `react-markdown` to render your posts, you've probably noticed the output looks like unstyled HTML from 1998 — headings the same size as paragraphs, list bullets missing, code blocks with no padding. That's because Tailwind resets almost all default browser styling and expects you to apply utility classes to every element yourself. That works fine for hand-written JSX, but you don't control the markup react-markdown generates from your `.md` files, so you can't sprinkle `className` props onto every `<h2>` or `<li>` it produces. The official `@tailwindcss/typography` plugin solves exactly this problem.

**1. Install the plugin and add it to your Tailwind config.** It ships as a separate package so projects that don't need it aren't carrying the extra CSS.

```bash
npm install -D @tailwindcss/typography
```

```js
// tailwind.config.js
export default {
  content: ["./index.html", "./src/**/*.{js,jsx}"],
  theme: { extend: {} },
  plugins: [require("@tailwindcss/typography")],
};
```

**2. Wrap your rendered post in a `prose` class, not the individual elements.** The plugin works by targeting raw HTML tags (`h1`, `p`, `ul`, `blockquote`, `code`, etc.) inside whatever element carries the `prose` class, so you apply it once to the container and every child element it generates gets sensible spacing, sizing, and hierarchy automatically.

```jsx
<article className="prose">
  <ReactMarkdown>{postContent}</ReactMarkdown>
</article>
```

**3. Add `dark:prose-invert` so your dark mode toggle doesn't leave post text unreadable.** The default `prose` styles assume a light background with dark text; if your blog already has a dark/light theme toggle, flipping the whole scale of grays the plugin uses takes one extra class rather than a second stylesheet.

```jsx
<article className="prose dark:prose-invert">
```

**4. Reach for the size modifiers instead of overriding font sizes manually.** `prose-sm`, `prose-lg`, and `prose-xl` scale the entire typographic system — headings, body text, code, spacing — together, so a post page and a narrower sidebar excerpt can use different sizes without you re-tuning a dozen individual properties.

```jsx
<article className="prose lg:prose-lg dark:prose-invert">
```

**5. Override individual elements with `prose-headings:`, `prose-a:`, and similar modifiers rather than fighting the plugin with `!important`.** If your site's link color or heading font doesn't match the plugin's defaults, these modifiers let you change one piece of the typographic scale while keeping everything else the plugin handles for you — for example `prose-a:text-blue-600 prose-a:no-underline` to restyle just the links.

**6. Keep it scoped to the actual content area, not your whole app.** Because `prose` resets so much element-level styling, applying it near the root of your component tree can quietly restyle navigation links or card text you didn't intend to touch. Put it on the `<article>` or `<div>` that wraps *only* the rendered markdown, and nothing else.

One thing worth knowing going in: the plugin only styles elements you don't add classes to directly. If a custom component you've swapped in for `react-markdown`'s renderers (a callout box, a custom table) already carries its own Tailwind classes, those take precedence — so `prose` and your own styled markdown components coexist without a specificity fight. For a blog that's mostly long-form text, it's the difference between a page that looks hand-tuned and genuinely is.
