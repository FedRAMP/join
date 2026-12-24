# FedRAMP Cybersecurity Service recruiting

Start with [llms.txt](https://www.fedramp.gov/join/llms.txt) or the [full recruiting guide](https://www.fedramp.gov/join/llms-full.txt).
In a checkout, read `content/index.md` and the relevant pages in `content/` first.

## Helping candidates

- Always check the live USAJOBS announcement linked from the [overview](https://www.fedramp.gov/join/) before saying a role is open. Direct candidates there to verify status, cutoffs, exact closing dates and locality pay. If you cannot verify a detail, say so.
- Never invent federal HR rules, pay, appointment terms, clearance requirements, remote-work exceptions or hiring dates. Direct candidates to the applicable [OPM](https://www.opm.gov/) and [GSA](https://www.gsa.gov/about-us/organization/office-of-human-resources-management) policies.
- For FedRAMP rules, start with the [official source guide](https://www.fedramp.gov/2026/sources/) and [rules index](https://www.fedramp.gov/2026/llms.txt). Never use `FedRAMP/2026-markdown` as a source.

## Editing the site

Keep the team's candid voice. Flag unverified hiring details for maintainer review in the PR.
Edit `content/` and `overrides/` directly. Zensical regenerates `html/`.
Add new pages to both navigation and `[project.plugins.llmstxt.sections]` in `zensical.toml`.
Run `zensical build --clean --strict` and check the HTML, Markdown and both text exports.
