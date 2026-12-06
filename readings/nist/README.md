# The readings of the NIST pages

The three pages the research file cites, saved as fetched on 2026-12-06. `fetch-log.tsv` holds the fetch time, the size and the digest of each saved file, and the address it was fetched from. The saved copies carry one redaction: each page embeds the same Mapbox **public** access token (`pk.…`) in its map widget, and the token text is replaced with `pk.REDACTED` so that the repository's secret scanning does not mistake a client-side public token for a secret. No fact of a record is read from that token, and the digest in `fetch-log.tsv` and in the records is the digest of the saved, redacted copy.

| File | The page | What it holds |
|---|---|---|
| `nist-organization-structure.html` | https://www.nist.gov/director/nist-organization-structure (updated 2026-07-09) | the leadership chart: Office of the Director, CHIPS for America, Laboratory Programs and its laboratories and staff offices, Innovation & Industry Services, Management Resources, the Chief of Staff offices |
| `itl.html` | https://www.nist.gov/itl | the six divisions of ITL, ITL's mission, and the site menu of laboratories, user facilities and major programs |
| `itl-leadership.html` | https://www.nist.gov/itl/about-itl/itl-leadership (updated 2026-11-16) | the ITL posts with their holders and the inline `(Acting)` and `Vacant` markers |

## What the records carry, and what they do not

- The pages publish no state of a unit; every record carries `active` with the certainty `inferred` at the fetch time, as the rulings require of a body that publishes no state.
- A post carries its holder where the chart names one. The chart prints no role for a laboratory head or a staff-office head, so those posts carry a holder and no role, and the checks report the nil role rather than the register inventing a title.
- `(Acting)` is carried in the post, in the holder name as the chart prints it (`Ari Feldman (Acting)`, `Melissa Taylor (Acting)`); `Vacant` is a state and not a name, and the post it stands for (Associate Director, Office of IT Standardization) is not recorded, because a post of the record has no field for a vacancy and the register will not write a state as a holder.
- The chart prints an office with no holder and no marker (Congressional & Legislative Affairs); it is recorded without a post.
- `CHIPS for America` sits in the Office of the Director on the chart and is the `CHIPS for America Initiative` of the major-programs menu: one record, two names.
- The `Hollings Manufacturing Extension Partnership` of the chart and the `Manufacturing Extension Partnership (MEP)` of the menu are one record, two names; so are `Technology Partnerships` and `Technology Partnerships Office`.
- The NIST kinds scheme holds no term for a `Program` under `Innovation & Industry Services`, so Baldrige's kind reports that finding. The duration of the four major programs is not established by the research file, and the records state none; the checks report the nil duration.
- The research file's path `/itl/ai` names a page no cited page names a unit after, and no record is minted from it.
