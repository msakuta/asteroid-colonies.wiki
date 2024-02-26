# Deadlocks of transporting items

Sometimes the items in the transportation get stuck at the exit of a building.
It happens when an item is going out and another is coming in at the same time.

![image](https://github.com/msakuta/asteroid-colonies/assets/2798715/4b90071e-5da8-467a-8607-64522c329671)

Since we check collisions between transporting items, they interlock each other and cannot move.


## Solution proposals

### Auto-detect deadlocks and remove (or resolve)

One way to detect a deadlock is to record a blocking object and make a graph of dependency (blocking relationships) and detect a cycle.
It is sort of expensive computation, but it should be possible with mark and sweep algorithm like GC.

### Output or Input items on the conveyor

The problem occurs because the outputting items appear inside the building and try to exit, and the input need to be inside the building.
By skipping the last tile, we can resolve the direct deadlock of an input and an output.
However, this method only resolves the deadlock just next to a building.
More general cases can occur anywhere in the conveyor that has more than one incoming or outgoing graph edges (splitters and mergers).

### Ignore collision inside buildings

It is similar to the solution above.
It may not solve all edge cases.
