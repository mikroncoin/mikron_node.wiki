* Continuous genesis (In Progress)
* Light node (Planned)
* Smaller balance representation (Planned)

Blockchain:
* Blocks include creation time
* Genesis block type is state block (not legacy open block)
* Genesis address is different (and matching public+private keys)
* Slightly different PoW difficulty threshold

Network protocol and peering:
* Default [port](Port-Numbers) is 7042
* Default node ('node.mikron.io')
* Protocol magic identifier is 'MI'
* Block type in messages with blocks is not part of the common header, but message-specific

Wallet:
* Address representation starts with 'mik_'

Software:
* Data directory name ('MikronNode')
* Executable names and versions
