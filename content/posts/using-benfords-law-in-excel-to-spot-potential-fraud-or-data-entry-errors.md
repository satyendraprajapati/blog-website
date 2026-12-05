---
title: "Using Benford's Law in Excel to Spot Potential Fraud or Data Entry Errors"
date: "2026-12-05"
tags: ["excel", "data-analysis", "data-cleaning"]
excerpt: "A first-digit frequency check built from a handful of Excel formulas that can flag fabricated numbers or systematic data entry errors before you report on them."
---

Most naturally occurring numeric datasets — expense reports, invoice amounts, population counts, transaction totals — don't have their leading digits distributed evenly. A number is roughly six times more likely to start with a 1 than with a 9. This is Benford's Law, and auditors use it because fabricated or manually altered numbers tend to break that pattern, clustering around digits people subconsciously prefer. You don't need specialized software to check for it — a few Excel formulas will do.

**1. Extract the leading digit from each value.** For a column of positive numbers in `Amounts`, this formula strips the number down to its first digit regardless of magnitude:

```excel
=VALUE(LEFT(TEXT(ABS(B2), "0"), 1))
```

`TEXT` converts the number to a clean string (handling scientific notation that a raw `LEFT` would choke on), `LEFT` grabs the first character, and `VALUE` converts it back to a number you can tally.

**2. Count how often each leading digit actually appears.** With the digits extracted into a helper column `D`, count occurrences of each digit 1–9:

```excel
=COUNTIF($D$2:$D$1000, 1) / COUNT($D$2:$D$1000)
```

Repeat for digits 2 through 9, or better, build a small 9-row table with the digit in one column and this `COUNTIF` formula (referencing the digit cell instead of a hardcoded `1`) in the next, so you get an actual observed-frequency distribution.

**3. Compare that distribution against Benford's expected percentages.** The expected share of numbers starting with digit *d* is `LOG10(1 + 1/d)`. As a formula:

```excel
=LOG10(1 + 1/A2)
```

with `A2` holding the digit. Put this next to your observed frequencies — digit 1 should land near 30.1%, digit 9 near 4.6%, and so on down a logarithmic curve.

**4. Chart observed vs. expected to see the deviation, not just the numbers.** A simple line or column chart with both series plotted against the digits 1–9 makes gaps obvious in a way that a table of percentages doesn't — a dataset that's fine will track the expected curve closely, and one with a problem will show spikes or flat spots that jump out visually.

**5. Know what a deviation actually means before you raise an alarm.** Benford's Law works best on datasets that span several orders of magnitude and aren't artificially bounded — invoice totals, reimbursement claims, transaction amounts. It does *not* apply well to data that's constrained by design, like ages, phone numbers, prices ending in .99, or anything with a hard minimum or maximum. A deviation is a prompt to look closer, not proof of fraud — it's just as likely to reveal a broken export, a rounding rule, or a batch of numbers someone typed from memory instead of a source document.

**6. Use `CHISQ.TEST` for a statistical read instead of eyeballing the chart.** Excel's built-in chi-square test compares your observed counts against the expected counts and returns a p-value, which turns "that bar looks a bit high" into an actual, reportable significance check:

```excel
=CHISQ.TEST(observed_range, expected_range)
```

A low p-value means the deviation from Benford's distribution is unlikely to be random noise — worth a closer look at the source data before it goes into a report.

This isn't a replacement for a proper audit, but as a five-minute sanity check on a column of financial or claims data before you build anything on top of it, it's cheap insurance that a spreadsheet can run on its own.
