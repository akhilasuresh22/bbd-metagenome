BBD Metagenome: Assembly
================
Akhila
2026-12-09

Assembly of the BBD nanopore reads with Flye. Commands for this step
were run in `flye/`.

Flye assembles the long reads into contigs. The reads are a subset of
Julia Hung’s black band disease data from *Acropora hyacinthus* at
Orpheus Island. I ran Flye in metagenome mode (`--meta`) because the
microbes in a mixed community have very uneven coverage.

``` bash
cd ~/bbd-metagenome/flye

# Link to the reads instead of copying the large file
ln -s /pvol/data/metagenome_assembly/bbd_0.1.fastq.gz .

# run_flye_bbd.sh runs this command (12 CPUs, 20 GB memory):
# flye --nano-hq bbd_0.1.fastq.gz --threads 12 --out-dir bbd --meta
sbatch run_flye_bbd.sh

# Check the job really worked (the log always says "Finished", even after a failure)
sacct -j 478 --format=JobID,State,MaxRSS,Elapsed
ls -l bbd/assembly.fasta
```

The job state was COMPLETED and `bbd/assembly.fasta` was created.

## Assembly statistics

Metrics & Values:

Total assembly length \| 66,656,895 bp (about 66.7 Mb) Number of contigs
\| 7,958 Contig N50 \| 13,033 bp Largest contig \| 4,706,701 bp
(contig_134) Mean read coverage \| 32x

The assembly is fragmented, with a short N50 for a bacterial assembly.
This is expected for a metagenome, because many species at different
abundances are assembled together and low-coverage organisms break into
short contigs. The largest contig (4.7 Mb) is close to the size of a
whole bacterial genome, so the most abundant organism in the community
assembled very well.
