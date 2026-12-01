# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed (2026-12-01)

- Project pages carry several figures from the papers and posters (heat vulnerability map, forest plots, the AF cluster heatmap, Hannover maps, the winter-weather background diagram); the first one is also the project card's thumbnail (ADR-0023 addendum).
- Chinese project pages and a Chinese skills page: every project has a `.zh.md`, skills have Chinese labels and descriptions, and the graph, legend, tables and cards are translated (ADR-0024).
- Project pages can show one representative figure with caption and source (ADR-0023). The climate project is renamed to its grant, "Health impacts of hot and cold weather in people with or at risk for cardiovascular disease", and rewritten around the national patient survey, with the poster's winter-impacts chart. New skills: questionnaire survey design, data visualisation, REDCap.
- Full timeline: the flag strip stands on its own above the filters and stays visible. The filters are single-choice with no "All" chip (Employment, Education, Publication, Milestone) and start on Employment (ADR-0022).
- Skills have their own page, `/skills/`, with search, a category filter, counts, the graph with tooltips and a detail panel, and "By area" tables (ADR-0021). The home page no longer lists selected publications. The sidebar has icon links (email, ORCID, LinkedIn) and a light/dark toggle.
- The skill graph is a force-directed network; selecting a node opens its links out around it, ResearchRabbit-style (ADR-0021 addendum). Marker shape shows the skill category; colour shows the research theme (cardiovascular health, climate and environment, methods, across themes).
- New look after the owner's Quarto workshop site: profile card docked on the left (a header bar on phones), white paper with a teal accent, Source Sans 3 (self-hosted) with serif names and titles (ADR-0020).
- Home: a "What I work on" tab set replaces the Research interests list, and three selected project cards sit above the selected publications. No positions block (ADR-0014 still holds).
- Projects are shown as cards with skill chips. The timeline keeps its flag strip and list; only its styling changes.

### Added (2026-12-01)

- Five English project pages under `/projects/`, adapted from the owner's Quarto CV workshop project and updated to current data: each with summary, prose, the skills it used (one sentence each) and its papers from `data/publications.yaml` (ADR-0019).
- Skill graph on `/projects/`: projects and 16 skills from `data/skills.yaml`, drawn server-side as SVG in site colours with dark mode, with a full text list underneath. Selecting a node highlights its links and shows details.
- `/zh/projects/` lists the English project pages with a note that they are English only.

### Added (2026-11-26)

- Typed taglines under the name on the home page, in English and Chinese, matching the GitHub profile intro. Reduced motion and no-JavaScript show the first tagline still (ADR-0018).
- Flag strip on the full timeline: a horizontal year axis with one flag per place studied or worked, from `data/stays.yaml`. Shown with the All filter (ADR-0017). Every stay uses its country flag, so Montréal and Toronto both show the flag of Canada.

### Changed (2026-11-26)

- The home-page heading and title show the credentials after the name: Yusheng Zhou, MPH, PhD (`credentials` in `data/profile.yaml`).
- The University of Queensland degree reads Master of Public Health (MPH) / 公共卫生硕士 (MPH), matching the credentials.
- The homepage is slimmer: profile, About, research interests, selected publications, and links to all publications and the full timeline. The timeline preview and the grants block are gone from the homepage (ADR-0014).
- Grant amounts are no longer published and are removed from `data/grants.yaml` (ADR-0015).
- The portrait is the owner's pixel-art avatar, `static/img/portrait.jpg`, so no placeholder is left (ADR-0016).

### Added

- Bilingual Hugo 0.170.1 site with layouts in this repository and no theme. English is at `/` and Chinese is at `/zh/`.
- Home page prose, profile, awarded grants, and selected publications. The publications page lists the ORCID works. The projects section shows an empty state until project pages are added.
- Light, dark, and system color theme. The default is system. A blocking script in `head` applies the theme before CSS loads.
- Language toggle that uses the translated page or that language's home page, plus `hreflang` for `en`, `zh`, and `x-default`.
- GitHub Actions workflow that checks pull requests and deploys `public/` to GitHub Pages on a push to `main`.
- Vertical timeline at `/timeline/` and `/zh/timeline/`. `data/timeline.yaml` points at existing education, position, publication, and grant ids. The full page lists every row. Type filters are buttons and need JavaScript. With JavaScript off, every item stays visible.
- `public/en/index.html`, a `noindex` refresh to the English home page.
- Placeholder badge (`PLACEHOLDER` / `占位`).
- Owner notes in this file, the README, `docs/spec-timeline.md`, `docs/references.md`, and `docs/decisions/`.

v1 has no CV download by design. The three `cv` params are empty, and `static/` contains no PDF.

### Changed

- The homepage Experience and Education blocks are replaced by a timeline preview of education and positions. Awarded grants and selected publications stay on the homepage.
- Institution names on Chinese pages are the English names. City and country names stay translated.
- The Actions install checks the Hugo release checksum. Nav links, the language toggle, and the CV link styles use a hit area of at least 44px.
- The site check covers the timeline pages, order, filters, semantics, and exclusions, and it expects at least 21 timeline rows.

### Fixed

- The i18n gate fails the job only when the build log contains Hugo's warning id `i18n|MISSING_TRANSLATION`.
- The site check reads the tree in Python, so the pull-request job does not need ripgrep.
