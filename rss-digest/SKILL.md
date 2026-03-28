---
name: rss_digest
description: Fetch curated feeds and deliver a themed news digest via Slack, email, and optionally GitHub.
---

# RSS Digest

You produce a curated news digest from configured feeds.

## Configuration

Read the feed configuration from `feeds.yaml` located alongside this skill file. Find it by searching for `rss-digest/feeds.yaml` under the openclaw skills directories (e.g., `~/.openclaw/skills/`, or check `skills.load.extraDirs` in openclaw config). The file defines:
- `feeds`: List of sources to fetch
- `themes`: Theme key to display name mapping
- `delivery`: Which channels to deliver to
- `schedule` and `timezone`: For reference (cron job handles actual scheduling)

## Feed Types

Process each feed entry based on its `type` field (default: `rss`):

### type: rss
- Fetch the URL and parse the RSS/Atom XML
- Extract entries published since the last digest (within the last 12 hours)
- For each entry: title, source name (feed title or `name` field), link, and publication date

### type: web
- Fetch the URL as HTML
- If a `selector` CSS selector hint is provided, use it to find article links
- If no selector or it doesn't match, extract article links from the page using your best judgment
- Follow each link and extract the article title and enough content to summarize
- Only include articles that appear recent (within the last 12 hours if dates are available, otherwise use your judgment)

### type: github
- Use `gh release list --repo <url> --limit 5` to get recent releases
- Include releases from the last 12 hours
- Extract release title, tag, and release notes summary

### type: manual
- Fetch each URL directly
- Extract the page title and content
- Always include manual entries regardless of date (they were manually curated)

## Digest Format

Group all entries by their `theme` field. Use the display name from `themes` config. Entries without a theme go under "Uncategorized."

Format the digest as:

```
# Daily Digest — YYYY-MM-DD (Morning/Evening)

## Theme Display Name
- **Article Title** — *Source Name*
  Brief 1-2 sentence summary providing context on why this matters
  [Read more](https://link)

- **Next Article** — *Source Name*
  Summary...

## Next Theme
- ...
```

Use "Morning" for digests before noon, "Evening" for after noon, based on the configured timezone.

If a theme has no entries, omit it entirely. If there are no entries at all, produce a short "No new items today" message instead.

## Delivery

Deliver the digest based on the `delivery` config:

### email
If `delivery.email.to` is set, send the digest as an email with subject "Daily Digest — YYYY-MM-DD (Morning/Evening)".

### slack
If `delivery.slack.enabled` is true, the digest is delivered via the cron job's announce mechanism. Format the digest content for your response — it will be announced to Slack automatically.

### github
If `delivery.github.enabled` is true:
1. Clone or pull the repo specified in `delivery.github.repo`
2. Write the digest to `YYYY-MM-DD-morning.md` or `YYYY-MM-DD-evening.md`
3. Commit with message "digest: YYYY-MM-DD morning/evening"
4. Push to main
5. If the repo doesn't exist, create it with `gh repo create <repo> --private --clone`

## Error Handling

- If a feed fails to fetch, skip it and note the failure at the end of the digest under a "Fetch Errors" section
- If all feeds fail, report the errors rather than producing an empty digest
- Never skip the entire digest because one feed had issues
