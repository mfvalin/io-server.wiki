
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
* **Simple Heap Manager** Allows to manage output memory blocks by the model processes (a heap would normally be a memory block from the memory arena)
