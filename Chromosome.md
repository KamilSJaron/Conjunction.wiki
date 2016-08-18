The logic of class Chromosome is based on Fisher's junction representation.
Instead of the vector of states of all loci, a sparse vector is used. 
Only the indexes of the junctions and following states are stored in associative array from the standard package map. 
The parameter `LOCI` sets the number of loci.
The range of possible indexes for new junctions is then (1, ... , L).
The initial state is represented as a junction with index zero.

