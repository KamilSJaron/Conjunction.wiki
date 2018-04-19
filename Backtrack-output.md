For cases where ability to reconstruct coalescence is desired, we are implementing now a type of [[output|The-simulation-output]] `backtrace` in a branch `coalescence_log`. The formatting is similar to [[block output]], but instead of block state it stores a the genealogy information (who is parent of who) and all the recombination events.

The current format is, the third line is an example of format using variables, the sixth line is an example how how it could look like. `~` is a symbol we use for no chiasma. All recombination events are assumed to start from haplotype 0, if the recombination have started by the haplotype 1, a chiasma 0 will be added at the very beginning. The reparation of information in blocks is using comma (`,`) the separation of fields is using tab (`\t`). To reconstruct coalescence it would be smart to reverse the order of lines before parsing this format.

```
IND PARENT_h0 PARENT_h1 CH1h0 CH1h1 CH2h0 CH2h1 ...
# generation 1, individuals = 1024
d,index d,index d,index c1,c2,c3 c1 ~ c1,c2 ...
...
# generation 1, individuals = 1536
1,6 2,3 1,7 32,55,1926 18 ~ 0,32 ...
```

The interpretation of the last line is that the sixth individual of deme one is product of third individual from deme two and the seventh individual of deme one (parents lived in the previous generation) and that the first chromosome from the first parent (haplotype 0) is product of 0 - 32 of parent one h0, 32 - 55 of parent one h1, 55 - 1926 of h0 of parent one and 1926 - end of chromosome of h1 of parent one. The first chromosome from the parent two is 0 - 18 from h0 and 18 on from h1. Etc.

TODO : make sure how the recombination events relate to positions of loci (since they can not fall into loci but always in between).
TODO : resolve how to keep the parental information even after migration