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
