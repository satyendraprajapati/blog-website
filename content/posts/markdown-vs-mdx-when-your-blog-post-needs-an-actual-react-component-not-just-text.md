---
title: "Markdown vs. MDX: When Your Blog Post Needs an Actual React Component, Not Just Text"
date: "2026-12-11"
tags: ["web-development", "react", "markdown"]
excerpt: "Plain Markdown plus react-markdown covers most blog posts, but MDX lets you drop a live, interactive React component directly into the content when prose and a static chart image aren't enough."
---

This blog's posts are plain `.md` files, parsed with `gray-matter` and rendered with `react-markdown` — and that setup covers almost everything a data-analysis blog needs. But "almost" has an edge, and it's worth knowing where that edge is before you hit it mid-post.

**1. Plain Markdown renders to a fixed set of HTML elements.** `react-markdown` turns `# Heading` into `<h1>`, `` `code` `` into `<code>`, and so on — you can customize those mappings with component overrides, but you can't drop an arbitrary, self-contained interactive widget into the middle of a paragraph without restructuring how the post is parsed. A static screenshot of a Power BI slicer is Markdown's ceiling; an actual *working* slicer the reader can click is not.

**2. MDX is Markdown that also allows JSX.** It's a different file format (`.mdx`) and a different parser (`@mdx-js/rollup` or `@mdx-js/react`), but the authoring experience is nearly identical — you still write `## Heading` and `**bold**` the same way. The difference only shows up when you want to import and use a real component inline:

```mdx
## Filtering live, right in the post

import { TagFilterDemo } from '../components/TagFilterDemo'

Try narrowing the list below by tag — this isn't a screenshot, it's the actual component.

<TagFilterDemo tags={['excel', 'power-bi']} />

The rest of this post continues as normal Markdown.
```

**3. That power comes with a real cost: build complexity.** Plain Markdown files can be read at runtime with `import.meta.glob` and parsed on the fly, which is exactly how this blog currently loads posts. MDX needs to be compiled — each `.mdx` file becomes a React component at build time via a Vite plugin, which means posts are no longer "just data" you can read generically; they're code that gets bundled. Switching formats changes your build pipeline, not just your file extension.

**4. Most "I need MDX" situations are actually "I need one more react-markdown component override."** Before reaching for MDX, check whether a custom renderer for a specific Markdown construct — a fenced code block with a special language tag, a particular blockquote style — solves the problem. This blog's syntax highlighting and callout boxes are both done this way, entirely within plain Markdown, because the component only needs *props derived from the Markdown content*, not arbitrary custom JSX per post.

**5. Reach for MDX specifically when a post needs a component with its own internal state.** An embedded calculator, a toggleable before/after chart, a mini interactive demo of a technique you're explaining — these need `useState` and event handlers living inside the content itself, which plain Markdown has no mechanism for. If you can picture the post needing its own "Try it" button that does something, that's the MDX signal.

**6. You can run both formats side by side.** Nothing requires an all-or-nothing migration — a loader can check the file extension and route `.md` files through the existing `react-markdown` pipeline while routing `.mdx` files through an MDX-compiled component, so the hundreds of existing posts don't need to be touched to add one interactive one.

For a blog built around static write-ups with the occasional embedded chart, plain Markdown remains the right default — it's simpler to parse, safer to accept content into, and good enough for almost every post. MDX earns its added build-time complexity only when a specific post genuinely needs a live, stateful widget that a static image or an existing component override can't fake.
