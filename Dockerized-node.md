[![Docker Pulls](https://img.shields.io/docker/pulls/mikroncoin/mikron.svg)](https://hub.docker.com/r/mikroncoin/mikron/)

A fast and convenient way to set up a Mikron node is via a docker container from DockerHub.  You'll need a semi-recent version of Docker, Client Version ~ 1.5.0.

### Installation instructions

https://docs.docker.com/engine/installation

### Pulling Docker image

```bash
sudo docker pull mikroncoin/mikron
```

### Running

```bash
sudo docker run -d -p 7042:7042/udp -p 7042:7042 -p [::1]:7043:7043 -v ~:/root --restart=unless-stopped mikroncoin/mikron
```

This command:

* Starts the docker container as a daemon `-d`
* Maps the network activity port `-p 7042:7042/udp`
* Maps the bootstrapping TCP port `-p 7042:7042`
* Maps the RPC control port to the local adapter only `-p [::1]:7043:7043`
* Maps the host's home directory to the guest /root directory `~:/root`
* Restarts the container if it crashes `--restart=unless-stopped`
* Specifies the container to execute `mikroncoin/mikron`

This will put the data in a permanent location in your hosts's home directory, outside the docker container.

### Troubleshooting

If you get `Error starting userland proxy: port is not a proto:IP:port: 'tcp:[:'.` or want to expose IPv4 port, use `-p 127.0.0.1:7043:7043`.

If you get `create ~: volume name is too short, names should be at least two alphanumeric characters.` replace the `~` with the full pathname such as `/Users/someuser`.

### Setting up a wallet and adding accounts

You'll need the container ID for the following commands. You can get it with `sudo docker ps` e.g. `d9416b274092`. Replace `<CONTAINERID>` with that ID.

Check number of blocks within node:

```bash
sudo docker exec <CONTAINERID> /usr/bin/mikron_node --debug_block_count
```

First create a new wallet:

```bash
sudo docker exec <CONTAINERID> /usr/bin/mikron_node --wallet_create
```

You should get a wallet ID which you need in the next step.

```bash
sudo docker exec <CONTAINERID> /usr/bin/mikron_node --account_create --wallet=<WALLETID>
```

You get a new Mikron address back (mik_...).

To import a seed execute:

```bash
sudo docker exec <CONTAINERID> /usr/bin/mikron_node --wallet_change_seed --wallet <WALLETID> --key <SEED>
```

### RPC interface

You can use the RPC interface on the local host via `curl`.

For example the version of the node:

```bash
curl -d '{ "action" : "version" }' [::1]:7043
```

Or the blockcount:

```bash
curl -d '{ "action" : "block_count" }' [::1]:7043
```

### Updating

To update your container you need to rebuild it.

**Make sure that you have your seed backup up!**

First stop your old container:

```bash
sudo docker stop <CONTAINERID>
```

Then remove it:

```bash
sudo docker rm <CONTAINERID>
```

Then pull the new image and run the image just like you did at first start.

### Usability

You can find reference material for using docker here: https://docs.docker.com/engine/reference/commandline/

You can create a custom name for your container at the `docker run`command by adding e.g. `--name mikronnode`.

Once set up, using bashrc to create an alias can save you time.

For example (when `mikronnode` is the name your docker container):

`sudo docker exec mikronnode /usr/bin/mikron_node --diagnostics`

Can be shortened to:

`mikronnode --diagnostics`

By editing ~/.bashrc to add the alias:

`alias mikronnode='sudo docker exec mikronnode /usr/bin/mikron_node'`

## See also:
* [Running a node](Running-a-node)
* [NodeID handling](NodeID-Handling-(for-Node-Reward))
* [Running as a service](Running-mikron_node-as-a-service-(Linux))
* https://hub.docker.com/u/mikroncoin
