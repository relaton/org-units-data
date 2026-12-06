# The readings of the JISC and METI pages for the unit records

The statutory texts and the METI page the research file (`jis.md`) cites, fetched on
2026-12-06. The unit records in `jisc/` carry the digest of each text in the record's
`sources`; the file `fetch-log.tsv` holds the fetch time, the URL, the status, the size,
the SHA-256 digest and the final address of each page.

## The readings

| File | The page | What the records read from it |
|---|---|---|
| `industrial-standardization-act.xml` | https://laws.e-gov.go.jp/api/1/lawdata/324AC0000000185 | 産業標準化法 (昭和二十四年法律第百八十五号): the council placed in 経済産業省 (article 3), the council's deliberation and report (article 3), its 30 members and their two-year term (article 4), 臨時委員 (article 6) and 専門委員 (article 7), the accreditation and its renewal (articles 22 to 29); the supplementary provisions carry the former name 日本工業標準調査会 |
| `jisc-rules.xml` | https://laws.e-gov.go.jp/api/1/lawdata/413M60000400002 | 日本産業標準調査会規則 (平成十三年経済産業省令第二号): divisions 部会 (article 3), the officers and the conduct of business (articles 2 and 4), the secretariat work in 経済産業省イノベーション・環境局基準認証政策課 (article 5); the enactment formula carries the former name 日本工業標準調査会 |
| `meti-document.html` | https://www.meti.go.jp/policy/economy/hyojun-kijun/maintenance/document.html | the council documents: 第42回日本産業標準調査会 総会 (2026-09-28), 第113回標準第一部会 (2026-09-30), and the expert committees 化学・環境技術 (第55回, 2026-11-11), 適合性評価・管理システム・サービス規格 (第14回, 2026-10-28), 土木技術 (第28回, 2026-10-23), 医療機器技術 (第33回, 2026-09-09), 金属・無機材料技術 (第44回, 2026-09-07), each with its meeting documents |
| `jisc-go-jp.html` | https://www.jisc.go.jp/ | the site answered 502 on 2026-12-06, as it did on 2026-12-05; no fact of a record is read from it |

The METI page answered a plain fetch today (the research file records a 403 on 2026-12-05
read through a reader service). The 基本政策部会 is named by the research file only; no
page fetched today lists it, so its record carries a source `org-units-research jis.md` at
2026-12-05.
