
## Process types

There will be 2 types of nodes, running 3 different types of processes:

* One or more IO server nodes
    - Multiple IO processes each
* Many compute nodes, each with
    - 1 relay process (between the node and the IO server)
    - Many compute processes
    
![plan](https://github.com/mfvalin/io-server/raw/main/doc/plan.svg)


## General flow of data

1. Computation data is exchanged exclusively between compute nodes as the model is running (not part of this project)
2. On each node, results are first transmitted from every compute process to their relay process
3. Results from each relay process will be transmitted to the IO server
4. IO server writes everything into files and performs optional horizontal interpolations


<img src="https://github.com/mfvalin/io-server/raw/main/doc/communication_pattern.svg" alt="data_flow"
	title="Data flow" width="300"/>


## Communication details

In general, all data is transferred using a first in, first out (FIFO) queue,
where each queue is only used by a single sender and a single receiver.
These queues are implemented in a lockless fashion with circular buffers.
More details on that in [Implementation elements](#Implementation)

* Relay processes
    * Will collect data in local circular buffers, located in shared memory
    * 1 buffer for each compute process on the node
    * Data exchanged directly through shared memory
        * Written in place by the compute processes, using the memory arena component and the heap manager

    <img src="https://github.com/mfvalin/io-server/raw/main/doc/local_circular_buffers.svg"
         title="Shared memory circular buffers" width="500" />

* IO server processes
    * Will collect data in remote circular buffers (located on the server)
    * 1 buffer for each relay process
    * Data exchanged using MPI 1-sided
    
## Implementation elements

* **MPI instrumentation**. The mpi-tools library (?) intercepts every MPI calls and collects timing and data transfer statistics.
* **Shared memory circular buffer**. Allows to locally accumulate data from compute processes on their node. (lockless first-in first-out queue)
* **Memory arena ?**. Allows to manage shared memory on a compute node. (keep tabs on the circular buffers herd)
* **Remote circular buffer**. Allows to transfer data (MPI flavor of shared memory sibling)
* **Simple Heap Manager**. Allows to manage output memory blocks by the model processes (a heap would normally be a memory block from the memory arena)
* **Communication protocol(s)**. Define how data is exchanged between processes on a node and between nodes. Also determine how buffers are updated.

### Circular buffer

- First-in, first-out queue to hold data. It is only made for exchanging data between **two** processes, one *producer* (sender) and one *consumer* (receiver).
- When storing it in shared memory, there is a single instance of the entire buffer, including its header (metadata).
- To add data to the queue, the producer
  - waits until there is enough free space
  - puts the data in the next available slot(s)
  - updates the *insertion* pointer of the queue
- To take data from the queue, the consumer
  - waits until there is data in the queue
  - reads the data
  - updates the *extraction* pointer of the queue
- The entire set of operations takes place without any lock
  - *Do we want the two pointers (insertion/extraction) to be on different cache lines?*
  - Only the producer modifies the insertion pointer
  - Only the consumer modifies the extraction pointer
  - Every other operation (than add/consume) only reads these pointers

### Remote circular buffer

- Stored in a memory area that is only accessible by one of the nodes. In our case, the consumer node holds the data, since the goal is to transfer it there.
- Uses almost the same protocol to produce/consume as the local circular buffer. However, since communication is more expensive, we want to minimize the number of MPI API calls. Proposed plan:
  - The buffer header will be present (duplicated) on both users of the queue. The *local* header in on the consumer node (same as the data), the *remote* header in on the producer node. Here, *local* and *remote* are in relation to the place where the data is located.
  - To add data, the producer:
    - Checks the *remote* header for available space (no communication)
    - If there isn't enough, reads the *local* header (communication), updates the *remote* version, checks for space again
    - If there still isn't enough space, writes on the *local* header (communication) that it is waiting for space
    - Waits for space to be available, only checks the *remote* header (no communication)
    - When there is **finally** some space, puts the data (communication), then updates the *remote* header with the new pointer (no communication)
    - If the consumer is waiting for data, updates the *local* header too (communication)
  - To extract data, the consumer:
    - Checks the *local* header for available data (no communication)
    - If there isn't any, reads the *remote* header (communication), updates the *local* version, checks for data again
    - If there still isn't enough data, writes on the *remote* header (communication) that it is waiting for data
    - Waits for data to appear, only checking the *local* header (no communication)
    - When the data is **finally** there, reads it (no communication), then updates the *local* header with the new pointer (no communication)
    - If the producer is waiting for space, updates the *remote* header too (communication)
  - **Still missing**. It's not described here yet, but we need to make sure that the two processes don't wait forever on each other. A problem can occur if, for example:
    - Producer checks *local* for space
    - Consumer updates *local* header
    - Producer realizes there isn't enough space, so asks the consumer to notify when there is space again
    - Consumer doesn't say anything because it has already finished its update
    - *How do we deal with that?*