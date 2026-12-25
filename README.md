# mollyrose-news

News data for [mollyrose.ie](https://www.mollyrose.ie). The website fetches
`news.json` from this repository at runtime, so adding a news item here updates
the live site with no redeploy and no cost.

## Adding a news item

1. Open `news.json` in this repository (GitHub website or app).
2. Click the pencil (Edit) icon.
3. Copy an existing entry in the `"articles"` list, paste it at the **top** of
   the list, and change the fields:
   - `name` — the headline
   - `content` — a short excerpt or summary
   - `link` — the full web address of the article
   - `date` — e.g. `"25th Dec 2026"`
   - `provider` — e.g. `"Irish Times"`
4. Make sure there is a comma after your new entry's closing `}`.
5. Click **Commit changes**.

The new item appears on mollyrose.ie on the next page load. Older items can be
moved into the `"archived"` list the same way.
