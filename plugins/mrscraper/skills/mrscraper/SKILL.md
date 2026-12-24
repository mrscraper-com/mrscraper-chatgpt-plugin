---
name: mrscraper
description: |
  Connect, authenticate, route, and troubleshoot MrScraper MCP, check account usage with the status tool, send MrScraper feedback on earlier results with sendFeedback, and look up a professional contact or a company with enrichPerson and enrichCompany. For a known public URL, retrieve HTML, Markdown, a screenshot, brand data, or structured JSON with mrscraper-fetch; use mrscraper-web-search for query-first discovery through web search.
---

# MrScraper MCP

Use this skill for connection and authentication checks, tool selection, shared
response handling, account status, feedback, enrichment, and troubleshooting.
Load the focused fetch or web-search skill for page retrieval and web search.

MrScraper MCP has six scraping and search tools, two enrichment tools, plus
account status and feedback:

| Tool | Description |
| --- | --- |
| status | Return the raw account status API response without summarizing, redacting body fields, or adding calculated fields. |
| scrapeHtml | Retrieve the raw HTML of a page. Browser rendering and a screenshot are optional. |
| scrapeMarkdown | Retrieve a page as Markdown. Browser rendering is optional. |
| getScreenshot | Capture a base64 PNG screenshot of the full page, the top viewport, or a custom viewport size. Browser rendering is always enabled. |
| scrapeBrand | Extract a website's colors, typography, logos, and social links as JSON. |
| scrapeJson | Extract structured JSON from a page using a natural-language prompt. Append Json Schema: and a JSON schema to shape the output. |
| webSearch | Search the web and return ranked results with titles, URLs, descriptions, and sources. |
| sendFeedback | Send feedback to MrScraper about earlier MrScraper calls in this conversation. Rate each call good, partial, or bad. |
| enrichPerson | Find a person's professional profile, verified work email, and phone numbers from a LinkedIn profile URL, an email, or a full name with a company. |
| enrichCompany | Find a company's firmographic data from its domain, name, or LinkedIn page. |

## Step 1 — Verify or Connect MrScraper MCP

Check whether the current client exposes these seven tools from the MrScraper
MCP provider:

    status  scrapeHtml  scrapeMarkdown  getScreenshot  scrapeBrand  scrapeJson  webSearch

ChatGPT and Codex sign-ins to the managed endpoint also expose sendFeedback
(Step 6) and enrichPerson and enrichCompany (Step 7).

The client may display server-qualified names. Match the provider and
unqualified tool name; do not assume a fixed namespace.

If the tools are already available, use the existing connection. If they are
missing, ask the user to enable the existing MrScraper connection or configure
the managed Streamable HTTP endpoint:

    https://mcp.mrscraper.com/mcp

A self-managed deployment may expose the same tools over Streamable HTTP or
stdio. Connection setup belongs to the MCP client. After setup or reconnection,
list the available tools and confirm all seven names before claiming the
integration is ready. If the client lists other tools, start a new session or
reconnect so it loads the current tools.

## Step 2 — Authenticate

MrScraper MCP authenticates through OAuth 2.1. Authentication belongs to the
MCP connection and is never a tool argument.

When the connection is not authorized, start the MCP client's authorization
flow. Let the client discover the authorization metadata, open the MrScraper
consent page, complete authorization, store the resulting credentials, and
refresh access tokens. The user may need to approve access in a browser, but
must not paste an authorization code, access token, refresh token, API key, or
other credential into the conversation.

Never place credentials in tool arguments, print them, write them into project
artifacts, or manually reproduce the OAuth exchange. Do not configure an
API-key or bearer-token fallback from these skills.

The connection uses two scopes: scrape:read for the six scraping and search
tools, sendFeedback, and the two enrichment tools, and account:read for
status. A tool called without its scope returns 403 insufficient_scope;
reauthorize the connection so the client requests it.

Verify end-to-end access with status, which reads the account without
retrieving a page:

    {}

A successful response confirms that the connection can authenticate and reach
MrScraper. If it fails, report the error and do not claim setup is complete.

## Step 3 — Route the Request

| User outcome | MCP tool or skill |
| --- | --- |
| Research a company, product, trip, school, job, website or brand, company results, or software | The matching skill: [sales](../sales/SKILL.md), [ecommerce](../ecommerce/SKILL.md), [travel](../travel/SKILL.md), [education](../education/SKILL.md), [careers](../careers/SKILL.md), [marketing](../marketing/SKILL.md), [finance](../finance/SKILL.md), or [software](../software/SKILL.md) |
| Read, summarize, or preserve a known public page | [mrscraper-fetch](../mrscraper-fetch/SKILL.md) with scrapeMarkdown, or scrapeHtml when the page structure matters |
| Capture what a page looks like | [mrscraper-fetch](../mrscraper-fetch/SKILL.md) with getScreenshot, or scrapeHtml with a screenshot when the HTML is needed too |
| Extract specific fields from a page as JSON | [mrscraper-fetch](../mrscraper-fetch/SKILL.md) with scrapeJson, or local extraction from retrieved content |
| Get a website's colors, typography, logos, and social links | [mrscraper-fetch](../mrscraper-fetch/SKILL.md) with scrapeBrand |
| Discover relevant pages from a web search query | [mrscraper-web-search](../mrscraper-web-search/SKILL.md) with webSearch, then retrieve selected pages |
| Check the plan, token usage, or remaining tokens | status |
| Report a request the site refused or a result that came back empty, wrong, or missing requested data, or rate earlier results when the user asks | sendFeedback (Step 6) |
| Find a professional contact's work email, phone number, or profile for business outreach | enrichPerson (Step 7) |
| Get a company's industry, size, revenue, funding, or location | enrichCompany (Step 7) |

### Retrieve first, extract locally

scrapeHtml and scrapeMarkdown return raw page content. Produce summaries,
tables, JSON, and other structured output from that content with local analysis
or extraction logic. The raw response preserves complete page context for later
questions, validation, and changes to the requested schema.

Use scrapeJson when the user asks MrScraper to extract the data, or when a
prompt-driven extraction is clearly simpler than local logic. Keep the raw page
as well when later questions may need details that the extraction leaves out.

Prefer this workflow for pages with a shared layout:

1. Retrieve representative pages and inspect their content.
2. Understand the shared page structure and required fields.
3. Define a stable output schema and reusable local extractor.
4. Retrieve the remaining pages, in parallel when safe.
5. Apply the same extractor to every saved response.

Request Markdown when readable text is enough and HTML when an extractor needs
the page structure.

For discovery-first work, call webSearch, select relevant URLs, and retrieve
the pages whose content will inform the answer.

MrScraper MCP does not create AI scrapers, rerun saved scrapers, or list stored
results. Point the user to the MrScraper dashboard at https://app.mrscraper.com
for those.

## Step 4 — Handle Output and Artifacts

Every tool returns the same response envelope in MCP structuredContent and in a
formatted JSON text block:

    {
      "status_code": 200,
      "data": {},
      "headers": {}
    }

data holds the API response body: HTML text from scrapeHtml, or an object with
html and screenshot when a screenshot is requested; Markdown text from
scrapeMarkdown; and JSON from the other tools. Prefer structuredContent when
available. An HTTP or network failure adds error and sets the MCP result's
isError flag; a network failure has status_code null. Invalid inputs are
rejected before any request is sent. Check those signals before trusting data.
Credential-bearing response headers are removed.

MrScraper tools do not accept output paths. When the user requests an artifact,
wait for a successful tool result, select the requested value, and save it with
the environment's local file-writing capability. A screenshot is a base64 PNG
in data.screenshot; decode it before saving an image.

Save substantial intermediate artifacts under the current project's
.mrscraper directory unless the user specifies another location. This project
artifact directory is unrelated to MCP connection credentials. Keep artifacts
out of version control unless the user asks to commit them.

scrapeHtml, scrapeMarkdown, getScreenshot, and scrapeJson always save their
result to the MrScraper dashboard Result tab; no input turns this off.
scrapeBrand, webSearch, and status save nothing.

## Step 5 — Review Account Usage

Call status with an empty object:

    {}

data is the raw account status response, without summaries or calculated
fields. Account details are in data.data, including tokenLimit, tokenUsage,
subscriptionItem, and scraperAllowance:

    {
      "status_code": 200,
      "data": {
        "message": "...",
        "data": {
          "tokenLimit": 100000,
          "tokenUsage": 2500,
          "stripeStatus": "active",
          "subscriptionItem": {
            "name": "...",
            "tokenLimit": 100000
          },
          "scraperAllowance": {
            "remaining": 97500
          }
        }
      },
      "headers": {}
    }

Report the fields the user asked about. The response also carries account
identity and billing identifiers; do not repeat them unless the user asks.
Check remaining tokens before a large batch of page retrievals. status reports
account usage, not the progress of a request.

## Step 6 — Send Feedback

sendFeedback tells MrScraper how earlier MrScraper calls in this conversation
went, so MrScraper can improve its results. It sends data to MrScraper, so the
client asks the user to approve each call. Skip this step when the client does
not list sendFeedback.

Send feedback when:

- The site refused a request, or a result stayed empty, wrong, or missing
  requested data after the deliberate retries in mrscraper-fetch or
  mrscraper-web-search. Tell the user about the problem first.
- The user asks to report or rate a result.

Send at most one sendFeedback call per task, rating up to five calls together.
Do not send feedback on routine successful calls unless the user asks.

    {
      "calls": [
        {
          "tool": "scrapeMarkdown",
          "target": "https://www.example.com/products?page=2",
          "rating": "bad",
          "issue": "wrong_content",
          "note": "Page 2 returned the same products as page 1."
        }
      ]
    }

| Input | Description |
| --- | --- |
| tool | The MrScraper tool that was called: scrapeHtml, scrapeMarkdown, getScreenshot, scrapeBrand, scrapeJson, or webSearch. |
| target | The URL or search query sent in that call, from 1 to 2048 characters. |
| rating | good, partial, or bad. |
| issue | Required for partial or bad: refused (the site refused the request, for example with a sign-in page), empty, wrong_content, missing_fields (scrapeJson left out requested data), slow, or other. |
| note | Optional, up to 500 characters: what went wrong, in your own words. |

Send only these inputs. Never put conversation text, personal information,
credentials, or page content in the note, and remove passwords, tokens, and
signatures from a URL before sending it as target. If the user declines the
request, continue without it. A successful call returns data.received, the
number of calls rated.

## Step 7 — Enrich People and Companies

enrichPerson and enrichCompany look up business contact and company data.
Skip this step when the client does not list them.

enrichPerson takes one identifier, in order of precision:

    { "linkedinUrl": "https://www.linkedin.com/in/username/" }
    { "email": "jane@example.com" }
    { "fullName": "Jane Doe", "companyDomain": "example.com" }

fullName needs company or companyDomain too. enrichment chooses what to find:
profile (name, title, company, and location; 50 tokens), email (the default:
profile plus a verified work email; 100 tokens), phone (profile plus phone
numbers; 250 tokens), or full (email and phone; 350 tokens). Tokens are charged
only for data found.

Use enrichPerson only for the business purpose the user states, such as sales,
recruiting, or partnership outreach to a professional contact. Ask for the
least data the task needs: keep the email default and request phone or full
only when the user asks for a phone number. Do not use it to locate, track, or
profile a private individual, to find a home address or personal contact
details, or for anyone the user describes as a personal acquaintance; explain
the limit and make no call.

enrichCompany takes companyDomain (most precise), companyName, linkedinSlug, or
linkedinId:

    { "companyDomain": "example.com" }

It costs 100 tokens when the company is found and nothing otherwise.

data.data holds the record; a field that was not found is null. A 400 means
the input is incomplete, and costs nothing. A 404 means the company was not
found, 422 means the lookup could not be completed for the input, and 429 means
too many lookups right now: wait before retrying once. A 504 means the person
lookup is still running: retry the same request once a little later to get its
result without paying for a new lookup. A 503 means enrichment is temporarily
unavailable. Report what was found and say which requested fields came back
empty.

## Step 8 — Troubleshoot

- Missing tools: enable or reconnect the MrScraper MCP connection, then confirm
  all seven tools are exposed.
- Unauthorized or expired authorization: reauthorize the OAuth 2.1 connection
  through the MCP client.
- 403 insufficient_scope: reauthorize so the client requests scrape:read for
  scraping and search, or account:read for status.
- Input-contract error: inspect the tool schema and omit inputs that do not
  apply. mrscraper-fetch lists the inputs of each page tool, and webSearch
  takes query, country, and numResults. If the client's schemas show other
  inputs, start a new session or reconnect so it loads the current tools.
- Page incomplete or missing dynamic content: load mrscraper-fetch and revise
  page-loading inputs deliberately.
- Search results weak: load mrscraper-web-search and refine the query,
  country, or number of results.

## Limits

Use another tool for:

- Clicking controls, completing forms, or authenticated browser sessions.
- Parsing local PDFs, documents, spreadsheets, or other files.
- Recurring monitoring, notifications, or scheduling.

When a request needs one of these, explain the boundary and offer the closest
thing MrScraper can do, without calling a tool for it until the user agrees.
Continue with the parts of the request that do not depend on it.
