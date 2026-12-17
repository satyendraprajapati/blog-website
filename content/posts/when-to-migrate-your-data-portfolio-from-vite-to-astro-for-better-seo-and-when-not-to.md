---
title: "When to Migrate Your Data Portfolio From Vite to Astro for Better SEO (and When Not To)"
date: "2026-12-17"
tags: ["web-development", "astro", "seo"]
excerpt: "A plain Vite + React blog ships every post as client-rendered JavaScript -- Astro renders pages to static HTML by default, which matters for search traffic but isn't worth a rewrite for every portfolio site."
---

A Vite + React blog is fast to build and fine for a personal site, but it ships with a known trade-off: the page a search crawler fetches is a near-empty HTML shell until JavaScript runs and renders the real content. Most of the time that's a non-issue — Google's crawler does execute JavaScript. But it's slower and less reliable than serving real content on the first response, and if organic search traffic actually matters to you, that gap is worth understanding before deciding whether to migrate.

**1. The core difference is when HTML gets generated, not what you can build.** Vite + React (without prerendering) sends a blank `<div id="root">` and builds the page in the browser. Astro generates full HTML per page at build time by default — your Markdown posts, frontmatter, and layout all turn into static files during `astro build`, with zero JavaScript shipped unless a component explicitly needs interactivity.

**2. Astro's "islands" model matters more than the SEO win for most blogs.** Every component in Astro is static HTML unless you opt it into client-side JavaScript with a directive:
```astro
<InteractiveChart client:load />
<PostCard post={post} />
```
`PostCard` above ships zero JavaScript. `InteractiveChart` hydrates on load. For a blog that's 90% static prose and 10% embedded charts, this means most of the page costs nothing to run — a meaningfully smaller bundle than a React blog where the whole tree hydrates by default.

**3. If search traffic is already fine, this isn't worth doing.** A personal blog with most traffic from direct links, social shares, or RSS gets little practical benefit from the migration — the existing `sitemap.xml`, `robots.txt`, and meta tags already covered in this blog's SEO setup are doing the heavy lifting that actually matters for discoverability. A framework swap is a multi-day project for a marginal gain if organic search isn't where visitors come from.

**4. If you're chasing specific SEO or performance metrics, the case gets stronger.** Core Web Vitals scores (particularly Largest Contentful Paint and Total Blocking Time) are usually better out of the box with Astro, because there's less JavaScript to parse and execute before content is visible. If a Lighthouse audit on the current site shows a real gap, or search traffic is a stated growth goal, the migration addresses the root cause instead of papering over it with more client-side optimization.

**5. Content and data layers port over almost unchanged.** Astro reads Markdown with frontmatter the same way this project's `gray-matter`-based `posts.js` helper does — `content/posts/*.md` can move with minimal changes, and the frontmatter schema (title, date, tags, excerpt) doesn't need to change at all. The work is mostly in rebuilding page layouts and routing, not in touching the content.

**6. Routing and dynamic pages need a rethink, not a straight copy.** React Router's `/blog/:slug` pattern becomes Astro's file-based `src/pages/blog/[slug].astro` with `getStaticPaths()` generating one static file per post at build time. It's a different mental model — build-time generation instead of runtime matching — but it maps cleanly onto a blog where the full list of posts is known at build time anyway.

**7. A smaller first step exists: prerendering the current Vite + React site instead of switching frameworks.** Tools that prerender a React SPA into static HTML snapshots close most of the SEO gap without a rewrite, at the cost of some complexity in keeping the prerendered output in sync with the live app. It's worth trying before committing to a full Astro migration, especially if the site's component logic is already substantial.

The decision comes down to one question: is organic search actually a priority for this site? If yes, and a Lighthouse or Search Console check shows real room to improve, Astro (or prerendering as a lighter first step) addresses it directly. If the blog's traffic comes from elsewhere, the migration is mostly busywork dressed up as a technical upgrade.
