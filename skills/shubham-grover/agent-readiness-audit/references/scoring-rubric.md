# Scoring rubric: five steps, four states, one ordering

The score exists to rank fixes. Compute it after the evidence is written down, and never let it become the headline.

## The four states

| State | Means | Counts as |
| :--- | :--- | :--- |
| `pass` | The step completes with no human and no missing fact. Evidence is a URL plus the text that did it. | 2 points |
| `partial` | The step completes but a fact is missing, stale or ambiguous, or one extra human touch is needed to finish it. | 1 point |
| `fail` | The step cannot complete. The wall is identified and quoted. | 0 points |
| `blocked` | The step was not tested because an earlier step stopped the path. | no points, no penalty |

A step scores 2, 1 or 0, and the task's maximum is 10. Report the task score as `points / 10` with the blocked count beside it, always: `7 of 10, 1 step blocked`. Two tasks with the same points and different blocked counts are different findings, and the blocked count is the one that moves work.

## What separates pass from partial

Decide these once per engagement, write them down, and apply them to every task.

| Step | Pass | Partial |
| :--- | :--- | :--- |
| Discover | The company is named for the task and the answer links a page that serves the task | Named, but the link goes to a homepage or a generic category page |
| Understand | Product, audience, limits and what it does not do are all stated in the page text | One of the four is missing, or only inferable from a video, a logo wall or a demo |
| Price | A number, its unit and the terms are in text on a public page | A band or a starting price is public, the real number needs a form or a call |
| Compare | Facts for a named competitor are on the page in text: inclusions, limits, contract, migration | Comparison exists but is marketing copy ("better together") with no numbers or limits |
| Transact | Trial, checkout or a written purchase request an agent can complete or hand off, with the handoff stated | Path exists but needs an email verification loop, a calendar booking or a sales reply with no stated turnaround |

## The ordering rule

Sort the fix list by `steps unblocked`, then by `steps moved from partial to pass`, then by effort, cheapest first. A fix that unblocks a step further down the path is worth more than a fix that polishes a step already passing, because everything after the blocked step is currently untested.

Worked ordering for one task, `buy a 25-seat annual plan`:

| Finding | Effect | Steps unblocked |
| :--- | :--- | :--- |
| Price only behind "talk to sales" | price fails, compare and transact untestable | 2 |
| Plan table rendered as an image | price unreadable as text | 1 (price), 1 partial (compare) |
| No competitor facts anywhere on the site | compare fails | 0, blocks nothing else |
| Missing `Product` structured data | nothing | 0 |

The image table and the form gate are the same wall seen twice: fixing the price as text on a public page closes both, so they are one line on the list, not two. Merging findings that share a cause is most of the value of this rubric.

## Effort, and the trap in it

Estimate effort in half-days of the team that owns the page, and mark the owner: product marketing for price and comparison copy, engineering for rendering and checkout, devrel for docs. Do not put a cheap engineering fix above an expensive content fix when the content fix unblocks two more steps; that is the trap that produces audits nobody acts on.

A price change is a commercial decision, not a content edit. If the client will not publish a price, the honest fix is a published band with the terms, and the audit should say so plainly instead of listing "publish pricing" as a two-hour task.

## Worked example, start to finish

A 200-person B2B vendor, task "buy an annual plan for 25 seats". Fictional, but the arithmetic is the pattern.

- Discover: named for the task, links a pricing page. `pass`, 2.
- Understand: page text says what the product is and who it is for, never what it does not do. `partial`, 1.
- Price: the only page with numbers renders the plan table as an image and puts the annual rate behind "talk to sales". `fail`, 0.
- Compare: not tested, the path stopped at price. `blocked`, 0.
- Transact: not tested. `blocked`, 0.

Score: `3 of 10, 2 steps blocked`. The single finding is the price. Publish the table as text with the annual rate and the seat terms, and the same run goes to at least 5 of 10 with one step left to test. Reporting "3 of 10" without the blocked count would suggest a broad failure; the real finding is one page and two untested steps.

## When the human wall is a policy, not a fault

Enterprise, healthcare, financial and public-sector sellers often must keep a human in the purchase. That does not make the step a fail. Score it on the handoff: is the qualification path written down and machine-readable (what the product does, who it is for, the price band, how to request a quote, the response commitment), and can an agent complete the request without a form that rejects it. A stated handoff is a `pass` for the step. An unstated one is a `fail` with the same score as a broken checkout, because an agent has no way to tell the difference.
