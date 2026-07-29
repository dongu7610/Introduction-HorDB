# HormoneDB

**Web Application: [https://hordb-2026.web.app/](https://hordb-2026.web.app/)**

> This repository provides information, documentation, publication figures, and selected data resources associated with the HormoneDB web resource. It does **not** contain the application source code or deployment configuration.

## Overview

HormoneDB is a web resource for exploring cumulated RNA-seq data collected from *Arabidopsis thaliana* under salicylic acid (SA) and methyl jasmonate (MeJA/JA) treatment. It allows users to search individual genes/transcripts or keywords, compare expression across Control / SA / JA conditions, and browse functional annotation and pathway context for genes of interest.

## Data

The underlying dataset consists of RNA-seq expression profiles from *Arabidopsis thaliana* seedlings treated with:

- **SA** (salicylic acid)
- **JA** (methyl jasmonate, MeJA)

alongside untreated controls. From this dataset, SA- and JA-associated candidate transcripts were identified and further characterized by GO enrichment analysis, summarized with REVIGO.

## Features

- Gene / transcript ID search
- Keyword search
- Control / SA / JA expression comparison (boxplots)
- `candidate-genes` search
- MapMan functional annotation
- KEGG pathway and one-step neighbor information
- Browsing of candidate transcript lists and GO/REVIGO enrichment results

## Usage

Try searching the following on [hordb-2026.web.app](https://hordb-2026.web.app/):

```
AT1G19180
AT1G19180.1
JAZ
candidate-genes
```

- A locus ID (e.g. `AT1G19180`) or transcript ID (e.g. `AT1G19180.1`) returns expression and annotation for that gene.
- A keyword (e.g. `JAZ`) returns matching genes by name/annotation.
- `candidate-genes` opens the candidate gene search/table view.

## Publication Figures

The figures below are from the original publication (see [Citation](#citation)) and illustrate the analysis behind HormoneDB and its main interface.

### Figure 2 — Candidate gene identification and GO/REVIGO analysis
![Figure 2](images/fig2_candidate_gene_revigo.webp)

Random Forest feature importance and clustering used to define SA/JA candidate genes, together with REVIGO visualization of their GO enrichment results.

### Figure 3 — HormoneDB gene query interface
![Figure 3](images/fig3_hormonedb_interface.webp)

Example of a single-gene query in HormoneDB, showing the expression boxplot, MapMan description, one-step neighbor view, and KEGG-related information.

### Figure 4 — Candidate gene search
![Figure 4](images/fig4_candidate_gene_search.webp)

Example of the `candidate-genes` search, showing the candidate gene table and associated expression boxplot.

## Data Resources

### SA candidate transcripts
[`data/sa_candidate_transcripts.txt`](data/sa_candidate_transcripts.txt) — SA-associated candidate transcript IDs (199 transcripts).

```
AT2G21900.1
AT3G28550.1
AT5G45180.1
AT4G30230.1
AT5G01900.1
...
```

### JA candidate transcripts
[`data/ja_candidate_transcripts.txt`](data/ja_candidate_transcripts.txt) — JA-associated candidate transcript IDs (264 transcripts).

```
AT1G12010.1
AT1G67590.1
AT3G07310.1
AT3G19000.1
AT4G37330.1
...
```

### SA REVIGO results
[`data/revigo_sa.csv`](data/revigo_sa.csv) — REVIGO summary of the GO enrichment results for SA candidate transcripts (61 GO terms).

| term_ID | description | frequency | plot_X | plot_Y | plot_size | log10 p-value | uniqueness | dispensability | representative | eliminated |
|---|---|---|---|---|---|---|---|---|---|---|
| GO:0007275 | multicellular organism development | 1.559% | -5.528 | -2.165 | 5.301 | -7.3979 | 0.908 | 0.000 | 7275 | 0 |
| GO:0048856 | anatomical structure development | 2.540% | null | null | 5.513 | -3.9208 | 0.917 | 0.886 | 7275 | 1 |
| GO:0009791 | post-embryonic development | 0.163% | null | null | 4.320 | -1.4559 | 0.915 | 0.742 | 7275 | 1 |
| GO:0008152 | metabolic process | 75.387% | -4.916 | -4.468 | 6.986 | -1.4559 | 0.992 | 0.000 | 8152 | 0 |
| GO:0009628 | response to abiotic stimulus | 0.571% | 0.015 | 6.529 | 4.865 | -5.6383 | 0.918 | 0.000 | 9628 | 0 |

*(showing the first 5 of 61 rows — see the full file for the complete result)*

### JA REVIGO results
[`data/revigo_ja.csv`](data/revigo_ja.csv) — REVIGO summary of the GO enrichment results for JA candidate transcripts (75 GO terms).

| term_ID | description | frequency | plot_X | plot_Y | plot_size | log10 p-value | uniqueness | dispensability | representative | eliminated |
|---|---|---|---|---|---|---|---|---|---|---|
| GO:0006810 | transport | 17.616% | 5.645 | 3.165 | 6.354 | -2.8539 | 0.941 | 0.000 | 6810 | 0 |
| GO:0051234 | establishment of localization | 17.756% | null | null | 6.358 | -2.8539 | 0.941 | 0.794 | 6810 | 1 |
| GO:0007275 | multicellular organism development | 1.559% | 3.619 | 5.498 | 5.301 | -11.1024 | 0.878 | 0.000 | 7275 | 0 |
| GO:0048856 | anatomical structure development | 2.540% | null | null | 5.513 | -7.7959 | 0.918 | 0.886 | 7275 | 1 |
| GO:0009791 | post-embryonic development | 0.163% | null | null | 4.320 | -1.3188 | 0.892 | 0.742 | 7275 | 1 |

*(showing the first 5 of 75 rows — see the full file for the complete result)*

## Citation

If you use HormoneDB or these resources, please cite:

> Woo DU, et al. Database: web application for visualization of the cumulated RNA-seq data against the salicylic acid (SA) and methyl jasmonate (MeJA) treatment of *Arabidopsis thaliana*. *BMC Plant Biology* (2020).
> DOI: [10.1186/s12870-020-02659-y](https://doi.org/10.1186/s12870-020-02659-y)

## Contact

For questions about HormoneDB or this repository, please open a GitHub issue.

## Notes

This repository provides information, documentation, publication figures, and selected data resources associated with the HormoneDB web resource. It is intended as a documentation/data reference, not as the application source code or a deployment guide (Docker, Google Cloud Run, Firebase, etc. are intentionally out of scope).
