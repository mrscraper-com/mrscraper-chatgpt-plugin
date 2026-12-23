---
name: ecommerce
description: |
  Check products and shops with MrScraper: prices and stock at several sellers, prices in other countries, what reviewers and buyers say, and competitor prices for a shop owner. Use when the user asks what a product costs, where to buy it, whether it is worth it, or how their own prices compare.
---

# Product and Price Research with MrScraper

## Prices and stock

1. Pin down the exact item: brand, model number, size or color, and new or
   used. Compare only that item.
2. Read each seller's own product page. Price comparison sites help find
   sellers, but their prices can be old.
3. Return a table with the seller and link, price and currency, stock,
   delivery cost when shown, and when you read the page.

When the text of a product page lacks the price or stock, read that page once
with scrapeHtml: shops often keep both in the page's data. Say when a
marketplace seller, not the shop itself, sells the item.

## Prices in another country

Set country in webSearch and geoCode in the page tools to that country's code,
and read stores that sell there. Keep the local currency. When you convert,
give the rate, its date, and its source.

## Reviews

Read at least four independent sources, and keep reviewers' tests apart from
buyers' comments. Report the praise and the complaints that several sources
repeat, how many repeat them, and where they disagree. Give each review's
date, and leave out buyers' names.

## Prices for a shop owner

Put the user's own price in the first row, and show the gap to each competitor
in currency and percent.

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
