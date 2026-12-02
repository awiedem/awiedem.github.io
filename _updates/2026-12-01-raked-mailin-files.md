---
date: 2026-12-01 12:00:00 -0800
title: "Federal municipality results with raked mail-in allocation; gerda 0.8.3"
major: true
---
**Three new federal files, `federal_muni_unharm_raked`, `federal_muni_harm_21_raked` and `federal_muni_harm_25_raked`, split shared mail-in districts' votes across parties using each municipality's own in-person result.** The default files are unchanged.
- In the default files, every municipality in a shared mail-in district receives the district's mail-in party shares, which pulls its results toward the district average. The raked files keep each municipality's number of mail-in votes and the district's party totals, but let each municipality's mail-in votes lean the way its in-person votes do. See the [usage notes](/usage-notes/#federal-elections).
- Only party shares in municipalities that share a mail-in district differ, by 0.2–0.4 percentage points on average. In the raked files, party votes add up to valid votes in all but a few rows.
- Available as CSV and RDS, and through `gerda` 0.8.3 (CRAN) and `gerda` 0.2.2 for Python.
