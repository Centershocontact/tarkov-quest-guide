# Security policy

## Supported versions
Only the latest release of Tarkov Quest Guide receives security fixes. The app checks GitHub Releases for updates once a day (you can turn this off in Settings).

## Reporting a vulnerability
Please **do not** open a public issue. Report privately through
[GitHub Security Advisories](https://github.com/Centershocontact/tarkov-quest-guide/security/advisories/new).
Include the version, operating system and steps to reproduce.
We aim to reply within 72 hours and to ship a fix for confirmed issues within 14 days.

## Scope
- Crafted import files (TarkovTracker or JSON) or API responses that crash the app or make it write outside its data folder.
- Markdown in steps or notes that runs script or opens links without a click.
- On Windows: anything that makes the optional log reader open files outside the game's log folder.
- The updater: anything that could install an unsigned or tampered build.

## What Tarkov Quest Guide does not do
It has no account system, sends no telemetry and uploads nothing; progress stays on the user's computer. It does not touch the game process. Automatic network requests are quest data from tarkov.dev and the update check.
