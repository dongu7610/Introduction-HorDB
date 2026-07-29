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
[`data/sa_candidate_transcripts.txt`](data/sa_candidate_transcripts.txt) — SA-associated candidate transcript IDs (199 transcripts), selected by Random Forest feature importance (see Figure 2). This is the same list returned by the `candidate-genes` search on the HormoneDB website when filtered to SA.

### JA candidate transcripts
[`data/ja_candidate_transcripts.txt`](data/ja_candidate_transcripts.txt) — JA-associated candidate transcript IDs (264 transcripts), selected by Random Forest feature importance (see Figure 2). This is the same list returned by the `candidate-genes` search on the HormoneDB website when filtered to JA.

### SA REVIGO results
[`data/revigo_sa.csv`](data/revigo_sa.csv) — REVIGO summary of the GO enrichment results for the SA candidate transcripts above (61 GO terms), corresponding to the SA REVIGO plot in Figure 2.

### JA REVIGO results
[`data/revigo_ja.csv`](data/revigo_ja.csv) — REVIGO summary of the GO enrichment results for the JA candidate transcripts above (75 GO terms), corresponding to the JA REVIGO plot in Figure 2.

## Citation

If you use HormoneDB or these resources, please cite:

> Woo DU, et al. Database: web application for visualization of the cumulated RNA-seq data against the salicylic acid (SA) and methyl jasmonate (MeJA) treatment of *Arabidopsis thaliana*. *BMC Plant Biology* (2020).
> DOI: [10.1186/s12870-020-02659-y](https://doi.org/10.1186/s12870-020-02659-y)

## Contact

For questions about HormoneDB or this repository, please open a GitHub issue.

## Notes

This repository provides information, documentation, publication figures, and selected data resources associated with the HormoneDB web resource. It is intended as a documentation/data reference, not as the application source code or a deployment guide (Docker, Google Cloud Run, Firebase, etc. are intentionally out of scope).
