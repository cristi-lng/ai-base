---
name: ai-base-search-reddit
description: Search and fetch Reddit posts, threads, comments and subreddit data via authenticated .json endpoints. Use when the user mentions reddit, a subreddit (r/...), asks what reddit says about something, or wants to read or search reddit threads and comments.
---

# Search Reddit

## Instructions

- Do NOT fetch reddit HTML pages (`www.reddit.com/r/...`, `old.reddit.com/...`) — they are JS-rendered and text extraction returns almost nothing.
- Do NOT use `web_search` for reddit content — reddit blocks crawlers, so it returns 0 results.
- Do NOT fetch a reddit URL without passing `auth: "reddit"` to `fetch_content` — anonymous requests get HTTP 403.
- Do NOT set up auth yourself — the `reddit` profile already exists in `~/.pi/agent/web-search.json`. If a fetch fails with a cookie error, stop and tell the user; the fix is machine setup (Chrome login, `libsecret-tools`), not config changes in-session.
- Do NOT send a search query with raw spaces — URL-encode it first (`q=my%20query` or `q=my+query`), otherwise the request breaks.
- Do NOT dump a full reddit response — they are large (a 5-post fetch can exceed 80 KB). Pass `&limit=25` on every listing/search URL, then read the stored result in slices with `get_search_content`.
- Do NOT try a failing Reddit request more than 3 times in total. After 3 failures, stop and ask the user to find the thread in their browser.

## Typical flow

1. Search: `https://www.reddit.com/search.json?q=<query>&sort=top&t=year`
   (within one subreddit: `/r/<sub>/search.json?q=<query>&restrict_sr=1&sort=top`)
2. Pick threads from `data.children[]` using `title`, `score`, `num_comments`.
3. For the good ones, fetch the thread with `auth: "reddit"`:
   `https://www.reddit.com/comments/<post_id>.json?sort=top` (works without the slug).
4. Read comments: top-level are `data.children[]`; replies under `data.replies.data.children[]`.

## URL recipes

- Subreddit listings: `https://www.reddit.com/r/<sub>/top.json?t=day|week|month|year|all&limit=25` (also `/new.json`, `/hot.json`).
- Pagination: take `data.after` from a response and append `&after=t3_xxxxx` to the next request.
- Useful fields: `title`, `selftext`, `score`, `num_comments`, `permalink`, `created_utc`, `author`; comments use `body`. Skip `media_metadata` and `preview` blobs unless images are explicitly needed.

## Troubleshooting

- `HTTP 403: Blocked` → `auth: "reddit"` was not passed, or the profile is missing from `~/.pi/agent/web-search.json`.
- `could not read browser cookies ... does not contain cookies` → the user is not logged into reddit in Chrome, or has never visited reddit there. Ask them to open Chrome, log in, and retry.
- `No detected Chromium profile contains a cookie database` → Chrome is not installed or the profile path changed; machine-level setup problem.
- Cookies fail to decrypt on Linux → `libsecret-tools` (secret-tool) is missing or the keyring is locked. Ask the user to install it / unlock the keyring, then retry.
- Do NOT try Firefox cookies — this toolchain reads Chrome only.
