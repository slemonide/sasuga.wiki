A class for cells storage.

Basically, a parallelepiped space with some new features.

### Objectives:
* Assign each parallelepiped to a specific **WorldCell**
* Make it possible to add arbitrary **CellParallelepiped** to the storage
* Make it possible to remove (or cut out) arbitrary **Parallelepiped** from the storage
* Make it possible to iterate through and update all **DynamicCell**s
* Make it possible to record state changes to make it possible to incrementally redraw graphical primitives
* Above should also account for **AnimatedCell**s. Maybe move updates of animated cells to **ui.Environment**?