# COX1 Phylogenetic Analysis of Six Vertebrate Species

Phylogenetic tree of six vertebrates built from the mitochondrial COX1 gene using MEGA12.

## Species
Homo sapiens, Pan troglodytes, Bos taurus, Mus musculus, Gallus gallus, Danio rerio (outgroup)

## Method
1. COX1 coding sequences downloaded from NCBI (RefSeq mitochondrial genomes; human: GenBank OM986073.1).
2. Sequences aligned with MUSCLE in MEGA12.
3. Neighbor-Joining tree built (Maximum Composite Likelihood distances, 500 bootstrap replicates), using 1st and 2nd codon positions (1,036 sites).
4. Tree rooted on Danio rerio.

![NJ tree](NJ_codon12_rooted_named.png)
## Results
- Human and chimpanzee group together (bootstrap 100).
- Chicken groups with the mammals (bootstrap 99); zebrafish is the outgroup.
- Support for the cow/mouse placement within mammals is low (bootstrap 59).
- A first tree using all codon positions placed mouse with zebrafish, likely due to saturation at 3rd codon positions. Excluding them gave the expected topology.

## Files
- `*_COX1.fasta`: sequence per species
- `COX1_all`: combined FASTA
- `COX1_alignment`: MEGA alignment session
- `NJ_codon12_rooted_named.png`: final tree
- `NJ_codon12_rooted_accessions.png`: same tree with accession IDs

## Tools
NCBI Nucleotide, MEGA12 (MUSCLE, Neighbor-Joining)
