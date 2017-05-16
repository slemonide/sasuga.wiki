A class for cells storage.

Basically, a parallelepiped space with some new features.

### Objectives:
* Assign each parallelepiped to a specific **WorldCell**
* Make it possible to add arbitrary **CellParallelepiped** to the storage
  * Combine **Parallelepiped**s with the same **StaticCell**s and **AnimatedCell**s together
* Make it possible to remove (or cut out) arbitrary **Parallelepiped** from the storage
  * Rebuild resulting **Parallelepiped**s effectively
* Make it possible to iterate through and update all **DynamicCell**s
  * Caching
* Make it possible to record state changes to make it possible to incrementally redraw graphical primitives
  * Above should also account for **AnimatedCell**s. Maybe move updates of animated cells to **ui.Environment**?
* Structure merging and shape recomputation should happen in a separate thread

### Implementation details:
* Basically, *Map<Parallelepiped, WorldCell>*
  * Actually, doesn't even have to be a map. Can simply be a Set<CellParallelepiped>.
* A separate map for **DynamicCell**s to make the thing a bit more efficient
* Probably put **AnimatedCell**s and **StaticCell**s to the same map
* Maybe also put all cells of different types into different maps to speed up shape recomputation
* This class doesn't really need to implement a *Map*
* Make use of **CollectionObserver** interface

## Other things that would be affected:
* Cursor
  * Needs more complicated shape and position logic
* **us.Environment**
  * Would need to re-think polygon reduction algorithms
