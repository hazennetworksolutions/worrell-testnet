<div align="center">

# ⛓️ Worrell Testnet — Full Node & Validator Setup Guide

**A complete guide to running a Worrell testnet full node and registering as a validator**
*Prebuilt binary or build from source, genesis, peers, the v0.2.1 upgrade, systemd service, and validator creation — step by step.*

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

## 📚 Guide

| Type | Language | Link |
|------|----------|------|
| Full Node & Validator Setup | 🇬🇧 English | [testnet-en.md](testnet-en.md) |

---

## 📋 Overview

Worrell is a sovereign proof-of-stake blockchain built on the Cosmos SDK (v0.53.9) and CometBFT (v0.38.27), purpose-built for payments and energy infrastructure rather than as a general-purpose chain. It targets fast, low-fee value transfer (min gas price `0.025uworrell`, ~5–6s block time).

`worrell-testnet-2` started on 10 November 2026 at 08:00 UTC from a gentx genesis ceremony, the same way mainnet will start: 45 genesis validators (the founder node and 44 operators). Network parameters are the mainnet ones, except the unbonding period (3 days instead of 21). IBC is closed at genesis. The chain was upgraded to `v0.2.1` (security patch) at height `534400` by governance proposal #4. HazenNetworkSolutions runs a genesis validator on this network.

- Official Website: [worrellchain.com](https://worrellchain.com)
- Node Source: [github.com/worrellchain/worrell](https://github.com/worrellchain/worrell)
- Network Guide / Genesis: [worrellchain/networks — worrell-testnet-2](https://github.com/worrellchain/networks/tree/main/worrell-testnet-2)
- Validator Guide (upstream): [worrellchain/worrell — docs/RUNNING-A-NODE.md](https://github.com/worrellchain/worrell/blob/main/docs/RUNNING-A-NODE.md)
- Upgrade Guide (upstream): [worrellchain/worrell — docs/UPGRADES.md](https://github.com/worrellchain/worrell/blob/main/docs/UPGRADES.md)
- Explorer: [explorer.hazennetworksolutions.com/worrell-testnet-2](https://explorer.hazennetworksolutions.com/worrell-testnet-2/) (Hazen Network Solutions) · [xplr.crptcpchk.com/worrell-t2](https://xplr.crptcpchk.com/worrell-t2) (community, by crptcpchk) · [explorer.bonynode.online/worrell-testnet-2](https://explorer.bonynode.online/worrell-testnet-2) (community, by BonyNode)
- RPC: [worrell-testnet-2-rpc.hazennetworksolutions.com](https://worrell-testnet-2-rpc.hazennetworksolutions.com) (Hazen Network Solutions)
- REST API: [worrell-testnet-2-api.hazennetworksolutions.com](https://worrell-testnet-2-api.hazennetworksolutions.com) (Hazen Network Solutions)
- Faucet: closed at the moment (see the [network guide](https://github.com/worrellchain/networks/tree/main/worrell-testnet-2) for its status)
- Validator Announcements: Telegram [t.me/worrellvalidators](https://t.me/worrellvalidators)
- Support: [GitHub Discussions](https://github.com/worrellchain/worrell/discussions) · [hello@worrellchain.com](mailto:hello@worrellchain.com)

### Network Facts

| Field | Value |
|---|---|
| Chain ID | `worrell-testnet-2` |
| Binary | `worrelld` v0.2.1 (Cosmos SDK v0.53.9, CometBFT v0.38.27) |
| Genesis binary | `worrelld` v0.2.0 (until height `534400`) |
| Upgrade `v0.2.1` | Height `534400`, governance proposal #4 (applied) |
| Token | WORRELL (base denom `uworrell`, 6 decimals) |
| Bech32 prefix | `worrell` |
| Min gas price | `0.025uworrell` |
| Genesis time | `2026-11-10T08:00:00Z` |
| Genesis sha256 | `ed4555669ba42158ee97a59d9f4b527f8491833848a3e2440d38d127f89a018a` |
| Persistent peers | [`worrell-testnet-2/peers.txt`](https://github.com/worrellchain/networks/blob/main/worrell-testnet-2/peers.txt) |
| Max validators | 100 |
| Min commission (global) | 5% |
| Unbonding period | 3 days |
| Downtime jail duration | 12 hours |

---

## About the Author

This guide was prepared by **HazenNetworkSolutions**.
🌐 [hazennetworksolutions.com](https://hazennetworksolutions.com)
