# Process mapping

1. Write the trigger ("every Sunday", "when a form is submitted", "when an email arrives from…").
2. List each step as verb + object + system ("download invoice PDF from Gmail").
3. Mark decisions and who makes them.
4. Note inputs, outputs and where data lives.
5. Measure: how often, how long each time, how many errors, cost of an error.

## Is it worth automating?
Time saved per year = frequency × minutes saved. Compare with build time plus maintenance
(roughly 10–30% of build time per year). Also count error reduction and speed, not only time.
Automate high-frequency, rule-based, stable steps first; keep judgement steps human.

## Fix first
Remove unnecessary steps, standardise inputs (templates, forms with validation), and agree the
rules before writing code.
