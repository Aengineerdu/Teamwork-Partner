# Teamwork Partner GH02u

Last updated: 2026-12-31

A web page that helps project teams check their plan and write a brief for any AI assistant. No AI runs on the page, and nothing a user types is sent anywhere.

- `index.html`: the whole page. Edit "COURSE SETTINGS" near the top of its script for each course: instructor contact, AI policy, course files, any dates when everyone is away, and which AI tools each organization has cleared.
- `reference/teamwork-guide.txt` and `reference/schedule-library.txt`: optional background that an assistant can open or a user can attach.
- `.nojekyll`: tells GitHub to serve the files as they are.

Direct links open the page already set for one audience: add `#student`, `#nonprofit` or `#drexel-senior-design` to its address. Add others under `links` in COURSE SETTINGS.

New in GH02n: questions about the plan ask what could make it fail at any point, not only in the first week. `TECH` holds the checks for technical projects. A needs specification or a Solution Alternatives record can be attached, and its open questions become tasks.

**GH02u (2026-12-31)**: the guide link on the first screen has a book symbol and larger type.

**GH02t (2026-12-31)**: links, on the first screen and in the footer, to the guide to the AI Partners, a website drawn from a Gemini Notebook. They go through a short page on AI Partners Home.

**GH02s (2026-12-29)**: the feedback request in the AI chat has a link to click, with the plain address under it in case the link opens a search page.

**GH02r (2026-12-29)**: the feedback request in the AI chat now stands apart at the end of the final reply, with a heading and bold text.

**GH02q (2026-12-29)**: feedback links in the footer and the last step, a line in the brief so that the AI chat shows the link with the final result, and an email address for problems. The links open short pages on AI Partners Home, which lead to one Google Form.

To update the version, change `VERSION` at the top of the script in `index.html`. The start page, the brief and the saved files all show it. Change the title and date in this file too.

To publish: put these files at the top of a public repository, then choose Settings, Pages, Deploy from a branch, main, / (root).
