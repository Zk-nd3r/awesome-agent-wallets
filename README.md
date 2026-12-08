# awesome agent wallets

[![awesome](https://awesome.re/badge.svg)](https://awesome.re)

curated list of agent wallet and custody infrastructure.  evaluated against five properties that define real agent custody.

## the five properties

any agent that holds real capital needs all five.  if it is missing one, it is not custody.  it is a hot wallet with extra steps.

1. **non-drainable.**  no single key compromise drains the wallet.  threshold or split-key signing minimum.
2. **policy-bound.**  spend limits, allowlists, time locks enforced on chain.  not in client code.
3. **attested.**  every action produces a verifiable proof.  anchored to an immutable ledger.
4. **remembering.**  the agent carries context across sessions.  decisions are traceable.
5. **killable.**  a human or risk system can halt the agent instantly.  no override.

## comparison

| project | non-drainable | policy-bound | attested | remembering | killable | privacy |
|---------|:---:|:---:|:---:|:---:|:---:|:---:|
| [shieldedvault](https://frontiercompute.cash) | yes (FROST 2-of-3) | yes (Sui Move) | yes (ZAP1 mainnet) | yes (MemPalace) | yes | yes (Zcash shielded) |
| [coinbase agentkit](https://github.com/coinbase/agentkit) | no (custodial) | partial (server-side) | no | no | partial | no |
| [trust wallet TWAK](https://trustwallet.com) | no (single key) | no | no | no | no | no |
| [privy agentic wallets](https://docs.privy.io) | no (single key) | partial (policy API) | no | no | partial | no |
| [crossmint agent wallets](https://crossmint.com) | no (custodial) | partial | no | no | partial | no |
| [chimoney AI wallets](https://chimoney.io) | no (custodial) | no | no | no | no | no |
| [lit protocol](https://litprotocol.com) | partial (N-of-M) | partial (conditions) | no | no | partial | no |
| [fireblocks](https://fireblocks.com) | yes (MPC) | yes (policy engine) | partial (audit log) | no | yes | no |
| [human.tech WaaP](https://human.tech) | partial (2PC-MPC) | partial (Sui Move) | no | no | partial | no |
| [aeon protocol](https://aeon.xyz) | partial (Ika MPC) | partial | no | no | partial | no |

## threshold signing

tools that split keys so no single compromise drains funds.

- [shieldedvault FROST CLI](https://github.com/Frontier-Compute/zap1) FROST(Pallas, BLAKE2b-512) with RedPallas.  2-of-3 threshold.  keygen, sign, verify.  Zcash native.
- [zcash-ika](https://www.npmjs.com/package/@frontiercompute/zcash-ika) 2PC-MPC split-key custody via Ika dWallets.  54 exports.  BTC + ZEC + EVM signing.

## policy enforcement

on-chain rules that limit what the agent can do.

- [shieldedvault Sui Move policy](https://github.com/Frontier-Compute/zap1) programmable spend limits, allowlists, time locks.  deployed on Sui testnet.

## attestation

verifiable proof of what the agent did.

- [ZAP1](https://github.com/Frontier-Compute/zap1) attestation protocol.  BLAKE2b Merkle tree anchored to Zcash mainnet.  9 event types.  verified on 5 EVM chains.  [ZIP-1243](https://github.com/zcash/zips/pull/1243) under editor review.

## memory and context

persistent agent memory across sessions.

- [MemPalace](https://github.com/milla-jovovich/mempalace) semantic search + knowledge graph.  19 MCP tools.  ChromaDB + SQLite KG.

## agent frameworks with wallet support

- [coinbase agentkit](https://github.com/coinbase/agentkit) MPC wallets, 60+ on-chain actions, multi-framework (LangChain, CrewAI, Vercel AI).
- [hermes agent](https://github.com/NousResearch/hermes-agent) 37K stars.  blockchain skills (Base, Solana, [Zcash](https://github.com/NousResearch/hermes-agent/pull/6349)).

## MCP servers for blockchain

- [zcash-mcp](https://www.npmjs.com/package/@frontiercompute/zcash-mcp) 22 tools for Zcash.  blockchain queries, memo decoding, attestation verification.  2,480 downloads/month.
- [IMBA Wallet Agent MCP](https://github.com/IMBAwallet/agent-mcp) — non-drainable prepaid agent spending wallet (Ed25519 signed, zero crypto-withdrawal endpoints) with keyless Docs MCP (`https://imbawallet.com/mcp/docs`) and Spend MCP (`https://imbawallet.com/mcp/spend`) for virtual Visa/Mastercard cards, 150+ country travel eSIMs, ~20,000 gift cards, and KYT address risk checks.

## contributing

PRs welcome.  add your project with an honest assessment against the five properties.  no marketing copy.  just facts.

## license

CC0
