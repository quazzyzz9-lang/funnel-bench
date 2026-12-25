# Funnel Bench

A local-first browser tool for exploring aggregate onboarding funnels. It helps identify the transition with the largest loss by count; it does not explain why people leave.

## Quick start
Open index.html in a modern browser. No server, account, GPU, package installation or API key is needed. The fictional example loads automatically.
1. Paste CSV or use Open CSV.
2. Choose Analyze funnel. Values are counts, not individual records.
3. Compare retention from the first step and drop-off from the previous step. Load example restores fictional data.

## Input contract
Use UTF-8 CSV with exactly two columns, step,count, a header and 2–100 ordered rows. Each count is a non-negative whole number of unique people from the same cohort who completed that step AND all preceding steps. Counts must never increase.
Blank rows are ignored. Quote names containing commas, and double quotes inside quoted names. File size is limited to 1 MB and names to 120 characters.
Example:
```csv
step,count
"Start, tutorial",100
Hatch,60
Build,30
```

## Math and interpretation
Retention is current count divided by first count. Drop-off is (previous minus current) divided by previous. When the denominator is zero, the rate is shown as a dash. Largest loss uses number of people, not percentage; ties show the first transition. A funnel shows where to investigate, not causality. Check instrumentation and talk to users.

## Privacy
The app uses no external scripts or network calls. Imported data is read locally into page memory and discarded on refresh. Do not enter names or event-level records: it is designed for aggregate counts. Sharing data manually, and browser or device security, are outside the tool's control.

## Scope and status
This is an early local prototype. It does not collect events, deduplicate people, create cohorts, save data, compare segments, or validate whether counts really represent a nested cohort. Those responsibilities remain with the data producer.
See LICENSE for the MIT license and TESTING.md for manual checks. No adoption or community impact is claimed.
