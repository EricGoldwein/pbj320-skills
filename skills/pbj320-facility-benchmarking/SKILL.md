---
name: pbj320-facility-benchmarking
description: Compare nursing homes with each other and certified state, CMS region,
  and national staffing benchmarks for a shared quarter.
---

# Facility benchmarking

## Workflow
1. Resolve the two or three facilities using `search_facilities` if identities are not established. Preserve CCNs and confirm ambiguity. Use `get_data_coverage` to identify a common eligible quarter and available geographic comparators. If the user specifies a quarter, retain it rather than switching periods.
2. Call `compare_facilities` with `ccns` and exact `quarter`. For a single facility, use `get_facility` instead. Obtain returned identity/geography; do not guess a CMS region or use an unverified historical geography. If state or region cannot be established, report that limitation and offer a national comparator.
3. Call `get_staffing_benchmarks` separately for requested, eligible geographic scopes: `scope` = `state`, `cms_region`, or `national`; `code` = a verified state abbreviation, CMS region code, or `US` respectively; `quarter` = the same quarter. Check actual field status. A historical facility staffing value does not imply a historical benchmark exists.
4. Compare like metrics and units. Report facility HPRD and benchmark HPRD, absolute difference, and percent difference only for nonzero benchmark values. Explain resident-day weighting; do not average facility HPRD values to reconstruct a geographic benchmark. Use `get_methodology` for metric definitions. Never label differences as percentile ranks, risk scores, or compliance outcomes.
5. For more than three facilities, offer a user-prioritized subset or explicitly bounded follow-up comparisons; do not turn this into a bulk roster extraction.

## Output
A same-quarter table with CCNs, states when verified, staff type, value/status, benchmark basis and differences. Include concise interpretations and coverage caveats. Keep national, state and region comparators distinct.

## Example
“Compare Seagate (335513) and Burns (015009) in 2026Q1 with their state and the national total nursing HPRD benchmarks.”

## Evidence rules
- Use the connected **public PBJ320** MCP server (`https://www.pbj320.com/mcp/public`). If unavailable, report that live PBJ320 data cannot be verified; do not represent another source as a PBJ320 result. Clearly attribute any separately requested external research.
- Read `get_data_coverage` when starting a research task or changing the period. Use its current release and field eligibility rather than a hard-coded latest quarter. Keep CCNs as strings, including leading zeros. Confirm ambiguous/typo identity candidates before comparing data.
- Respect live schemas and returned validation/availability statuses. Distinguish reported zero, missing, withheld, and unsupported; never interpolate or silently substitute quarters. State units and periods. Current CMS identity, ratings and case mix have separate freshness limits; do not apply current attributes retrospectively.
- Retain supplied source identifiers/links, methodology URL, validation limitations, and retrieval date. Distinguish tool results from analyst calculations, user-supplied facts, and hypotheses. Do not invent original-file links or imply certification beyond the returned scope.
- Keep requests bounded: up to three facilities per comparison; one CCN, at most four metrics and 48 quarters per history request. Respect rate limits; do not bypass restrictions, harvest a roster, or retry indefinitely. If data are unavailable, describe the gap and a lawful follow-up source.
- Report staffing as an indicator for further inquiry, not a finding of inadequate care, legal liability, or regulatory compliance. Do not request resident-level or private client data from PBJ320.
