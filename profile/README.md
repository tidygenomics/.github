<h1 align="center">tidygenomics</h1>

<p align="center">
  <strong>A grammar of graphics for genomic data.</strong><br>
  Tidy, publication-ready R packages for visualising and analysing bioinformatics data.
</p>

<p align="center">
  <a href="https://github.com/loukesio"><img src="https://img.shields.io/badge/maintainer-loukesio-2B7A78?style=flat-square" alt="Maintainer"></a>
  <a href="https://orcid.org/0000-0001-6418-4652"><img src="https://img.shields.io/badge/ORCID-0000--0001--6418--4652-A6CE39?style=flat-square&logo=orcid&logoColor=white" alt="ORCID"></a>
  <img src="https://img.shields.io/badge/language-R-276DC3?style=flat-square&logo=r&logoColor=white" alt="R">
  <img src="https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square" alt="MIT">
</p>

---

Genomics produces figures that are hard to make well: volcano plots that hide the genes you care
about, Manhattan plots that flatten a whole genome into an unreadable smear, synteny diagrams
drawn by hand in Illustrator. These packages take the **ggplot2 grammar** and extend it to those
problems, so a genomic figure is composed the same way any other ggplot is — layer by layer, in
code you can re-run.

Everything here is plain R, tested, documented, and free.

<br>

## 📊 Visualisation

Building figures from tidy data frames, using the ggplot2 grammar.

| Package | What it does | Status |
|---|---|---|
| **[ggvolc](https://github.com/loukesio/ggvolc)** | Volcano plots for differential expression. Reads `DESeq2`, `edgeR` and `limma` output directly with automatic column detection. Highlight genes of interest, tune thresholds, and compose gene tables with `gt` and `patchwork`. | [![CRAN](https://www.r-pkg.org/badges/version/ggvolc)](https://cran.r-project.org/package=ggvolc) [![R-CMD-check](https://github.com/loukesio/ggvolc/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/loukesio/ggvolc/actions) |
| **[gwasplot](https://github.com/loukesio/gwasplot)** | GWAS results as linear Manhattan plots, per-chromosome panels, and circular CMplot-style layouts with multiple concentric trait rings. Interactive versions via `ggiraph`, top-hit tables via `gt`. | [![R-CMD-check](https://github.com/loukesio/gwasplot/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/loukesio/gwasplot/actions) |
| **[ggvmap](https://github.com/loukesio/ggvmap)** | Voronoi map treemaps — space-filling partitions where each cell's area is proportional to its weight. Hierarchical layouts, annotation rings, image and flag annotations. Pure R, no compiled dependencies. | [![R-CMD-check](https://github.com/loukesio/ggvmap/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/loukesio/ggvmap/actions) |

<br>

## 🧬 Sequences & barcodes

Getting from raw reads to something you can actually plot.

| Package | What it does | Status |
|---|---|---|
| **[barbac](https://github.com/loukesio/barbac)** | End-to-end DNA barcode lineage analysis, from raw FASTQ to error-corrected centroid clusters. Abundance-ranked greedy Levenshtein clustering with a distance-aware merge guard, backed by a bit-parallel 64-bit edit-distance kernel in C++. | [![R-CMD-check](https://github.com/loukesio/barbac/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/loukesio/barbac/actions) |
| **[blastar](https://github.com/loukesio/blastar)** | Retrieve nucleotide and protein sequences from NCBI, run pairwise and multiple alignments, and build phylogenetic trees. Implements Needleman–Wunsch, Smith–Waterman and Neighbor-Joining. | [![R-CMD-check](https://github.com/loukesio/blastar/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/loukesio/blastar/actions) |
| **[barcosim](https://github.com/loukesio/barcosim)** | Simulate barcoded amplicon sequences for testing clustering algorithms and forecasting experimental outcomes before you sequence. | ![status](https://img.shields.io/badge/status-experimental-orange?style=flat-square) |

<br>

## 🎨 Design layer

| Package | What it does | Status |
|---|---|---|
| **[ltc](https://github.com/loukesio/ltc-color-palettes)** | Artistic and nature-inspired colour palettes for R. Not a genomics package — it's the shared palette layer the plots above are designed against, so figures from different packages sit together in one manuscript. | [![CRAN](https://www.r-pkg.org/badges/version/ltc)](https://cran.r-project.org/package=ltc) [![downloads](https://cranlogs.r-pkg.org/badges/grand-total/ltc)](https://cran.r-project.org/package=ltc) |

<br>

## 🚧 In development

- **[ggsynteny](https://github.com/loukesio/ggsynteny)** — synteny visualisations with curved connections across multiple species. Currently a working script, being packaged.
- **tidygenomics-plot-atlas** — a teaching atlas of data visualisation for the life sciences, in R and Python. Private while it's being built.

<br>

## 📦 Install

Released versions from CRAN:

```r
install.packages(c("ggvolc", "ltc"))
```

Development versions from GitHub:

```r
# install.packages("remotes")
remotes::install_github("loukesio/ggvolc")     # volcano plots
remotes::install_github("loukesio/gwasplot")   # GWAS plots
remotes::install_github("loukesio/ggvmap")     # Voronoi treemaps
remotes::install_github("loukesio/barbac")     # barcode lineages
remotes::install_github("loukesio/blastar")    # alignments & trees
```

<br>

## 🤝 Contributing

Bug reports and feature requests belong on the issue tracker of the individual package —
each repository above links to its own. Pull requests are welcome; if you're planning
something substantial, open an issue first so we can talk it through.

<br>

## 📮 Contact

Maintained by **[Loukas Theodosiou](https://github.com/loukesio)**
([ORCID](https://orcid.org/0000-0001-6418-4652)) at the Max Planck Institute for
Evolutionary Biology.

If one of these packages was useful in your work, a citation or a star is genuinely appreciated.
