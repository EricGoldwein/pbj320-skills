---
name: pbj320-ombudsman-visit-brief
description: Prepare a nursing home visit briefing with public quarterly staffing,
  benchmark context, and practical questions for ombudsmen or resident advocates.
---

# Ombudsman visit brief

## Workflow
1. Resolve the facility with `search_facilities` if needed. Use `get_data_coverage` to establish current coverage; if a visit date or quarter is supplied, distinguish the visit date from the relevant reporting period.
2. Call `get_facility` for the selected quarter. Include total, RN, LPN and aide HPRD when reported, and eligible census or contract metrics if useful. Current ratings and case mix may be included only when returned as eligible current snapshot fields. Call `get_staffing_history` for up to the preceding eight eligible quarters (bounded by the available archive), four core staffing metrics.
3. Use `get_staffing_benchmarks` for the same-quarter national or verified state comparison if certified. Check methodology and limitations with `get_methodology`. Explain that staffing measures are facility-level reported averages, not direct observations of residents' care or shift coverage.
4. Identify two or three concrete questions tied to returned patterns, such as staffing coverage across shifts, how care needs are assessed, or how agency staff are integrated. Clearly label questions as inquiry priorities. Do not infer specific incidents, shortages on particular days, neglect, or a regulatory violation from quarterly averages. Avoid disclosing or soliciting resident names or medical records.
5. Identify unavailable domains explicitly: daily staffing, complaints, inspections, enforcement, ownership and resident-specific events are not supplied by this public connector. Recommend reviewing official survey records or appropriate local records as separate follow-up, not as verified tool results.

## Output
A concise one-page brief: facility and CCN; selected period and current coverage; staffing snapshot; historical observations and benchmark context; 3–5 visit questions; limitations and source links. If the user supplies observations, separate those from PBJ320 findings.

## Example
“Prepare an ombudsman visit brief for Seagate Rehabilitation, with three questions to ask based on staffing trends.”

## Evidence rules
- Use the connected **public PBJ320** MCP server (`https://www.pbj320.com/mcp/public`). If unavailable, report that live PBJ320 data cannot be verified; do not represent another source as a PBJ320 result. Clearly attribute any separately requested external research.
- Read `get_data_coverage` when starting a research task or changing the period. Use its current release and field eligibility rather than a hard-coded latest quarter. Keep CCNs as strings, including leading zeros. Confirm ambiguous/typo identity candidates before comparing data.
- Respect live schemas and returned validation/availability statuses. Distinguish reported zero, missing, withheld, and unsupported; never interpolate or silently substitute quarters. State units and periods. Current CMS identity, ratings and case mix have separate freshness limits; do not apply current attributes retrospectively.
- Retain supplied source identifiers/links, methodology URL, validation limitations, and retrieval date. Distinguish tool results from analyst calculations, user-supplied facts, and hypotheses. Do not invent original-file links or imply certification beyond the returned scope.
- Keep requests bounded: up to three facilities per comparison; one CCN, at most four metrics and 48 quarters per history request. Respect rate limits; do not bypass restrictions, harvest a roster, or retry indefinitely. If data are unavailable, describe the gap and a lawful follow-up source.
- Report staffing as an indicator for further inquiry, not a finding of inadequate care, legal liability, or regulatory compliance. Do not request resident-level or private client data from PBJ320.
