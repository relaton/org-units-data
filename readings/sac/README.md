# The readings of the SAC pages for the unit records

The two published texts the research file (`gb.md`) cites, fetched on 2026-12-06, and the
platform page it read on 2026-12-05. The unit records in `sac/` carry the digest of each
text in the record's `sources`; the file `fetch-log.tsv` holds the fetch time, the URL, the
status, the size, the SHA-256 digest and the final address of each page.

## The readings

| File | The page | What the records read from it |
|---|---|---|
| `measures.html` | https://www.moj.gov.cn/pub/sfbgw/flfggz/flfggzbmgz/201711/t20171129_146068.html | 《全国专业标准化技术委员会管理办法》: the identifiers SAC/TC××× and SAC/TC×××/SC×× (article 33), the five-year term and reappointment 换届 (article 34), the sub-technical committee inside a technical committee's field (article 22); the charter of every record |
| `standardization-law.html` | https://policy.mofcom.gov.cn/claw/clawContent.shtml?id=64075 | 《中华人民共和国标准化法》 (2017 revision): the technical committee's drafting and technical review (article 16), the expert group where no committee exists, the group standard issued by a social organization (article 18); fetched as corroboration, not cited by a record |
| `org.html` | https://std.samr.gov.cn/org | the platform shell and the current notices (2026-12-06); it does not serve the directory rows the research file names, so the records carry a source `org-units-research gb.md` at that page and 2026-12-05 for the committees and subcommittees |

The platform page of 2026-12-05 is the only source the records have for the committee codes
and titles: the directory is a JavaScript application (`orgTcQuery`), and the static HTML
fetched today lists notices, not committees. The five-year term (article 34) is carried by
the charter reference to the Measures on every record.
