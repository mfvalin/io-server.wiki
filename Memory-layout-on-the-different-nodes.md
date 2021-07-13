## Compute nodes

<img src="https://github.com/mfvalin/io-server/raw/main/doc/compute_node_memory.svg" alt="compute_node_memory"
	title="Memory on a compute node" width="600"/>

- The shared memory segment on compute nodes only contains a memory arena, from which all shared memory structures will be allocated.
- Every compute *and* relay process will have a heap (large), an inbound circular buffer (small), and an outbound circular buffer (medium)
- The in/out circular buffers allow communication between relay and compute processes for input and output operations respectively.

<img src="https://github.com/mfvalin/io-server/raw/main/doc/server_memory.svg" alt="server_memory"
	title="Memory on the server node" width="600"/>