# Economic Community of West African States

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law. This repository holds the law of the Economic Community of West African States (ECOWAS): its treaties and protocols, the supplementary acts and decisions of the Authority of Heads of State and Government, and the regulations, directives and decisions of the Council of Ministers.

| Folder | What it holds | Acts |
| --- | --- | ---: |
| `regulation/` | regulations, by institution, year and number | 132 |
| `decision/` | decisions, by institution, year and number | 103 |
| `protocol/` | numbered protocols and supplementary protocols | 13 |
| `directive/` | directives of the Council of Ministers | 5 |
| `treaty/` | treaties and protocols without a number | 4 |
| `supplementary-act/` | supplementary acts | 4 |
| `recommendation/` | recommendations | 1 |

Each act is one commit, credited to the act and dated by the day it took effect. To read an act on a day: `python tools/on.py 2005-01-19 decision/authority/2005/01-004`.

Language: English (248), French (14).

## Limits of this record

- Each act is given as signed. Later amendments are not worked into earlier texts, and whether an act still applies was not checked.
- The Official Journal is not complete on the Community's site; these are the acts of the issues it has put online, with the treaties.
- Work programmes, budgets and long annexes are given as far as the Official Journal prints them.
- 1 known acts are left out, each with the reason, in `data/pending.json`.
- 169 acts were read, whole or in part, from scans by text recognition and can hold reading errors. Each commit's `Text-source:` says so.
