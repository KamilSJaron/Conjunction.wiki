The logic of class Chromosome is based on Fisher's junction representation.
Instead of the vector of states of all loci, a sparse vector is used. 
Only the indexes of the junctions and following states are stored in associative array from the standard package map. 
The parameter number of [[loci]] L sets the number of loci.
The range of possible indexes for new junctions is then (1, ... , L).
The initial state is represented as a junction with index zero.

The recombinational map position of the loci on the chromosome can be set using parameter probability vector 

<math> p = (p_1, p_2, ... , p_{L+1}) </math>, 

which defines the probabilities of [[recombination]]. 
The possibility of occurrence of chiasma before the first and after the last locus is also considered, 
therefore the length of the probability vector is L + 1. 
If the vector is not is not of this form the default probability vector is used instead. 
The probability vector is normalized, if the summation of all elements of the probability map is not one.