Epoch2 is the first non-compatible (breaking) upgrade of the P2P Mikron network.  Sometimes the term 'hard fork' is used, but this term is rather misleading.

Epoch2 switchover is scheduled to take place on **Aug 12, 2019** 08:00 UTC.

### What
Epoch2 was needed for the introduction of the **[[Account Comment|Account-Comment-(Public-Label)]]** feature.  Additionally, two other smaller breaking changes were introduced: separation of manna account from genesis (for security hardening), and node-level banning of sending to self.

### Why
Mikron nodes with versions pre-dating the Account comment development are not able to accept account comment blocks, for that upgraded nodes are needed.  But what happens in a network with mixed old and new nodes?  If new nodes accept an account comment on a chain, old nodes will reject them.  Any subsequent block will be also rejected, as blocks are linked in a chain.  So with time the network will split into two separate partitions, with unpredictable consequences.  Therefore new nodes are designed not to connect to old nodes, after a transition period.

### How
A transition period is set up, during which all nodes should upgrade.  The Epoch2 is turned on only at the end of the transition period, in a pre-programed, time-based fashion.  During the transition period new nodes report version 4, but interconnect with old version 3 nodes, but after the transition period, they do not interconnect any more.  It is expected that almost all nodes are upgraded during the transition period.

### Do I need to upgrade?
That depends on the type of Mikron software used:
* Web Wallet (<https://wallet.mikron.io>): no action needed, handled by the Mikron team;
* Desktop Wallet (windows): The wallet will upgrade itself, the upgrade has to be accepted.
* Desktop Wallet (Linux): Auto upgrade does not work, has to be upgraded manually.
* Command line node: Has to be upgraded manually.

### What happens if I don't upgrade?
Once the Epoch2 is enabled, your node will split from the rest of the network, distancing further and further.  It will not see some newer block, it will be not possible to send and receive from other (upgraded) nodes.  However, no funds will be lost, with a later upgrade the node will sync with the network.  However, any blocks created during the split state will have undefined fate, so upgrading is strongly recommended.

### Do I have to remove the old version first? (Can I keep my data directory?)
The upgrade is an in-place upgrade, so you **don't** need to remove the old version first, you can install over it.  This way your data directory is preserved, with all the existing blocks in it.  (Note, however, that downgrading is not possible with preserving data, but you should not downgrade!)
