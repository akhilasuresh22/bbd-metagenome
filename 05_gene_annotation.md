BBD Metagenome: Gene Annotation
================
Akhila
2026-12-10

Gene prediction and annotation of the top 14 bins with Prokka. Commands
for this step were run in `prokka/`.

``` bash
cd ~/bbd-metagenome/prokka

# Job script: runs Prokka on every bin listed in bbd_topbins.txt (run on the cluster with sbatch)
cat run_prokka.sh
sbatch run_prokka.sh

# Check the job finished and all 14 bins have a .tsv result file
squeue -u $USER
ls */*.tsv | wc -l

# Count the genes (CDS) and the genes with an EC number in one bin
awk -F'\t' 'NR>1 && $2=="CDS"' metabat.31/metabat.31.tsv | wc -l
awk -F'\t' 'NR>1 && $2=="CDS" && $5!=""' metabat.31/metabat.31.tsv | wc -l
```

Results: Prokka finished for all 14 bins. In total it found **16,769
genes** (CDS). Of these, **4,368 genes (26.0%)** had an EC number. The
rest were mostly “hypothetical proteins”, which means the gene was found
but its job is not known.

The two largest bins (metabat.31 and contig_134) hold more than half of
all genes. The small bins have few genes because they are only 15 to 34%
complete.
