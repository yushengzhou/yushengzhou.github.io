# ADR-0023: One representative figure per project page

- Date: 2026-12-01
- Status: accepted

## Context

The owner wants each project page to show its most representative figure or table, taken from the project's own papers or posters, and corrected the climate project: its grant is "Health impacts of hot and cold weather in people with or at risk for cardiovascular diseases: developing research priorities", and it studies patients' perceived experience with a questionnaire survey.

## Decision

- A project's front matter may hold one `figure` (`src` under `static/`, `alt`, `caption`, `credit`, optional `license`). The page shows it between the lead and the text, on a white card so charts read in dark mode too, with "Source:" and the credit underneath.
- Figures come only from the owner's own posters or from papers whose licence allows reuse with attribution (CC BY or CC BY-NC on a non-commercial site); the licence is named in `license`. Closed-access figures are not reproduced.
- Images are resized to 1600 px wide and palette-compressed.
- The climate project is renamed and rewritten around the national survey; its figure is the poster's psychosocial-impacts chart. New skills: questionnaire survey design, data visualisation, REDCap. Mixed methods and knowledge translation are dropped, as no project now uses them.
- Skill links on project pages now point to the Skills page.

## Addendum (2026-12-01): several figures and card thumbnails

- `figure` became `figures`, a list. The first sits under the lead; the rest follow the text, before "Skills used". The first also shows as the thumbnail on the project cards (home and `/projects/`), on white with `object-fit: contain`.
- Figures now on: hot and cold weather (poster background diagram, winter-impacts chart), extreme heat (Montreal heat vulnerability map, meta-analysis forest plot (CC BY 4.0), Montreal relative-risk forest plot), atrial fibrillation (JAHA cluster heatmap, CC BY-NC 4.0), green space (Hannover maps, IJERPH, CC BY 4.0). The stroke paper is not open access and has no figure. Images supplied by the owner.
