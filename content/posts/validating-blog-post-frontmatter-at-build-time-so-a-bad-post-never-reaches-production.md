---
title: "Validating Blog Post Frontmatter at Build Time So a Bad Post Never Reaches Production"
date: "2026-12-07"
tags: ["react", "web-development", "data-analysis"]
excerpt: "A small Node script that checks every markdown post's frontmatter before the build, so a missing title or bad date never ships."
---

A markdown-and-frontmatter blog has no database to enforce a schema — every post is just a text file, and nothing stops you from saving one with a missing `date`, a `tags` field that's a string instead of an array, or an `excerpt` you forgot to fill in. With a handful of posts you'd probably notice. With hundreds, a single malformed file can silently break the post listing, the sitemap generator, or the RSS feed, and the first you hear about it is a broken production page.

**1. Write a validator as a plain Node script, not a React component.** It needs to run before the build, against the raw files on disk, so it belongs next to your other build scripts — not inside the app that only ever sees already-parsed posts.
```js
import fs from "fs";
import path from "path";
import matter from "gray-matter";

const POSTS_DIR = path.join(process.cwd(), "content/posts");
const errors = [];

for (const file of fs.readdirSync(POSTS_DIR)) {
  if (!file.endsWith(".md")) continue;
  const { data } = matter(fs.readFileSync(path.join(POSTS_DIR, file), "utf8"));
  const fileErrors = validateFrontmatter(data, file);
  errors.push(...fileErrors);
}
```

**2. Check that every required field exists before checking its shape.** `title`, `date`, `tags`, and `excerpt` are the fields the rest of the site assumes are present — list them explicitly rather than inferring a schema from whichever posts happen to be correct today.
```js
function validateFrontmatter(data, file) {
  const errors = [];
  for (const field of ["title", "date", "tags", "excerpt"]) {
    if (!data[field]) errors.push(`${file}: missing "${field}"`);
  }
  return errors;
}
```

**3. Validate the date format with a regex, not `new Date()`.** `new Date("2026-13-45")` doesn't throw — it just returns `Invalid Date`, and some malformed strings parse into a date that's simply wrong rather than invalid. A strict `YYYY-MM-DD` regex catches typos that `Date` parsing would quietly accept or quietly mangle.
```js
if (data.date && !/^\d{4}-\d{2}-\d{2}$/.test(String(data.date))) {
  errors.push(`${file}: "date" must be YYYY-MM-DD, got "${data.date}"`);
}
```

**4. Confirm `tags` is actually an array, and non-empty.** Frontmatter is YAML, and it's easy to type `tags: "excel"` instead of `tags: ["excel"]` — valid YAML, wrong shape, and a page that does `tags.map(...)` on it will crash at runtime instead of at build time.
```js
if (data.tags && !Array.isArray(data.tags)) {
  errors.push(`${file}: "tags" must be an array`);
}
```

**5. Exit with a non-zero code and print every error at once.** Fail loud and fail all the way — list every broken file in one pass instead of stopping at the first, and use `process.exit(1)` so the build genuinely halts rather than just logging a warning that scrolls past.
```js
if (errors.length) {
  console.error(errors.join("\n"));
  process.exit(1);
}
```

**6. Wire it in as a `prebuild` npm script.** npm runs `prebuild` automatically before `build`, with no extra configuration in your CI or Vercel settings — so the check runs on every deploy without anyone having to remember to run it by hand.
```json
"scripts": {
  "prebuild": "node scripts/validate-frontmatter.js",
  "build": "vite build && npm run generate-feeds"
}
```

The payoff isn't catching dramatic failures — it's catching the boring ones. A forgotten excerpt or a date typed as `2026-02-30` is easy to miss reading a pull request, and much cheaper to catch as a one-line build error than as a page that renders "undefined" to a reader.
