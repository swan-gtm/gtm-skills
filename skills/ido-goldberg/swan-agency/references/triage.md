# Daily portfolio review

Use the thresholds below to interpret a flag. The live overview supplies its own attention codes. The fallback reconstructs what it can from individual reads.

| Signal | What to check | Decision |
| --- | --- | --- |
| Inactive plan | Confirm status and renewal with the payer. | Keep it out of active totals. Check the inactive filter before assuming access was lost. |
| Critical (red) | An active client is out of credits, or more than half the agents are blocked or more than half the enabled automations repeatedly fail. Either majority requires at least two affected. | Check the balance in Treasury or the shared cause in Barracks. Count affected automations, never individual failed runs. |
| Needs attention (amber) | One blocked agent, exactly half affected, unknown totals with a blocker, or an isolated recurring failure. | Check the individual blocker. Two of three blocked agents qualify as critical. Two of four stay amber. |
| Low credits | At most 10% of the plan remains. Estimate whole days left as remaining credits × 30 divided by credits used over 30 days, rounded down. | Compare with renewal. With zero spend or missing data, skip the projection. |
| Late reviews | Latest review more than seven days old, absent or unavailable. | Inspect the last successful run before reporting progress. |
| Stale KPI | Time since the last successful refresh exceeds the configured interval. | Check the source. Keep the last good value and its date. Never invent a replacement reading. |
| Approvals | Split into 0–2, 3–6 and 7 or more days old. | Look at the oldest approvals and sender readiness together. At daily capacity, a queue taking more than one day to drain deserves a separate check. |
| Client follow-up | Three or more overdue, open, unsnoozed tickets for one client teammate. | Draft one reminder under 110 words. Lead with the two or three most consequential items. Keep the remaining count. |

## What the counts mean

**Tickets** combines visible agency assignments across all listed clients, including inactive clients. Use the email in the picker to distinguish teammates with identical names. Counts reflect loaded rows. The 50-ticket limit applies per client before filtering. If a list is incomplete, older tickets may have earlier deadlines. Refresh to catch changes by other people.

The map uses the larger of the personal and team ticket counts because they can overlap. **Town Hall → To do** has a narrower scope. The client overview counts open tickets assigned to current agency members. It excludes client-owned, snoozed and expired tickets. An Admin in that client workspace sees all agency assignments there. A Member sees only their own. Zero means no visible assignments for this viewer. Refresh after membership or assignment changes.

Use the overview total even when the list is shorter. It returns at most 50 summaries, newest first. If the total is 63, the oldest 13 are outside this view. Check the source for deadlines before declaring anything clear. Account checks and outreach approvals are separate from the ticket count. If the overview lacks the agency fields, report unavailable coverage and avoid guessing ownership.

When ticket actions are enabled, open one agency assignment and answer each outstanding request. Inspect the recipient and full content of any staged send. Choose **Review answer** and confirm only if the client and effects match. Snoozing temporarily hides the ticket. Dismiss with a reason only when the run should stop without receiving an answer. If the result is uncertain, check the ticket in the source before retrying.

**Open** separately checks up to 500 visible tickets in pages of 25. Use it to find overdue client follow-ups. When the agency list is incomplete or access is limited, the list groups tickets by person without assigning them to a team. Closed and snoozed tabs cover up to 100 each. Harbor checks up to 500 approvals in pages of 50. When the limit is reached, describe the visible subset and check the source for older work before claiming the queue is clear.

## Three demo walkthroughs

**Cove → Pineport.** The client has two open tickets. One asks whether to narrow prospecting. Teams with at least 50 employees produced 9 positive replies from 148 contacts (6.1%). Smaller teams produced 1 from 212 (0.5%). Propose a limited test on the larger segment, keep current sequences running and compare qualified meetings as well as reply rates. The pricing reply is a separate approval. A targeting decision never authorizes sending it.

**Cove → Windrow.** The balance is 260 of 8,000 (3.25%). Open Treasury, check renewal and compare the projected runway. If the client will run out first, agree on a bridge amount and confirm both post-transfer balances. The prompt must stop if either balance changed. If renewal comes first, monitor instead.

**Cove · 18 → Luma Bay.** The demo reports a disconnected sender and 41 waiting sequences. Reconnecting belongs to the sender owner. Check that the intended sender is available, then inspect one pending sequence for fit, accuracy and existing contact. Recheck before approving. Verify the queue moves and the next run succeeds. Never bulk-approve the backlog to make the alert disappear.
