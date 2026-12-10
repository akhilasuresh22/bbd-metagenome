BBD Metagenome: Binning
================
Akhila
2026-12-10

Binning of the assembled contigs into genomes with MetaBAT 2. Commands
for this step were run in `metabat/`.

MetaBAT2 groups contigs into bins using their sequence composition and
read depth. Each bin is a draft genome of one species or strain in the
BBD community.

``` bash
cd ~/bbd-metagenome/metabat

# Get the depth (coverage) of each contig from the Flye assembly info
cat ../flye/bbd/assembly_info.txt  | grep -v '#' | awk '{OFS="\t";print $1,$3}' > depths_bbd.txt

# Put the contigs in the same order as the depth file
cat depths_bbd.txt | awk '{print $1}' | xargs samtools faidx ../flye/bbd/assembly.fasta > assembly_bbd_ordered.fasta

# Run MetaBAT2 (--seed 5 makes the result repeatable)
metabat2 -i assembly_bbd_ordered.fasta -a depths_bbd.txt --cvExt -o bins_bbd/metabat --seed 5
```
