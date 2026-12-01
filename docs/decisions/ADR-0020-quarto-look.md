# ADR-0020: Docked profile card and the Quarto workshop look

- Date: 2026-12-01
- Status: accepted

## Context

After seeing both, the owner preferred the overall look of the Quarto CV workshop site to this site's, but wanted to keep this site's timeline (flag strip with a horizontal year axis, then the vertical list). The owner also kept the slim homepage of ADR-0014: no recent-positions block.

## Decision

- Layout: on screens 60rem and wider, a profile card is docked on the left (avatar, name, credentials and role, vertical navigation, email/ORCID/Aarhus links, language and theme switches) and the page sits beside it. On narrower screens the card is a header bar.
- Palette: white paper and one teal accent (`#2f6f6a`; `#6cc3b8` in dark mode); skill categories use the workshop site's colours.
- Type: Source Sans 3, self-hosted under `static/fonts/` (SIL Open Font License, copied beside the files) so no request goes to a font service; names and page titles in a serif.
- Home: name, typed taglines, role and contact, About, a "What I work on" tab set (`focus` in `data/profile.yaml`, English and Chinese), three selected project cards (`featured: true`), selected publications. The "Research interests" list is folded into the tabs.
- Projects: the list is a grid of cards with date range, summary, skill chips and paper count.
- Timeline: unchanged in structure; only colours and the type labels change.

## Consequences

- Without JavaScript the three focus sections show one after another with their own headings; the script turns them into keyboard-operable tabs (arrow keys).
- The homepage email check now looks inside `<main>`, because the sidebar also links to the email address.
- The tagline check reads only the `taglines` block of `profile.yaml`, which now has a `focus` block after it.
