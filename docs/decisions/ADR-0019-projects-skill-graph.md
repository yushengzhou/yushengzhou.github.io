# ADR-0019: Project pages and a server-drawn skill graph

- Date: 2026-12-01
- Status: accepted

## Context

The owner's Quarto CV workshop project has five project pages and a skills page with a project–skill graph. The owner chose to bring that content into this site rather than move to Quarto, keeping the existing layout.

## Decision

- Projects are `content/projects/<slug>.en.md` with front matter for dates, skills, per-skill evidence sentences and paper DOIs. Papers are looked up in `data/publications.yaml`, not copied.
- Skills are a closed list in `data/skills.yaml` (16 skills, five categories).
- The graph sits on `/projects/` under the project list, not on a separate page, so the navigation does not change.
- Hugo computes the layout (projects on an inner circle, skills on an outer ellipse in category order) and writes plain SVG. No graph library is loaded. An inline script of about 50 lines adds hover, click and keyboard selection and a detail panel.
- The prose was rewritten from the Quarto drafts: author notes and "listed automatically" sections removed, dates and papers brought up to date (Toronto role ended October 2026; JAHA 2026 and IJHG 2021 papers added).
- English first. Chinese project pages wait for the owner's review of the English text.

## Consequences

- Without JavaScript the graph is still visible and the full skill list below it carries the same information.
- On phones the graph keeps a minimum width and scrolls sideways inside its box; the list is the readable form there.
- Category colours are tokens in `main.css` with light and dark values.
- The site check fails on an unknown skill or DOI, an unused skill, evidence for an unlisted skill, or a graph whose edge count differs from the front matter.
