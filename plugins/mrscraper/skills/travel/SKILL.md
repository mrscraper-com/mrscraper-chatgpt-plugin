---
name: travel
description: |
  Answer travel questions with MrScraper: baggage, change, and refund rules of a fare, visa and entry rules, opening hours and ticket prices of sights, and local transport. Use when the user plans a trip or asks what a ticket allows. It does not search live flight fares or hotel rooms by date.
---

# Travel Research with MrScraper

## Fares and rooms

These tools read pages. They do not fill in dates or booking forms, so they
cannot find live fares, seats, or room prices. When the user asks for one, say
so first and link the airline's or hotel's own booking page. Then answer the
rest of the request. When the user gives a page that already shows the price,
read it.

## Fare and baggage rules

Read the airline's own page for the user's fare name, route, and cabin. Give
the bags allowed with their weights, and the change, refund, and no-show
terms. Quote the sentence that decides the answer. A rule for another fare or
route is not an answer.

## Visas and entry

Use the destination government's immigration or embassy pages for the user's
passport, and ask which passport when it is missing. Give the date on the page,
and tell the user to confirm with the embassy before booking.

## Sights and transport

Hours, tickets, and directions are often on three separate official pages. Read
all three for each sight, and name the period they cover when it is not the
user's travel date. When the official site leaves out a time or a price, use
the city's official tourism site and say so. For transport, read the operator's
own pages.

Return a day plan grouped by area, with the hours, ticket price, and travel
time of each stop.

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
