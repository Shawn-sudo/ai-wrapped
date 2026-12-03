# AI Wrapped

A Spotify-Wrapped-style card of your year with AI coding tools: total tokens,
top tools, top models, busiest day and month, and a heatmap of the days you
used them. It's sized for a phone screenshot, so you can post it as a story.

## Make yours

Open this repo with your AI coding agent (Claude Code, Codex, Cursor, …) and
ask:

> Make my AI Wrapped.

It will ask which tools you used, show you where each one reports your token
count, fill in the card, and help you screenshot it. The instructions it
follows are in [AGENTS.md](AGENTS.md).

## Or by hand

Everything on the card comes from the `window.CARD` object near the top of
[index.html](index.html). Edit the numbers, open the file in a browser, and
screenshot it at phone size. [AGENTS.md](AGENTS.md) explains each field and
where to find your numbers.

Nothing is uploaded anywhere: the card is a single local page.
