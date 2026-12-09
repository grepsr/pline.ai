---
name: pline-ai
description: Use when fetching web pages, extracting HTML, Markdown or screenshots, scraping URL lists, crawling sites, discovering URLs, or searching through the pline.ai API.
---

# pline.ai API

Use the pline.ai MCP tools that ship with this plugin. The user signs in to pline.ai when the server
first connects and chooses the workspace it uses; there is nothing to configure here and nothing to
ask the user for. If the tools are not connected, ask the user to connect the pline.ai server
from their client's MCP settings rather than calling the API another way.

The server documents itself: read the `pline://guide` resource for usage guidance and
`pline://reference` for every field, output format, action, and constraint.

## Choose the operation

| Need | MCP tool |
|---|---|
| One page | `scrape` |
| Known URLs | `batch_scrape_start`, then `batch_scrape_status` |
| Discover and scrape pages | `crawl_start`, then `crawl_status` |
| Discover URLs only | `map_site` |
| Search results | `search` |
| Remembered sessions (process-local) | `sessions_list` |
| Imported browser sessions (workspace saved logins) | `imported_sessions_list` |

Prefer a batch for known URLs. Size an unknown site with `map_site` before crawling and establish a
page limit within the user's requested scope before starting a large paid job.

## Fetching and sessions

Prefer Markdown for reading. Leave `js_render` and `proxy_strategy` unset initially; the service
decides. `js_render=true` forces a browser; `js_render=false` forbids it and cannot be combined with
actions or screenshots.

To pull fields out of a page, fetch Markdown or HTML and work from that content. Each scrape
response reports what it cost in `meta_data.credits_used`.

The server remembers a session per host and reuses it automatically; pass `new_session=true` only
when a fresh identity is needed. Do not issue parallel calls that share one session.
`sessions_list` shows that process-local map only.

For a saved login from the Pline extension, call `imported_sessions_list`, pick a matching
`session_id` (`imp_*`), and pass it to `scrape`. When a page seems to need authentication and you
do not already have a session id, list imports first; the server does not auto-inject one.

Scrape and batch accept `actions`. Crawl takes per-page options such as `actions`, `output`, and
`js_render` directly.

## Background jobs and results

`batch_scrape_start` and `crawl_start` return an `id`. Check progress with `batch_scrape_status` or
`crawl_status`; on completion the status includes download links (batch: JSONL, crawl: ZIP). For long
jobs, return the ID and current status. Use `batch_scrape_cancel` or `crawl_cancel` when requested.

Check the returned `status` and `data`; empty content can be a soft failure. If rendering was unset,
retry with `js_render=true`; if pinned to the basic proxy tier, remove the pin. Report the API's error
detail and `request_id` when available. Preserve the user's requested outputs.
