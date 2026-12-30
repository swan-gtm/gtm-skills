# The machine-readable layer

An agent reading a page gets a response, not a browser. Everything here is about what that response contains. Test each item with a plain fetch of the URL, then compare it with the rendered page; the gap between the two is the finding.

## Fetch versus render

- **Empty response, full page.** If the fetched HTML has no product text, the site renders client-side and an agent that does not execute scripts sees nothing. Server-render the pricing, product and docs pages, or ship a text fallback.
- **Content behind an interstitial.** Consent walls, age gates and region gates that return a redirect before content are a fail for a non-browser fetcher even when the page is public.
- **Bot protection.** A challenge that returns a 403 or an empty body to a fetcher blocks every step at once. Check the rules, not just the page: a WAF rule aimed at scrapers usually catches agent fetchers too.
- **Crawler rules.** Read the crawler rules file and check, per user agent, whether the pages on the path are allowed. A rule that allows search crawlers and blocks assistant and agent fetchers closes discover without any visible symptom.

## Pricing as data

- The number must exist as text in the response, with its unit and its currency, on a URL that does not require a session.
- Plan tables built as images, canvas or a comparison widget with no server-rendered fallback are the most common image wall. If the table is a widget, ship a static HTML table of the same facts underneath it.
- Publish the pricing page in the sitemap and keep the URL stable. Agents cache and cite the URL they were given; a redesigned path breaks every reference to it.

## Structured data worth having

Only mark up facts that are true and visible on the page. Structured data that contradicts the page is worse than none.

- `Organization`: name, URL, logo, same-as links. Feeds entity resolution, which decides whether an agent recognises the brand at all.
- `Product` or `SoftwareApplication` with `Offer`: price, currency, unit, availability. The machine-readable twin of the pricing page.
- `FAQPage` on the pages that answer one question each. Cheap, and it is the shape answers lift.
- `BreadcrumbList` on docs and comparison pages, so an agent can place a page in the site's structure.
- `HowTo` and `Article` where they genuinely apply, with an author and a date.

## Docs and the public reference

- A public, text, linkable reference beats a beautiful one behind a login. If the reference is gated, everything an agent needs to understand the product is behind the same wall.
- Every doc page needs a stable URL, a plain-language summary at the top, and code in text rather than screenshots.
- A machine-readable index of the docs helps more than a prose table of contents: one page listing every reference page, its URL and one line on what it covers.

## The index file, honestly

A plain-text file at the root listing the pages worth reading, with a one-line description of each, is a low-cost experiment and nothing more. No major search engine has committed to using it, so it belongs in the fix list as a cheap add-on to a site that already has its content and pricing in text, never as the headline fix. Never present it as a ranking factor.

## Sitemaps and stability

- Every page on the buying path belongs in the sitemap, including pricing, comparison, docs and legal terms.
- Keep URLs stable. Redirect chains and query-string variants split the page an agent cites.
- Legal terms, refund policy and data-handling pages are part of transact, not boilerplate: an agent asked to buy reads them before it commits.

## What not to chase

Page speed, Core Web Vitals, image compression and design polish are real work for humans and do not move any of the five steps. Put them in the appendix and say so, or the report reads like a technical SEO audit wearing a new title.
