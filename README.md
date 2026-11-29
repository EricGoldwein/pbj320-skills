# PBJ320 Research Workflows

Public nursing home staffing research from 320 Consulting LLC. Six text-based skills help journalists, ombudsmen, advocates, researchers and attorneys interpret available public CMS Payroll-Based Journal data. The plugin connects only to the existing read-only PBJ320 public MCP endpoint, with no account or credentials required.

## Install in Claude Code

You need Git read access to the private GitHub repository. Run this in Claude Code:

```text
/plugin install pbj320-research-workflows --marketplace EricGoldwein/pbj320-skills
```

To add the marketplace and install in separate steps, run these commands in your terminal:

```sh
claude plugin marketplace add EricGoldwein/pbj320-skills
claude plugin install pbj320-research-workflows@pbj320-skills
```

The public PBJ320 MCP connection requires no account or credentials.


## Workflows

- Staffing trend analysis
- Facility benchmarking
- Ombudsman visit brief
- Journalist research brief
- Source and data verification
- Preliminary case screening

## Scope and data handling

The skills send bounded facility identifiers, geography, quarter, metric and methodology queries to `https://www.pbj320.com/mcp/public`. The plugin contains no executable code, local scripts, hooks, data archives, credentials or private-service configuration. It does not collect or store additional information itself. The remote service is governed by the [PBJ320 privacy policy](https://www.pbj320.com/privacy). Do not send private client or resident information to the connector. Public tools cover eligible quarterly staffing, certified geographic benchmarks and source availability; availability and validation can change. They do not provide daily staffing investigations, employee-level analysis, inspections, enforcement, ownership portfolios or private litigation workspaces. Preliminary screening does not establish liability, regulatory compliance or care quality.

## Examples

- Chart staffing at Seagate Rehabilitation since 2020.
- Compare Seagate (335513) and Burns (015009) in 2026Q1 with certified benchmarks.
- Prepare an ombudsman visit brief for Seagate.
- Prepare a reporting brief with questions for independent reporting.
- Which staffing releases were documented as available through August 1, 2026?
- Summarize available quarterly staffing around a specified event, with limitations.

Documentation: https://www.pbj320.com/agents. Support: eric@320insight.com.
