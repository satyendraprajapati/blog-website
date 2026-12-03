---
title: "JSON vs. CSV vs. Parquet: Choosing the Right Data Format to Publish on Your Portfolio Site"
date: "2026-12-03"
tags: ["web-development", "data-analysis", "beginner"]
excerpt: "The three formats you're most likely to ship alongside a dashboard or case study each trade off differently on file size, parse speed, and how much tooling the browser needs."
---

A data portfolio case study usually needs a dataset sitting in `public/` somewhere for a chart or table to load. Which format you export it as isn't a minor detail — it changes how big the file is, how fast the browser can use it, and whether a visitor can just open it and read it.

**1. CSV is the format to reach for when someone might want to open the raw file.** It's plain text, every spreadsheet tool opens it natively, and it's about as small as a text-based format gets since there's no repeated key names cluttering every row. The tradeoff is that everything is a string until you parse it — a column of dates or numbers needs explicit conversion after loading, and nested or hierarchical data doesn't fit the format at all.
```javascript
const res = await fetch("/data/sales.csv");
const text = await res.text();
const rows = text.trim().split("\n").map(r => r.split(","));
```

**2. JSON is the format to reach for when the data has structure CSV can't express.** Nested objects, arrays within a row, or values that need to stay typed as numbers and booleans rather than strings all work naturally in JSON, and `fetch().then(r => r.json())` hands you a ready-to-use JavaScript value with no parsing step of your own. The cost is file size — repeating the same keys on every single record adds up fast on a dataset with more than a few hundred rows.
```javascript
const res = await fetch("/data/sales.json");
const rows = await res.json();
```

**3. Parquet is the format to reach for once the dataset itself is the bottleneck.** It's a columnar binary format — values in the same column are stored together and compressed as a block, which is why a Parquet file is routinely a quarter the size of the equivalent CSV for data with repetitive values. The catch is that nothing reads it natively: the browser needs a library like `hyparquet` or `parquet-wasm` to decode it, and you lose the "just open the file" convenience CSV gives you for free.
```javascript
import { parquetRead } from "hyparquet";

const buffer = await fetch("/data/sales.parquet").then(r => r.arrayBuffer());
parquetRead({ file: buffer, onComplete: rows => console.log(rows) });
```

**4. Let the dataset's size and audience make the call, not habit.** A few hundred rows backing a chart on a case study page is CSV territory — it's small either way, and a reviewer being able to open the file in a text editor or Excel is worth more than the few extra bytes JSON would cost. A dataset running into the tens of thousands of rows, where load time on a slow connection actually matters, is where Parquet's size advantage starts paying for the extra library weight it brings in.

**5. A middle ground exists before you reach for a new file format at all.** Vercel serves static files with gzip/Brotli compression automatically, which shrinks a repetitive CSV or JSON file dramatically over the wire even though the file on disk looks the same size — check your Network tab's "size" versus "content" columns before concluding you need to switch formats just to cut transfer size.

For most posts on a personal data portfolio, CSV or JSON will cover it — Parquet only earns its added complexity once file size is the thing actually slowing the page down.
