
# Gossip-based BP Auto-Peering
Spring v1.2.0 includes a brand new p2p feature designed to automate peering between consensus nodes to reduce laborious manual configuration and make the network more resilient.

The benefits of gossip-based bp auto-peering are numerous:

- **Zero-touch connectivity**: No more manually maintaining peer lists—nodes automatically discover and link to every active producer in the schedule.
- **Resilience to change**: As new nodes join, upgrades roll out, or producer rankings shuffle, the mesh of connections between consensus nodes will self-heal and keep every finalizer and proposer connected.
- **Rapid DDoS recovery:** If a node’s endpoint becomes unavailable or under attack, you can update its advertised address and peers will pick up the change via gossip instantly.
- **Secure, authenticated peering**: On-chain “peer keys” ensure that connection details remain private, only shared with other trusted consensus nodes.
- **Operational automation**: With a single HTTP call, you retrieve live peer endpoints for firewall updates.

## High Level Overview of System
The new gossip-based auto-peering in Spring v1.2.0 works like this:

- Each block producer calls `regpeerkey` to publish a public peer key tied to their account.
- Relays only accept gossip from nodes with valid block producers
  - authenticated with a valid bp peer key.
  - Up to the top 50 bps by rank
    - Has vote power at least half of the vote power of the BP in rank 21
- Every relay broadcasts a signed gossip_bp_peers_message listing:
  - Its own current address
  - Peer addresses it has learned
- Nodeos automatically maintains P2P connections with each discovered producer in the top 21
- As the producer schedule changes, new nodes spin up, or versions upgrade, gossip updates propagate
- Nodes with firewall protections in place use `/v1/net/connections` to dynamically update their firewall


## Step by Step Setup Guide

Here’s a step-by-step guide for Node Operators to enable Gossip-Based Auto-Peering in Spring v1.2.0:

---

### 1. Generate a New Peer Key Pair

You need an EOS-compatible key pair that you’ll register on-chain and use on your canary relay node.

1. On your operator machine, run:
   ```bash
   cleos create key --to-console
   ```
2. Save the output:
   - **Public Key** (e.g. `EOS6y94JK7Dsg3iJCrnvdbyLPZJvaAhfBSU44eU8jkPd4VHX9CJzp`)
   - **Private Key** (e.g. `5J6Z64Jqexample…`)

Keep the private key secure—this is how your bp relay node will use to authenticate itself to other BPs when participating in gossip.

---

### 2. Register Your Peer Public Key On-Chain

Use the system contract’s `regpeerkey` action to tie your public key to your block‐producer account:

```bash
cleos push action eosio regpeerkey \
  '["<your_bp_account>","<your_public_key>"]' \
  -p <your_bp_account>@active
```

- If you ever need to replace it, just call `regpeerkey` again with a new key.
- To remove your key (e.g. when retiring a node), use:
  ```bash
  cleos push action eosio delpeerkey \
    '["<your_bp_account>"]' \
    -p <your_bp_account>@active
  ```

---

### 3. Configure Your Spring Node

On each relay node you use for inter-BP peering (often co-located with your producer/finalizer), add these to `config.ini`:

```ini
# Identify which producer account this node represents
p2p-producer-peer = <your_bp_account>

# Present your on-chain peer key when connecting out
signature-provider = <your_public_key>=KEY:<your_private_key>

# Ensure that you provide valid endpoint for other BPs to connect to your bp peering node
p2p-server-address = bp1.sample.com:8192

# One or more “bootstrap” endpoints of known BPs to jumpstart peering
# Can be DNS:PORT or IP:PORT
p2p-auto-bp-peer = bp1.example.com:9876
p2p-auto-bp-peer = 192.0.2.5:9876
```

- **p2p-producer-peer** must exactly match your producer account name.
- **signature-provider** pairs your public key with the private key file to authenticate gossip messages.
- **p2p-auto-bp-peer** entries are _only_ used as initial seeds; once gossip starts, your node will discover the rest automatically.
- **p2p-server-address** must be set to a valid and resolvable endpoint. This will be what is gossiped to other BPs and ultimately what they will connect to.

After editing, restart your nodeos for changes to take effect.

> [!NOTE]
> **Bootstrapping Gossip:** You need to manually configure at least one “bootstrap” peer already in the gossip network so your node can join the gossip network—once connected to one, your node will learn all the other peers automatically.

---

### 4. Optional: Automated Firewall Updates

It is possible to dynamically update  firewalls.

**Monitor current P2P connections**
Request `/v1/net/connections` and observe
  - `last_handshake.p2p_address` (the DNS/IP:PORT they’re using)
   - `last_handshake.node_id`
   - `is_bp_gossip_peer` will be `true` if a BP gossip peer connection

**Automate firewall updates**
    Write a script to execute on a frequent cron job which updates your firewall settings to allow connections from bp gossip peers.

---

With those four steps in place, your node will:

1. **Authenticate** in the BP gossip network.
2. **Automatically discover** all active producers as they rotate.
3. **Maintain peering** without any manual edits.
4. **Dynamically adapt** your firewall to only allow trusted BP connections.