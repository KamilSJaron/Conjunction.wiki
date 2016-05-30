This class handles creation of the environment, [[migration]] and parsing and saving the simulation output.

### Edge types

The behavior of up down borders and left right borders on the edge of the grid of [[demes|deme]] is described using user-defined parameters. There are several ways to handle borders on the edges of the defined world. The emigrants of an extending border are pure natives of population A (left) or B (right). If any non-pure A or B [[individual]] emigrating out of the defined world, a new column of demes is created. The behavior of a population border is similar to the extending border with only difference, all migrants crossing population border exit simulated world. All emigrants attempting to leave the universe through reflective edge return to the deme at which they have started. A wrapping edge connecting the ﬁrst deme in row or column with the last as neighbors, allowing eg simulation on a torus. Edge behavior is defined though two parameters only; Type of Up-Down edges and type of Left-Right edges.

<img src="https://cloud.githubusercontent.com/assets/8181573/15645680/d43ab914-2651-11e6-93ce-852d2e6b7aea.png" width="640">

The space on the Figure contains 2 × 2 demes. The left edge behaves as an extending border. The right edge is a population border to native ’B’ population. Up-Down edge type of the ﬁrst column is reflective. The Up-Down edge of the second column is wrapping. Note, that user defines left-right edges and up-down edges using two parameters only, therefore the figure is just illustrative. 

### dispersal

Implementation of [[migration]] ﬁxes the scale of dispersal σ in a given spatial dimension. Migration is symmetrical, so the expectation for displacement X is E[X] = 0, then for a one dimensional simulation standard deviation of the parent offspring position (σ) is

![eq](http://mathurl.com/gwexe3k.png)

where pi is probability of an individual moving to position −1 or 1 respectively.