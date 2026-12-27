# Source timing, population, and history coverage

Read before selecting records, identifying first-ever conversions, or applying tracked-source fallback.

## Confirm field meanings

Present the candidate fields and their meanings for confirmation.

Distinguish:
- Contact creation from conversion date.
- Meeting booking date from meeting occurrence date.
- Traffic source from record-creation source.
- Latest session from the last session before conversion.
- Current declared answer from the answer submitted at conversion.

For an export, confirm the corresponding columns and timestamp formats.

## Define the counting unit

For unique-person reporting, use a stable person ID.

Disclose duplicate-record limitations. Do not silently deduplicate by company or assume different email addresses identify different people.

For event reporting, use a stable event ID or documented composite key.

Do not silently change between people and events.

## Identify first-ever conversions

Check all known qualifying form versions.

Find each person’s earliest retained qualifying conversion before applying the date window.

Report separately:
- New people: first qualifying conversion is in the window.
- Repeat submissions: additional events from those new people.
- Returning people: first qualifying conversion predates the window.
- Returning submissions: their qualifying events inside the window.

Do not call the earliest in-window submission “first-ever” without checking earlier history.

Do not rely solely on contact creation or first/latest conversion names. A qualifying form can sit between unrelated submissions.

Validate retained histories against submission totals and history caps where possible. Disclose deleted-record, anonymous-submission, and unavailable-history limitations.

## Time boundaries

State exact dates and timezone.

For “through today,” use the actual pull cutoff; do not imply the day is complete.

Convert timestamps before assigning dates or months.

Compare complete periods or equivalent elapsed periods. Mark partial periods visibly.

## Source timing

Prefer conversion-time snapshots or property histories.

When only current contact properties are available:
- Preserve observation time.
- Compare source timestamps with conversion time.
- Flag later or unknown timestamps.
- Label the analysis current-source reconciliation.
- Explain that later activity can change historical results.

Apply the same caution to declared answers that may have been edited or supplied later.

Do not assign one current answer to several past conversions as though it was submitted at each.

## Fallback is not missingness

Confirm fallback eligibility separately from comparison usability.

Example:
- Primary Direct, secondary Organic Search: use secondary if the agreed rule permits.
- Both Direct: retain Direct as observed tracking.

If fallback postdates conversion, it may be used in a confirmed current-source analysis with a timing flag. Never describe it as the source of the earlier conversion.

Preserve offline and campaign categories unless explicit evidence and confirmed mappings justify greater specificity.

## Optional connector detail

Some CRMs distinguish Original Source, Latest Source, and Record Creation Source. Others offer session or event histories.

Inspect actual property definitions. Do not assume the field label establishes its timing or meaning.

## Exclusions and privacy

Apply only agreed exclusions and show counts.

Keep qualification separate from attribution. Do not silently remove small companies, customers, suspected spam, or tests.

Expose personal record-level evidence only to the authorized audience.

Use synthetic or fully anonymized examples in public materials. Remove names, emails, domains, CRM links, IDs, exact identifying timestamps, and sensitive free text.
