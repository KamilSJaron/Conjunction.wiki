is a type of [[simulation output]] defined by keyword `blocks` is the representation of full genotype information of every individual. The output file is a `.tsv` file, where each line is an individual present in a `DEME`. The first column represent [[deme]] of origin of an [[individual]]. All the rest of columns represent [[chromosome]] haplotype (encoding explained bellow). Currently simulations are diploid, therefore each chromosome have representation of both haplotypes (h0 and h1), however the order of haplotypes is by nature of simulation completely arbitrary. Every file contains a following header

```
DEME	C1h0	C1h1	2h0	...	Cnh0	Cnh1
```

where `n` is number of simulated chromosomes per individual. Genotypes of individual's chromosomes are encoded by sizes of blocks starting always by `A` block delimited by comma. For example an individual in deme 9 with 2 chromosomes and 10 loci per chromosome and genotype `AAABBBBBAA AAAAAAAAAA BBBBBBBBBA BBBBBBBBBB` will be represented as:

```
9	3,5,2	10	0,9,1	0,10
```

The order of demes is from the leftmost (pure A) to rightmost (pure B). Order of individuals within a deme is arbitrary.

This format have several implicit properties:

- number of rows is equal to total number of individuals in simulation
- number of columns is number of chromosomes * 2 + 1
- number of blocks per chromosome is equal to number of non-zero elements
- A blocks have always even positions in the encoding (the comma separated cells), B blocks have always odd positions
