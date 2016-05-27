First of all, log is always printed to standard error stream, even when it reports successful generation, or parameter reading. The reason is to separated log of the process with the summary of simulation, which is printed to standard output stream.

The summary is printed in the end of every simulation and every time, when any output file is saved. Files can be saved using 4 parameters in [[setting]].

`NUMBERofSAVES = 5`

Specifies number of saves. The save is done every `NUMBERofGENERATIONS` / `NUMBERofSAVES` generations, if `DELAY` is not specified.

`NAMEofOUTPUTfile = simul_out`

Specifies the name of output. If user specified parameters using vectors this information will be added to the end of the filename as well as `.dat` sulfix. Latter the sulfix might be dependent on parameter `TYPEofOUTPUTfile`, but so far it is always generic `.dat`.

`TYPEofOUTPUTfile = summary`

   `TYPEofOUTPUTfile` | outputed data
--------------------|--------------------
`hybridIndices`   |   Every line starts by an index of [[deme]] and it is followed by tab delimited hybrid indices of all [[individuals|individual]]. Demes are ordered according their position in the simulated grid of demes from the left to right. Columns of demes in case od 2d are resolved from the top deme to the bottom deme. This principle is applied every time an individual-wise output is saved.
`hybridIndicesJunctions` | Hybrid indices and Number of junctions of all individuals (2 lines per deme)
`complete` | Hybrid indices, Number of junctions and Heterozygocity of all individuals (3 lines per deme)
 `blocks`  | Every 2 lines represent sizes of blocks of 'A' and 'B' material respectively of one individual. Blocks are ordered from first to last chromosome (note, that individuals are diploid, hence there will be at least 2 values in those two lines). Complete sum of all the number from lines of one individual have to be equal to `NUMBERofCHROMOSOMES` * `LOCI` * 2.
`summary` | Saves the summary printed to standard output stream also to files
 `raspberrypi` | This is just fun mode under construction. Mode slows down the simulation (1 generation per second) and prints on the standard output RGB colors of 8x8 demes (required by definition). The stream can be used for real time visualization of the simulation on the grid of 64 LED attached to computer RasberryPi in the same network using [[this|https://bitbucket.org/Davydov/funpi]] interface.

`DELAY = 500`

Allows to delay the start of saving files. Then the save will be done every (`NUMBERofGENERATIONS` - `DELAY`) / `NUMBERofSAVES` generations. If number is not round, it is rounded down, but the final save is done after the last generation anyway.

Hint: If you can set `NUMBERofSAVES = 0`, if you with to work only with statistics of demes printed to error stream in the end of every simulation.