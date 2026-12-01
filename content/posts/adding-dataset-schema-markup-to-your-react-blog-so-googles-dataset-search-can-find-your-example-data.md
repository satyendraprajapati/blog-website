---
title: "Adding Dataset Schema Markup to Your React Blog So Google's Dataset Search Can Find Your Example Data"
date: "2026-12-01"
tags: ["web-development", "seo", "react", "beginner"]
excerpt: "A tutorial post that links to a downloadable sample CSV can be indexed by name in Google's Dataset Search, not just regular web search, with one more JSON-LD block."
---

A data-analysis blog ends up linking to a fair number of actual datasets — a sample CSV for a Power Query walkthrough, a cleaned-up export used across several Excel posts. Regular search only ever sees those as a link inside a page. Google runs a separate index, Dataset Search, specifically for files that are datasets rather than articles, and it only picks one up when a page carries `Dataset` schema — a different JSON-LD type from the `Article`, `FAQPage`, or `BreadcrumbList` markup already covered elsewhere on this blog.

**1. Add it only to posts that link to or embed a real, downloadable dataset.** A tutorial that just screenshots a PivotTable doesn't qualify — Dataset schema describes an actual file a visitor can fetch, so forcing it onto a post with nothing to download gets flagged by Google's own validator as missing content.

**2. Add a small `dataset` object to that post's frontmatter**, next to the other plain fields like `tags` and `excerpt`:
```yaml
dataset:
  name: "Sample Regional Sales Data"
  description: "500 rows of fictional regional sales data used in the SUMIFS walkthrough above."
  fileUrl: "/datasets/regional-sales-sample.csv"
  format: "text/csv"
```
Most posts won't have this field, and the component below renders nothing when it's missing — same pattern as the optional `faqs` field used for FAQ schema.

**3. Generate the `Dataset` JSON-LD from that same frontmatter data:**
```jsx
function DatasetSchema({ dataset, siteUrl }) {
  if (!dataset) return null;

  const schema = {
    "@context": "https://schema.org",
    "@type": "Dataset",
    name: dataset.name,
    description: dataset.description,
    distribution: {
      "@type": "DataDownload",
      contentUrl: `${siteUrl}${dataset.fileUrl}`,
      encodingFormat: dataset.format,
    },
  };

  return (
    <script type="application/ld+json">
      {JSON.stringify(schema)}
    </script>
  );
}
```
`name`, `description`, and a `distribution` with a resolvable `contentUrl` are the three fields Google's documentation actually requires — everything else on the Dataset type is optional polish.

**4. Link to the file as plain, visible text too, not only inside the script tag.** The same rule that applies to FAQ and HowTo markup applies here: structured data should describe something a visitor can see and click, not exist only in the page's `<head>`. A plain `<a href={dataset.fileUrl}>Download the sample CSV</a>` near the top of the post covers that.

**5. Validate with the Rich Results Test, then check Search Console's Dataset report separately.** Dataset Search results don't show up in the regular Search Console performance report the way FAQ or breadcrumb rich results do — there's a dedicated validation path for structured data errors, but confirming the dataset actually appears means searching for it directly on datasetsearch.research.google.com after Google has had time to recrawl the page.

This is a small-audience win — most readers arrive to read the tutorial, not to search a dataset index — but for the handful of posts that hand out a real sample file, it's a few more lines of JSON-LD standing between that file and an index built specifically to surface it.
