# Learning notes: blockchain_learning

This repo is a reading list: videos and articles on Bitcoin, Ethereum, DeFi and scaling. These notes are the self-test that goes with it: flip-cards on the core ideas those resources teach, so you can check what stuck after watching.

## Concept map

```mermaid
flowchart TD
  H[Hash functions] --> M[Merkle trees]
  H --> C[Consensus: PoW vs PoS]
  M --> B[Blocks & light clients]
  C --> L[Ledger models: UTXO vs account]
  L --> E[EVM & gas]
  E --> A[AMMs: x·y = k]
  A --> IL[Impermanent loss]
  E --> O[Oracles]
  C --> S[Liquid staking & restaking]
  C --> SC[Scaling: Lightning, rollups]
```

Where each idea shows up in the [README](README.md):

- **Hashing, mining, halving, PoW**: [Blockchain Technologies](README.md#blockchain-technologies) (Bitcoin's model)
- **Accounts, EVM, gas, PoS**: [Blockchain Technologies](README.md#blockchain-technologies) (Ethereum explained)
- **Oracles**: [Blockchain Technologies](README.md#blockchain-technologies) (Chainlink)
- **AMMs, liquidity pools, impermanent loss**: [Decentralized Finance](README.md#decentralized-finance-defi) (liquidity pool, AMM, Uniswap, Balancer)
- **Restaking**: [Scaling Ethereum](README.md#scaling-ethereum) (EigenLayer)
- **Payment channels, rollups**: [Scaling Bitcoin](README.md#scaling-bitcoin), [Scaling Ethereum](README.md#scaling-ethereum)

## Flashcards

### Foundations

<details>
<summary><b>Q:</b> Which three properties of a cryptographic hash does a blockchain rely on?</summary>

**A:** **Preimage resistance** (can't find an input from its hash), **second-preimage / collision resistance** (can't find two inputs with the same hash), and the **avalanche effect** (one changed bit flips about half the output). Bitcoin uses double SHA-256 for block and transaction hashes; Ethereum uses Keccak-256 (the pre-standard SHA-3 variant, which pads differently from NIST SHA3-256).
</details>

<details>
<summary><b>Q:</b> Why does changing one old transaction "break the chain"?</summary>

**A:** Each block header contains the hash of the previous header and the Merkle root of its transactions. Edit a transaction → its Merkle root changes → that block's hash changes → the next block's "previous hash" no longer matches, and so on. An attacker would have to redo the work (PoW) or the votes (PoS) for every later block.
</details>

<details>
<summary><b>Q:</b> What is a Merkle tree, and how big is a proof that a transaction is in a block?</summary>

**A:** A binary tree of hashes: leaves are transaction hashes, each parent is the hash of its two children, the top is the **Merkle root** stored in the header. To prove inclusion you give the sibling hash at each level: **⌈log₂ n⌉ hashes**. For a million transactions that's 20 hashes. This is what lets light clients (SPV) verify payments without downloading blocks.
</details>

<details>
<summary><b>Q:</b> Proof of Work vs Proof of Stake in one line each, plus the security cost?</summary>

**A:** **PoW** (Bitcoin): miners search for a nonce so the header hash is below a target; rewriting history costs real energy and hardware. **PoS** (Ethereum since The Merge, Sept 2022): validators lock ETH (32 per validator) and are chosen to propose and attest; misbehaving (e.g. signing two conflicting blocks) gets their stake **slashed**. Attacking costs capital you can lose rather than electricity you burn.
</details>

<details>
<summary><b>Q:</b> What is the Bitcoin halving, and why does it cap supply near 21M?</summary>

**A:** Every 210,000 blocks (about 4 years) the block subsidy halves: 50 → 25 → 12.5 → 6.25 → 3.125 BTC (April 2024). The total is a geometric series: 210,000 × 50 × (1 + ½ + ¼ + …) ≈ 21,000,000 BTC. Difficulty retargets every 2,016 blocks to keep blocks ~10 minutes apart.
</details>

<details>
<summary><b>Q:</b> UTXO model vs account model?</summary>

**A:** **UTXO** (Bitcoin): there are no balances, only unspent outputs; a transaction consumes whole outputs and creates new ones (payment + change). Easy to validate in parallel, better privacy with fresh addresses. **Account** (Ethereum): a global map address → balance, nonce, code, storage; a transaction updates it. Simpler for smart contracts; the **nonce** prevents replaying the same transaction.
</details>

### Ethereum and DeFi

<details>
<summary><b>Q:</b> What is gas, and how is a fee computed after EIP-1559?</summary>

**A:** Gas measures EVM work (a plain ETH transfer is 21,000 gas; storage writes are among the most expensive ops). Since EIP-1559 (London, 2021): fee = gas used × (base fee + priority tip). The **base fee is burned**; the tip goes to the block proposer. The base fee moves up to 12.5% per block depending on whether the last block was above or below its gas target. Gas exists so every computation has a price and infinite loops halt.
</details>

<details>
<summary><b>Q:</b> What does a constant-product AMM (<code>x · y = k</code>) do?</summary>

**A:** A pool holds two tokens with reserves x and y. A trade must keep x · y constant (before fees), so the price is the ratio y / x and it moves with every trade: no order book, no counterparty. Liquidity providers deposit both tokens and earn the swap fee (0.3% in Uniswap v2). Balancer generalises it to several tokens with weights: ∏ Bᵢ^wᵢ = k.
</details>

<details>
<summary><b>Q (interview):</b> Pool has 10 ETH and 20,000 USDC. You sell 1 ETH. How much USDC do you get (ignore fees), and what's the price impact?</summary>

**A:** k = 200,000. New x = 11, so y = 200,000 / 11 ≈ 18,181.82. You get 20,000 − 18,181.82 ≈ **1,818.18 USDC**, an average price of 1,818 vs a spot price of 2,000: about **9% slippage**, because you traded 10% of the pool. With Uniswap v2's 0.3% fee (only 0.997 ETH counts): ≈ 1,813.22 USDC.
</details>

<details>
<summary><b>Q:</b> What is impermanent loss, and how big is it when the price doubles?</summary>

**A:** The value an LP gives up versus just holding the two tokens, because the pool keeps selling the token that's rising. For a price change ratio r: IL = 2√r / (1 + r) − 1. r = 2 → **−5.7%**; r = 4 → **−20%**. "Impermanent" because it vanishes if the price returns; it becomes real when you withdraw. Fees have to beat it for LPing to be worth it.
</details>

<details>
<summary><b>Q:</b> Why can't a smart contract just call a price API, and what's an oracle?</summary>

**A:** Every node must re-execute a transaction and get the **same** result; an HTTP call could return different data to different nodes, so the EVM has no network access. An **oracle** posts off-chain data on-chain as a transaction. Chainlink uses many independent nodes and aggregates their answers so no single reporter controls the price.
</details>

<details>
<summary><b>Q (interview):</b> A lending protocol reads the ETH price from one DEX pool's current reserves. How do you attack it?</summary>

**A:** Take a **flash loan**, dump into that pool to skew its reserves, borrow against the now-mispriced collateral in the same transaction, repay the loan, keep the difference. Defences: decentralised oracle feeds, time-weighted average prices (TWAP) over many blocks, and sanity bounds on price moves.
</details>

<details>
<summary><b>Q:</b> What is liquid staking?</summary>

**A:** You stake ETH through a protocol (e.g. Lido, Rocket Pool) and get a token back (stETH, rETH) that represents your stake plus rewards and can be traded or used in DeFi while the ETH stays staked. stETH **rebases** (your balance grows); rETH **accrues value** (the exchange rate grows). Risks: smart-contract bugs, slashing of the operators, the token trading below ETH, and stake concentrating in one protocol.
</details>

<details>
<summary><b>Q:</b> What does EigenLayer's restaking add on top of staking?</summary>

**A:** Restakers opt in to let their staked ETH (or liquid staking tokens) also secure other services ("actively validated services"), earning extra rewards in exchange for **extra slashing conditions**. More yield, more ways to lose stake, and shared risk if one service's rules are badly designed.
</details>

### Scaling

<details>
<summary><b>Q:</b> How does the Lightning Network move payments off-chain without trusting the other side?</summary>

**A:** Two parties lock BTC in a 2-of-2 multisig on-chain (the **channel**), then exchange signed balance updates off-chain. Broadcasting an old state can be punished: the other side claims the whole channel. Payments route across several channels with **HTLCs** (hash time-locked contracts): everyone along the path is paid when the receiver reveals the preimage of a hash.
</details>

<details>
<summary><b>Q:</b> Optimistic rollup vs ZK rollup?</summary>

**A:** Both run transactions off L1 and post compressed data to Ethereum. **Optimistic** (e.g. Arbitrum, Optimism): assume batches are valid, allow a **fraud proof** during a challenge window, so withdrawals to L1 wait about a week. **ZK** (e.g. zkSync, Starknet): each batch comes with a **validity proof** Ethereum verifies, so it's final once verified, at the cost of heavier proving.
</details>

<details>
<summary><b>Q:</b> What does the stock-to-flow model claim, and what's the main criticism?</summary>

**A:** Stock-to-flow = existing supply ÷ yearly new supply; halvings double it, and the model maps that ratio to price. Criticism: it only models supply and ignores demand, so it's a curve fit, not a law. Use it as a talking point, not a forecast.
</details>

## Try it yourself

1. **Hash by hand.** Hash `hello` and `hellp` with SHA-256 and count the differing bits.
   <details><summary>Hint</summary><code>python3 -c "import hashlib;print(hashlib.sha256(b'hello').hexdigest())"</code>; XOR the two as ints and use <code>bin(x).count('1')</code>.</details>
2. **Build a Merkle root** for 5 strings and a proof for one of them.
   <details><summary>Hint</summary>Pair and hash level by level; Bitcoin duplicates the last hash when a level has an odd count.</details>
3. **Toy PoW.** Find a nonce such that `sha256(f"block{nonce}")` starts with 5 hex zeros. Time it, then try 6.
   <details><summary>Hint</summary>Each extra hex zero is 16× more work on average.</details>
4. **AMM simulator.** Code `swap(x, y, dx, fee=0.003)` and plot slippage against trade size.
   <details><summary>Hint</summary><code>dx_eff = dx * (1 - fee)</code>; <code>dy = y * dx_eff / (x + dx_eff)</code>.</details>
5. **Impermanent loss curve.** Plot IL for r from 0.1 to 10 and check r = 2 gives −5.7%.
   <details><summary>Hint</summary>It's symmetric in log-price: r and 1/r give the same loss.</details>

## Go deeper

- Satoshi Nakamoto, *Bitcoin: A Peer-to-Peer Electronic Cash System* (2008)
- Andreas M. Antonopoulos, *Mastering Bitcoin* (chapters on transactions, the blockchain and mining)
- Antonopoulos & Wood, *Mastering Ethereum*
- [ethereum.org developer docs](https://ethereum.org/en/developers/docs/) (gas, proof-of-stake, oracles, scaling)
- [EIP-1559](https://eips.ethereum.org/EIPS/eip-1559) and the Uniswap v2 whitepaper (Adams, Zinsmeister, Robinson, 2020)
- Poon & Dryja, *The Bitcoin Lightning Network: Scalable Off-Chain Instant Payments* (2016)
