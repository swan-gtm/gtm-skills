# Worked examples and output checks

All examples below are synthetic.

## 1. Declared search, tracked referral

Declared: Organic Search.
Selected tracked source: Website Referral.

Status: Mismatch.
Final source: Organic Search.
Reason: Explicit declared answer preferred.

The person may have discovered the business through search and later clicked a referral link. Preserve both observations.

Reverse case:
- Declared Website Referral.
- Tracked Organic Search.
- Final Website Referral.
- Status Mismatch.

The rule is symmetric. It resolves reporting, not factual disagreement.

## 2. Personal recommendation versus website referral

Declared: Referred by Coworker or Friend.
Tracked: Organic Search.

Status: No CRM equivalent, assuming no dedicated comparable category was confirmed.
Final: Referred by Coworker or Friend.

Do not merge personal recommendations with tracked website referrals or count this case as a tracking error.

## 3. Direct remains observed tracking

Declared: Search Engine.
Primary: Direct.
Secondary: Direct.
Confirmed mapping: Search Engine compares with Organic Search.

Selected tracked source: Direct.
Status: Mismatch.
Final: Search Engine.

Include the record in both agreement and Search Engine capture denominators.

## 4. Partial information survives

Dropdown: Other.
Free text: Google.
Tracked: Direct.

Normalized declared: Search—paid/organic unknown.
Final: Search—paid/organic unknown.

At broad search-versus-Direct level, this is a mismatch.

Do not count it as an Organic Search declaration. If the requested comparison requires a paid/organic subtype, mark Insufficient detail for that comparison.

## 5. AI discovery, tracked search

Declared: AI Engine.
Primary: Organic Search.
Secondary: Direct.

Selected tracked source: Organic Search.
Status: Mismatch.
Final: AI Engine.

This does not prove search tracking failed. The observations may represent different journey stages.

## 6. Fallback after conversion

Declared: Other, without explanatory text.
Primary: Direct.
Secondary: Email.
Secondary session: after conversion.

For confirmed current-source reconciliation:
- Selected tracked source: Email.
- Status: Tracked-only.
- Final: Email.
- Timing flag: selected session postdates conversion.

For conversion-time attribution:
- Retrieve source history as of conversion.
- If unavailable, disclose that conversion-time source cannot be established.
- Do not describe the later email session as producing the earlier conversion.

## 7. First-ever versus returning

Person A has their first qualifying conversion in the window and submits again.

Count:
- One new person.
- One additional repeat submission.

Person B first converted before the window and submits twice inside it.

Count:
- Zero new people.
- One returning person.
- Two returning submissions.

Show both groups separately rather than inflating the new-person table.

## 8. Clean final output

Synthetic population: 10 unique people.

| Final attributed source | Leads | Share |
|---|---:|---:|
| Organic Search | 3 | 30% |
| Personal recommendation | 2 | 20% |
| AI Engine | 2 | 20% |
| Search—paid/organic unknown | 1 | 10% |
| Direct | 1 | 10% |
| Unresolved | 1 | 10% |
| Total | 10 | 100% |

Eight use declared answers, one uses tracked fallback, and one remains unresolved.

Place the final table first. Supporting comparisons must use the same population.

## Explain what changed

Show actual tracked-to-final changes:

| Selected tracked source | Final source | Records | Reason |
|---|---|---:|---|
| Organic Search | AI Engine | 2 | Declared answer preferred |
| Direct | Personal recommendation | 1 | Declared answer preferred |

These rows explain reassignment; they are not additional leads. Report unchanged and unresolved counts separately.

## Final checks

- Field meanings and mappings were confirmed.
- Final counts equal the agreed population.
- Every record has one final source.
- Raw values remain intact.
- Partial information is preserved.
- Agreement shows numerator, denominator, and population coverage.
- Retained Direct is not treated as missing tracking.
- Repeats do not inflate unique-person counts.
- Later sessions are not described as conversion-time sources.
- Record-level evidence stays within the authorized audience.
- Results contain no skill-development commentary.
