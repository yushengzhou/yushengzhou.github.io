# ADR-0022: Standalone flag strip, single-choice timeline filter starting on Employment

- Date: 2026-12-01
- Status: accepted

## Context

On the full timeline the "All" chip showed what the flag strip and the other chips already show, and the strip was hidden whenever a chip other than All was picked. The owner asked to keep the flag strip on its own, drop All, keep one chip at a time, and start on Employment.

## Decision

- The flag strip (ADR-0017) sits above the filters and is always shown. Filters no longer hide it.
- Chips: Employment, Education, Publication, Milestone. No "All". Exactly one is pressed at a time; Employment (`data-tl-filter="position"`) is pressed on load.
- "Position" is labelled "Employment" / "工作经历" in the chip and the item tag. Data type ids are unchanged.
- The chips start `hidden` and the script shows them, so without JavaScript every item is listed and there are no dead buttons. This supersedes the "All" chip in ADR-0014.

## Consequences

- A visitor sees jobs first; education, papers and grants are one click away, and the strip gives the whole path at a glance.
- `scripts/check_site.py` fails if an `all` chip returns, if Employment is missing, or if the strip comes after the chips.
