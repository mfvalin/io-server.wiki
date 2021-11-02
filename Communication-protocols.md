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

## Relay process (server-bound data)
Each relay process mostly goes through the CBs from all model processes it manages and passes the content along. There are some additional steps in some cases.
- For all commands, the message header, content and cap is just stored in a larger buffer to pack a bunch of messages together before sending them to the server (we want larger, less-frequent MPI communications).
- For data messages, the message header is put into the larger buffer, then the data is retrieved from the corresponding shared memory heap and copied into the buffer.
  - Gotta also put metadata, before the data (not implemented yet)
- During any of these steps, if the larger buffer becomes full, it is sent to the server and emptied before moving on.

## Server process (server-bound data)
Each server process loops through the CB instances it manages within the DCB and processes any message found in them.
- It processes messages individually, not as an entire batch from a relay
- For _command_ messages, it does the corresponding action (see [Commands](#Commands))
- For _data_ messages, it puts the given data into the corresponding data assembly line, within the file associated with the message. If there is no corresponding assembly line yet, it creates it.
- At every loop iteration, checks whether the files this process is responsible for contain a completed assembly line. If so, write that line to disk. Only writes lines according to their tag order (it shouldn't be possible to complete a line with a higher tag before one with a lower tag in any case...)
