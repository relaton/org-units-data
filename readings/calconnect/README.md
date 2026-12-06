# The readings of the CalConnect pages

The six pages the research file cites, saved as fetched on 2026-12-06. `fetch-log.tsv` holds the fetch time, the size and the digest of each saved file, and the address it was fetched from.

| File | The page | What it holds |
|---|---|---|
| `structure.html` | https://www.calconnect.org/about/structure/ | the Board of Directors, the TCC, the Technical Committees, the approval of a TC by the TCC, and the site menu that lists `TC-TASKS` with the current committees |
| `technical-committees.html` | https://www.calconnect.org/about/technical-committees/ (Last Updated October 2020) | the 14 technical committees with a title and a charter scope each, and the `iCal4J development` ad-hoc committee |
| `closed-tcs.html` | https://www.calconnect.org/about/technical-committees/closed-tcs/ (As of October 2015) | 15 closed committees, with the closure year where the page states one and the successor where it names one |
| `liaisons.html` | https://www.calconnect.org/about/liaisons-and-relationships/ (As of June 2021) | the three liaison forms, the ten ISO Category A liaisons, the two IETF working-group relationships and the ITU External Cooperation Agreement |
| `tcc.html` | https://www.calconnect.org/about/technical-committees/tcc/ | the TCC's charter, its standing, its reflector, and its chair |
| `tc-vcard.html` | https://www.calconnect.org/about/technical-committees/tc-vcard/ | the TC VCARD charter, its begin and end dates, and its co-chairs |

## What the records carry, and what they do not

- Every technical committee is recorded as time-bound by charter, as the research file states the kind; the pages publish no state word, so a current committee carries `active` with the certainty `inferred` at the fetch time.
- A closed committee carries `concluded` with the certainty `stated`: the closed page states the closure, dates it for nine of the fifteen, and names a successor unit for eight; a closure the page leaves undated carries no date, and a successor that is not a unit (TC-USECASE's mandate, assigned to the CalConnect Steering Committee) is not recorded as one.
- `TC-TASKS` stands in the site menu with the current committees and on the closed page with the closed ones; the closed page states no closure for it and the menu states no charter, so it is recorded `active` with no charter date.
- The charter of every technical committee is a fact with the deciding body `TCC` and the charter's address; the only charter date published is TC VCARD's (`Begin: October 2016`, `End: tbd`), read on its page and matching the local charter text the research file quotes.
- The liaisons the liaisons page publishes are carried on the TCC, the committee the pages charge with coordinating liaisons with external standards bodies. M3AAWG and OASIS are reciprocal-membership organizations, and a liaison of the record points at a unit; those two relationships are not carried.
- The provisional committees `PC-SEC` and `PC-QR` are carried from the research file, with the local charter text it cites; no published PC register was found and no state is published, so they carry no status.
