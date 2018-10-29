**Mikron** is based on the [**Nano**](https://github.com/mikroncoin/mikron_node/wiki/About-Nano) digital currency, with fast and no-fee transactions, using a novel block-lattice architecture.  Differences between Mikron and Nano are summarized here:

* Light node (Planned)
* Optional Account comments and transaction comments (Planned)

Objectives, philosophy:   
* Different main objectives -- community building, reward system.

Blockchain:
* Compact [balance representation](https://github.com/mikroncoin/mikron_node/wiki/Amount-Balance-Representation)
* [Continuous Genesis, 'Manna'](https://github.com/mikroncoin/mikron_node/wiki/Manna-(Continuous-Generation))
* Address representation starts with '**mik_**'
* Blocks include creation time
* Genesis block type is state block (not legacy open block)
* Genesis address is different (and matching public+private keys)
* Slightly different PoW difficulty threshold

Network protocol and peering:
* Default [port](Port-Numbers) is 7042
* Default nodes ('node.mikron.io')
* Protocol magic identifier is 'MI'
* Block type in messages with blocks is not part of the common header, but message-specific

Software:
* Data directory name ('MikronNode')
* Executable names and versions
