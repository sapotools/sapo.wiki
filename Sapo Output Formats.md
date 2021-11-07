The Sapo stand-alone application, `sapo`, always prints the output as list of 
objects. These objects vary depending on the performed analysis: if `sapo` was 
requested to compute a reachability set, the list contains one single flowpipe; if, otherwise, the synthesis was requested, `sapo` prints a list of pairs 
parameter set-flowpipe. This is due to the ability of splitting parameter set 
into subsets and processing them independently whenever original parameter 
domain cannot be refined without reducing it to the empty set. The result of 
this procedure is a distinct flowpipe for each subset and, as a consequence, 
the synthesis outcome is a list of pairs. 
In order to have an uniform output for any kind of input, Sapo presents a list 
also when plain reachability analysis is performed.

`sapo` has two kind of output format: the text-based format and the JSON format.

# Text-based Output Format
The text-based output format is the standard one. 

#### Lists
Every element in a list is headed by a line containing twenty `=`.

Each of the elements themselves can consists in either a flowpipe alone, 
when the reachability analysis has been performed, or a pair 
parameter set-flowpipe, in the case of synthesis.

#### Parameter sets
Each parameter set section begins with a line exclusively containing the string 
`PARAMETER SET`. Then the parameter set is reported as a union of convex 
polyhedra.

#### Flowpipes
Flowpipes are introduced by the string `FLOWPIPE`. They are printed as  
unions of convex polyhedra, one per time stamp, separated by output lines 
exclusively containing twenty `-`.
 
#### Convex Polyhedra
They are represented as linear systems of the kind `A x <= b` where `A` is an 
`n x m`-matrix of real values and `b` is a `m`-dimensional vector. 

An example of convex polyhedron representation is reported in the following:

```
1 0 0 0 <= 5
0 1 0 0 <= -3.4
0 0 1 0 <= 0.01
0 0 0 1 <= 0.4
-1 0 0 0 <= -3
0 -1 0 0 <= 2.1
0 0 -1 0 <= 0
0 0 0 -1 <= 0.3
```

#### Unions of Convex Polyhedra
The non-empty unions of convex polyhedra are printed as the convex polyhedra 
contained in it separated by empty lines.

If the union of convex polyhedra is empty, `sapo` reports a line containing 
the string `empty set`.


# JSON Output Format
Sapo can provide the outputs 
