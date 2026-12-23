# znode

znode is the node of the ZeroFi protocol, which brings assets from other blockchains to EVM chains as wrapped tokens. The first is Monero, issued as Wrapped Monero (zXMR) on Ethereum and on Hyperliquid (HyperEVM).
Every node runs this one binary beside its own Monero daemon and bonds 1,000,000 ZeroFi (ZFI) at the protocol's staking contract on Ethereum.

## Requirements

- A server running Ubuntu 22.04 or 24.04, or Debian 12, on x86-64, with root access (the commands below use `sudo`) and `curl`.
- A public IPv4 address on the server itself: the join refuses a server whose default route leaves from a private address, as behind NAT.
- TCP port 9000 open to the internet (the node listens there for its peers), the clock kept in sync (the join does not set this up), and disk room under /data for the pruned Monero chain.
- RPC endpoints. Each node needs its own endpoint for Ethereum and for Hyperliquid (HyperEVM), from any provider you like. Look for a plan with:
  - room for up to 3 million requests a month for both chains together (50,000 a day for each chain). That includes a wide safety margin;
  - 25 requests a second;
  - standard read calls over HTTPS. No archive data, websockets or tracing needed.
- A new Ethereum key made for this node. It is stored on the server. Its address needs 1,000,000 ZFI for the bond and some ETH for the transactions at the join and when the node leaves.

## Node specs

Per host, one node plus one monerod:

| Part | Spec |
|---|---|
| CPU | 4 vCPU |
| RAM | 8 GB |
| Disk | 250 GB SSD or NVMe |
| Network | public IPv4, 1 Gbit port, 2 TB a month or unmetered |
| OS | Ubuntu 24.04, x86_64, systemd |

## Download and check

```
curl -fLO https://github.com/Zerofi-io/znode/releases/download/mainnet-2/znode
curl -fLO https://github.com/Zerofi-io/znode/releases/download/mainnet-2/SHA256SUMS
curl -fLO https://github.com/Zerofi-io/znode/releases/download/mainnet-2/znode.sig
sha256sum -c --ignore-missing SHA256SUMS
chmod +x znode
```

The check must print `znode: OK`; do not run a binary that fails it.

Check the signature:

```
echo 'zerofi-release sk-ssh-ed25519@openssh.com AAAAGnNrLXNzaC1lZDI1NTE5QG9wZW5zc2guY29tAAAAIBVXzhFa9rz+H6TpmtT02oyvXQURmKuc5adRZ3VCytVFAAAABHNzaDo=' > znode.signers
echo 'zerofi-release sk-ssh-ed25519@openssh.com AAAAGnNrLXNzaC1lZDI1NTE5QG9wZW5zc2guY29tAAAAIFEsEFNjevU8mZt8fI7WPeUusUa1CtouTvi4yVlciWtAAAAABHNzaDo=' >> znode.signers
ssh-keygen -Y verify -f znode.signers -I zerofi-release -n znode@0x7e92649548ecaeac6f69f0da2a4e803ab2748c8bc3a97c73f31304d9ccc6e0fe -s znode.sig < znode
```

It must print a line that begins `Good`; do not run a binary that fails it.

## Join

```
sudo ./znode join
```

It asks three things:

- `Ethereum RPC URL:` your Ethereum endpoint.
- `HyperEVM RPC URL:` your Hyperliquid (HyperEVM) endpoint.
- `Node key (the funded address's private key, 64 hex digits):` the key, with or without 0x; it is not shown while you type.

It prints the node's address and the server's public address, then installs and starts everything:

1. It checks the binary's sha256 and the node's config and genesis before it changes anything.
2. It creates the system users `znode` and `monero`.
3. It installs the node binary at /usr/local/bin/znode.
4. It downloads monerod v0.18.5.5 from getmonero.org, checks its sha256 and runs it under systemd (`monerod`): pruned, its RPC on 127.0.0.1:18081 only. The daemon syncs the Monero main chain from scratch, which takes days.
5. It writes /etc/znode/config.json and /etc/znode/genesis.json.
6. It stores the node key, encrypted under a fresh secret: /var/lib/znode/secret and /var/lib/znode/data/keys.redb.
7. It stakes once: approve and stake at the staking contract, skipped when the node is bonded already.
8. It installs and starts the `znode` systemd unit, which starts the node at boot and restarts it whenever it exits.

It ends with `joined`. If it stops on an error, fix what its last lines name and run it again: every step whose state already holds is skipped.

## Health

```
curl -s http://127.0.0.1:9001/v1/health
```

- `head`: the height of the last block the node committed. It rises while the node catches up with the other nodes; `head_age_blocks`, that block's age in blocks, stays near 0 once it has.
- `peers`: how many peers the node is connected to.
- `monerod`: the Monero daemon's top block as the node last read it, its `height` and `age_secs` (the age of that block). While the daemon syncs, `age_secs` is large and falls as it catches up. It is `null` until the node first scans a wallet, which it does only once it is a member of a cluster (listed under `clusters`).

The logs: `journalctl -u znode -f`; the daemon writes /data/monero/log/monerod.log.

## Upgrade

Download the new release and check it as above, then run `sudo znode upgrade ./znode ./znode.sig`. It asks the same three things, installs the new binary and restarts the node. The key and the stake stay as they are.

## Stop

```
sudo systemctl stop znode
sudo systemctl start znode
```

A node stopped this way stays stopped until it is started again or the server boots.

## Exit and release

An exit can be requested only inside the node's exit window. The window opens `lockBlocks()` Ethereum blocks after the stake and stays open for `windowBlocks()` blocks. Then the same repeats. `exitWindow(<node-address>)` at the staking contract gives the block it opens and the block it closes. Before it opens, the request is refused (`Locked`) and sends nothing.

To leave, request the exit, wait, then release the bond. Both commands send a transaction from the node key and need the node stopped, since the running node holds its key store open. Stop it and keep it from starting at boot, show the staking contract's address, and request the exit with it:

```
sudo systemctl disable --now znode
sudo grep staking_contract /etc/znode/genesis.json
sudo -u znode znode exit /etc/znode/config.json <staking-address>
```

It prints `exit requested at block N` (`exiting already` when it was requested before). The node leaves the bonded list at once; its bond stays held, and slashable, until the release:

```
sudo -u znode znode release /etc/znode/config.json <staking-address>
```

The staking contract returns the bond only once:

- the exit request is at least `drainBlocks()` Ethereum blocks old, and
- the node is not in the custody registry's current roster, and `lagBlocks()` blocks have passed since a roster without it reached the registry.

Until then the release is refused (`TooEarly`, `InTip` or `Locked`): run it again later. It prints `released at block N`, or `no bond held` when no bond is left.

## Back up

Once the join is done, copy /var/lib/znode/secret and /var/lib/znode/data/keys.redb off the server: the protocol cannot give them back. To restore a node, put both back at their paths and run the join again with the same key.

## License

znode is under the MIT license (LICENSE); THIRD-PARTY-LICENSES.md lists the licenses of the packages it is built from.
