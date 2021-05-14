A few observations based on our benchmarks.

### One-sided MPI transfer

We tested various parameters that can be tuned using the IO-server structure of communication (1 relay per node, all sending to the server node):
- Number of relays
- Size of individual messages
- Number of channels on the server
- Shared vs exclusive locks on the MPI window
- Whether to use the MPI_MODE_NOCHECK assert when locking the window

_These results are valid for Banting only_

- A single relay, single channel can reach close to the maximum bandwidth for messages over 1MB in size


