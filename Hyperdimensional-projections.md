This page talks about how the hyperdimensionality could be implemented.


The game engine already provides the capabilities of rendering 3d space, so all we have to do is to develop a mechanism of projecting any n-dimensional space onto 3-dimensional space.

### The plan:

#### Proposal #1:

* Add "dimension shift" controls -- just press Z and use WASD/arrows to change the 3d subspace of n-space.
* The visible scale of the blocks is computed using the formula ![f(x) = e^{-k|x|}](https://github.com/slemonide/JLife/blob/master/doc/latex/scale_formula.png?raw=true), where k is some constant and x is the distance between current 3d subspace and the block (if the scale is to small, maybe don't render blocks at all).