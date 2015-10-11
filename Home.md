Forsim is software for forward simulations of genome admixture on [[hybrid zones|http://en.wikipedia.org/wiki/Hybrid_zone]] written in [[C++|http://en.wikipedia.org/wiki/C%2B%2B]]. The idea is to have friendly environment for simulations in command line application.
The own visualization engine based on [[g2|http://sourceforge.net/projects/g2/]] library is under construction. The visualization and analysis of the output is based on [[R|http://www.r-project.org/]] scripts provided in separated repository so far.

Hierarchically ordered classes [[Chromosome]], [[Individual]], [[Deme]] and [[Universe]] are implemented as core units of the program. 

Input parameters are read from the file “[[setting.txt|setting]]”, 
which is expected to be found in the directory where the simulation runs. 
According notational conventions, the discrete parameters are upper case and continuous are lower case.

The environment for simulation is initiated as a set of demes, once the parameters are loaded. 
Then, the simulation consists of three repetitively executed steps considered as one generation: 

1. [[migration]]
2. [[selection]] of parents
3. [[reproduction]].

Migration is exchange of individuals between neighboring demes,
but selection and reproduction are done independently in each deme. 
These three steps are executed repeatedly until the desired number of generations is reached. 

Random numbers of uniform distribution are generated through the standard C++ pseudo random number generator with an initial seed defined by the user, 
using parameter [[SEED]].
Random numbers from Poisson distribution are generated through standard random engine library, 
which uses its own sequence, 
but it is initiated by the seed of the generator of uniform numbers incremented by one, 
hence both generators have different and independent series of numbers.
Therefore, the reproducibility of every simulation is ensured.
