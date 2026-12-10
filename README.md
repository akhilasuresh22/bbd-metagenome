# The Metagenome of Black Band Disease

Black band disease (BBD) is a coral disease caused by a mat of many different microbes. In this project I looked at a nanopore metagenome from BBD on the coral Acropora hyacinthus. I built the assembly, sorted the contigs into bins, worked out which bacteria are in them, and predicted what they can do. This is my work for Workshop 4 of the MB5370 Marine Genomics module.

Main findings: the mat is dominated by a cyanobacterium (Roseofilum), which is the only bin with the full photosynthesis pathway. The sulfate-reducing bacteria I expected were mostly incomplete, so their pathways could not be confirmed.

The full report (background, results and discussion) is in index.html.

Assembly, binning and functional analysis of a nanopore metagenome from black band disease (BBD) on the coral *Acropora hyacinthus*, done for [Workshop 4](https://mb5370.bioinformatics.guide/workshop4.html) of the MB5370 Marine Genomics module.

## Analysis

Each link below opens my notes for one step, with the main commands.
1. [Assembly](01_assembly.md)
2. [Binning](02_binning.md)
3. [Bin quality](03_bin_quality.md)
4. [Taxonomy](04_taxonomy.md)
5. [Gene annotation](05_gene_annotation.md)
6. [Metabolic pathways](06_metabolic_pathways.md)

## Repository layout

Each step has a numbered RMarkdown file at the top of the repository and a folder where its commands are run.

| Step | Notes | Folder | Tool |
| --- | --- | --- | --- |
| Assembly | `01_assembly.Rmd` | `flye/` | Flye |
| Binning | `02_binning.Rmd` | `metabat/` | MetaBAT 2 |
| Bin quality | `03_bin_quality.Rmd` | `checkm/` | CheckM |
| Taxonomy | `04_taxonomy.Rmd` | `gtdbtk/` | GTDB-Tk |
| Gene annotation | `05_gene_annotation.Rmd` | `prokka/` | Prokka |
| Metabolic pathways | `06_metabolic_pathways.Rmd` | `minpath/` | MinPath |

`index.Rmd` joins all six steps into one web page, to make `index.html`.
