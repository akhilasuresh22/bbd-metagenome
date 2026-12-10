BBD Metagenome: Taxonomy
================
Akhila
2026-12-10

Taxonomic classification of the most complete bins with GTDB-Tk.
Commands for this step were run in `gtdbtk/`.

GTDB-Tk compares each bin with the Genome Taxonomy Database and gives a
classification from domain down to species where possible.

``` bash
cd ~/bbd-metagenome/gtdbtk

# Copy each top bin into the genomes folder (the input for GTDB-Tk)
while read bin;do cp "../metabat/bins_bbd/${bin}.fa" genomes;done < ../checkm/bbd_topbins.txt

# run_gtdbtk.sh runs this command :
# gtdbtk classify_wf -x fa --cpus 2 --genome_dir genomes --out_dir out --skip_ani_screen
sbatch run_gtdbtk.sh
sacct -j 607 --format=JobID,State,MaxRSS,Elapsed

# Copy the summary up so that git can see it
cp out/gtdbtk.bac120.summary.tsv .
```

The job state was COMPLETED. `genomes` held 14 bins.

Results: All 14 top bins were classified as Bacteria.

By phylum, there are 5 Campylobacterota bins, 3 Bacteroidota, 4
Desulfobacterota (3 plus 1 in Desulfobacterota_I), 1 Cyanobacteria and 1
Firmicutes_A. The cyanobacterial bin (metabat.31) is *Roseofilum*, a
genus first described from black band disease. The Desulfobacterota bins
include *Maridesulfovibrio* in the Desulfovibrionaceae, the expected
sulfate reducers. Many bins are only classified to family level or
above, which suggests these microbes are poorly represented in reference
databases, or that the bins are incomplete.
