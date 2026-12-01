# ADR-0024: Chinese project and skills pages

- Date: 2026-12-01
- Status: accepted

## Context

The project pages and the skills page were English only, with a note on `/zh/projects/` and `/zh/skills/`. The owner asked for the Chinese version to be filled in.

## Decision

- Each project has a `content/projects/<slug>.zh.md` with the same front matter keys; ids, dates, skills, papers and the figure image are the same as the English page, and the text (title, short, description, evidence, figure alt and caption, body) is Chinese. Paper entries stay in their published language.
- `data/skills.yaml` gives each skill a `zh` block (`label`, `short`, `what`); `layouts/partials/skills-data.html` returns the list in a page's language and falls back to English.
- `project-list-data.html` returns the projects of the page's own language, so the Chinese home, projects, skills pages and sidebar link to Chinese project pages.
- Graph, legend, filter, table and card strings are i18n keys; Chinese dates read "2016年12月 – 2021年10月" and "至今".
- The "English only" notes are removed.
