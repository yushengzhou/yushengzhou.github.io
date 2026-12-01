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

## Addendum: network layout (2026-12-01)

The owner found the ring layout scattered and asked for a divergent relation map in the style of ResearchRabbit. With JavaScript, the graph now settles into a force-directed network (deterministic: it starts from the server's ring, so every visit gets the same picture), with curved links and labelled project nodes. Selecting a node moves it to the centre, its direct links onto an inner ring and their links onto an outer ring; everything else fades out. Selecting it again, clicking the background or pressing Escape returns to the network. With `prefers-reduced-motion: reduce` the moves happen without animation. Without JavaScript the static ring stays.

## Addendum: shapes for category, colour for recency (2026-12-01)

All-round markers in category colours were confusing, so the owner asked for shapes instead of colours. Category is now the marker's shape (hexagon = language, circle = method, triangle = tool, diamond = field, star = working with people, rounded square = project; `layouts/partials/shape.html`). Colour now gives the research theme, matching the home-page tabs: cardiovascular health, climate and environment, methods, or grey for skills that span themes (`theme` in `data/skills.yaml` and in each project's front matter). A first try coloured by last use; the owner rejected it because it made older skills look abandoned. Size still counts projects. Chips and tables use the same shape icons, and category colours are gone from the site.
