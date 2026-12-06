# The readings of the BSI committee pages

One file per committee page of the BSI Standards Development portal, saved as the page was read. A direct request to the portal (a curl with a browser user agent) fails to complete, as the research file states (it redirects in a loop); the pages were read through a reader service (`https://r.jina.ai/<page>`) on 2026-12-06 and the reading saved verbatim. `fetch-log.tsv` holds the fetch time, the size and the digest of each saved file, and the address it was fetched from.

| File | The page | What it holds |
|---|---|---|
| `spsc.md` | https://standardsdevelopment.bsigroup.com/committees/50002034 | SPSC, its overview, the committee members |
| `l-1.md` | https://standardsdevelopment.bsigroup.com/committees/50001580 | L/1, its overview naming ESSAC, 15 nominating organizations, 49 committee liaisons |
| `gel-9.md` | https://standardsdevelopment.bsigroup.com/committees/50001569 | GEL/9, its overview naming SPSC and the mirrored CENELEC/TC 9X and IEC/TC 9 |
| `gel-9-2.md` | https://standardsdevelopment.bsigroup.com/committees/50002309 | GEL/9/2, its overview naming GEL/9 and the mirrored CLC/SC 9XB and IEC/TC 9 |
| `zz-1.md` | https://standardsdevelopment.bsigroup.com/committees/50079215 | ZZ/1, the generic committee reference and its BSI role |

## What the records carry, and what they do not

- A post is recorded where the page names one (`Committee Manager`, `Committee Chair`, and their variants, read as the shared roles `manager` and `chair`); the pages name no person, so a post carries no holder.
- The `BSi Staff` entry under L/1's roles names no post and is not read as one.
- The liaisons whose target is a committee reference are read; `Ex Officio - IEC SMB` and `Ex Officio – CLC/BT` name bodies, `Individual Capacity - …` and `U K Expert - WG14` name no committee the record can refer to, and they are not read.
- The body a committee mirrors is recorded as a liaison of type `mirror-of` toward the mirrored unit. The liaison types scheme v2 holds no `mirror-of` value, so the record reports the finding (`Relaton::Org::Unit#diagnostics`) instead of the scheme widening it; the functions scheme v2 already names BSI's `mirror-of`.
- The committees located by search only carry the reference and the active-by-presence inference of the research file, and no title, because no title was read.
