---
name: pbj320-journalist-research
description: Prepare a source-backed nursing home staffing reporting brief with comparable figures, caveats and questions for independent reporting.
---

# Journalist research brief

1. Establish the facility, CCN, reporting question and relevant calendar quarters. Resolve uncertain identities using `search_facilities`; check `get_data_coverage`.
2. Use `get_facility` and a bounded `get_staffing_history` request for total, RN, LPN and aide HPRD. Use `compare_facilities` or `get_staffing_benchmarks` for an exact common quarter when appropriate and certified. Check definitions using `get_methodology`.
3. Identify two to four descriptive observations with exact periods, units, source identifiers and transparent arithmetic. Distinguish reported values from withheld and missing values. Do not infer causal relationships, compliance or care outcomes from staffing averages.
4. Produce a short reporting brief with a possible story angle, a factual table, questions for facility representatives or independent sources, and a list of claims that still need corroboration. Do not fabricate quotations or imply that suggested interview questions are answered.
5. If publication timing matters, query `get_staffing_releases` using the date cutoff. Explain the limits of the ledger and do not reconstruct an earlier database state.

## Example
“Prepare a reporting brief on staffing at Seagate Rehabilitation since 2020, including benchmark context and three questions to investigate.”

## Evidence rules
- Use the connected **public PBJ320** MCP server (`https://www.pbj320.com/mcp/public`). If unavailable, report that live PBJ320 data cannot be verified; do not represent another source as a PBJ320 result. Clearly attribute any separately requested external research.
- Read `get_data_coverage` when starting a research task or changing the period. Use its current release and field eligibility rather than a hard-coded latest quarter. Keep CCNs as strings, including leading zeros. Confirm ambiguous/typo identity candidates before comparing data.
- Respect live schemas and returned validation/availability statuses. Distinguish reported zero, missing, withheld, and unsupported; never interpolate or silently substitute quarters. State units and periods. Current CMS identity, ratings and case mix have separate freshness limits; do not apply current attributes retrospectively.
- Retain supplied source identifiers/links, methodology URL, validation limitations, and retrieval date. Distinguish tool results from analyst calculations, user-supplied facts, and hypotheses. Do not invent original-file links or imply certification beyond the returned scope.
- Keep requests bounded: up to three facilities per comparison; one CCN, at most four metrics and 48 quarters per history request. Respect rate limits; do not bypass restrictions, harvest a roster, or retry indefinitely. If data are unavailable, describe the gap and a lawful follow-up source.
- Report staffing as an indicator for further inquiry, not a finding of inadequate care, legal liability, or regulatory compliance. Do not request resident-level or private client data from PBJ320.
