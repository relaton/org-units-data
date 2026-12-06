# The readings of the OIML site for the unit records

One file per page of the OIML site as it was fetched on 2026-12-06. The unit records in
`oiml/` are built from the facts these pages state, with the digest of each page in the
record's `sources`. The file `fetch-log.tsv` holds the fetch time, the URL, the status, the
size, the SHA-256 digest and the final address of each page.

## The readings

| File | The page | What the records read from it |
|---|---|---|
| `structure.html` | https://www.oiml.org/en/structure | the place of the Conference, the CIML, the Digitalization Task Group, CEEMS, the TCs and SCs and the RLMO Round Table in the OIML structure |
| `structure-tc-sc.html` | https://www.oiml.org/en/structure/tc-sc | the term Project Group (PG) and its place under a TC or SC, the CIML as the body that allocates secretariats and convenerships, the B 6 reference |
| `tc-sc-register.html` | https://www.oiml.org/en/tc-sc-pg/tc-sc | the 18 technical committees, 46 subcommittees and 39 project groups with their titles and the deliverable each project group carries (the page redirects to `tclist_view`) |
| `structure-ciml.html` | https://www.oiml.org/en/structure/ciml | the CIML title and role |
| `structure-ciml-presidency.html` | https://www.oiml.org/en/structure/ciml/presidency | the President, the two Vice-Presidents, the five Presidential Council members and the Council's Secretary |
| `structure-conference.html` | https://www.oiml.org/en/structure/conference | the Conference title and role |
| `cs-management-structure.html` | https://www.oiml.org/en/oiml-cs/management-structure | the OIML-CS Management Committee and its officers, the Review Committee, the Maintenance Group, the Test Laboratories Forum and the Board of Appeal, with the OD-01 and OD-02 references |

The parentage of the technical committees, subcommittees and project groups, the kind and
parentage of the Digitalization Task Group, CEEMS and the RLMO Round Table, the place of
the DTG subgroups and the CEEMS Advisory Group, and the Board of Appeal composition and
its B 18 reference are not stated by these pages; those records carry a source
`org-units-research oiml.md` at the page and date the research file states, as its
section 8 proposes. The kinds no kinds scheme maps are the DTG subgroups' `Subgroup` and
the `CEEMS Advisory Group` — reported by their records, as the register README describes.
