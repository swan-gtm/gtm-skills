---
name: attribution-reconciliation
title: Attribution reconciliation
description: |
  Use this skill when comparing CRM-tracked sources with self-declared
  answers from demo or meeting forms. Produces a clean final attribution
  table, declared-versus-tracked comparisons, capture rates, and an
  auditable explanation of differences. Trigger on requests such as
  "combine CRM source with how did you hear about us," "what is hiding
  in Direct," "which channels does tracking miss," or "reconcile
  self-reported attribution."
category: RevOps
tags: [Marketing, RevOps, Demand Gen]
---

Use when inbound conversion records contain tracked sources and self-declared discovery answers.

Produce one final attribution table under an agreed reporting rule, with separate declared and tracked views.

## Inspect the data, then confirm the fields

Inspect the connected CRM or supplied file before asking the user to locate fields.

Identify and present the proposed fields for:

- Stable person or lead ID.
- Qualifying form submission or meeting booking.
- Conversion date.
- “How did you hear about us?” dropdown and free text.
- First-touch and latest-touch sources, details, and timestamps.
- Available conversion and property histories.

Ask the user to confirm these are the right fields before calculating. If several fields could fit, explain the difference and ask which to use. If a required field is absent, ask where it lives.

Do not confuse missing fields with individual blank answers.

## Confirm the setup together

Batch straightforward decisions into one short setup:

- Qualifying forms or bookings, including historical replacements.
- Date window, timezone, and counting unit.
- Repeat handling and explicit exclusions.
- Channel mappings and comparison groups.
- Primary tracked field and fallback rules.
- One-time test or recurring dashboard.

Recommend unique people dated by their first-ever qualifying conversion, with repeats and returning people reported separately.

For recurring work, default to the current calendar month plus the preceding five months. Mark partial periods and display exact dates.

Read `references/source-timing-and-counting.md` before selecting records.

## Confirm channel meanings

List configured declared options and observed tracked categories with counts, including blanks and zero-count options.

Preserve the company’s channel names. Propose mappings as assumptions; obtain confirmation before treating them as final.

Personal recommendations are not website referrals. Search Engine and Social Media do not inherently distinguish paid from organic.

Read `references/channel-mapping.md` for free-text handling, comparison eligibility, and metrics.

Retain uncertain values separately. If confirmation is unavailable, label affected results provisional rather than silently mapping them.

## Select and resolve

Use the confirmed primary tracked field; recommend first touch.

Apply the confirmed fallback rule only when the other field provides a more specific mapped source. Otherwise retain the primary value.

Direct may permit fallback, but remains an observed category, not missing data.

Record the selected source, field, fallback use, and timing basis. Preserve first and latest touch independently.

Resolve the final reporting source:

1. Use an explicit declared channel, preserving any unknown subtype.
2. Otherwise use an interpretable tracked source, including Direct.
3. Otherwise use Unresolved.

Label it “Final attributed source—declared preferred.” Explain that precedence resolves reporting, not factual disagreement or causality.

Keep lead quality separate. Apply only agreed exclusions and disclose their counts.

## Lead with the clean answer

Show the exact window, counting basis, and n, followed by:

| Final attributed source | Leads | Share |
|---|---:|---:|
| Each resolved channel | Count | Percentage |
| Unresolved | Count | Percentage |
| Total | n | 100% |

State how many records use declared answers, tracked fallback, or remain unresolved.

Below it, provide:

- Declared and selected tracked mixes.
- Separate first-touch and latest-touch views.
- Capture rates and agreement with denominators and coverage.
- Declared channels inside Direct and Organic Search.
- One declared-by-tracked matrix.
- Tracked-to-final changes with counts and reasons.
- Record-level evidence with raw values and selected fields.
- Mapping settings, limitations, and refresh time.

Highlight up to three comparable channels with the most uncaptured declared records. Distinguish different tracked categories from missing tracking. Flag small samples.

Keep written interpretation brief. Keep skill-development commentary outside the results.

## Validate and refresh

Retrieve all relevant pages. Confirm final counts equal n.

For recurring work, save and reuse the setup, recompute the full window, and expose new unmapped values for confirmation. State the actual refresh schedule only after it is configured.

Check tracking annotations before interpreting sudden changes. Ask about unexplained tracking changes and compare equivalent periods.

Label incomplete loads partial and failed refreshes stale. Read `references/worked-examples.md` for output checks.

## What good looks like

The final table is immediately usable. Every assignment traces to an explicit answer or documented fallback. Ambiguity survives normalization, and agreement always includes population coverage.

The expert checks field meanings, conversion timing, and population selection before interpreting gaps. The common mistake is treating current properties as conversion-time evidence or assuming every mismatch is a tracking error.

## Rules

- MUST confirm fields, mappings, and reporting rules before final calculation.
- MUST preserve raw values and distinguish declared, tracked, and final views.
- MUST show denominators, exclusions, and data limitations.
- NEVER infer a source or paid/organic subtype without evidence.
- NEVER overwrite CRM source fields as part of this skill.
- NEVER expose record-level personal data beyond the authorized audience.
