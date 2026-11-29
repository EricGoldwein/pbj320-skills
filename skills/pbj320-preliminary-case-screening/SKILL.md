---
name: pbj320-preliminary-case-screening
description: Identify the facility and reporting periods relevant to an allegation or case question and summarize available public quarterly staffing information for preliminary screening.
---

# Preliminary case screening

1. Identify the named facility and date range from the user’s question. Treat allegations as allegations. Keep client names, resident identifiers, medical details and confidential document contents out of MCP requests.
2. Resolve the CCN using `search_facilities`; confirm ambiguous matches. Convert dates to calendar quarters and check `get_data_coverage`.
3. Retrieve `get_facility` for the relevant eligible quarter and, if needed, `get_staffing_history` for a short surrounding range of up to four quarters. Consult `get_methodology` and certified same-quarter benchmarks when appropriate.
4. Provide a concise screening summary: facility/CCN, relevant quarter, reported staffing and missing or withheld values, sources, and information not established. Explain that daily or shift-level conditions cannot be inferred from quarterly staffing.
5. Do not present a case-specific evidence package, expert opinion, legal conclusion, discovery plan, admissibility assessment or claim of authenticated exhibits. Detailed investigation requires separate records and professional review.

## Example
“What public quarterly staffing data is available for facility 335513 around May 2025, and what can’t it establish?”

## Evidence rules
- Use the connected **public PBJ320** MCP server (`https://www.pbj320.com/mcp/public`). If unavailable, report that live PBJ320 data cannot be verified; do not represent another source as a PBJ320 result. Clearly attribute any separately requested external research.
- Read `get_data_coverage` when starting a research task or changing the period. Use its current release and field eligibility rather than a hard-coded latest quarter. Keep CCNs as strings, including leading zeros. Confirm ambiguous/typo identity candidates before comparing data.
- Respect live schemas and returned validation/availability statuses. Distinguish reported zero, missing, withheld, and unsupported; never interpolate or silently substitute quarters. State units and periods. Current CMS identity, ratings and case mix have separate freshness limits; do not apply current attributes retrospectively.
- Retain supplied source identifiers/links, methodology URL, validation limitations, and retrieval date. Distinguish tool results from analyst calculations, user-supplied facts, and hypotheses. Do not invent original-file links or imply certification beyond the returned scope.
- Keep requests bounded: up to three facilities per comparison; one CCN, at most four metrics and 48 quarters per history request. Respect rate limits; do not bypass restrictions, harvest a roster, or retry indefinitely. If data are unavailable, describe the gap and a lawful follow-up source.
- Report staffing as an indicator for further inquiry, not a finding of inadequate care, legal liability, or regulatory compliance. Do not request resident-level or private client data from PBJ320.
