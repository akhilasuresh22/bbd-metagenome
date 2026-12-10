BBD Metagenome: Bin Quality
================
Akhila
2026-12-10

Quality check of the bins with CheckM (Step 4) and selection of the best
bins (Step 5). Commands for this step were run in `checkm/`.

CheckM reports the completeness and contamination of each bin from the
single-copy marker genes it finds. Completeness is the percentage of
expected marker genes present. Contamination is the percentage found
more than once, which suggests a mix of genomes.

## Step 4: CheckM

``` bash
cd ~/bbd-metagenome/checkm

# Find the longest contig (it is the last line). It is usually left out of the MetaBAT bins.
cat ../flye/bbd/assembly.fasta | bioawk -c fastx '{print length($seq),$name}' | sort -n

# The longest contig was contig_134. Save it as its own bin and copy all bins here
samtools faidx ../flye/bbd/assembly.fasta contig_134 > ../metabat/bins_bbd/contig_134.fa
cp ../metabat/bins_bbd/*.fa bins_bbd/

# run_checkm_bbd.sh runs this command (6 CPUs, 40 GB memory):
# checkm lineage_wf bins_bbd out -t 6 -x fa -f checkm_results_bbd.txt
sbatch run_checkm_bbd.sh
sacct -j 494 --format=JobID,State,MaxRSS,Elapsed
```

The job state was COMPLETED (about 14.5 minutes).

## Step 5: Select bins

I kept the bins with a completeness above 15%, because they are the best
assembled and the most abundant community members. Completeness is
column 13 of the results.

``` bash
cat checkm_results_bbd.txt | awk '$13>15{print $1}' > bbd_topbins.txt
```

This gave **14 bins**, listed in `bbd_topbins.txt` and used in all later
steps.

Two bins (metabat.31 and contig_134) are more than 90% complete with
less than 5% contamination, which meets the usual thresholds for a
high-quality draft genome. The other 12 bins are clean (contamination 0
to 0.13%) but only 15 to 34% complete. They probably come from less
abundant organisms whose genomes were only partly assembled.
