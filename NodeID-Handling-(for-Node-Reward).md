**See also:** [Running a node](Running-a-node)

Each Mikron node has a **NodeID** -- this is used for node identity certification, and also in the Node Reward program (for reserves and payouts).  The NodeID is normally a **random** account number, but one has to set it if wishing to participate in the **Node Reward** program.  The NodeID is reported by each node to other nodes, so is is a public information -- have this in mind when setting it.

The NodeID is stored in the local block store, and it is reported by nodes over the P2P protocol (handshake).

Here is the guide for checking, setting the NodeID.

**PRIVACY WARNING:  By setting the NodeID to your account number, you accept that your account number will be publicly visible on the Mikron peer-to-peer network, and attached to your public IP address.**

## Checking the NodeID

**In the log file**

The NodeID is displayed in the beginning of each log file.  Example:

    [2019-01-11 09:42:33.407656]: Node ID: mik_3yuph7my9x5dsemuwydx4wnbj3p4t697oeuurhykhpp4qfubceiir9n47shj

**Through RPC**

If RPC is enabled, the NodeID can be obtained through RPC too:

    > curl -g -d '{"action": "node_id_get"}' http://[::1]:7043

    {"node_id": "mik_3yuph7my9x5dsemuwydx4wnbj3p4t697oeuurhykhpp4qfubceiir9n47shj"}

## Setting the NodeID

NodeID can be set to _an account already configured into the node_.  If no wallet is configured, a new one has to be created.  Then, it can be sued (and later filled up with appropriate reserve), or a seed can be imported with an existing account.  Below are the exact steps.

### Using Command-line option

**List wallets**

    > ./mikron_node --wallet_list

**Create wallet and/or account** (if needed)

    > ./mikron_node --wallet_create                           # outputs new wallet_id
    Wallet ID: D810170134C2A025AB7376851F952012B64E509BE67BB2014F7F22201246734E
    
    > ./mikron_node --account_create --wallet <wallet_id>     # outputs new account_id
    Account: mik_1587o7bqh1emp34j9h1jrefma7dea47kt7zgihqoguwq5k3fpnesd4myrife
    
    ./mikron_node --wallet_list
    Wallet ID: D810170134C2A025AB7376851F952012B64E509BE67BB2014F7F22201246734E
    mik_1587o7bqh1emp34j9h1jrefma7dea47kt7zgihqoguwq5k3fpnesd4myrife

**Import wallet (by seed) into existing wallet** (if needed)

    > ./mikron_node --wallet_change_seed --wallet <wallet_id> --key <seed>

**Setting the NodeID** to the first account within a wallet

    > ./mikron_node --set_node_id --wallet <wallet_id>
    Node ID set: mik_1587o7bqh1emp34j9h1jrefma7dea47kt7zgihqoguwq5k3fpnesd4myrife

A --password option may be required as well, in case the wallet is password-protected.

**Starting the node**

    > ./mikron_node --daemon

**Resetting the NodeID** -- will be set to a new random value

    > ./mikron_node --delete_node_id
    Deleted Node ID

### Using RPC

RPC has to be enabled, together with RPC control.

**Create wallet and/or account** (if needed)

    > curl -g -d '{"action": "wallet_create"}' http://[::1]:7043

    {"wallet": "E5B32ABCACB93EC9F080F8936CD6F368861D6E0310CAD50DB7D5BAEE17E0B009"}

    > curl -g -d '{"action": "account_create", "wallet": "E5B32ABCACB93EC9F080F8936CD6F368861D6E0310CAD50DB7D5BAEE17E0B009"}' http://[::1]:7043

    {"account": "mik_1ngycuigfcbdwoe98yhy51k5jtswbqnsjy7uu41gwhhxyygddcfcohxi9dij"}
    
    > curl -g -d '{"action": "account_list", "wallet": "E5B32ABCACB93EC9F080F8936CD6F368861D6E0310CAD50DB7D5BAEE17E0B009"}' http://[::1]:7043

    {
        "accounts": [
            "mik_1ngycuigfcbdwoe98yhy51k5jtswbqnsjy7uu41gwhhxyygddcfcohxi9dij"
        ]
    }

**Import wallet (by seed) into existing wallet** (if needed)

    > curl -g -d '{"action": "wallet_change_seed", "wallet": "1FE9C726BB76AD5E5101BC13F8720EF39944D054DD1392DB55791E45E55EE313", "seed": "96B4ECDB7BF49F58E45862049AE06AFBB0AEBB51C53C859708001BE8A1D4E40F"} ' http://[::1]:7043

    {"success": ""}

**Setting the NodeID** to the first account within a wallet

    > curl -g -d '{"action": "node_id_set", "wallet": "E5B32ABCACB93EC9F080F8936CD6F368861D6E0310CAD50DB7D5BAEE17E0B009", "index": 0}' http://[::1]:7043

    {"node_id": "mik_1ngycuigfcbdwoe98yhy51k5jtswbqnsjy7uu41gwhhxyygddcfcohxi9dij"}

**Resetting the NodeID** -- will be set to a new random value

    > curl -g -d '{"action": "node_id_reset"}' http://[::1]:7043

    {"node_id": "mik_3s3ck6d3hkjyps6rc5n5kyrnwyc1xq17668bygbukad3rdu14uori3bkxs4p"}
