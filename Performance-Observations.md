A few observations based on our benchmarks.

### One-sided MPI transfer

We tested various parameters that can be tuned using the IO-server structure of communication (1 relay per node, all sending to the server node):
- Number of relays
- Size of individual messages
- Number of channels on the server
- Shared vs exclusive locks on the MPI window
- Whether to use the MPI_MODE_NOCHECK assert when locking the window


The results:
- A single relay, single channel can reach close to the maximum bandwidth for messages over 1MB in size

### Disk write bandwidth

- We seem to reach the maximum write speed at around 4 processes. Adding more concurrent processes only brings marginal improvement (if any).

