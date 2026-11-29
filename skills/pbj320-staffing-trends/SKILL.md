---
name: pbj320-staffing-trends
description: Analyze and chart a nursing home’s quarterly PBJ staffing history, staff
  mix, and reported changes. Use for longitudinal staffing questions, journalism,
  or research.
---

# Staffing trend analysis

## Workflow
1. Identify facility and requested start/end periods. For a name, use `search_facilities` with `query` and optionally `state` or `city`; confirm competing matches. Use `get_data_coverage` to select the latest eligible quarter if none was given. Do not assume earlier periods exist.
2. Call `get_staffing_history` with `ccn`, `start_quarter`, `end_quarter`, and an explicit `metrics` list. Default to `total_nurse_hprd`, `rn_hprd`, `lpn_hprd`, `nurse_aide_hprd`. Public history begins no earlier than 2017Q1; only request eligible periods. For another metric or a longer allowed range, use a separate bounded call when necessary; don't retrieve excess data.
3. Use `get_methodology` (topic `hprd` or the relevant metric topic) to explain definitions. If current context is needed, call `get_facility` for the exact quarter. Do not use current ratings or case mix as historical values.
4. Calculate changes only from comparable reported points. Label baseline and endpoint; report absolute HPRD change, and percent change only when baseline is nonzero. For year-over-year comparisons, use matching calendar quarters. Flag gaps and avoid causal claims. Distinguish possible seasonal patterns from sustained changes; use transparent descriptive calculations, not unsupported significance claims.
5. Create a line chart when requested using actual returned values and chronological quarters, with breaks for missing/withheld points. If chart rendering is unavailable, provide a table with values/statuses. If user wants a spreadsheet, include a long-form source table: CCN, quarter, metric, value, unit, status, source.

## Output
- Facility, CCN, coverage range and latest returned quarter.
- Quarterly chart/table and two to four evidence-backed observations, with the exact comparison windows.
- Coverage gaps, limitations, and links supplied by the tool.

## Example
“Chart Seagate Rehabilitation (335513) since 2020, with total, RN, LPN, and aide HPRD. Identify the largest reported changes.”

## Evidence rules
- Use the connected **public PBJ320** MCP server (`https://www.pbj320.com/mcp/public`). If unavailable, report that live PBJ320 data cannot be verified; do not represent another source as a PBJ320 result. Clearly attribute any separately requested external research.
- Read `get_data_coverage` when starting a research task or changing the period. Use its current release and field eligibility rather than a hard-coded latest quarter. Keep CCNs as strings, including leading zeros. Confirm ambiguous/typo identity candidates before comparing data.
- Respect live schemas and returned validation/availability statuses. Distinguish reported zero, missing, withheld, and unsupported; never interpolate or silently substitute quarters. State units and periods. Current CMS identity, ratings and case mix have separate freshness limits; do not apply current attributes retrospectively.
- Retain supplied source identifiers/links, methodology URL, validation limitations, and retrieval date. Distinguish tool results from analyst calculations, user-supplied facts, and hypotheses. Do not invent original-file links or imply certification beyond the returned scope.
- Keep requests bounded: up to three facilities per comparison; one CCN, at most four metrics and 48 quarters per history request. Respect rate limits; do not bypass restrictions, harvest a roster, or retry indefinitely. If data are unavailable, describe the gap and a lawful follow-up source.
- Report staffing as an indicator for further inquiry, not a finding of inadequate care, legal liability, or regulatory compliance. Do not request resident-level or private client data from PBJ320.
