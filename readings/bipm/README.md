# The readings of the BIPM site for the unit records

One file per page of the BIPM site as it was fetched on 2026-12-06, in the form the page
was served: the HTML the site returns. The unit records in `bipm/` are built from the facts
these pages state, with the digest of each page in the record's `sources`. The file
`fetch-log.tsv` holds the fetch time, the URL, the status, the size, the SHA-256 digest and
the final address of each page.

## The readings

| File | The page | What the records read from it |
|---|---|---|
| `committees.html` | https://www.bipm.org/en/committees | fetched, not cited by a record |
| `cc.html` | https://www.bipm.org/en/committees/cc | the ten consultative committees, their abbreviations and full titles; the CIPM-D-01 reference |
| `cc-cctf.html` | https://www.bipm.org/en/committees/cc/cctf | the CCTF title, president and executive secretary, its working groups, the CCDS formation in 1956 and renaming by the CIPM in 1997, its mission |
| `ci-cipm.html` | https://www.bipm.org/en/committees/ci/cipm | the CIPM title and officers, its sub-committees, sectoral task group and ad hoc working group |
| `cg-cgpm.html` | https://www.bipm.org/en/committees/cg/cgpm | the CGPM title, its working group and election commission |
| `jc.html` | https://www.bipm.org/en/committees/jc | the three joint committees and their titles |
| `cc-ccauv.html` … `cc-ccu.html` | https://www.bipm.org/en/committees/cc/{ccauv,ccem,ccl,ccm,ccpr,ccqm,ccri,cct,ccu} | fetched as corroboration of the committee URLs and titles; not cited by a record |

The nine consultative committee pages beyond CCTF are not cited by a record: the research
file cites only the committee index and the CCTF page, and the records keep facts to the
research file and the pages it cites.
