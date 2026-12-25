# Teamwork Partner GH02m

Last updated: 2026-12-25

A web page that helps project teams check their plan and write a brief for any AI assistant. No AI runs on the page, and nothing a user types is sent anywhere.

- `index.html`: the whole page. Edit "COURSE SETTINGS" near the top of its script for each course: instructor contact, AI policy, course files, any dates when everyone is away, and which AI tools each organization has cleared.
- `reference/teamwork-guide.txt` and `reference/schedule-library.txt`: optional background that an assistant can open or a user can attach.
- `.nojekyll`: tells GitHub to serve the files as they are.

Direct links open the page already set for one audience: add `#student`, `#nonprofit` or `#drexel-senior-design` to its address. Add others under `links` in COURSE SETTINGS.

To update the version, change `VERSION` at the top of the script in `index.html`. The start page, the brief and the saved files all show it. Change the title and date in this file too.

To publish: put these files at the top of a public repository, then choose Settings, Pages, Deploy from a branch, main, / (root).
