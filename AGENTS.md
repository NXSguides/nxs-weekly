# NXS Weekly — rules for AI agents

This repository is the weekly newsletter of the Kingshot alliance NXS (Kingdom 2189).
It is separate from the guide site (NXSguides/Kingshot_guideline_NXS). Never edit that repository.

## Game terms
- Never translate a game term yourself. Use the official in-game wording from the alliance glossary: `data/terms.js` in this repository.
- That file is copied automatically every day from the guide site (https://raw.githubusercontent.com/NXSguides/Kingshot_guideline_NXS/main/data/terms.js). Never edit it here: the next copy replaces it.
- Each row lists one term in this order: en, zh, ko, de, fr, pt, tr, id, ru, th, ar, es. A 13th item, when present, is a note, not a translation.
- Read the glossary again before every translation task. It is updated often.
- If a term is not in the glossary, keep the English term and list it in the pull request so a human can check it in the game.

## Event calendar
- Dates come from data/calendar.json in this repository (a daily copy of the guide site's home calendar). Never guess dates.
- Each event run has: id, emoji, name (12 languages, use the reader's language), start and end (UTC days, end = last day), days, fightDays (which day of the run is the battle), times (battle times in UTC, by day of the run).
- "updated" says when it was made. If it is more than 3 days old, say so in the pull request.

## Languages
- 12 languages: en, zh, ko, de, fr, pt, es, tr, id, ru, th, ar.
- Chinese is Traditional Chinese (Taiwan). Never Simplified.
- Arabic is right-to-left.

## Alliance names
- NXS = main alliance, nxs = second alliance, nXs = farm. These are three different alliances. Keep the exact letter case.

## Times
- All times are UTC.

## Privacy
- No member data other than what the officers give for an issue. No player IDs, no power numbers, no last-online information.
- No secrets or keys in the repository.

## How to work
- One change per pull request, with a short description of what changed.
- A pull request opened from a branch of this repository is merged automatically (`.github/workflows/auto-merge.yml`) and the site updates a minute or two later. A draft pull request is not merged until it is marked ready.
- Do not remove past issues from the archive.
