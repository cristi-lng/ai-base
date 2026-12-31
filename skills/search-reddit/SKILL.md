---
name: ai-base-search-reddit
description: Search and read Reddit posts, threads and comments through a visible Chrome window driven by the Playwright MCP server. Use when the user mentions reddit, a subreddit (r/...), asks what reddit says about something, or wants to read or search reddit threads and comments.
---

# Search Reddit with a visible Chrome window

The user can watch the window and take over at any time. Never click captcha or log in for them.

## Setup check

1. Look for the tool `mcp__browser__browser_navigate`.
2. If the browser server uses `deferred` exposure, the tools are not declared yet. Call `tool_search` with query `browser navigate snapshot find click` first. The tools stay declared after that.
3. If the server is not installed:
   - Tell the user: "The Playwright browser server is not installed. I will add it for this machine."
   - Run with bash:
     `pi mcp add browser --exposure deferred --description "Chrome browser control via Playwright" -- npx -y @playwright/mcp@latest --browser chrome --user-data-dir ~/.cache/pi-browser --output-dir ~/.cache/pi-browser-output`
   - Tell the user to run `/reload` and then say "continue".
   - Check the tools again after reload.
   - If they are still missing, run `pi mcp list`, report the error, and tell the user what to check: Node, npx, Chrome, and the command output.
4. If a server named `browser` already exists, use it.

## Search

1. Build the subreddit search URL:
   `https://www.reddit.com/r/<sub>/search/?q=<url-encoded-query>&restrict_sr=1&sort=relevance&t=all`
   Without a subreddit: `https://www.reddit.com/search/?q=<url-encoded-query>&sort=relevance&t=all`
2. Open it with `browser_navigate`.
3. If Reddit shows "Prove your humanity" or a login wall, stop and ask the user to handle it in the window. Do not click the captcha or log in.
4. Find threads with `browser_find`, or read the snapshot file at `~/.cache/pi-browser-output/page-*.yml` with the `read` tool. Do not paste the whole tool result into chat.
5. Pick the best threads by title, score, and comment count.

## Read a thread

1. Open the thread permalink with `browser_navigate`.
2. Read the snapshot file. It has authors, times, text, and permalinks.
3. Collapsed replies show as buttons like `5 more replies`. Click one at a time with `browser_click`, with a pause, only when the reply matters.
4. Keep one tab and one page at a time. Wait 10 to 20 seconds between page loads.
5. Read only. No votes, replies, posts, or messages.

## Stop rules

- Stop after 3 failures and report what happened.
- If a page is blocked, rate limited, or needs login, stop and ask the user.
- If the user already pasted thread text, use that instead of opening the browser.

## Notes

- The `.json` endpoints and `fetch_content` with `auth: "reddit"` return 403. Do not use them.
- `web_search` returns no Reddit results. Do not use it for Reddit content.
- The browser is a normal Chrome window with its own profile at `~/.cache/pi-browser`. It does not touch the user's main Chrome profile.
- Do not send a search query with raw spaces. URL encode it first.
