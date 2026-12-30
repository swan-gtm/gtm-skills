# Step checks: what to look for and what evidence to keep

Run the checks in order per task. For every check record the URL, the response you got, and one of `pass`, `partial`, `fail`, `blocked`. A check without a URL is not a finding.

## 1. Discover

- Write the task as the buyer's sentence, then run it on the surfaces that matter to the client's category: an assistant with a search tool, a citation-first answer engine, and a search engine's AI answer. Note which surface produced a link and which produced only prose.
- Record the landing URL each surface gives. A homepage link when the task named a specific job is a partial, not a pass.
- Check the brand is retrievable for its own name plus the task ("<brand> pricing", "<brand> vs <competitor>"). A brand invisible on its own comparison query has no evaluation path.
- Evidence to keep: the task sentence, the surface, the landing URL, and the answer text that carried it.

## 2. Understand

Four facts, and the page text must carry all four: what the product is, who it is for, what it does not do, and what it costs in effort to adopt.

- Read the page with images and video ignored. If the value proposition exists only in a hero image, a customer logo strip or a two-minute demo, the step is partial at best.
- Check the first paragraph. Agents quote and lift from plain statements, not from a headline pun.
- Look for the "not for" statement. Its absence is the most common partial in B2B, and it is the sentence that stops an agent recommending the product for the wrong job.
- Docs and API reference, if the product has them, are part of understand: is there a public, text, linkable reference without a login?

## 3. Price

- Is there a number, a unit and the terms on a public page: per seat, per month, annual commitment, what is metered, what triggers an overage?
- Is the price in HTML text, not an image, a canvas, a PDF or a JS-rendered widget with no fallback?
- Does the page require an email to see the number? That is a fail, however friendly the form.
- If the model genuinely is custom, is there a published band or a floor, and a stated path to a quote?
- Evidence: the exact string that carries the price, or the exact element that hides it.

## 4. Compare

- Pick the competitor the buyer actually shortlists, not the one the client prefers. Two competitors is enough for the audit; more is a content project.
- Look for facts an agent can weigh: inclusions, limits, contract length, migration path, support terms, proof with numbers. "Better together" copy is a partial.
- Check whether the comparison page is indexable and reachable from the pricing page. A comparison buried three clicks deep is not on the path.
- Check the third-party pages an agent reads instead: review sites, directories, marketplace listings. If the client's facts are wrong there, that is a finding with a different owner.

## 5. Transact

- Try the shortest real path an agent would take: open a trial, open a checkout, or submit a purchase request. Do not enter real payment details in an audit; stop at the point where the path is clear or blocked, and say where you stopped.
- Record every human gate in order: work email with a verification link, a calendar booking, a sales reply, an approval queue, a phone call.
- Check whether the gate is written down. "Our team responds within one business day" is a pass for the handoff. An unexplained form that returns a generic thank-you is a fail.
- Check the post-purchase path too when the task is a purchase: can an agent read an invoice, a receipt, a licence key or a seat count without a human?
- Evidence: the URL, the gate, and what the page said after you stopped.

## Checks that are not steps

Keep these out of the five-step score and put them in a short appendix, because they explain failures rather than cause them: page weight and render time, cookie consent behaviour, analytics and consent-mode gaps, broken links in the docs, and the client's own brand-consistency issues. Mixing them into the score is how an audit becomes a checklist.
