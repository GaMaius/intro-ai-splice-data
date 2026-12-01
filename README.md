# Splice-junction gene sequences (CSV)

`splice.csv` — 3,004 primate DNA sequences of length 60, each labelled by what lies at the centre of the window.

| Column | Meaning |
|---|---|
| `name` | original instance name (contains label hints such as `DONOR`/`ACCEPTOR`/`NEG`; not a model input) |
| `sequence` | 60 nucleotides, position -30 to +30 around the candidate splice point |
| `label` | `EI` exon→intron boundary (donor), `IE` intron→exon boundary (acceptor), `N` neither |

Label counts: N 1,653 / EI 679 / IE 672.

## Source and license

Molecular Biology (Splice-junction Gene Sequences) [Dataset]. (1991). UCI Machine Learning Repository. https://doi.org/10.24432/C5M888
Donors: G. Towell, M. Noordewier, J. Shavlik. Sequences from GenBank 64.1.
Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Changes from the original `splice.data` (3,190 rows)

- Trimmed whitespace, added a header and reordered the columns.
- Removed 184 duplicate rows (identical sequence and label; the first one was kept), so identical sequences cannot appear in both train and test.
- Removed 2 rows with the same sequence but conflicting labels (`HUMCYPIIE-ACCEPTOR-12121` = IE, `HUMCYPIIE-NEG-12121` = N).
