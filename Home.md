# Conjunction

 is simulator of secondary **con**tact based on Fisher's **junction** representation of genome admixture written in [[C++|http://en.wikipedia.org/wiki/C%2B%2B]]. This project has started as [[master project|http://is.muni.cz/th/376090/prif_m/thesis_jaron_zadani.pdf]] called forsim (forward simulator). The body of thesis is written in English, but official pages at the beginning are according to rules of Masaryk University in Czech.

## Install

The simulator is not using external libraries, just standard C and C++. Therefore, writing to terminal in the folder of the project

`make`

should compile the simulator. The binary of the simulator is now prepared to use. 

## Usage

Input parameters are read from the file “[[setting.txt|setting]]”, 
which is expected to be found in the directory where the simulation runs. 

`./conjunction 1> sim_summary.out 2> sim_log.err`

The log is printed to standard error stream (sim_log.err), the summary of simulation is printed to standard output stream (sim_summary.out). Detailed outputs are saved to files according to the setting.

The output can be easily parsed in [[R|http://www.r-project.org/]] using package [ConjunctionStats](https://github.com/KamilSJaron/ConjunctionStats)

Several examples can be found in repository [ConjunctionExamples](https://github.com/KamilSJaron/ConjunctionExamples). Examples are simulations with known analytical results, therefore it serves as verification of the correct implementation of Conjunction.

## Principles

The environment for simulation is initiated as a set of demes, once the parameters are loaded. 
Then, the simulation consists of three repetitively executed steps considered as one generation: 

1. [[migration]]
2. [[selection]] of parents
3. [[reproduction]].

Migration is exchange of individuals between neighboring demes,
but selection and reproduction are done independently in each deme. 
These three steps are executed repeatedly until the desired number of generations is reached. 

## Implementation

Hierarchically ordered classes [[Chromosome]], [[Individual]], [[Deme]] and [[World]] are implemented as core units of the program.

All random numbers are generated through the standard C++ pseudo random number generator with an initial seed defined by the user, using parameter `SEED`. Therefore, the reproducibility of every simulation is ensured.
