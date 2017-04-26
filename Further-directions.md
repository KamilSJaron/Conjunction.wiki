page containing a list of ideas (possibly sorted by relevance) for extension of the simulator in format:

***

### Neutral loci

====== REPLACE ME BY PROBLEM DESCRIPTION AND POTENTIAL SOLUTION ========

will be developed in branch `netural`.

***

### Resume simulation

The output [[block output]] contain full information of the simulated world (without parameters and passed generations). It would be useful to resume simulaiton using `block` file, setting file that produced that output and generation of resume. The problem is that SEED have to way to be restored, the only possibility to reproduce resumed simulation would be to define new seed for resumed simulation.

developed in local branch `load_blocks`.


***

### Generalization of migration

Requires parametriazation of migration. It would be just extension of 0d case. User would define number of migrants emigration deme in given direction (i.e. 2 numbers for 1d, 4 numbers for 2d, etc.). Possibly with relative definitions of direction (towards center of HZ, left, right and opposite directions to the first direction). However, this extension would need a neat solution of different numbers of emigrants from each deme.

Allows to explore behavior of combined tension zone with capture of the zone by higher migration towards center.


***

### Shrinking world

Redefine a generation method to be able to discard demes filled purely by native individuals.

Allows migration wave exploration.

***
