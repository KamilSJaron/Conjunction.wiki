## Random number generation

I am still using `rand()` for generation random numbers. This is probably reason why I had troubles in making the code multi-threated. However, I am correcting for modulo bias, therefore if we assume solid generation of numbers from uniform distribution (which is not really crazy assumption, I tested it), the random numbers should be fine.

To solve this issue I would have to generate numbers in a class on some higher level (i.e. random number generator for every deme, not chromosome) and then all random number would have to be passed from there.

## Combination based setting

At the begging every run of program was supposed to be a simulation. But then I realized that almost every experiment needs a greater range of simulations and sometimes even a grid of simulations (i.e. test several values of more than one parameters), so I implemented vector definition of parameter values and I am performing simulations for every **combination**. A nice thing is if you really need a full gird, but latter on I found that often I would like to specify a pairs of parameter values (pairs of selection and beta to produce cline of similar width etc.). Given the design of the simulator, it would be a lot of rewriting therefore in the standalone version of this simulator, combination-based setting will remain as legacy.

I am more and more thinking in integrating the program in R package. In that case user would manipulate with simulations withing R environment and it would probably simplify a lot everything.

## map based representation of chromosomes

I believe that I could save a LOT of space by using more efective storage of the basic unit of the chromosome. This is again problem of legacy, I started to use map at the beginning because I have forseeked the need of the hash function latter on, but in the end, I have not used it for anything, therefore now I should rewrite the basic unit again...