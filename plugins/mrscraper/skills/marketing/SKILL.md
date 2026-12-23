---
name: marketing
description: |
  Review websites and brands with MrScraper: how a site looks and reads on a computer and a phone, page titles and headings for search, a brand's colors, fonts, and logos, and competitors' messaging. Use when the user wants feedback on a website, asks why a page ranks lower, or needs brand details for a design.
---

# Website and Brand Research with MrScraper

## Website review

1. Capture the page twice with getScreenshot: 1440x900 for a computer and
   390x844 for a phone.
2. Read it with scrapeHtml for the title, meta description, headings, image alt
   text, and sharing tags.
3. Judge the first screen as a newcomer: what is offered, to whom, and what to
   do next.

Return the fixes, the most useful first. For each one, give what the page shows
now, why it matters, and the new wording or change.

## Search visibility

Search for the phrase the user wants to be found for. Then read the user's page
and the pages above it with scrapeHtml, and compare their titles, headings, and
how fully they answer the search. These tools do not show links from other
sites or visitor numbers, so call a cause likely, not proven.

## Brand colors, fonts, and logos

Call scrapeBrand once with the site's address. Give the colors with their hex
codes, the fonts, the logo links, and the social links. When something is
missing, look for the company's public brand guidelines.

## Competitors' messaging

Read each competitor's home page and pricing page. Compare the promise,
audience, proof, and call to action in one table.

## For every answer

- Find pages with MrScraper's webSearch, then read them with scrapeMarkdown,
  several at once. It reads PDF links too. A search snippet is a lead, not a
  source.
- Use at most 3 searches and 12 pages, then answer. Ask the user before going
  further.
- Link each fact to its page and give the date the page shows. List what you
  could not confirm.
- Read only public pages the user may read, and follow each site's terms. When
  a site refuses the request or asks for a sign-in, say so and use another
  source.
- The tools describe their own inputs. Only when a call goes wrong, see
  [mrscraper-web-search](../mrscraper-web-search/SKILL.md),
  [mrscraper-fetch](../mrscraper-fetch/SKILL.md), or, for the connection,
  [mrscraper](../mrscraper/SKILL.md).
