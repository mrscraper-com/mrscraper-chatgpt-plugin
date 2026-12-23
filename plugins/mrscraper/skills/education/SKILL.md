---
name: education
description: |
  Research study options with MrScraper: scholarships and who can apply, degree programs, tuition for international students, entry and English requirements, and deadlines. Use when the user looks for funding or a course, compares schools, or asks what an application needs.
---

# Study Research with MrScraper

Use the pages of the university or the funder itself. Ranking sites and agents
help find names, but they are not the source. Name the intake year of each fee
and deadline, and say when only another year's is published.

Fees and eligibility depend on nationality and level of study. Ask for them
when they are missing and would change the answer.

## Scholarships

Cover who can apply, what it pays for, the documents, and the deadline with its
time zone. Say whether applications are open now.

## Programs

A full answer takes about four pages per school: the program, international
fees, entry and English requirements, and deadlines. With more than three
schools, ask which three come first.

Return a table with the program and link, length, total tuition for
international students in the school's currency, English requirement, and
deadline.

Leave the application itself to the user, and do not ask for personal
documents.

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
