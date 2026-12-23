# GoHighLevel MCP API Dashboard

Generated from official GHL docs commit: a9cb995

## Coverage

- Official GHL docs source: https://github.com/GoHighLevel/highlevel-api-docs.git
- Official docs commit: a9cb995
- Current/default v3 official endpoints: 1066 / 1066
- Current/default v3 coverage: 100%
- Legacy v2 compatibility endpoints: 758 / 758
- Dual-generation endpoint union: 1071 / 1071
- MCP tools in registry: 1318
- Read tools: 596
- Write tools: 557
- Delete/destructive tools: 165
- Current-v3 local-only endpoint references tracked: 239
- Dual-generation local-only endpoint references tracked: 234

## Stability Tiers

- Official OpenAPI tools: 650
- Live-docs supplemental tools: 4
- Legacy-compatible tools: 493
- Private/internal unstable tools: 88
- Deprecated/compatibility tools: 83

## Largest Tool Categories

| Category | Tools |
| --- | ---: |
| official-ad-publishing | 96 |
| official-emails | 49 |
| official-events-management | 45 |
| official-projects | 45 |
| agent-workspace | 44 |
| official-courses | 42 |
| calendar | 39 |
| official-social-planner | 38 |
| official-calendars | 33 |
| official-opportunities | 33 |
| courses | 32 |
| official-affiliate-manager | 32 |
| contacts | 31 |
| official-clientportal-ai | 29 |
| locations | 27 |
| official-brand-boards | 23 |
| payments | 22 |
| conversations | 20 |
| phone-numbers | 20 |
| social-media | 19 |

## Maintenance Commands

```bash
npm run tools:doctor
npm run tools:report
npm run scan:ghl-api
npm run ci:ghl-api-drift
```

The daily API drift workflow refreshes the official GoHighLevel docs snapshot and opens a PR when generated MCP artifacts change.
