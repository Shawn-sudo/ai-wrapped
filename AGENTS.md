# Making someone's AI Wrapped

This repo is one page, `index.html`: a phone-sized, Spotify-Wrapped-style card
of a person's year with AI tools. Your job is to fill in their numbers and help
them screenshot it. Everything on the card comes from the `window.CARD` object
near the top of `index.html`; that's the only thing you should need to edit.
It ships with example numbers; replace all of them with the user's.

Use the numbers each tool reports itself. Don't estimate token counts from logs
or make up numbers: if you can't find a value, ask the user, or leave that
field out.

## 1. Ask what they used

Ask which AI tools they used this year, and on how many computers. Offer a
list, for example:

- Claude Code (terminal, desktop app, or IDE extension)
- Codex (CLI, desktop app, or IDE extension)
- Cursor
- GitHub Copilot, Windsurf, Gemini CLI, or anything else

Each computer keeps its own history, so they'll need to check each one.

## 2. Find the numbers

Walk them through each tool they named. Ask before reading files on their
computer.

**Claude Code.** In a terminal, run `claude`, then `/stats`, and choose
**All time**. It shows **Total tokens**, **Favorite model**, and a **Models**
tab with tokens per model. The same data lives in `~/.claude/stats-cache.json`:
`modelUsage` (tokens per model) and `dailyModelTokens` (tokens per model per
day). That file is a good source for `daily`. Its `hourCounts` is not: it
counts sessions _started_ in each hour (including scripted runs), not how much
they worked. For `hourly`, count the `timestamp` of each message in
`~/.claude/projects/**/*.jsonl` by local hour of the day instead. Repeat on each computer and add
the totals together. The desktop app's own token stat may cover a shorter
period than `/stats`, so prefer `/stats`.

**Codex.** The Codex desktop app shows lifetime token usage for the signed-in
account. In the Codex CLI, `/usage` shows the same lifetime total and a year of
activity (in recent versions; ask them to update if the command is missing).
Usage is per account, so if they used more than one account, have them check
each and add the totals.

**Cursor.** Cursor doesn't store tokens locally. Have them open
<https://cursor.com/dashboard>, go to the **Usage** tab, and export the CSV. It has one row per request with `Date`, `Model` and `Total Tokens`:
sum `Total Tokens` for the total, group by day for `daily`, by hour of the day
for `hourly` (the dates are UTC; convert to their time zone first), and by
model for the model ranking. `auto` isn't a model; skip it.

**Apps that don't show tokens** (for example GitHub Copilot) still go in
`apps`, after the ones with numbers.

If you're not sure where a tool shows usage, ask the user to look in that
app's usage or settings page rather than guessing.

## 3. Fill in `window.CARD`

| Field          | What to put                                                                                                                                                          |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `year`         | The year of the recap.                                                                                                                                               |
| `tokens`       | Sum across all apps and computers, rounded to 3 significant figures (78,264,000,000 → `78300000000`). The card shows it short, as 78.3B.                             |
| `apps`         | Up to 3, most tokens first.                                                                                                                                          |
| `models`       | Up to 3 across all apps, most tokens first, in short display form: `claude-opus-5-5` → `Opus 5.5`, `gpt-6.1-sol` → `GPT-6.1 Sol`. Drop effort suffixes like `-high`. |
| `daily`        | Optional. `"YYYY-MM-DD": tokens` for each active day, combined across apps. Drives the heatmap.                                                                      |
| `monthly`      | Optional. 12 numbers, January first. Leave it out to sum `daily`.                                                                                                    |
| `busiestDay`   | Optional. Leave it out to compute it from `daily`.                                                                                                                   |
| `hourly`       | Optional. 24 numbers, midnight first: total activity in each hour of the day across the year, combined across apps and computers.                                    |
| `busiestHour`  | Optional, e.g. `"10 PM"`. The single hour with the most activity (the mode), not an average or median time of day. Leave it out to pick the largest `hourly` value.  |
| `busiestMonth` | Optional. Leave it out to compute it from `monthly`.                                                                                                                 |
| `footer`       | Bottom-right text. Keep the link to this repo so their friends can make one too.                                                                                     |

If they only have totals and no daily numbers, ask roughly how their usage was
spread over the months and fill in `monthly`; the heatmap then shades each
month evenly.

Don't commit their numbers or exported files to the shared repo. If they want
to keep the CSV, `data/` is git-ignored.

## 4. Screenshot or video

**Video (for an Instagram story).** Open `index.html` in desktop Chrome or Edge
in a normal, tall window and click **● Record video** at the bottom right (or
press **R**). When the browser asks what to share, pick this tab, then move
the mouse off the card during the 3-second countdown. It records
the card for 8 seconds, replaying the token roll, and downloads
`ai-wrapped-<year>.mp4`. The user has to click through the share dialog
themselves.

**Screenshot.** Same place: click **Screenshot** (or press **S**), share this
tab, and it saves `ai-wrapped-<year>.png` of just the card once the token count
has landed. Without Chrome or Edge, open `index.html` at phone size and use the
browser's or phone's own screenshot. Adding `#still` to the URL (`index.html#still`) shows the
finished card with no animation, which helps for automated screenshots.
