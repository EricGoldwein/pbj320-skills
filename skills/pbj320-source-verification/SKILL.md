---
name: pbj320-source-verification
description: Check what PBJ320 can support, trace staffing findings to documented
  CMS sources and release periods, and explain historical availability and validation
  gaps.
---

# Source and data verification

## Workflow
1. Identify the claim, facility CCN if applicable, metric, requested period and whether the question is about current archive values or historical publication availability. Use `search_facilities` when a facility is ambiguous and `get_data_coverage` to establish admitted periods, fields and eligibility.
2. Use the most targeted public tool for the claim: `get_facility` for a single exact-quarter profile, `get_staffing_history` for a bounded series, `compare_facilities` for two or three facilities, or `get_staffing_benchmarks` for certified geographic values. Keep the requested period unchanged. Do not convert withheld values into estimates.
3. For a date cutoff, call `get_staffing_releases` with `as_of` in YYYY-MM-DD. Report documented PBJ320 availability, any upper-bound dates, and the evidence start. Absence from an incomplete ledger is not proof of nonpublication. Do not equate CMS release dates with PBJ320 publication dates or infer exact historical value replay.
4. Use `get_methodology` for relevant topics: `hprd`, `direct_care`, `contract_staff`, `census`, `identity`, `validation`, `quarters_and_releases`, `historical_semantics`. Distinguish original public CMS sources from PBJ320 transformations and distribution validation.
5. Preserve the actual tool-supplied release IDs, processing dates, source links and validation metadata when present. Do not claim to have independently downloaded or checked a raw file unless that happened. If no exact file link is returned, provide the source name and methodology link if supplied; flag that retrieving the original file is a separate step.

## Output
An evidence ledger: claim, metric/CCN, requested quarter, observed value/status, source and release, methodology, eligibility, caveats, and whether claim is supported, contradicted, or not established. If the question is date-based, provide a publication timeline and clear limitations. Include retrieval date and exact calculations if any.

## Example
“Which quarterly staffing releases were documented as available through August 1, 2026? Explain the source and limits of reconstructing historical availability.”

## Evidence rules
- Use the connected **public PBJ320** MCP server (`https://www.pbj320.com/mcp/public`). If unavailable, report that live PBJ320 data cannot be verified; do not represent another source as a PBJ320 result. Clearly attribute any separately requested external research.
- Read `get_data_coverage` when starting a research task or changing the period. Use its current release and field eligibility rather than a hard-coded latest quarter. Keep CCNs as strings, including leading zeros. Confirm ambiguous/typo identity candidates before comparing data.
- Respect live schemas and returned validation/availability statuses. Distinguish reported zero, missing, withheld, and unsupported; never interpolate or silently substitute quarters. State units and periods. Current CMS identity, ratings and case mix have separate freshness limits; do not apply current attributes retrospectively.
- Retain supplied source identifiers/links, methodology URL, validation limitations, and retrieval date. Distinguish tool results from analyst calculations, user-supplied facts, and hypotheses. Do not invent original-file links or imply certification beyond the returned scope.
- Keep requests bounded: up to three facilities per comparison; one CCN, at most four metrics and 48 quarters per history request. Respect rate limits; do not bypass restrictions, harvest a roster, or retry indefinitely. If data are unavailable, describe the gap and a lawful follow-up source.
- Report staffing as an indicator for further inquiry, not a finding of inadequate care, legal liability, or regulatory compliance. Do not request resident-level or private client data from PBJ320.
