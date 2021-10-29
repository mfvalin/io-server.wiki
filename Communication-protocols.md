# Communication

This page describes how messages are sent from Model processes to the server. These messages can be either a command or grid data to process and assemble on the server.

## Message structure

Every message consists of three parts
1. A message header
1. The message content (optional)
1. An end cap

### Message header
The _message header_ contains basic info about the message:
- **Length of the data**.
- **Command code**. This is either "data" or some other command, like "open" or "close" file.
- **Stream ID**. Most messages relate to a specific file manipulated by the model, so we need to identify it.
- **Tag**. Almost all messages are collective calls; the server might receive them in any order, so it needs to be able to match all messages from a single call. 1 call = 1 tag
- **Sender rank**. On the communicator that includes all IO-server processes

### Message content
The content is interpreted according to what the header indicates. If the header contains an _open_ command, the message content will be the name of the file to open. If the header indicates the message contains _grid data_, the content will have a more complex structure (detailed below).

### End cap
The end cap is simply an integer that repeats the length of the message. It is used to make (somewhat) sure the entire message has been received.

## Types of messages

### Commands
The possible commands are, so far
- **Data**. Grid data, to assemble on the server. More detail below.
- **dummy**. Used for debugging. Usually just an empty message, but could in theory contain any amount of data.
- **Open file**. Open a file for subsequent writing by the model. The content is just the collective file name.
- **Close file**. Close a previously open file. No content needed, since the file ID is included in the message header.
- **Stop**. Indicate that this model process will no longer send anything (end of execution, basically)
- **Acknowledge**. Is this still used? Kind of like the dummy...

### Data
Since the server needs a bit more information to assemble the grid, the content of a _data_ message is more complex. It consists of
- **Record**.
  - Global grid dimensions
  - Subgrid dimension (this process' section of the global grid)
  - Position of this subgrid within the global one
  - Number and size of variables
  - A pointer to the data within this process' heap
  - The size of any additional data.
- **Compression metadata** (optional).
- **Jar metadata** (optional).
- **The data itself** (for relay-server communication only). This data is not directly included in model-relay communications, since the relay can simply read it directly from the node's shared memory. This avoids a bit of copy and MPI transmission.

## Relay process
**TODO**
Does a tiny bit of processing to pass model message all the way to the server

## Server process
**TODO**
