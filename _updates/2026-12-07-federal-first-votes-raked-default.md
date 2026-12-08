---
date: 2026-12-07 14:00:00 -0500
title: "Federal first votes (Erststimme), harmonized results from 1980, constituencies from 1949, raked mail-in votes; council sizes"
major: true
---

**Federal first votes (Erststimme), harmonized federal results from 1980, constituency results from 1949, and council sizes in the municipal files.**

- Federal and European files now split shared mail-in votes by raking. The old rule stays in the `_proportional` files, the `_raked` files remain as copies for this release, and the previous data are at the tag [`data-2026-12-02`](https://github.com/awiedem/german_election_data/tree/data-2026-12-02).
- Federal elections: first votes (Erststimme) per municipality, harmonized files from 1980, constituency files from 1949, DIE FRAUEN in its own column (`die_frauen`), and fixes to shared mail-in districts.
- Municipal council elections: council size (`seats_total`), the Sachsen-Anhalt elections of 2009, and harmonized shares weighted by voters. The party crosswalk adds PolPaL IDs.
- Packages: `gerda` 0.8.3 on CRAN loads the default files with the new numbers; the new files need the GitHub version of the R package or `gerda` 0.2.3 for Python.
