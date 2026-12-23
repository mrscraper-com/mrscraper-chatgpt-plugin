---
name: software
description: |
  Research software and APIs with MrScraper: how-to answers from official docs, what changed in a release, upgrade steps, and what a plan costs for the user's size. Use when the user asks how to set something up, what is new in a version, whether an upgrade breaks something, or which tool is cheaper.
---

# Software Research with MrScraper

Use the project's own docs, release notes, repository, and pricing page.

## Docs

Read the docs for the version the user runs. When they did not say, answer for
the current version and name it. Give the steps or code from the docs, and mark
what you added yourself.

## Releases and upgrades

Read the release notes and the upgrade guide, not only the announcement. Give
the version and its date, and any security fix. Then go through what the user
said they use, say what breaks and what does not, and list the upgrade steps in
order.

## Plans and prices

Read the official pricing page and work out the total for the user's own size:
billed monthly, billed yearly, and past the plan's limits. Pricing pages often
show only one billing period in their text. Read the page once with scrapeHtml
to find the other. Compare plans that include what the user needs, not the
cheapest names.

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
