# Contributing to Tarkov Quest Guide

Thanks for helping make Tarkov Quest Guide, the free step-by-step quest guide and tracker for Escape from Tarkov, better. Bug reports, quest steps and tips written in your own words, translations, docs and code are all welcome.

## Before you start
- Search [issues](https://github.com/Centershocontact/tarkov-quest-guide/issues) and [Discussions](https://github.com/Centershocontact/tarkov-quest-guide/discussions) first.
- For anything bigger than a small fix, open an issue so we can agree on the approach before you write code.

## What Tarkov Quest Guide will not become
These are not up for discussion, so please do not spend time on them:
- No reading or writing of game memory, no injection, no overlay drawn inside the game, no input sent to the game.
- No copying of text from the community wiki or other guides; steps are written by contributors in their own words and pages link to the wiki.
- No datamined or unreleased content: only quests that are live in the current game version.
- No selling of items, boosting or carry services, no links to them.
- No account, no cloud sync, no telemetry, no ads.
- No claim that Tarkov Quest Guide is "undetected", "ban-proof" or approved by Battlestate Games.

## Reporting a bug
Use the **Bug report** template. The most useful things to include: the Tarkov Quest Guide version, operating system, PvP or PvE, the quest name and what the step said versus what happened in the game, what you saw and what you expected. *Settings → Copy diagnostics* fills most of it and contains no account names.

## Development setup
```bash
git clone https://github.com/Centershocontact/tarkov-quest-guide
cd tarkov-quest-guide
# app source lives in /app (Tauri 2 + Rust + TypeScript)
npm install
npm run tauri dev
```

## What a good pull request looks like
- One topic per PR, with a short description and a linked issue.
- **Steps and tips**: one PR per quest or per map. Write them yourself, check them in a raid on the current game version, and note that version. Keep each step short: where to go and what to do.
- **Plan logic**: explain how the change affects the order on two or three example accounts (level, finished quests).
- **Data fixes**: quest names, objectives and requirements come from tarkov.dev; fix them there and only add an override here if the fix is waiting.
- **UI** changes follow `design/DESIGN.md`: Fraunces for headlines, Archivo for the UI, paper `#efeadf` with one brick accent `#b4462b`, 1 px rules, no gradients, no emoji in the UI. Re-render the screenshots with `python design/render.py .`
- No new network requests without discussion. Automatic requests are only quest data from tarkov.dev and the update check.
- Update `CHANGELOG.md` under **Unreleased**.

## Game data
Quest list, objectives and requirements come from the community API at tarkov.dev; please report data errors there. Steps and tips in `data/steps/` are written by contributors and licensed under MIT with the code. Do not paste text from the community wiki or from paid or video guides.

## Code of conduct
Be kind, assume good intent, keep discussions about the work. No cheat requests, no links to cheats, no harassment of other players or of the game's developers.

By contributing you agree that your contribution is licensed under the MIT License.
