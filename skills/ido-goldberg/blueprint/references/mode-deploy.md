# Verify a play before turning it on

## Prepare

Read the approved scope, local rules and current configuration. Identify the exact workspace, play revision, owner, sender, audience, limits, integrations and rollback. Check for existing sequences and automations covering the same people. One system owns each next touch. Leave active conversations with their current owner until reconciled.

Show a diff and estimated cost. Get approval before staging. Keep triggers disabled and outward actions in draft or approval mode. Never rename or remove existing CRM stages or properties. Propose a separate mapping if required. If a safe test isn't possible, stop at a preview and name the missing check.

## Test with external effects disabled

Use authorized test inputs. Check the resulting state, including what did **not** happen.

| Case | Evidence required |
|---|---|
| Eligible example | Expected output for the right account, owner and recipient. Inspect the actual draft and its claims. |
| Exclusion | A blocked record stays out. No send or unintended write appears. |
| Change after queuing | Simulate an opt-out or reply on either channel. A fresh check must prevent the pending touch. |
| Timeout and retry | Reconcile the first attempt by its operation ID. Demonstrate no duplicate action or double reservation. An unknown result stays pending. |
| Limits or unavailable data | A reached cap, revoked permission or incomplete read holds affected work and gives the operator a reason. |

Adapt the cases to the actual play. Record expected versus observed, source, run identifier, cost and time. A checklist, success message or completed chat alone proves nothing. Report skipped tests as unverified. A paper walkthrough remains a preview.

## Launch separately

Only after applicable tests pass, ask for explicit approval of the named live action, volume, sender, spend and stop conditions. Executive senders require their designated approver. Enabling recurring or autonomous work requires its own approval. Confirm fresh eligibility, replies, suppression, limits and ownership immediately before acting. If those protections cannot be enforced, keep manual review.

Start with the smallest approved batch. Check actual provider or destination records. On a mismatch, prevent further actions within the approved scope, alert the owner and reconcile before restarting. Never retry an uncertain external write blindly.

Log who changed what, when, why, the previous configuration, evidence and next review in the client run file. Reverting settings cannot recall sent messages. Report launch state separately from business results. At review, compare equal windows and denominators and inspect replies for actual interest.
