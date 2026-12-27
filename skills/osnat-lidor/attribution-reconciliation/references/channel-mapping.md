# Channel mapping and comparison rules

Read when confirming mappings, interpreting answers, or calculating metrics.

## Establish a shared comparison level

Use the company’s declared channel names as the starting point. Do not force every tracked category into a form option.

Preserve detailed tracked categories even when a broader comparison group is needed.

| Declared answer | Decision to confirm |
|---|---|
| Search Engine | Organic Search only, or a combined search group? |
| Social Media | Should paid and organic social both count as matches? |
| AI Engine | Which explicit tracked category identifies AI referrals? |
| Coworker or Friend | Keep separate from website referral traffic. |
| Event | Do not equate all offline records with events. |
| Other | Inspect free text; retain Other when no channel is identifiable. |

Show all configured form options, even when their count is zero.

Save the confirmed mapping, comparison groups, and any category with no comparable tracked equivalent.

## Preserve partial information

Normalize clear synonyms without adding meaning:

- “Google” → Search—paid/organic unknown.
- “LinkedIn” → Social—paid/organic unknown.
- “ChatGPT” → the confirmed AI channel name.
- “A colleague recommended it” → personal recommendation.
- “An agency” → ambiguous unless the discovery mechanism is stated.

A mapping approved for a dropdown does not automatically apply to weaker free text. Confirming Search Engine = Organic Search does not establish that every “Google” answer means organic.

If several channels are named without a primary, retain Multiple/ambiguous. Do not select the first mention.

If dropdown and free text conflict, preserve both and flag the conflict. Use tracked fallback unless a confirmed rule resolves it.

Keep Blank, Other, Unmapped, partial-channel information, and Multiple/ambiguous distinct.

## Comparison statuses

Assign one status:

- Match: interpretable, comparable declared and tracked categories agree.
- Mismatch: interpretable, comparable categories differ.
- Declared-only: declared is interpretable; tracked is absent or uninterpretable.
- Tracked-only: tracked is interpretable; declared is absent or uninterpretable.
- No CRM equivalent: declared identifies a channel without a confirmed comparable tracked category.
- Insufficient detail: both sides contain information, but their specificity prevents the agreed comparison.
- Unresolved: neither supplies an interpretable channel.

A specific declared channel versus retained Direct is a mismatch, not declared-only.

Track comparison eligibility separately. A broad answer can supply the final source without supporting a paid-versus-organic comparison.

“No CRM equivalent” does not mean technically untrackable. An event may generate tagged visits without having a dedicated traffic-source category.

## Capture rate

For each comparable declared channel:

Matching tracked records / all records declaring that channel.

Separate uncaptured records into:
1. Different interpretable tracked category.
2. Missing or uninterpretable tracking.
3. Insufficient detail for comparison.

Do not force partially identified answers into a narrower denominator.

## Overall agreement

Matches / all interpretable, comparable declared–tracked pairs.

Include retained Direct. Exclude missing or uninterpretable answers, no-equivalent channels, and insufficient-detail cases.

Show:
- Matches and eligible denominator.
- Eligible records / total population.
- Excluded counts by reason.

Never present an agreement percentage without showing how much of the population it covers.

## Final-source precedence

Use explicit declared information first, including a channel with an unknown subtype.

Otherwise use the selected interpretable tracked category, including Direct. If neither is usable, use Unresolved.

Every record receives exactly one final source. Preserve secondary mentions separately.

A source difference may describe different moments in a valid journey. Do not interpret the declared answer as verified truth or the tracked category as an error.
