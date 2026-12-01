# ADR-0021: Separate Skills page, sidebar icons, no publications on the home page

- Date: 2026-12-01
- Status: accepted

## Context

Reviewing the first version of ADR-0020, the owner found the home page too busy, wanted the sidebar icons of the Quarto workshop site, and wanted skills on their own page as in that site, with its search-and-filter idea for the skill map.

## Decision

- Home: name, taglines, role and contact, About, "What I work on" tabs, selected project cards, link to the full timeline. Selected publications are removed; the Publications page is in the navigation. This supersedes that part of ADR-0014.
- Sidebar: icon links for email, ORCID and LinkedIn (`linkedin` in `data/profile.yaml`) and a light/dark toggle (Bootstrap Icons 1.11.3, MIT, inlined from `assets/icons/`). The three-button theme switch is gone; the stored preference and the no-flash head script are unchanged. On a project page the sidebar lists the project pages under Projects. Navigation order: About, Timeline, Projects, Skills, Publications.
- `/skills/` (`content/skills.*.md`, `data: skills`): search box, category filter, counts, the server-drawn graph (projects as numbered squares, a numbered key below), hover tooltip, detail panel, then "By area" tabs (Methods, Fields, Languages, Tools, Working with people) with a table per area: skill and description, project count, projects as filled chips. The graph is no longer on `/projects/`, which links to the Skills page instead.
- Tabs share one script (`layouts/partials/tabs-script.html`) for the home page and the Skills page.

## Consequences

- Without JavaScript the toolbar stays hidden, the graph is static and the area tables show one after another.
- Skill and project text is English on `/zh/skills/` until the project pages are translated.
- The site check now expects `skills/index.html` in both languages, reads the graph there, and fails if the home page lists publications.
