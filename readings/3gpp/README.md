# The readings of the 3GPP site for org:parse:3gpp

One JSON file per page of the 3GPP site, in the form the parser `Relaton::Org::Parsers::ThreeGpp` reads (relaton/relaton#695): a page of groups holds the page, the word it states for the status of the groups it lists and one row per group, and a history of officials holds the page, the code the page names the group by and one row per officer. The pages are HTML tables and page-builder markup the site serializes no other way, so the step from a page to its rows is taken here and not by the parser.

Every page was fetched on 2026-12-06T06:14:27Z. The file `fetch-log.tsv` holds the fetch time, the size and the final address of each.

## The readings

| File | The page | What it holds | Rows |
|---|---|---|---|
| `tsg-ran.json` | https://www.3gpp.org/3gpp-groups/radio-access-networks-ran | a page of groups | 7 |
| `tsg-ct.json` | https://www.3gpp.org/3gpp-groups/core-network-terminals-ct | a page of groups | 5 |
| `tsg-sa.json` | https://www.3gpp.org/3gpp-groups/service-system-aspects-sa | a page of groups | 7 |
| `closed-groups.json` | https://www.3gpp.org/3gpp-groups/closed-groups | a page of groups | 13 |
| `pcg.json` | https://www.3gpp.org/about-us/project-coordination-group | a page of groups | 1 |
| `mcc.json` | https://www.3gpp.org/about-us/mobile-competence-centre | a page of groups | 1 |
| `officials-PCG.json` | https://www.3gpp.org/dynareport?code=TSG-WG--PCG--officialsHistory.htm | the history of officials of 3GPP PCG | 91 |
| `officials-RP.json` | https://www.3gpp.org/dynareport?code=TSG-WG--RP--officialsHistory.htm | the history of officials of 3GPP RAN | 65 |
| `officials-CP.json` | https://www.3gpp.org/dynareport?code=TSG-WG--CP--officialsHistory.htm | the history of officials of 3GPP CT | 49 |
| `officials-SP.json` | https://www.3gpp.org/dynareport?code=TSG-WG--SP--officialsHistory.htm | the history of officials of 3GPP SA | 54 |
| `officials-R1.json` | https://www.3gpp.org/dynareport?code=TSG-WG--R1--officialsHistory.htm | the history of officials of 3GPP RAN 1 | 54 |
| `officials-R2.json` | https://www.3gpp.org/dynareport?code=TSG-WG--R2--officialsHistory.htm | the history of officials of 3GPP RAN 2 | 51 |
| `officials-R3.json` | https://www.3gpp.org/dynareport?code=TSG-WG--R3--officialsHistory.htm | the history of officials of 3GPP RAN 3 | 57 |
| `officials-R4.json` | https://www.3gpp.org/dynareport?code=TSG-WG--R4--officialsHistory.htm | the history of officials of 3GPP RAN 4 | 56 |
| `officials-R5.json` | https://www.3gpp.org/dynareport?code=TSG-WG--R5--officialsHistory.htm | the history of officials of 3GPP RAN 5 | 40 |
| `officials-Ritu.json` | https://www.3gpp.org/dynareport?code=TSG-WG--Ritu--officialsHistory.htm | the history of officials of 3GPP RAN AHG-ITU | 6 |
| `officials-S1.json` | https://www.3gpp.org/dynareport?code=TSG-WG--S1--officialsHistory.htm | the history of officials of 3GPP SA 1 | 53 |
| `officials-S2.json` | https://www.3gpp.org/dynareport?code=TSG-WG--S2--officialsHistory.htm | the history of officials of 3GPP SA 2 | 54 |
| `officials-S3.json` | https://www.3gpp.org/dynareport?code=TSG-WG--S3--officialsHistory.htm | the history of officials of 3GPP SA 3 | 51 |
| `officials-S4.json` | https://www.3gpp.org/dynareport?code=TSG-WG--S4--officialsHistory.htm | the history of officials of 3GPP SA 4 | 50 |
| `officials-S5.json` | https://www.3gpp.org/dynareport?code=TSG-WG--S5--officialsHistory.htm | the history of officials of 3GPP SA 5 | 53 |
| `officials-S6.json` | https://www.3gpp.org/dynareport?code=TSG-WG--S6--officialsHistory.htm | the history of officials of 3GPP SA 6 | 22 |
| `officials-C1.json` | https://www.3gpp.org/dynareport?code=TSG-WG--C1--officialsHistory.htm | the history of officials of 3GPP CT 1 | 44 |
| `officials-C3.json` | https://www.3gpp.org/dynareport?code=TSG-WG--C3--officialsHistory.htm | the history of officials of 3GPP CT 3 | 50 |
| `officials-C4.json` | https://www.3gpp.org/dynareport?code=TSG-WG--C4--officialsHistory.htm | the history of officials of 3GPP CT 4 | 40 |
| `officials-C6.json` | https://www.3gpp.org/dynareport?code=TSG-WG--C6--officialsHistory.htm | the history of officials of 3GPP CT 6 | 36 |
| `officials-NP.json` | https://www.3gpp.org/dynareport?code=TSG-WG--NP--officialsHistory.htm | the history of officials of 3GPP CN | 13 |
| `officials-N1.json` | https://www.3gpp.org/dynareport?code=TSG-WG--N1--officialsHistory.htm | the history of officials of 3GPP CN 1 | 11 |
| `officials-N2.json` | https://www.3gpp.org/dynareport?code=TSG-WG--N2--officialsHistory.htm | the history of officials of 3GPP CN 2 | 12 |
| `officials-N3.json` | https://www.3gpp.org/dynareport?code=TSG-WG--N3--officialsHistory.htm | the history of officials of 3GPP CN 3 | 11 |
| `officials-N4.json` | https://www.3gpp.org/dynareport?code=TSG-WG--N4--officialsHistory.htm | the history of officials of 3GPP CN 4 | 8 |
| `officials-N5.json` | https://www.3gpp.org/dynareport?code=TSG-WG--N5--officialsHistory.htm | the history of officials of 3GPP CN 5 | 8 |
| `officials-C5.json` | https://www.3gpp.org/dynareport?code=TSG-WG--C5--officialsHistory.htm | the history of officials of 3GPP CT 5 | 8 |
| `officials-GP.json` | https://www.3gpp.org/dynareport?code=TSG-WG--GP--officialsHistory.htm | the history of officials of 3GPP GERAN | 34 |
| `officials-R6.json` | https://www.3gpp.org/dynareport?code=TSG-WG--R6--officialsHistory.htm | the history of officials of 3GPP RAN 6 | 5 |
| `officials-TP.json` | https://www.3gpp.org/dynareport?code=TSG-WG--TP--officialsHistory.htm | the history of officials of 3GPP T | 12 |
| `officials-T1.json` | https://www.3gpp.org/dynareport?code=TSG-WG--T1--officialsHistory.htm | the history of officials of 3GPP T 1 | 12 |
| `officials-T2.json` | https://www.3gpp.org/dynareport?code=TSG-WG--T2--officialsHistory.htm | the history of officials of 3GPP T 2 | 12 |
| `officials-T3.json` | https://www.3gpp.org/dynareport?code=TSG-WG--T3--officialsHistory.htm | the history of officials of 3GPP T 3 | 15 |

The 6 pages of groups state 34 group rows: the 3 TSGs and the 16 working groups and ad hoc groups under them, the Project Coordination Group, the Mobile Competence Centre, and the 13 closed groups. The 33 histories state 1137 officer rows. The index page `https://www.3gpp.org/3gpp-groups` is read as no reading of its own, because its rows are the rows of the three pages of the TSGs; a reading of it would state every current group twice.

## How a row is read from a page

- A current group is read from the page of its TSG: the acronym is the designation that page lists it by (`RAN2`, `CT1`, `RAN AH1`), the name is the title it states beside it, and the TSG is its parent. The kind is the term the page uses for it, as the kinds scheme of the parser holds that term.
- The code and the key of the URL of a group are read from the page of its history of officials: the heading names the group and the code (`3GPP RAN 2 ("R2")`), and the address of the page holds the key (`TSG-WG--R2`). The Mobile Competence Centre states no code and has no officials page, so its row states neither.
- A closed group is read from the page of the closed groups: the heading gives the designation and the title, the address of its history of officials gives the code and the key, and the note under the heading states the closure where the page states one. A note is read as a date at the precision the page states it (`March 2005` is `2005-03`) and as the destinations of the work: a destination is a unit, or the working groups of a TSG where the page names them as one body of work.
- An officer is read from the table of the history of officials: the position, the date of the election or the appointment, the date the term ended or `(current)`, the name, the organization, the 3GPP OP and the remarks, as the page prints them.

## Limits

- 3GPP truncates the remarks of an officer at 50 characters on its own page, and holds the rest nowhere in the page; the readings carry the truncation (`elected at RAN2#48; changed employer May 2006 (R2`).
- One term of the history of TSG CN ends before it starts: NAKAMURA, Hiroshi, Vice Chair, elected 2001-03-14, term of office ended 2000-03-15. The reading carries it as the page states it.
- The page of the closed groups names the destination of the work of TSG CN as a body of work, "the new TSG CT working groups", and states no one of them. The reading states the destination as the working groups of TSG CT, which the reading holds: CT1, CT3, CT4, CT5 and CT6. The set as it stood in March 2005 is not established.
- The same page states no date for the closure of CT WG5, so its closure carries none.
- The page states who decided no closure, so no closure carries a decider or a decision.

## What the readings state and the record does not carry

- The meeting of an election or of an appointment, which the remarks state (`Elected at R2#123`): a post of the record has no note.
- The organization and the 3GPP OP of an officer, and the remarks themselves: a post holds its holder as one agent, and the record has no affiliation of a holder.
- The Open Mobile Alliance, to which the page states the future development of CT WG5 went: a successor of an event of the record is a unit.
- The line from the Project Coordination Group to the TSGs, which the page of the group states: the record holds the body as the parent of a TSG.
- The terms of reference of a group and the meeting that approved them, the current officials apart from their history, and the support team the page of the Mobile Competence Centre lists with the groups each member supports: none of them is a fact of a unit the record has a place for.
- A sub working group: no page of the site lists one.

`Ritu`, which the data of relaton held as an editorial group name without a unit, is the code of RAN AH1: the heading of its history of officials reads `3GPP RAN AHG-ITU ("Ritu")`.

## The run

With relaton/relaton in a bundle of its own:

```
rake "org:parse:3gpp[/tmp/3gpp-readings,,/tmp/org-units-data/3gpp-full]"
```

The task splits the files of the directory by the key they hold, `groups` or `officials`, and writes one YAML record per unit.

