# Classical-Consumer-Producer-Problem
# Spring Workers

## Overview

This project simulates a fruit-picking system using parallel processes/threads and synchronization mechanisms.

A tree contains a fixed number of fruits represented by an integer array. Three picker workers collect fruits simultaneously and place them into a crate with **12 slots**.

When the crate becomes full:

1. A picker signals the loader.
2. The loader places the full crate into a truck.
3. The loader provides a new empty crate.
4. Pickers continue working.

When all fruits are picked:

* Pickers terminate and return to the main function.
* The loader checks for any partially filled crate and loads it into the truck.
* Proper synchronization ensures no fruit is picked twice and no crate corruption occurs.

# Objectives

* Implement process/thread synchronization.
* Enforce mutual exclusion on shared resources.
* Simulate producer-consumer behavior.
* Demonstrate coordination between multiple workers.

# Problem Components

## 1. Tree
The tree is implemented as a global integer array.
Each array element represents one fruit.
## 2. Pickers

Three picker processes/threads run concurrently.

Responsibilities:

* Pick one fruit at a time.
* Ensure no fruit is picked more than once.
* Place fruits into the shared crate.
* Notify the loader when the crate becomes full.
## 3. Crate

Shared container with:

* Capacity = 12 fruits

Shared among all picker workers.

## 4. Loader

The loader process/thread:

* Waits until the crate is full.
* Loads the crate into the truck.
* Supplies a new empty crate.
* At the end, loads any partially filled crate.

---

# Synchronization Requirements

The following shared resources require protection:

| Shared Resource  | Reason                                          |
| ---------------- | ----------------------------------------------- |
| Tree index       | Prevent multiple pickers from taking same fruit |
| Crate slots      | Prevent race conditions while adding fruits     |
| Loader signaling | Coordinate crate replacement                    |

---

# Synchronization Tools

Typical synchronization primitives:

* Mutex
* Semaphore
* Condition Variable

# Workflow

## Step-by-Step Execution

### 1. Program Starts

* Main initializes tree and empty crate.
* Creates:

  * 3 picker threads
  * 1 loader thread

### 2. Picker Actions

Each picker:

1. Locks shared tree access.
2. Picks a fruit.
3. Unlocks tree access.
4. Locks crate access.
5. Places fruit into crate.
6. If crate is full:

   * Signals loader
   * Waits for new crate
7. Unlocks crate.

### 3. Loader Actions

Loader:

1. Waits for full crate signal.
2. Moves crate to truck.
3. Prints loading action.
4. Provides new crate.
5. Wakes waiting pickers.

### 4. Completion

When tree becomes empty:

* Pickers terminate.
* Loader checks partial crate.
* Partial crate is loaded if not empty.
* Program exits cleanly.

# Expected Output

Example:

```text
Picker 1 picked fruit 5
Picker 2 picked fruit 6
Picker 3 picked fruit 7

Picker 2 placed fruit 6 in crate slot 4

Crate is full.
Picker 1 called loader.

Loader loaded crate #1 into truck.
Loader provided a new empty crate.

Picker 3 picked fruit 18

Tree is empty.
Loader loaded partially filled crate into truck.

# Key Features

* Concurrent execution
* Mutual exclusion
* Safe shared memory access
* Producer-consumer synchronization
* Proper thread termination

---

# Technologies Used

* Language: C
* Libraries:

  * `pthread.h`
  * `semaphore.h`

# Conclusion

The Spring Workers simulation demonstrates how multiple concurrent workers can safely cooperate on shared resources using synchronization techniques. Proper mutual exclusion ensures correctness while maintaining efficient parallel execution.
