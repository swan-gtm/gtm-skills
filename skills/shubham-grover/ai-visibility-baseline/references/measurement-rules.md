# Measurement rules: states, runs, intervals, breaks

The method survives an argument only if these rules are applied mechanically. Write down any decision that is not here, once, and keep it for the series.

## The three states

**In sources** — was the brand's own domain among the sources the answer used? `yes` when a URL on the brand's domain is shown as a source, link or inline citation. `no` when the answer shows sources and none is the brand's. `unclear` when the surface showed no sources at all, or answered without retrieval: there was nothing to cite, which is different from being excluded.

**In the answer** — did the brand's name appear in the answer text? `yes` for any occurrence, including a dismissal. Register the aliases before the baseline (legal name, product names, common misspellings, parent company) and record which string matched. `unclear` when the answer is truncated or region-blocked.

**Recommended** — did the answer put the brand forward as a choice? `yes` in a shortlist, a "best for X" sentence, or a direct suggestion. `no` when named without endorsement, listed for completeness, or raised in a comparison the answer decides against. `unclear` when the endorsement is genuinely ambiguous, such as an unranked table with no prose. A recommendation requires a mention; a log that claims otherwise is broken.

## Edge cases to decide once

| Case | Decision |
| :--- | :--- |
| A directory or comparison site mentions the brand | In the answer, not in sources. The directory is not the brand's domain |
| The brand's own comparison page is cited and the answer names the brand | All three yes |
| The brand is named only to say it is unsuitable | Named, not recommended |
| The brand appears only in a logo, image or footnote | Not named. Record it as a near miss |
| The answer praises "the market leader" without a name | Unclear if the client plausibly is that leader, otherwise no. Say which |
| A personalised or cached view answered | Unclear, then re-run in a clean session |

## Why three runs and what the interval buys

Three runs turn a coin flip into a count: 0 of 3 and 3 of 3 are different facts. With 12 to 20 prompts that is 36 to 60 runs per engine, enough for an engine-level rate and not enough for a per-prompt rate — report per prompt as counts, per engine as rates.

Use a Wilson score interval. At 6 of 48 the 95% interval runs from about 6% to 25%; at 1 of 3 it runs from about 2% to 91%. Two intervals that overlap mean the difference has not been demonstrated, so the honest sentence is that nothing moved.

## Breaks, and the two ways a series lies

A panel change is a break. New prompts, a removed prompt, a reworded prompt, or a new engine all produce a new baseline, marked as such in the report. Splicing two panels into one line manufactures a trend.

The other lie is a mixed series: same panel, but the runs were made in different markets, on different surfaces, or half of them logged in and half logged out. Fix the conditions before the first run and record them in the report, because nobody can reconstruct them later.

## Two people scoring

Score the first twenty runs separately, compare, reconcile every disagreement into a rule here, then score the rest. The disagreements are always the same four: a mention inside a comparison the answer argues against, a directory page, an alias, and a truncated answer.
