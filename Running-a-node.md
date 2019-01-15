Running a Mikron node is relatively easy.  Exact details depend on the OS, flavor, and usage; here is a collection of relevant documentation:

**Binaries**

* Download the binaries, from the [Releases](https://github.com/mikroncoin/mikron_node/releases), or

* Build it, see the [build instructions](Build-Instructions), or

* a convenient way is to use the official Docker image, see the [Docker instructions](Dockerized-node)

**Try it**

The node can be started up with the --daemon option:

    > mikron_node --daemon

Execution can be verified in the log files, by default under ~/MikronNode/log.

To check that blocks have been downloaded, one can use:

    > mikron_node --debug_block_count

Status can be checked also with RPC (provided RPC is enabled), e.g.:

    > curl -g -d '{ "action": "block_count" }' http://[::1]:7043

**Configure it**

Things like listening port and RPC can be set in the config file, by default located here: ~/MikronNode/config.json.  

It makes sense to configure automatic running: [instructions for setting up as a service on Linux](Running-mikron_node-as-a-service-(Linux)).

Setting up NodeID (may be needed for node reward) is described here: [NodeID Handling](NodeID-Handling-(for-Node-Reward)).

Wallets, seeds can be controlled through command-line options or through RPC.
