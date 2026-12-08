# SwapRouter

- Contract: [`0x2bF87C691f5FA9401352F206E38E5e1A80F3afF8`](https://bscscan.com/address/0x2bF87C691f5FA9401352F206E38E5e1A80F3afF8#code) (verified on BscScan, MIT)
- Form: plain single contract (no proxy / no initializer / no storage gaps), `Ownable + ReentrancyGuard + constructor` deployment; logic is fixed once deployed — the owner can only adjust runtime parameters (fees, limits, router addresses)
- Compiler: solc `v0.8.24`, viaIR, optimizer 200 runs, evmVersion `cancun`
- Dependencies: OpenZeppelin Contracts v5 (Ownable / ReentrancyGuard / IERC20 / SafeERC20)

## Modules

This repository also hosts the following modules (each in its own directory with its own README and license):

| Module | Language | Description |
|---|---|---|
| [`ERC8004-pay/`](./ERC8004-pay) | Solidity (Foundry) | **ERC-8004 — AI Agent Payment Standard**: a draft EIP and reference implementation for agent-to-agent payments on EVM chains |
| [`omnicore/`](./omnicore) | C++17 | **Omni Core (Omni Layer)**: a fast, portable implementation of the Omni protocol — a Bitcoin-anchored layer-2 token & smart-contract platform (consensus engine, RPC, DEX, crowdsale and metadata logic packaged as a standalone library) |
| [`uniswap-dualpool/`](./uniswap-dualpool) | Solidity (Foundry) | **DualPool**: a Uniswap-style AMM over two ERC-4626 yield-bearing vaults (GPL-2.0) |

The `gh-pages` branch additionally hosts the project's web frontends on GitHub Pages (`/alchemy/1213/` and `/alchemy/613/`).

---

## BTCA → BTCB (one-way)

**Entry points**: `swapBTCAToBTCB(btcaIn)`; `swapBTCAToBTCBWithNfts(btcaIn, ringIds, fitIds)` (with NFT fee discount)

Flow — BTCA is truly burned, BTCB is paid out from the BTCBVault:

1. **Pricing**: oracle-quoted — BTCB out = BTCA amount × BTCA price ÷ BTC price (Chainlink BTC/USD)
2. **Vault health**: if the vault health factor (HF) < 1, the output is scaled down by HF to protect reserves
3. **Temperature ladder discount**: applies when the PowerRelease temperature source is wired (not enabled in the current deployment)
4. **Tiered fee** (by per-swap BTCA amount):

   | Per swap (BTCA) | Fee |
   |---|---|
   | < 100 | 3% |
   | 100 – 1,000 | 6% |
   | 1,000 – 10,000 | 9% |
   | 10,000 – 100,000 | 12% |
   | ≥ 100,000 | 15% |

5. **NFT discount**: selected SwimRing / Fitness NFTs discount the fee (sum of the selected ids per class, total capped at 80%); the selected NFTs are burned once the swap succeeds; the saved fee accrues to `lpFeePool`
6. **Fee usage**: half of the user-paid fee buys UNI, the other half buys UNIX via UNI, forming **UNI/UNIX LP** to support both markets
7. **Limits** (owner-adjustable): per swap ≥ 1 BTCA; per address within a rolling 24h window at most 3 swaps and 10,000 BTCA cumulative

> The reverse direction (BTCB → BTCA) is permanently disabled (`swapBTCBToBTCA` always reverts).

## Security & Governance

- **Non-upgradeable**: the code is fixed after deployment; nobody — including the owner — can replace the logic
- **Owner boundary**: parameter-only setters (fees / limits / slippage / router addresses / pause switch); user-asset paths cannot be altered
- **Emergency withdrawal**: `rescue(token, amount)` recovers mistakenly sent tokens; `rescueLpFeePool(to)` extracts the accrued discount pool
- **Pause switch**: `setBtcaToBtcbPaused(true)` halts the BTCA→BTCB direction in an emergency
- **Reentrancy**: all swap entry points are `nonReentrant`

---

## BnbPowerClaim (claim contract)

- Contract: [`0x9Bc8269818e514Cd7Eaf7a2715440A3FF5a39BAa`](https://bscscan.com/address/0x9Bc8269818e514Cd7Eaf7a2715440A3FF5a39BAa#code) (verified on BscScan, MIT)

A dedicated free claim contract. Claim directly from a browser: open the contract on BscScan, connect a wallet, and call `claim()` — nothing to type, nothing to pay. It releases tokens already unlocked by the DualPool mining pool and shares the same per-user ledger and 24h cooldown as the site frontend claim.

**Write Contract (claim)**

- `claim()` — claim today's unlocked BTCA / BTCC; no payable amount and no fee; payout is 85% to the claimer, 10% to the upline node, 5% to the peer node, plus 20-generation acceleration rewards

**Read Contract (queries)**

- `claimable(user)` — whether the user can claim right now (`true` / `false`)
- `pending(user)` — the BTCA / BTCC amounts claimable right now (returns 0, 0 while on cooldown)
- `nextClaimAt(user)` — timestamp of the next allowed claim (= last claim + 24h)

## References

Open-source projects referenced by this repository:

- [bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) — Bitcoin Core, the reference Bitcoin full-node client (C++)
- [suebtwist/btcx-files](https://github.com/suebtwist/btcx-files) — 2018 mining-software data dumps (`.bin`) with structure-scanning parser scripts
- [tornadocash/tornado-core](https://github.com/tornadocash/tornado-core) — zkSNARK-based private transaction circuits and contracts

## License

MIT
