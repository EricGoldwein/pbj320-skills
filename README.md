<img src=".claude-plugin/icon.png" alt="PBJ320" width="88" />

# PBJ320 Research

**Public nursing home staffing research in Claude.**

Explore staffing trends, compare nursing homes, and prepare source-backed research briefs with public data from the Centers for Medicare & Medicaid Services (CMS).

[Explore PBJ320 and learn how to connect](https://www.pbj320.com/agents)

Built by 320 Consulting LLC for journalists, long-term care ombudsmen, advocates, researchers, and attorneys.

## What you can do

| Research task | Example question |
| --- | --- |
| Staffing trends | How has staffing at Seagate Rehabilitation changed since 2020? |
| Facility comparisons | Compare Seagate (335513) and Burns (015009) in 2026Q1 against their state and national staffing benchmarks. |
| Ombudsman visit preparation | Prepare a visit brief for Seagate with three questions to ask about staffing. |
| Journalism | Prepare a staffing research brief and identify questions for independent reporting. |
| Source verification | Which staffing releases were documented as available through August 1, 2026? |
| Preliminary case screening | Summarize available quarterly staffing around a specified event and explain what the data cannot establish. |

These are example research questions, not precomputed findings.

## How it works

PBJ320 Research packages six text-based research skills. The skills use the read-only PBJ320 public MCP connector to retrieve eligible nursing home staffing data and guide interpretation. No account or authentication is required for that public connection.

- **PBJ320 Research:** the research skills and instructions in this repository.
- **PBJ320 public data connector:** the data-access service used by the skills.
- **PBJ320:** the broader nursing home research website and services.

The public tools cover eligible quarterly staffing, certified geographic benchmarks, and source availability. Coverage and validation can change. Research should retain source identifiers, reporting periods, units, and relevant limitations.

## What the public plugin cannot do

The public tools do not provide daily staffing investigations, employee-level analysis, inspections, enforcement, ownership portfolios, or private litigation workspaces. Quarterly staffing is not evidence of staffing on a particular shift. Preliminary screening does not establish liability, regulatory compliance, or care quality.

For broader research and professional services, see the PBJ320 website through the documentation link above.

## Data handling and transparency

The skills send bounded facility identifiers, geography, quarter, metric, and methodology queries to the read-only public service at `https://www.pbj320.com/mcp/public`. Do not send private client or resident information to the connector.

The plugin contains no executable code, local scripts, hooks, data archives, authentication secrets, or private-service configuration. It does not collect or store additional information itself. The remote service is governed by the [PBJ320 privacy policy](https://www.pbj320.com/privacy).

## About this repository

This repository contains the public research skills and their plugin configuration, not the PBJ320 backend, datasets, or premium tools. The existing plugin identifier is unchanged for compatibility.

Documentation: https://www.pbj320.com/agents. Support: eric@320insight.com.
