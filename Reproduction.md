The pairing starts by computing of the ﬁtness of all [[individuals|individual]] in a [[deme]] (see [[selection]] step). Then, the cumulative ﬁtness vector g of their ﬁtnesses is created as

![eq](http://mathurl.com/zovb78x.png)

where ![eq](http://mathurl.com/h4p7zxs.png) is a fitness of the individual j in the deme and D represent a number of individuals per deme specified by parameter `DEMEsize`. Then the D pairs ![](http://mathurl.com/hbh45wd.png) and ![](http://mathurl.com/jnp9cqh.png) of numbers in range ![](http://mathurl.com/j4n63tf.png) are generated from a uniform distribution. The individuals k and l are parents of the next offspring i, if

![eq](http://mathurl.com/jdbenvk.png)

![eq](http://mathurl.com/jj278pj.png)

where g{k−1} = 0 in case ![](http://mathurl.com/hbh45wd.png) < g1 and gl−1 = 0 in case ![](http://mathurl.com/jnp9cqh.png) < g1 respectively. This procedure is analogous to generating random points in the squared space of all possibilities of parents pairs.

<img src="https://cloud.githubusercontent.com/assets/8181573/15645399/13ea37da-2650-11e6-8aff-5262c8daa3dd.png" width="520">