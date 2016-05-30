The ﬁtness of an [[individual]] is computed using an epistatic model as following

![equation](http://mathurl.com/q42apmg.png),

where x is a hybrid index and s and β are parameters `BETA` and `SELECTIONpressure` defined in [[setting.txt|setting]] file. Parameter β sets the strength of the epistatic effect. β smaller than 1 causes negative epistasis, and β greater than 1 will cause positive epistasis, respectively. s is selection pressure against maximally admixed individuals.

<img src="https://cloud.githubusercontent.com/assets/8181573/15645399/13ea37da-2650-11e6-8aff-5262c8daa3dd.png" width="520">

The selection is applied, when parents of next-generation offspring are produced and it is relative to the rest of individuals in [[deme]].