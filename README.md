# GitHub Trending Log

**English** · [Tiếng Việt](README.vi.md)

A daily log of the repositories trending on GitHub, built from [trendshift.io](https://trendshift.io) (daily, weekly and monthly tops). Every repo gets a short plain-language summary of what it is for and who would use it, plus its language, star/fork numbers, trendshift rank and two labels:

- **SECURITY**: security-related (detection, pentest, reverse engineering, OSINT, audits…)
- **2 NGUỒN** ("2 sources"): appears in both the weekly and the daily top

The page is one self-contained `index.html`. Its interface and summaries are in Vietnamese.

![Overview](docs/screenshots/overview.png)

## What's on the page

| Section | What it shows |
|---|---|
| **Top tuần hiện tại** (current weekly top) | The latest weekly ranking with total GitHub stars, stars/forks gained this week, rank change, and a summary per repo. Security repos are listed in a highlighted bar at the top. |
| **Top tháng** (monthly top) | Monthly ranking from trendshift, with how many days each repo stayed in the weekly top. |
| **Xu hướng top tuần** (weekly trend chart) | Line chart of stars gained per update. Pick up to 4 repos with the chips above the chart; hover for exact values. |
| **Repo mới theo ngày** (new repos by day) | One entry per day: a short trend summary, then only the repos appearing for the first time, from the weekly and daily lists. |

<table>
<tr>
<td><img src="docs/screenshots/trend-chart.png" alt="Weekly trend chart"></td>
<td><img src="docs/screenshots/overview-dark.png" alt="Dark mode"></td>
</tr>
<tr>
<td align="center">Trend chart</td>
<td align="center">Dark mode (follows the system setting)</td>
</tr>
<tr>
<td><img src="docs/screenshots/daily-entry.png" alt="Daily entry"></td>
<td><img src="docs/screenshots/monthly.png" alt="Monthly top"></td>
</tr>
<tr>
<td align="center">Daily entry: only new repos</td>
<td align="center">Monthly top</td>
</tr>
</table>

## How to view

- Open `index.html` directly in a browser, or
- Turn on GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / `(root)`**, then open `https://<owner>.github.io/github-trending-log/`.

## How it works

All data sits in one JSON block inside `index.html`:

```html
<script type="application/json" id="trend-data">
{
  "repos":  { "owner/repo": { "purpose": "...", "lang": "Rust", "sec": false } },
  "months": [ { "month": "2026-10", "items": [ { "ts": 1, "repo": "owner/repo", "stars": 15900, "forks": 1400 } ] } ],
  "days":   [ { "date": "2026-11-26", "week": "2026-48", "summary": "...",
                "weekly": [ { "ts": 1, "repo": "owner/repo", "stars": 19100, "forks": 387 } ],
                "daily":  { "ok": true, "items": [ { "ts": 1, "repo": "owner/repo", "score": 705 } ] } } ],
  "gh":     { "owner/repo": { "s": 18900, "f": 900, "d": "2026-11-26", "ps": 9400, "pd": "2026-11-22" } }
}
</script>
```

| Key | Meaning |
|---|---|
| `repos` | One entry per repo ever seen: summary (`purpose`), confirmed language (`lang`), security flag (`sec`). |
| `months` | Monthly tops. `stars`/`forks` are gains during the month, not totals. |
| `days` | One object per update. `weekly` = trendshift weekly list (gains in the week); `daily` = trendshift daily list (`score` is trendshift's ranking score, not stars). |
| `gh` | Total GitHub stars/forks from the GitHub API. `s`/`f` current, `d` date fetched, `ps`/`pd` previous value and date. Only ever increases. |

The page's JavaScript reads this block, picks the most recent numbers for each repo, re-ranks, and draws every table and the chart. Updating the page means editing JSON only; HTML/CSS/JS never change.

## Automate the daily update

A Claude scheduled task can fetch trendshift every morning, write summaries for new repos, update the JSON and push to this repo. Ready-to-paste prompts:

- [prompts/daily-update.en.md](prompts/daily-update.en.md) (English)
- [prompts/daily-update.vi.md](prompts/daily-update.vi.md) (Vietnamese)

Replace `<OWNER>/<REPO>` with your repository, set a daily schedule, and give the task push access.

## Companion page: favorite repos

A separate "Repo quan tâm" page collects the repos you want to follow long-term: summary, a note on how to apply it, one group by main use, and tags for filtering. The screenshot uses 6 sample repos.

<img src="docs/screenshots/favorites.png" alt="Favorite repos page (6 sample repos)" width="600">

Prompts to build the page and keep it synced daily: [prompts/favorites.en.md](prompts/favorites.en.md) (English) · [prompts/favorites.vi.md](prompts/favorites.vi.md) (Vietnamese).

## Notes

- The **☆ Quan tâm** ("favorite") button only works in the original version hosted on Claude, which has artifact storage. Outside Claude it hides itself; everything else works normally.
- Summaries are written by Claude from repo descriptions and READMEs. Repos that look abusive or likely break terms of service are flagged in their summary. Always review a repo yourself before running it.
- Data: [trendshift.io](https://trendshift.io) and the GitHub REST API.
