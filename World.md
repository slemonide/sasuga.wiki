**World** is a 3d grid, each cell is called *block*. A *block* can be occupied by a *cell* (analogy to an alive cell) or be empty.

A single cell can occupy more than one block, and each cell is confined to a *Parallelepiped* made up of blocks.

## Cells

There are three typed of cells:
* Static cell
* Animated cell
* Dynamic cell

All cells have the following properties:
* Color
* 4 * 2 = 8 textures for each side (optional)
* Name (since all cells are inventory items)
* A cell can be added and removed from a block

## Static cell

*Static cell* is a cell that never changes on its own.

Examples of *Static cell*s include:
* Decorations
* Memory cells

## Animated cell

*Animated cell* is slightly more active than static cell.
It is a cell that can change and whose change can easily be acquired for any future tick.
As such, it's state does not have to be recomputed each generation.

Examples of *Animated cell*s include:
* Timers
* Frequency generators
* Network I/O

## Dynamic cell

*Dynamic cell* is the most active cell there is.
This type of cell requires computation of each generation in order of acquiring any future generation.
As such, this is the true bottle neck of the World's `tick()` method (with exception of Network I/O *Animated cell*s).

Examples of *Dynamic cell*s include:
* Wireworld cells
* Game of Life cells
* Turmites

## Daemons

Can affect the world like *Dynamic cell*s, but don't have to have an assigned position. 