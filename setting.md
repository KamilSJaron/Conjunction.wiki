# Setting
Setting of simulator is based on presence of plain text setting file in working directory.

## Syntax
The # is the comment symbol, everything after # will be ignored. The syntax is "NAMEofPARAMETER = VALUE;". All variables are listed in the template available in repository. The range of the reasonable values is in comment after every parameter {min,max}. Values out of recommended range are allowed.

There are several numerical parameters defining basic character of simulation:

`LOCI = 50000                     # integer in {1;50000}`
Sets the number of loci per chromosome

`NUMBERofCHROMOSOMES = 1      # integer in {1;21}`
Sets the number of chromosomes per individual

`LAMBDA = 1        # real in {0;5}`
Sets the mean value of poison distribution, which is generating number of chiasmata per generation. The recombination rate between two loci of known distance can be computed using this parameter.

`SELECTIONpressure = 0.2      # real in {0;1}`
Sets the difference of fitness between completely admixed individuals and the native ones.

`BETA = 1                     # real in {0.0625;16}`
Sets the strength of epistasis interaction of simulated loci. Beta smaller than 1 causes negative epistasis, and beta greater than 1 will cause positive epistasis, respectively.

`DEMEsize = 512               # integer in {4;8192}, only powers of 4`
Sets the number of individuals per deme.

`SEED = 150923                # integer`
Sets the seed for generator of pseudo-random numbers.

`NUMBERofGENERATIONS = 10   # integer in {1,10000}`
The number of generations of simulation.

The standard error stream contains information about performance, standard output stream has only the final summary of all demes with statistics. There are several parameters defining more detailed output of the simulation:

`NUMBERofSAVES = 1                # integer smaller than number of generations`
The number of saves during simulation. When the number is higher than one, the saves are equally distributed to number of generations of simulation. For instance, 3 saves of 300 generations simulation will results in save of one file after 100 generations, 200 generations and in the end of the simulations.

`NAMEofOUTPUTfile = file_with_cool_results    # the sulfix will be added`
The name of output file. If more saves are set, the order of save will be added to defined name.

`TYPEofOUTPUTfile = hybridIndicesJunctions       # {summary, hybridIndices, hybridIndicesJunctions, } `
The file can contain summary very same as the one on the standard output stream or it can contain information about every individual - hybrid indices only or both number of indices and number of junctions.

`DELAY = 0 # delay in saving in number of generations`
Sets the number of generations which should be skipped before computing the generations, where the saves will occurs. This parameter allows for instance to measure variability after reaching quasi-equilibrium.

Last part of setting part has to be World definition. This defines the world, where the simulation will be performed.
	
`WORLDdefinition -quick = 'HybridZone' 3 `
`# {'HybridZone','LowMigrationBazykin','InfInf','Arena'}`
Quick definitions allows user to define world with minimal needed parameters. Complete description will be written in separate page... someday.

`#WORLDdefinition -standard = 1 'reflexive' 1 'reflexive' 1  `
`#{'extending','wrapping','infinite','reflexive'}`
If you are missing any world template, there is possibility to define all properties of world manually.