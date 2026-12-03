# AI Wrapped

A Spotify-Wrapped-style card of your year with AI coding tools: total tokens,
the apps you coded with, top models, busiest day and month, and a heatmap of
the days you used them. It's sized for a phone screenshot, so you can post it
as a story.

<p align="center"><img src="assets/example2.png" alt="An example AI Wrapped card: 48,600,000 tokens, coded with Claude Code, Cursor and Codex" width="320"></p>

## Make yours

Open this repo with your AI coding agent (Claude Code, Codex, Cursor, …) and
ask:

> Make my AI Wrapped.

It will ask which apps you used, show you where each one reports your token
count, fill in the card, and help you screenshot it. The instructions it
follows are in [AGENTS.md](AGENTS.md).

## Or by hand

Everything on the card comes from the `window.CARD` object near the top of
[index.html](index.html). Edit the numbers, open the file in a browser, and
screenshot it at phone size. [AGENTS.md](AGENTS.md) explains each field and
where to find your numbers.

## Share it

Open `index.html` in a desktop Chromium browser (Brave, Chrome, Edge) and
click **Screenshot** (or press **S**) for a PNG, or **● Record video** (or
press **R**) for an 8-second MP4 of the card animating. Share this tab when the browser asks, and move your mouse
off the card during the 3-second countdown. Either one is ready for an
Instagram story.

Nothing is uploaded anywhere: the card is a single local page.
