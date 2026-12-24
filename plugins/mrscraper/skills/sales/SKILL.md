---
name: sales
description: |
  Research companies for sales with MrScraper: a brief before a call, companies that fit an offer, competitors side by side, and recent company news. Use when the user prepares a pitch or meeting, asks what a company does or what is new with it, looks for companies to approach, or compares competitors.
---

# Sales Research with MrScraper

Research companies first. Name a company's published leadership when it
matters, and link its public contact page. When the user needs one person's
work contact for outreach, use enrichPerson if the client lists it (see
[mrscraper](../mrscraper/SKILL.md), Step 7). Do not collect personal emails,
phone numbers, or profiles from web pages.

## Brief before a call

Read the company's own site first, then the news. Fit the brief on one page:

- What it sells, to whom, and how it makes money.
- Its size and locations, as the company states them.
- News from the last three months, each item with its date. Add
  after:YYYY-MM-DD to the search query to get recent results.
- Three questions to ask, each tied to something in the brief.

## Companies to approach

1. Turn the user's offer into a test: industry, size, place, and a sign that a
   company needs it.
2. Collect names from directories, trade associations, and industry lists.
3. Read each company's own site and keep the ones that pass the test.

Return a table with the company and its link, what it does, its size, and why
it fits. Mark a figure that comes from a directory instead of the company.
Return fewer companies than asked rather than weak matches.

## Competitors

Read each company's home page and pricing page, including the user's own.
Compare offer, audience, entry price, and main promise in one table. Then say
where the user's company is weaker and where it is stronger.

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
