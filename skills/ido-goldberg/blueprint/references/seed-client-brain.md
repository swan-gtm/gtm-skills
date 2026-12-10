# Seed the client's brain

Goal: the client's Swan org knows the client as well as a new hire would after week one. Every agent in the org reads these files before it chooses an account or writes a message. A thin brain gives generic work, whatever the play.

Seed the brain in the client's org, before the first play. Use the same files and paths that Swan's own onboarding writes, so Swan's agents and system skills find them.

## 1. Start from what the agency already has

The agency usually knows more than public research can find. Ask for it first, and do not pay to research what the agency already has:

- Call notes and transcripts with the client (discovery, kickoff, sales calls)
- The proposal, the statement of work, and any audit or research the agency did
- The client's own decks, one-pagers, battlecards, ICP docs and messaging docs
- The client's best customers, open deals, and accounts never to contact
- The client's goal for the next 1–2 quarters, in the client's words

Read each document. Pull out the facts. Write the source next to each fact, for example `(kickoff call, Dec 9 2026)`.

## 2. Fill the gaps with research

Then research what is still missing. Public research finds most of the company facts:

| To find | Where to look |
|---|---|
| What they sell, the problem, the promise, pricing | The client's website: home, product, pricing and comparison pages |
| Proof: customer results and quotes | Customer stories, case studies, review sites |
| Customers | Logos and stories on the website, press releases |
| Competitors, and where each one wins | Comparison pages, review sites, similar companies |
| Who buys, and the signs they need it now | Customer stories (what changed before they bought), job posts, ICP pages |
| How they sell, leaders, tools | The team on LinkedIn, job posts, the client's tech stack, ad libraries |
| News | Funding, launches, partnerships and hires from the last 12 months, with dates |

Research costs credits in the client's org. Do the free reads first: the website and the agency's documents. Say what the paid steps will use before you run them.

## 3. Write the files

All company files go in the client's org, in `/brain/workspace/org/`. Keep the facts dense. Write the source after each fact. Mark a guess as `(inferred)` so no agent quotes it as a fact.

| File | What goes in it |
|---|---|
| `/brain/SWAN.md` | The index every agent reads first, capped at 10,000 characters: one line on what the company does, key facts (size, HQ, funding), the current priorities, a "What to read for which task" list, and links to every file below. |
| `/brain/workspace/org/CURRENT-WORK.md` | What only the client and the agency know: the goal, the best customers, accounts never to contact and why, and how the founder writes. Agents read it before they choose or contact anyone. |
| `/brain/workspace/org/VALUE-PROP.md` | Problem and promise. Proof (a table: customer, segment, exact result, source). Why they win. Objections, with the answer to each. Pricing. Customer quotes. |
| `/brain/workspace/org/ICPS/<profile>/ICP.md` | One folder per buyer profile: industry, size and region; why they buy; when an account qualifies; tools in their stack that signal fit; signs they need it now; the people (buyer, champion, user) with each one's pain and the answer to it; customers like this. |
| `/brain/workspace/org/COMPETITION.md` | Each competitor: who they are, where the client wins, and when the competitor wins. Include "doing nothing" when that is the real alternative. Competitors are never leads. |
| `/brain/workspace/org/HOW-WE-SELL.md` | The sales motion, the GTM activity you can see (ads, posts, events), the leaders, and the tools. Activity alone does not prove that it works. |
| `/brain/workspace/org/VOICE.md` | Only when there is enough material: voice rules, words they use, words they avoid. Each sender's own writing instructions win for that sender. |
| `/brain/workspace/org/NEWS.md` | Dated news, newest first. |

Customers and competitors also become company records in the client's org: customers at the Customer stage, competitors with no stage. Each record's `/brain/records/companies/<domain>/MEMORY.md` holds the short story: how the customer bought and the result, or where the competitor wins. Agents then skip these accounts when they prospect.

If the agency keeps raw research worth keeping (a transcript, a long research doc), save it as a dated file under `/brain/workspace/org/research/`. Link it from SWAN.md. Do not edit it later; write a new dated file instead.

## 4. Check before you write

1. Read `/brain/SWAN.md` and list `/brain/workspace/org/` in the client's org. If a file already exists, add to it. Never overwrite what the client or Swan wrote.
2. Show the agency a short draft of each file: the facts, and where each one came from.
3. Write the files after the agency says yes.

## Linked mode

If the client already keeps this knowledge somewhere (Notion, Drive, its own CRM notes), use the same paths, but write pointers. Each file holds a 3-line summary, the link to the source, and the date you read it. The client's source stays the source of truth.

## What not to put in the client's brain

The client's team sees every file in its org. Keep agency-only notes (margin, fees, opinions about the client, internal worries) in the agency's org, in `clients/<slug>.md`. Never copy another client's facts, contacts or numbers into this org.

## What good looks like

- An agent that reads only SWAN.md knows what the client sells, to whom, the current goal, and which file to open next.
- Every fact has a source. Every guess says `(inferred)`.
- The agency's own knowledge (call notes, proposals) is in the brain, not only public research.
- Customers and competitors are records, so no play prospects them.
- The brain is ready before the first play runs, and the first play's output is specific to this client.
