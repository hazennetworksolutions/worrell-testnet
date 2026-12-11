<div align="center">

# ⛓️ Worrell Testnet Full Node & Validator Setup Guide

**A complete guide to running a Worrell testnet full node and registering as a validator**
*Prebuilt binary or build from source, Cosmovisor, genesis, peers, the v0.2.1 upgrade, systemd service, and validator creation — step by step.*

[![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420?style=flat-square&logo=ubuntu&logoColor=white)](https://ubuntu.com)
[![Worrell](https://img.shields.io/badge/Worrell-Testnet-6C4DF6?style=flat-square)](https://worrellchain.com)
[![Version](https://img.shields.io/badge/Node%20Version-v0.2.1-brightgreen?style=flat-square)](https://github.com/worrellchain/worrell/releases/tag/v0.2.1)
[![Chain ID](https://img.shields.io/badge/Chain%20ID-worrell--testnet--2-blue?style=flat-square)](https://github.com/worrellchain/networks/tree/main/worrell-testnet-2)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-yellow?style=flat-square)](LICENSE)

[hazennetworksolutions.com](https://hazennetworksolutions.com)

</div>

---

> **Note:** `worrell-testnet-1` closed on 24 November 2026. This guide is for `worrell-testnet-2`.

> **Author:** HazenNetworkSolutions
> **Network:** Worrell Testnet (Chain ID: worrell-testnet-2)
> **Version:** v0.2.1
> **Last Updated:** December 2026

---

## Table of Contents

- [Hardware Requirements](#hardware-requirements)
- [Network Endpoints](#network-endpoints)
- [Binary Versions](#binary-versions)
- [Step 1 — System Verification](#step-1--system-verification)
- [Step 2 — System Update and Dependencies](#step-2--system-update-and-dependencies)
- [Step 3 — Install worrelld (choose ONE option)](#step-3--install-worrelld-choose-one-option)
- [Step 4 — Set Up Cosmovisor](#step-4--set-up-cosmovisor)
- [Step 5 — Initialize the Node](#step-5--initialize-the-node)
- [Step 6 — Download and Verify Genesis](#step-6--download-and-verify-genesis)
- [Step 7 — Configure Peers (config.toml)](#step-7--configure-peers-configtoml)
- [Step 8 — Set the Minimum Gas Price (app.toml)](#step-8--set-the-minimum-gas-price-apptoml)
- [Step 9 — Configure Custom Ports (Optional)](#step-9--configure-custom-ports-optional)
- [Step 10 — Enable Prometheus (Optional)](#step-10--enable-prometheus-optional)
- [Step 11 — Create Systemd Service](#step-11--create-systemd-service)
- [Step 12 — Start the Node](#step-12--start-the-node)
- [Step 13 — Verify Sync](#step-13--verify-sync)
- [Step 14 — Create a Wallet and Fund It](#step-14--create-a-wallet-and-fund-it)
- [Step 15 — Register as a Validator](#step-15--register-as-a-validator)
- [Monitoring & Avoiding Jailing](#monitoring--avoiding-jailing)
- [Useful Commands](#useful-commands)
- [Firewall](#firewall)

---

## Hardware Requirements

| Component        | Minimum (Testnet) |
| ---------------- | ------------------ |
| Operating System | Ubuntu 24.04 LTS   |
| CPU              | 2 vCPU             |
| RAM              | 8 GB               |
| Disk             | 100 GB SSD         |
| Network          | Stable connection, public IP for P2P |

> Mainnet, when it launches, will require more headroom (4+ vCPU, 16+ GB RAM, 500 GB+ NVMe SSD) since a validator must sign blocks continuously and keep history. This guide targets the **testnet**.

---

## Network Endpoints

| Type            | Endpoint                                                                 |
| ---------------- | ------------------------------------------------------------------------ |
| Chain ID          | `worrell-testnet-2`                                                     |
| RPC               | https://worrell-testnet-2-rpc.hazennetworksolutions.com (Hazen Network Solutions) |
| REST API          | https://worrell-testnet-2-api.hazennetworksolutions.com (Hazen Network Solutions) |
| Explorer          | https://explorer.hazennetworksolutions.com/worrell-testnet-2/ (Hazen Network Solutions) |
| Community RPC     | https://worrell-rpc-t2.crptcpchk.com (crptcpchk) · https://worrell-testnet2-rpc.bonynode.online (BonyNode) |
| Community API     | https://worrell-api-t2.crptcpchk.com (crptcpchk) · https://worrell-testnet2-api.bonynode.online (BonyNode) |
| Community explorers | https://xplr.crptcpchk.com/worrell-t2 (crptcpchk) · https://explorer.bonynode.online/worrell-testnet-2 (BonyNode) |
| Genesis           | https://raw.githubusercontent.com/worrellchain/networks/main/worrell-testnet-2/genesis.json |
| Genesis sha256    | `ed4555669ba42158ee97a59d9f4b527f8491833848a3e2440d38d127f89a018a`      |
| Persistent peers  | https://raw.githubusercontent.com/worrellchain/networks/main/worrell-testnet-2/peers.txt |
| Faucet            | Closed at the moment           |
| Node source       | https://github.com/worrellchain/worrell                                |
| Network guide     | https://github.com/worrellchain/networks/tree/main/worrell-testnet-2   |
| Website           | https://worrellchain.com                                               |
| Validator alerts  | https://t.me/worrellvalidators                                         |

---

## Binary Versions

`worrell-testnet-2` started with `v0.2.0` and was upgraded to `v0.2.1` at height `534400` (governance proposal #4). A node that syncs from genesis must run `v0.2.0` up to that height and `v0.2.1` after it. With Cosmovisor (Step 4) both binaries are placed in advance and the switch happens by itself.

| Upgrade name | Binary | Heights | Release |
|---|---|---|---|
| genesis | `v0.2.0` | `1` – `534399` | [v0.2.0](https://github.com/worrellchain/worrell/releases/tag/v0.2.0) |
| `v0.2.1` | `v0.2.1` | `534400` → | [v0.2.1](https://github.com/worrellchain/worrell/releases/tag/v0.2.1) |

`v0.2.1` is a security patch (CometBFT v0.38.21 → v0.38.27, Cosmos SDK v0.53.6 → v0.53.9) with no state migrations. Details: [UPGRADES.md](https://github.com/worrellchain/worrell/blob/main/docs/UPGRADES.md#upgrade-v021).

---

## Step 1 — System Verification

After SSH-ing into your server, verify the system meets requirements:

```bash
lsb_release -a
uname -r
lscpu | grep -E "Model name|CPU\(s\)|Thread|Socket|Core"
free -h
df -h
```

---

## Step 2 — System Update and Dependencies

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl build-essential jq wget tmux htop unzip
```

---

## Step 3 — Install worrelld (choose ONE option)

There are **two ways** to get the `worrelld` binaries — pick **one**, not both:

- **Option A (recommended):** download the prebuilt tarballs. Faster, no build tools needed.
- **Option B:** build from source. Slower, but lets you audit the code you're running.

Whichever you pick, the result is the same: `v0.2.0` at `$HOME/worrell-v0.2.0/worrelld` and `v0.2.1` at `$HOME/worrell-v0.2.1/worrelld`, which is what Cosmovisor (Step 4) expects.

### Option A — Prebuilt Binary (recommended)

From `v0.2.0` on, every `worrelld` binary is statically linked and self-contained — no system libraries and no Go toolchain required. Pick the tarballs matching your platform from the releases pages ([v0.2.0](https://github.com/worrellchain/worrell/releases/tag/v0.2.0), [v0.2.1](https://github.com/worrellchain/worrell/releases/tag/v0.2.1)):

| Platform (`uname -s` / `uname -m`) | Tarball |
|---|---|
| `Linux` / `x86_64` | `vX.Y.Z_linux_amd64.tar.gz` |
| `Linux` / `aarch64` | `vX.Y.Z_linux_arm64.tar.gz` |
| `Darwin` / `arm64` (Apple Silicon) | `vX.Y.Z_darwin_arm64.tar.gz` |
| `Darwin` / `x86_64` (Intel Mac) | `vX.Y.Z_darwin_amd64.tar.gz` |

Download both versions and verify them against the `release_checksum` file published with each release (example for `linux_amd64`):

```bash
cd $HOME
for V in v0.2.0 v0.2.1; do
  mkdir -p $HOME/worrell-$V && cd $HOME/worrell-$V
  curl -LO https://github.com/worrellchain/worrell/releases/download/$V/${V}_linux_amd64.tar.gz
  curl -LO https://github.com/worrellchain/worrell/releases/download/$V/release_checksum
  sha256sum -c release_checksum --ignore-missing     # must print: ${V}_linux_amd64.tar.gz: OK
  tar -xzf ${V}_linux_amd64.tar.gz
  cd $HOME
done
```

Expected sha256 (`linux_amd64`):

| Tarball | sha256 |
|---|---|
| `v0.2.0_linux_amd64.tar.gz` | `1ccccd39d57467236a2f64ee4809fee4de3cc3f1bc02c47e3e22aa9c6b414c76` |
| `v0.2.1_linux_amd64.tar.gz` | `3c6102d7c6da9fe7fe6606e66035c55458d5318619bd3994c84b2b208706ce68` |

Verify:

```bash
$HOME/worrell-v0.2.0/worrelld version
# v0.2.0
$HOME/worrell-v0.2.1/worrelld version --long | grep -E '^(version|commit|cosmos_sdk_version):|cometbft/cometbft@'
# version: v0.2.1
# commit: e2af4dc8e1c66d21cc5525af34cd8f22b6f63eb6
# cosmos_sdk_version: v0.53.9
# github.com/cometbft/cometbft@v0.38.27
```

> ✅ Done? **Skip Option B below** and go straight to [Step 4 — Set Up Cosmovisor](#step-4--set-up-cosmovisor).

### Option B — Build from Source

> Only do this if you did **not** already install the binaries via Option A above.

Dependencies: **Go 1.26.10** (the toolchain the official binaries are built with; `go.mod` accepts 1.25.10 or newer), `git`, `make`, `build-essential`.

```bash
sudo apt update && sudo apt install -y git curl build-essential
```

Install Go 1.26.10:

```bash
curl -LO https://go.dev/dl/go1.26.10.linux-amd64.tar.gz
sudo rm -rf /usr/local/go && sudo tar -C /usr/local -xzf go1.26.10.linux-amd64.tar.gz

[ ! -f ~/.bash_profile ] && touch ~/.bash_profile
echo 'export PATH=$PATH:/usr/local/go/bin:$HOME/go/bin' >> ~/.bash_profile
echo 'export GOPATH=$HOME/go' >> ~/.bash_profile
source ~/.bash_profile

[ ! -d ~/go/bin ] && mkdir -p ~/go/bin
go version
```

Clone and build both release tags:

```bash
git clone https://github.com/worrellchain/worrell.git $HOME/worrell
cd $HOME/worrell

git checkout v0.2.0
make install
mkdir -p $HOME/worrell-v0.2.0 && cp $HOME/go/bin/worrelld $HOME/worrell-v0.2.0/

git checkout v0.2.1
make install
mkdir -p $HOME/worrell-v0.2.1 && cp $HOME/go/bin/worrelld $HOME/worrell-v0.2.1/
```

`make install` compiles `worrelld` and places it in `$HOME/go/bin`.

```bash
$HOME/worrell-v0.2.0/worrelld version     # v0.2.0
$HOME/worrell-v0.2.1/worrelld version --long | grep -E '^(version|commit|cosmos_sdk_version):'
```

---

## Step 4 — Set Up Cosmovisor

> Continue here regardless of which option you chose in Step 3.

Cosmovisor manages the `worrelld` binary as a subprocess and swaps it at upgrade heights. Here it also carries a node that syncs from genesis across the `v0.2.1` upgrade at height `534400`.

Cosmovisor is installed with `go install`. If you chose Option A, install Go first with the commands in [Option B](#option-b--build-from-source) (only the Go part).

```bash
go install cosmossdk.io/tools/cosmovisor/cmd/cosmovisor@v1.6.0
```

Place the genesis binary (`v0.2.0`) and the upgrade binary (`v0.2.1`):

```bash
mkdir -p $HOME/.worrell/cosmovisor/genesis/bin
cp $HOME/worrell-v0.2.0/worrelld $HOME/.worrell/cosmovisor/genesis/bin/

mkdir -p $HOME/.worrell/cosmovisor/upgrades/v0.2.1/bin
cp $HOME/worrell-v0.2.1/worrelld $HOME/.worrell/cosmovisor/upgrades/v0.2.1/bin/
```

Create the symlinks so Cosmovisor and your shell point to the current version:

```bash
ln -sfn $HOME/.worrell/cosmovisor/genesis $HOME/.worrell/cosmovisor/current
sudo ln -sfn $HOME/.worrell/cosmovisor/current/bin/worrelld /usr/local/bin/worrelld
```

Verify:

```bash
cosmovisor version
worrelld version                                       # v0.2.0 until the node passes height 534400
ls $HOME/.worrell/cosmovisor/upgrades/v0.2.1/bin/      # worrelld
```

> ⚠️ Do **not** start the node from genesis with `v0.2.1`. A node that runs `v0.2.1` below height `534400` stops with `BINARY UPDATED BEFORE TRIGGER! UPGRADE "v0.2.1" - in binary but not executed on chain`.

> Future governance upgrades: place the new binary at `$HOME/.worrell/cosmovisor/upgrades/<UPGRADE-NAME>/bin/worrelld` before the upgrade height, and Cosmovisor will swap to it when that height is reached. Announcements are posted on [t.me/worrellvalidators](https://t.me/worrellvalidators) and in [UPGRADES.md](https://github.com/worrellchain/worrell/blob/main/docs/UPGRADES.md).

---

## Step 5 — Initialize the Node

Pick a moniker (your node's public display name) and initialize the data directory:

```bash
MONIKER="YOUR_MONIKER"

worrelld init "$MONIKER" --chain-id worrell-testnet-2 --default-denom uworrell

echo "export MONIKER=$MONIKER" >> $HOME/.bash_profile
echo "export WORRELL_CHAIN_ID=\"worrell-testnet-2\"" >> $HOME/.bash_profile
echo "export WORRELL_HOME=\"$HOME/.worrell\"" >> $HOME/.bash_profile
source $HOME/.bash_profile
```

> ℹ️ Replace `YOUR_MONIKER` with your own node display name.

This populates `~/.worrell` with:

- `config/genesis.json` — genesis (replaced in the next step)
- `config/config.toml` — CometBFT configuration (peers, P2P, RPC)
- `config/app.toml` — application configuration (gas, API, gRPC)
- `config/priv_validator_key.json` — validator signing key (**protect it!**)
- `config/node_key.json` — node network identity
- `cosmovisor/` — Cosmovisor's own directory structure (from Step 4)

Set the client defaults so you don't have to pass `--chain-id` on every command:

```bash
worrelld config set client chain-id worrell-testnet-2
```

---

## Step 6 — Download and Verify Genesis

Pull the published genesis from the official [`worrellchain/networks`](https://github.com/worrellchain/networks/tree/main/worrell-testnet-2) repo and verify the checksum before continuing:

```bash
curl -s https://raw.githubusercontent.com/worrellchain/networks/main/worrell-testnet-2/genesis.json \
  -o ~/.worrell/config/genesis.json

sha256sum ~/.worrell/config/genesis.json
# expected: ed4555669ba42158ee97a59d9f4b527f8491833848a3e2440d38d127f89a018a
```

```bash
jq -r '.chain_id, .genesis_time' ~/.worrell/config/genesis.json
# worrell-testnet-2
# 2026-11-10T08:00:00Z

worrelld genesis validate-genesis
```

> ⚠️ If the checksum does not match, **do not continue**. Re-download the genesis file from the [official repo](https://github.com/worrellchain/networks/blob/main/worrell-testnet-2/genesis.json) and do not edit it.

---

## Step 7 — Configure Peers (config.toml)

The persistent peers are published in [`worrell-testnet-2/peers.txt`](https://github.com/worrellchain/networks/blob/main/worrell-testnet-2/peers.txt), one peer per line: the founder's node (`4ae3601a733c88a1b8f377774ff197dbd3e377c6@144.91.82.147:26656`) and the operator peers from the gentx memos. Set all of them at once:

```bash
PEERS=$(curl -s https://raw.githubusercontent.com/worrellchain/networks/main/worrell-testnet-2/peers.txt | paste -sd, -)
sed -i.bak "s|^persistent_peers *=.*|persistent_peers = \"$PEERS\"|" "$WORRELL_HOME/config/config.toml"
```

> ⚠️ Do not copy peers from the gentx memos in the genesis: some of them carry private, placeholder or malformed addresses, and a malformed entry in `persistent_peers` stops the node at start (`could not add peers from persistent_peers field: invalid address`). Use `peers.txt`.

Optional — advertise your public IP for inbound P2P:

```bash
# Replace <PUBLIC_IP> with your actual server IP
sed -i.bak -e "s|^external_address *=.*|external_address = \"<PUBLIC_IP>:26656\"|" "$WORRELL_HOME/config/config.toml"
```

Verify:

```bash
grep -E '^(persistent_peers|external_address) ' "$WORRELL_HOME/config/config.toml"
```

---

## Step 8 — Set the Minimum Gas Price (app.toml)

This is **mandatory** for the node to accept and process transactions:

```bash
sed -i.bak 's|^minimum-gas-prices *=.*|minimum-gas-prices = "0.025uworrell"|' "$WORRELL_HOME/config/app.toml"
```

Recommended additional settings:

```bash
# Pruning (use "nothing" for archive nodes)
sed -i -e 's/^pruning *=.*/pruning = "default"/' "$WORRELL_HOME/config/app.toml"
```

By default the REST API (`1317`) and gRPC (`9090`) listen only on `localhost` — leave them that way unless you intend to serve public endpoints behind a reverse proxy.

---

## Step 9 — Configure Custom Ports (Optional)

Useful if you plan to run more than one node on the same server. Enter a 2-digit prefix (e.g. `46`) and rewrite the relevant ports in both files:

```bash
read -p "Enter your PORT prefix (2-digit, e.g. 46): " WORRELL_PORT
echo "export WORRELL_PORT=$WORRELL_PORT" >> $HOME/.bash_profile
source $HOME/.bash_profile
```

Apply to `app.toml`:

```bash
sed -i.bak -e "s%:1317%:${WORRELL_PORT}317%g" \
           -e "s%:9090%:${WORRELL_PORT}090%g" \
           -e "s%:9091%:${WORRELL_PORT}091%g" \
           "$WORRELL_HOME/config/app.toml"
```

Apply to `config.toml`:

> ⚠️ **Do NOT use a blanket `s/:26656/:XX656/g` replace on `config.toml`.** Your `persistent_peers` line (Step 7) also contains the literal string `:26656` — but those are the **remote** peers' ports (for example `144.91.82.147:26656`) and must stay untouched. A generic global replace corrupts them into `144.91.82.147:${WORRELL_PORT}656`, which doesn't exist, and your node will loop forever with `dial tcp ...: i/o timeout`. The patterns below are anchored to the exact local `laddr`/`proxy_app`/`pprof_laddr` lines so they can never touch `persistent_peers`, `seeds`, or `external_address`'s IP.

```bash
sed -i.bak \
  -e "s|^proxy_app = \"tcp://127.0.0.1:26658\"|proxy_app = \"tcp://127.0.0.1:${WORRELL_PORT}658\"|" \
  -e "s|^laddr = \"tcp://127.0.0.1:26657\"|laddr = \"tcp://127.0.0.1:${WORRELL_PORT}657\"|" \
  -e "s|^laddr = \"tcp://0.0.0.0:26656\"|laddr = \"tcp://0.0.0.0:${WORRELL_PORT}656\"|" \
  -e "s|^pprof_laddr = \"localhost:6060\"|pprof_laddr = \"localhost:${WORRELL_PORT}060\"|" \
  -e "s|^prometheus_listen_addr = \":26660\"|prometheus_listen_addr = \":${WORRELL_PORT}660\"|" \
  "$WORRELL_HOME/config/config.toml"

# If you set a real external_address in Step 7, update its port too (keeps your public IP intact):
sed -i.bak -E "s|^(external_address = \"[^:\"]+):26656\"|\1:${WORRELL_PORT}656\"|" "$WORRELL_HOME/config/config.toml"
```

Verify — and specifically confirm `persistent_peers` was **not** touched:

```bash
grep -E '^persistent_peers' "$WORRELL_HOME/config/config.toml" | tr ',' '\n' | head -3
# must still show ...@144.91.82.147:26656 — the REMOTE ports never change
```

```bash
grep -E ":(${WORRELL_PORT})" "$WORRELL_HOME/config/config.toml" | head -5
grep -E ":(${WORRELL_PORT})" "$WORRELL_HOME/config/app.toml" | head -5
```

Point the client at the new RPC port:

```bash
worrelld config set client node tcp://localhost:${WORRELL_PORT}657
```

> If you skip this step, the defaults (`26656`/`26657`/`1317`/`9090`) are used throughout the rest of this guide.

---

## Step 10 — Enable Prometheus (Optional)

```bash
sed -i -e "s/prometheus = false/prometheus = true/" "$WORRELL_HOME/config/config.toml"
```

Metrics become available at `http://127.0.0.1:26660/metrics` (or `${WORRELL_PORT}660` if you applied Step 9).

---

## Step 11 — Create Systemd Service

Run the node under `systemd` **through Cosmovisor** so upgrades are picked up automatically and the process restarts on failure — a node that restarts quickly after a crash is much less likely to be jailed for downtime.

```bash
sudo bash -c "cat > /etc/systemd/system/worrelld.service" << EOF
[Unit]
Description=worrelld node service
After=network-online.target
Wants=network-online.target

[Service]
User=$USER
ExecStart=$(which cosmovisor) run start
Restart=on-failure
RestartSec=3
LimitNOFILE=65535
Environment="DAEMON_HOME=$HOME/.worrell"
Environment="DAEMON_NAME=worrelld"
Environment="UNSAFE_SKIP_BACKUP=true"
Environment="DAEMON_ALLOW_DOWNLOAD_BINARIES=false"
Environment="PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin:$HOME/.worrell/cosmovisor/current/bin"

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable worrelld
```

> `DAEMON_ALLOW_DOWNLOAD_BINARIES=false`: Cosmovisor only runs binaries you placed and verified yourself (Step 4). `UNSAFE_SKIP_BACKUP=true` skips the data backup Cosmovisor takes at an upgrade height; remove it if you want that backup and have the disk space for it.

---

## Step 12 — Start the Node

```bash
sudo systemctl start worrelld
sudo journalctl -u worrelld -f --no-pager -o cat
```

Verify the service is running:

```bash
sudo systemctl status worrelld --no-pager
```

Expected output:
```
● worrelld.service - worrelld node service
     Active: active (running) since ...
```

---

## Step 13 — Verify Sync

```bash
worrelld status 2>&1 | jq '.sync_info | {latest_block_height, catching_up}'
```

Compare against the HazenNetworkSolutions RPC:

```bash
curl -s https://worrell-testnet-2-rpc.hazennetworksolutions.com/status \
  | jq -r '.result.sync_info.latest_block_height'
```

When the node reaches height `534400`, the log shows `UPGRADE "v0.2.1" NEEDED at height: 534400`; Cosmovisor switches to `upgrades/v0.2.1/bin/worrelld`, restarts the node and the log shows `applying upgrade "v0.2.1" at height: 534400`. After that:

```bash
worrelld version                        # v0.2.1
worrelld query upgrade applied v0.2.1   # 534400
readlink $HOME/.worrell/cosmovisor/current
```

> ⚠️ Wait until `catching_up` is `false` before creating a validator. Syncing from genesis replays the whole history and takes hours. State Sync gets a fresh node to the chain head faster — see section 4.6 of the [official validator guide](https://github.com/worrellchain/worrell/blob/main/docs/RUNNING-A-NODE.md#46-fast-synchronization-with-state-sync-recommended). A node restored with State Sync from a point after height `534400` starts directly with `v0.2.1`: point `current` to it before starting (`ln -sfn $HOME/.worrell/cosmovisor/upgrades/v0.2.1 $HOME/.worrell/cosmovisor/current`).

---

## Step 14 — Create a Wallet and Fund It

```bash
worrelld keys add wallet
```

> **CRITICAL:** Save your mnemonic phrase in a secure location. Without it, you cannot recover your wallet.

To recover an existing wallet:

```bash
worrelld keys add wallet --recover
```

Check your address:

```bash
worrelld keys show wallet -a
```

**Faucet:** the `worrell-testnet-2` faucet is **closed at the moment**. When it is open, it gives 100 WORRELL per request (one request per address, at most 3 per IP and 300 in total every 24 hours). Check the [network guide](https://github.com/worrellchain/networks/tree/main/worrell-testnet-2) and [t.me/worrellvalidators](https://t.me/worrellvalidators) for its status. The request, when it is open:

```bash
curl -X POST http://144.91.82.147:4500 \
  -H "Content-Type: application/json" \
  -d "{\"address\":\"$(worrelld keys show wallet -a)\"}"
```

Check your balance:

```bash
worrelld query bank balances $(worrelld keys show wallet -a)

# or through the HazenNetworkSolutions RPC while your node is still syncing
worrelld query bank balances $(worrelld keys show wallet -a) \
  --node https://worrell-testnet-2-rpc.hazennetworksolutions.com:443
```

---

## Step 15 — Register as a Validator

> The genesis validators of `worrell-testnet-2` joined with a gentx before the start. Every other validator joins with a normal `create-validator` transaction. The node must be **fully synchronized** (`catching_up: false`) first.

### 15.1 Get the consensus public key

```bash
worrelld comet show-validator
```

Returns a value like `{"@type":"/cosmos.crypto.ed25519.PubKey","key":"..."}`.

### 15.2 Create the validator JSON

```bash
cat > $HOME/validator.json << EOF
{
  "pubkey": $(worrelld comet show-validator),
  "amount": "95000000uworrell",
  "moniker": "$MONIKER",
  "identity": "",
  "website": "",
  "security": "",
  "details": "Worrell testnet validator",
  "commission-rate": "0.05",
  "commission-max-rate": "0.25",
  "commission-max-change-rate": "0.01",
  "min-self-delegation": "1000000"
}
EOF
```

### 15.3 Submit the transaction

```bash
worrelld tx staking create-validator $HOME/validator.json \
  --from wallet \
  --chain-id worrell-testnet-2 \
  --gas auto \
  --gas-adjustment 1.5 \
  --gas-prices 0.025uworrell \
  --yes
```

### 15.4 Field reference

| Flag / field | Example value | Meaning |
|--------------|-------------------|-------------|
| `amount` | `95000000uworrell` | Initial self-delegation (95 WORRELL in this example: one faucet request minus fees). Adjust to your available balance. |
| `commission-rate` | `0.05` | Current commission: 5%. **Cannot be lower than the global network minimum (5%).** |
| `commission-max-rate` | `0.25` | Maximum commission this validator allows itself. **Cannot be raised later** — choose carefully. |
| `commission-max-change-rate` | `0.01` | Maximum commission change per day: 1%. |
| `min-self-delegation` | `1000000` | Minimum self-delegation to maintain, in `uworrell`. `1000000 uworrell = 1 WORRELL`. |

> ⚠️ **Critical:** `min-self-delegation` is expressed in `uworrell`, **not** WORRELL. To guarantee 1 WORRELL minimum, use `"1000000"`. **Never** use `"1"` — that means 0.000001 WORRELL and leaves your validator far below the intended minimum.

> ℹ️ The **5% (`0.05`) minimum commission is global** — no validator can go below it. The maximum commission and max daily change rate are set per-validator at creation time and the max **cannot be increased afterward**.

### 15.5 Verify the validator

```bash
worrelld query staking validator $(worrelld keys show wallet --bech val -a)
```

Confirm `status` is `BOND_STATUS_BONDED` and `jailed` is `false`. The active set holds up to 100 validators.

---

## Monitoring & Avoiding Jailing

### Relevant slashing parameters

| Parameter | Value | Meaning |
|-----------|-------|---------|
| Signed-blocks window | 10,000 blocks | Period over which availability is measured |
| Minimum signed per window | 5% | Must sign at least 5% of blocks in the window |
| Downtime slashing | 0.01% | Slash on jailing for inactivity |
| Double-sign slashing | 5% + permanent tombstone | Slash for signing two blocks at the same height |
| Jail duration (downtime) | 12 hours | Minimum time jailed |
| Unbonding period | 3 days | Time for undelegated tokens to become liquid |

To avoid jailing due to downtime:

- Run the node under `systemd` + Cosmovisor with automatic restart (Step 11).
- Keep disk/CPU headroom — a node that can't keep up misses blocks.
- **Never** run two instances with the same `priv_validator_key.json` at once — this causes a **double sign** and a 5% + permanent tombstone slash, far worse than downtime jailing.
- Enable Prometheus (Step 10) and set up alerts on missed blocks.
- Subscribe to [t.me/worrellvalidators](https://t.me/worrellvalidators) for upgrade/governance announcements.

### Check signing info

```bash
worrelld query slashing signing-info $(worrelld comet show-address)
```

Watch `missed_blocks_counter` and `jailed_until`.

### Unjail after downtime

```bash
worrelld tx slashing unjail \
  --from wallet \
  --chain-id worrell-testnet-2 \
  --gas auto \
  --gas-adjustment 1.5 \
  --gas-prices 0.025uworrell \
  --yes
```

---

## Useful Commands

### Service Management

```bash
sudo systemctl start worrelld
sudo systemctl stop worrelld
sudo systemctl restart worrelld
sudo systemctl status worrelld
```

### Logs & Sync

```bash
# Live logs
sudo journalctl -u worrelld -f --no-pager -o cat

# Logs from last hour
sudo journalctl -u worrelld --since "1 hour ago"

# Sync status
worrelld status 2>&1 | jq '.sync_info | {latest_block_height, catching_up}'

# Node ID
worrelld comet show-node-id

# Connected peers
curl -s localhost:26657/net_info | jq '.result.n_peers'
```

### Wallet & Balance

```bash
# List wallets
worrelld keys list

# Show address
worrelld keys show wallet -a

# Check balance
worrelld query bank balances $(worrelld keys show wallet -a)
```

### Staking

```bash
# Delegate tokens
worrelld tx staking delegate \
  $(worrelld keys show wallet --bech val -a) 1000000uworrell \
  --from wallet --chain-id worrell-testnet-2 \
  --gas auto --gas-adjustment 1.5 --gas-prices 0.025uworrell -y

# Redelegate tokens
worrelld tx staking redelegate \
  $(worrelld keys show wallet --bech val -a) \
  <NEW_VALOPER> 1000000uworrell \
  --from wallet --chain-id worrell-testnet-2 \
  --gas auto --gas-adjustment 1.5 --gas-prices 0.025uworrell -y

# Undelegate tokens (3-day unbonding)
worrelld tx staking unbond \
  $(worrelld keys show wallet --bech val -a) 1000000uworrell \
  --from wallet --chain-id worrell-testnet-2 \
  --gas auto --gas-adjustment 1.5 --gas-prices 0.025uworrell -y
```

### Rewards

```bash
# Withdraw all rewards
worrelld tx distribution withdraw-all-rewards \
  --from wallet --chain-id worrell-testnet-2 \
  --gas auto --gas-adjustment 1.5 --gas-prices 0.025uworrell -y

# Withdraw commission
worrelld tx distribution withdraw-rewards \
  $(worrelld keys show wallet --bech val -a) \
  --commission \
  --from wallet --chain-id worrell-testnet-2 \
  --gas auto --gas-adjustment 1.5 --gas-prices 0.025uworrell -y
```

### Governance

```bash
# List proposals
worrelld query gov proposals

# Vote on a proposal
worrelld tx gov vote <PROPOSAL_ID> yes \
  --from wallet --chain-id worrell-testnet-2 \
  --gas auto --gas-adjustment 1.5 --gas-prices 0.025uworrell -y
```

Governance parameters on `worrell-testnet-2`:

| Parameter | Standard | Expedited |
|---|---|---|
| Minimum deposit | 1,500 WORRELL | 7,500 WORRELL |
| Deposit period | 14 days | 14 days |
| Voting period | 7 days | 24 hours |
| Quorum | 33.4% | 33.4% |
| Pass threshold | 50% | 66.7% |
| Veto threshold | 33.4% | 33.4% |

### Validator Operations

```bash
# Edit validator
worrelld tx staking edit-validator \
  --new-moniker "NEW_MONIKER" \
  --identity "YOUR_KEYBASE_ID" \
  --website "https://your-website.com" \
  --security-contact "your@email.com" \
  --details "Your validator description" \
  --from wallet --chain-id worrell-testnet-2 \
  --gas auto --gas-adjustment 1.5 --gas-prices 0.025uworrell -y

# Unjail validator
worrelld tx slashing unjail \
  --from wallet --chain-id worrell-testnet-2 \
  --gas auto --gas-adjustment 1.5 --gas-prices 0.025uworrell -y

# Check signing info
worrelld query slashing signing-info $(worrelld comet show-address)
```

### Cosmovisor Upgrades

```bash
mkdir -p $HOME/.worrell/cosmovisor/upgrades/<UPGRADE-NAME>/bin
cp <new-worrelld-binary> $HOME/.worrell/cosmovisor/upgrades/<UPGRADE-NAME>/bin/worrelld
chmod +x $HOME/.worrell/cosmovisor/upgrades/<UPGRADE-NAME>/bin/worrelld
```

Cosmovisor automatically swaps to the new binary and restarts `worrelld` once the upgrade height is reached — no manual `systemctl` intervention needed. Place the binary **before** the height; if the node already stopped at the height, place it with the node stopped and point `current` to `upgrades/<UPGRADE-NAME>` before starting (see [UPGRADES.md](https://github.com/worrellchain/worrell/blob/main/docs/UPGRADES.md)).

---

## Firewall

The P2P port must be reachable from outside; keep RPC/API/gRPC restricted to localhost or trusted IPs unless you intend to serve public endpoints behind a reverse proxy.

```bash
# P2P — must be open to the public
sudo ufw allow 26656/tcp comment "worrell P2P"

# RPC — open only if you serve public endpoints
sudo ufw allow 26657/tcp comment "worrell RPC"

# REST API
sudo ufw allow 1317/tcp comment "worrell REST"

# gRPC
sudo ufw allow 9090/tcp comment "worrell gRPC"
```

(Adjust the port numbers if you applied the custom prefix in Step 9.)

---

## About the Author

This guide was prepared by **HazenNetworkSolutions**.
🌐 [hazennetworksolutions.com](https://hazennetworksolutions.com)
