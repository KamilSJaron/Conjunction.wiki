# Setting
Setting of simulator is based on presence of plain text setting file in working directory. The [[template|https://github.com/KamilSJaron/conjunction/blob/master/setting.txt]] with default values of simulator is included in the repository.

## Syntax
The # is the comment symbol, everything after # will be ignored. The syntax is "NAMEofPARAMETER = VALUE;". All variables are listed in the template available in repository. The range of the reasonable values is in comment after every parameter {min,max}. Values out of recommended range are allowed.

## Parameters

### Chromosome, Individual, Deme and World setting

`LOCI = <int>`
Sets the number of loci per chromosome.

`NUMBERofCHROMOSOMES = <integer>`
Sets the number of chromosomes per individual

`LAMBDA = <real>`
Sets the mean value of [[Poisson distribution|https://en.wikipedia.org/wiki/Poisson_distribution]] generating number of chiasmata per recombination event. The recombination rate between two loci of known distance can be computed using this parameter using Haldane mapping function [[ref needed]].

`SELECTIONpressure = <real>`
Sets the difference of fitness between completely admixed individuals and the native ones. Values out of range from 0 to 1 are meaningless.

`BETA = <real>`
Sets the strength of epistasis interaction of simulated loci. Beta smaller than 1 causes negative epistasis, and beta greater than 1 will cause positive epistasis, respectively.

`DEMEsize = <int>`
Sets the number of individuals per deme. The migration rate is so far fixed to `m = 0.5`. Therefore choose only powers of 4 for 2d case to ensure, that only integer of individuals will migrate.

`SEED = <int>`
Sets the seed for generator of pseudo-random numbers. 

`NUMBERofGENERATIONS = <int>`
The number of generations of simulation.

The standard error stream contains information about performance, standard output stream has only the final summary of all demes with statistics. There are several parameters defining more detailed output of the simulation:

## Output setting

The summary and log will be always printed to standard output stream and the standard error stream respectively. However, various types of output could be captured during the time of simulation using following parameters.

`NUMBERofSAVES = <int>`
The number of saves and summary reports during simulation. When the number is higher than one, the saves are equally distributed to number of generations of simulation. For example, 3 saves of 300 generations simulation will results in save of one file after 100 generations, 200 generations and in the end of the simulations.

`NAMEofOUTPUTfile = <string>`
The name of output file, the sulfix will be added automatically. If more saves are set, the order of save will be added to defined name.

`TYPEofOUTPUTfile = <string>`
The file can contain summary very same as the one on the standard output stream or it can contain information about every individual - hybrid indices only or both number of indices and number of junctions. Known types `complete`, `blocks`, `hybridIndices` and `hybridIndicesJunctions` are saving information individual wise. Types `summary` and `raspberrypi` are types printing summaries of demes.

`DELAY <int>`
Sets the number of generations which should be skipped before computing the generations, where the saves will occurs. For example, 3 saves of 400 generations simulation with `DELAY 100` will result in the save of one file after 100 generations, 200 generations and in the end of the simulations.

### World definition. 

This defines the world, where the simulation will be performed.
	
`WORLDdefinition -quick = '<string>' <int>`

World defined using a `-quick` flag allows user to define world with minimal needed parameters. Templates are `HybridZone`,`LowMigrationBazykin` and `InfInf`,`Arena` and the `<int>` is number of demes per column, nothing, number of demes in both rows and columns and nothing respectively. Complete description of all [[templates]] is in separate page. For the interface reading setting is important to put here string in simple quotes: `''`.

The flag `-standard` activates a [[manual description of world]].