# Funnel Bench - manual test checklist

Open index.html in a modern browser. These are repeatable checks, not an automated suite. Use fictional data.

## Checks
1. Open example.csv and analyze: 100 started, 30 reached last, 30.0% overall retention; drop-offs 40% and 50%; largest loss 40 people.
2. Change the last count to 70 and analyze. The tool must reject an increase from the preceding 60.
3. Put a comma in a quoted step name, such as "Visited, tutorial". Analyze and confirm that the entire name is displayed.
4. Use counts 100, 0, 0. Expect zero retention at the end and a dash for drop-off when the previous count is zero.
5. Open the tool offline and analyze the example. Confirm it works without an account or API key. Reload: the fictional example returns.
