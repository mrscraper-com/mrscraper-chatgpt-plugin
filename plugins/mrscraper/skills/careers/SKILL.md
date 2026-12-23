---
name: careers
description: |
  Find jobs with MrScraper: openings by role and place that still take applications, their requirements, published pay, and the employer's background. Use when the user looks for work, asks whether a company is hiring, or wants to know what a role asks for or pays.
---

# Job Research with MrScraper

## Openings

Search results keep job pages long after they close. To find live ones:

1. Search for the role and place, with after:YYYY-MM-DD set about 30 days back.
2. Read the employer's current job list before single openings: its careers
   page, or its page on a hiring site such as Lever, Greenhouse, Ashby, or
   Workday.
3. Read each opening. It is open only when the page describes the job and still
   takes applications.

Return a table with the title and link, employer, place and remote policy, main
requirements, pay when published, and the posted or closing date. Return fewer
openings than asked rather than closed ones, and list separately those you
could not confirm.

## Requirements and pay

Compare several current openings for the role, and report what most of them ask
for. Give pay only from an opening, the employer, or official statistics, and
say which.

## The employer

For an employer's background before an interview, follow "Brief before a call"
in [sales](../sales/SKILL.md).

The user applies on the employer's own page. Do not collect recruiters'
personal contact details.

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
