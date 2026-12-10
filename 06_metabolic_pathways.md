BBD Metagenome: Metabolic Pathways
================
Akhila
2026-12-10

Metabolic pathways inferred from the Prokka annotations with MinPath.
Commands for this step were run in `minpath/`.

The Sato et al. model of BBD says the cyanobacteria should be the main
photosynthesisers, and that some bacteria (nominally *Desulfovibrio*)
should be able to do sulfate reduction. MinPath takes the EC numbers of
the genes in a bin and finds the smallest set of pathways that can
explain them (parsimony). This answers the question “what can these
bacteria do?”.

``` bash
cd ~/bbd-metagenome/minpath

# Look at the Prokka table for one bin
head ../prokka/metabat.31/metabat.31.tsv

# Make the MinPath input for every bin: gene ID (column 1) and EC number (column 5).
# Keep only genes that have an EC number, make it tab separated, and remove the header line.
while read bin;do 
  cat ../prokka/$bin/${bin}.tsv | awk -F '\t' '$5{printf("%s\t%s\n", $1,$5)}' | grep -v '^locus' > ${bin}.ec 
done < ../checkm/bbd_topbins.txt

# Run MinPath on every bin
while read bin;do 
  minpath -ec ${bin}.ec -report ${bin}.ec.report -details ${bin}.ec.details
done < ../checkm/bbd_topbins.txt

# Search all bins for two pathways
grep 'PWY-101' *.ec.report     # photosynthesis light reactions
grep 'PWY-5360' *.ec.report    # superpathway of tetrathionate reduction (sulfite to sulfide)

# Cross-reference the bins with their GTDB-Tk taxonomy
grep -E 'metabat.31|contig_134|metabat.37|metabat.53|metabat.74' ../gtdbtk/gtdbtk.bac120.summary.tsv
```

Results:

How to read a MinPath line: `naive 1` means at least one gene from the
pathway was found. `minpath 1` means MinPath kept the pathway in its
minimal set, and `minpath 0` means the evidence is weak. `fam0` is how
many gene families the pathway has, and `fam-found` is how many of them
were found in the bin.

### Question 4.1:

How many bins contain at least one gene from this pathway? - 4 bins.

Which bin has all of the genes (ie a complete pathway)? - metabat.31,
with all 4 of 4 gene families. This is the cyanobacterium *Roseofilum*.

For which bins does MinPath keep the pathway (minpath 1)? - Two bins:
metabat.31 and metabat.53. But the evidence is very different. In
metabat.31 all 4 of 4 gene families are found. In metabat.53 (a
Firmicutes_A bacterium) only 1 of 4 is found, so that is weak support
and not a real photosynthesis system.

This fits the Sato et al. model. The cyanobacteria are the main
photosynthesisers. The single gene family in the other three bins is
probably an enzyme that also works in other pathways, so it is weak
evidence. MinPath dropped it in two of them (contig_134 and metabat.37).

### Question 4.2:

How many bins contain this pathway PWY-5360? - 1 bin (metabat.74).

What order do these bins belong to? Are they in the same family? -
Campylobacterales, family Arcobacteraceae. With only one bin, there is
nothing to compare it with.

How strong is the evidence that these bins really have this pathway? -
Weak. Only 1 of 3 gene families was found, and MinPath did not keep the
pathway (minpath 0). So we cannot say this bin really reduces sulfite.

The expected sulfate reducers (*Desulfovibrio* relatives) are in bins
metabat.33 (*Maridesulfovibrio*) and metabat.37, .38 and .63
(Desulforegulaceae). None of them carries this pathway. The guide warns
that these bins are incomplete, and they are only 15 to 28% complete, so
the sulfate-reducing enzymes may simply be missing from the assembly.
