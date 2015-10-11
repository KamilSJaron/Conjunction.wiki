All individuals are considered diploid, thus Individual is matrix of chromosomes with two rows and number of columns set by parameter number of chromosomes (_C_).

The class Individual has a method which creates a haploid gamete.
Number of recombination events per chromosome pair is drawn from the Poisson distribution with $\lambda$ set by parameter mean number of chiasmata (λ).
The distribution of these events is with respect to the probability vector _**p**_.
The probability of splitting two loci by recombination (recombination rate) can be computed through Haldane's mapping function. 
Suppose that loci _L\_m_ and _L\_n_ are on the same chromosome at positions _m_ and _n_. 
The probability _P\_sep_ of one chiasma to separate these loci is then

![equation](http://mathurl.com/nmq77qq.png)

and the probability of these two loci to be separated by recombination event is

![equation](http://mathurl.com/otqrzuf.png)


where λ is the parameter mean number of chismata.
The equation for the default probability vector is


![equation](http://mathurl.com/qhrqbs2.png),

the fitness of an individual is computed using an epistatic model.
The fitness is

![equation](http://mathurl.com/q42apmg.png),

where parameter β sets the strength of the epistatic effect, _s_ is selection pressure against maximally admixed individuals and _x_ is the hybrid index. The function is symmetrical around proportion 0.5, 
therefore, which population is labeled by zero and which is labeled by one is irrelevant, when the hybrid index is computed.