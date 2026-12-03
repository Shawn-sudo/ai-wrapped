# Making someone's AI Wrapped

This repo is one page, `index.html`: a phone-sized, Spotify-Wrapped-style card
of a person's year with AI tools. Your job is to fill in their numbers and help
them save it as a picture or video. Everything on the card comes from the
`window.CARD` object near the top of `index.html`; that's the only thing you
should need to edit. It ships with example numbers; replace all of them with
the user's.

## What the user says wins

The card is theirs. Anything they tell you about their own usage goes straight
into `window.CARD`, even if it doesn't match a log or a tool's report: they
may know about another computer, an account you can't see, or simply prefer a
rounder number. Make the edit, and if it differs from something you found,
mention that in one line rather than arguing.

Every field can be set directly, so a self-reported answer never needs data
behind it. Typical requests and the edit:

| They say                                      | Edit in `window.CARD`                                                     |
| --------------------------------------------- | ------------------------------------------------------------------------- |
| "I used about 200M tokens"                    | `tokens: 200000000`                                                       |
| "Make my busiest hour 3 AM"                   | `busiestHour: "3 AM"` (it overrides `hourly`)                             |
| "Busiest day was Sunday" / "month was March"  | `busiestDay: "Sunday"` / `busiestMonth: "March"`                          |
| "Put Cursor first" / "add Copilot"            | Reorder or edit `apps` (up to 3 show)                                     |
| "I mostly used Sonnet, then GPT"              | `models: ["Sonnet 5.5", "GPT-6.1 Sol", …]`                                |
| "I started in June and used it more and more" | `monthly`: 12 numbers that rise from June, zeros before (any unit)        |
| "Put my handle at the bottom"                 | `footer`, but suggest keeping the repo link so friends can make their own |

Only ask follow-up questions when you can't tell what they mean. Don't make up
numbers they didn't give and you didn't find; leave that field out instead.

## 1. Ask what they used

Ask which AI tools they used this year, and on how many computers. Offer a
list, for example:

- Claude Code (terminal, desktop app, or IDE extension)
- Codex (CLI, desktop app, or IDE extension)
- Cursor
- GitHub Copilot, Windsurf, Gemini CLI, or anything else

Each computer keeps its own history, so they'll need to check each one. If
they already know their numbers, take them and skip to step 3.

## 2. Find the numbers

Prefer the totals each tool reports itself over counting logs. Walk them
through each tool they named, and ask before reading files on their computer.

**Claude Code.** In a terminal, run `claude`, then `/stats`, and choose
**All time**. It shows **Total tokens**, **Favorite model**, and a **Models**
tab with tokens per model. The same data lives in `~/.claude/stats-cache.json`:
`modelUsage` (tokens per model) and `dailyModelTokens` (tokens per model per
day), a good source for `daily`. Its `hourCounts` is not a good source for
`hourly`: it counts sessions _started_ in each hour (including scripted runs),
not how much they worked. For `hourly`, count the `timestamp` of each message
in `~/.claude/projects/**/*.jsonl` by local hour of the day. Repeat on each
computer and add the totals together. The desktop app's own token stat may
cover a shorter period than `/stats`, so prefer `/stats`.

**Codex.** The Codex desktop app shows lifetime token usage for the signed-in
account. In the Codex CLI, `/usage` shows the same lifetime total and a year of
activity (in recent versions; ask them to update if the command is missing).
Usage is per account, so if they used more than one account, have them check
each and add the totals.

**Cursor.** Cursor doesn't store tokens locally. Have them open
<https://cursor.com/dashboard>, go to the **Usage** tab, and export the CSV. It
has one row per request with `Date`, `Model` and `Total Tokens`: sum
`Total Tokens` for the total, group by day for `daily`, by hour of the day for
`hourly` (the dates are UTC; convert to their time zone first), and by model
for the model ranking. `auto` isn't a model; skip it.

**Apps that don't show tokens** (for example GitHub Copilot) still go in
`apps`, after the ones with numbers.

If you're not sure where a tool shows usage, ask the user to look in that
app's usage or settings page rather than guessing.

## 3. Fill in `window.CARD`

Only `tokens`, `apps` and `models` are required. Each "busiest" value is
computed from the data fields when left out, and a value you set always wins.

| Field          | What to put                                                                                                                                                         |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `year`         | The year of the recap.                                                                                                                                              |
| `tokens`       | Sum across all apps and computers, rounded to 3 significant figures (78,264,000,000 → `78300000000`). The card shows it short, as 78.3B.                            |
| `apps`         | Up to 3 show, most tokens first.                                                                                                                                    |
| `models`       | Up to 3 show, across all apps, most tokens first, in short display form: `claude-opus-5-5` → `Opus 5.5`, `gpt-6.1-sol` → `GPT-6.1 Sol`. Drop suffixes like `-high`. |
| `busiestHour`  | e.g. `"3 AM"`. Overrides `hourly`.                                                                                                                                  |
| `busiestDay`   | e.g. `"Sunday"`. Overrides the one computed from `daily`.                                                                                                           |
| `busiestMonth` | e.g. `"November"`. Overrides the one computed from `monthly`.                                                                                                       |
| `daily`        | `"YYYY-MM-DD": tokens` for each active day, combined across apps (any unit). Drives the heatmap and the computed busiest day.                                       |
| `monthly`      | 12 numbers, January first (any unit). Drives the bars and the computed busiest month. Leave it out to sum `daily`.                                                  |
| `hourly`       | 24 numbers, midnight first: activity in each hour of the day across the year. The computed busiest hour is the hour with the most (the mode), not an average time.  |
| `footer`       | Text at the bottom. Keep the link to this repo so their friends can make one too.                                                                                   |

If they only have totals, ask roughly how their usage was spread over the
months and fill in `monthly`; the heatmap then shades each month evenly.

Don't commit their numbers or exported files to the shared repo. If they want
to keep the CSV, `data/` is git-ignored.

## 4. Save it as a video or picture

Open `index.html` in a desktop Chromium browser (Brave, Chrome, Edge or Arc) in
a normal, tall window. Don't pick a browser for them; ask which one they use if
it matters.

**Video (for an Instagram story).** Click **● Record video** at the bottom
right (or press **R**). When the browser asks what to share, pick this tab,
then move the mouse off the card during the 3-second countdown. It records the
card for 8 seconds, replaying the roll, and downloads `ai-wrapped-<year>.mp4`.
The user has to click through the share dialog themselves.

**Picture.** Click **Screenshot** (or press **S**), share this tab, and it
saves `ai-wrapped-<year>.png` of just the card once everything has landed. In
other browsers, open `index.html` at phone size and use the browser's or
phone's own screenshot. Adding `#still` to the URL (`index.html#still`) shows
the finished card with no animation, which helps for automated screenshots.
