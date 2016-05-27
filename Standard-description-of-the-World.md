Using flag `-standard` the world for simulation can be defined using all properties of the class. Syntax is

`WORLDdefinition -standard = <dimension> '<Type of LR edges>' <Number of columns> '<Type of UD edges>' <Number of demes in column>`,

where `<dimension>`, `<Number of demes in column>` and `<Number of columns>` are integers and `'<LR edge type>'` and `'<UD edge type>'` are strings.

Parameter name | Description
-------------------|---------
Dimension | sets the dimension of the space to ∈ {0,1,2}
Number of demes in column  | sets the number of demes from top to bottom, when dimension is two; ≥ 1
Type of UD edges | sets the behavior of the top and bottom borders with edges of the simulation space, when dimension is two; ’wrapping’; ’reflective’
Number of columns |sets the number of demes from left to right, when di-mension is greater than zero; ≥ 1
Type of LR edges | sets the behavior of the left and right edge borders of the simulation space, when dimension is greater than zero; ’wrapping’; ’reflective’; ’inﬁnite’; ’extending’

Hint: If the Type of LR edges is ’extending border’, Number of columns should be set to two, because the space of demes will extend when needed and the total number of demes will capture all influence of the admixture process.

Types of edges are rather property of a class [[World]] so description can be found there.