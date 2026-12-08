# AgentVault: the wallet an AI agent cannot drain

**Live realm (Onyx testnet):** https://latest.testnets.gno.land/r/g16740fm9kd28luuktn3g42jfq3r998fm35chclv/agentvault/v1

An AI agent holding a wallet key can drain it in one transaction. AgentVault
makes the agent's spending limit a realm rule instead of a promise: the owner
funds the vault, sets a per-transaction cap and a daily cap per agent, and
every spend goes through the guard. A spend over the limit is refused by
deterministic realm code, and the refusal is logged on-chain where anyone can
read it.

What the guard does, on the live realm: an agent capped at 1 GNOT per
transaction tries to spend 10 GNOT and gets **0**. An attacker key with no
budget tries to drain the vault and gets **0 ugnot**. Two legit 1 GNOT spends
go through, the third is refused on the daily cap. Every attempt, allowed
and blocked, sits in the realm's public spend log with its reason. The dated
proof log below carries the transaction hashes for the completed arc
(2026-12-08).

## What is real and what is not

| Layer | Real? | Detail |
|---|---|---|
| Chain | Real | Onyx testnet (chain ID `onyx-1`), realm deployed and enabled via gpas |
| Money | Testnet | ugnot from the Onyx faucet; no mainnet value |
| Caps | Real | `caps.CheckSpend` in the importable package decides; no model in the loop |
| Name resolution | Real | `r/sys/users` on-chain registry; demo name `nym-george123` registered live |
| Escrow | Real | Coins held in the realm until recipient confirms or deadline refund |
| Agent | Simulated | The "agent" in the demo is a scripted key calling `Spend`; any agent framework can call the same functions |
| Approvals | Owner key | Cap changes are owner-only transactions; there is no multisig yet |

Known weakness, stated plainly: the owner is a single key set by a bootstrap
`SetOwner` call right after deployment (Gno has no safe deployer getter in
`init`). Until that call lands, anyone could claim the vault: we claimed it
in the same session (height 1610031). A production version needs a
constructor-time owner or a claim window; the code comments say so.

## Proof log (Onyx, dated)

| Date | Event | Height | Tx hash (hex) |
|---|---|---|---|
| 2026-11-23 | Demo name `nym-george123` registered (r/sys/namereg/v0) | 1344082 | 87d8c6ce889646a18a5470c0d5170c56f7db540fe8a3b5d41cfe2e7c551113dc (base64: h9jGzoiWRqGKVHDA1RcMVvfbVA/oo7XUHP4ufFURE9w=) |
| 2026-12-04 | Realm `agentvault/v1` deployed (addpkg, gpas passed, enabled +1h) | 1608421 | 7e1f8fc489e9eb03f0f4461a3e2b6f6d45c213d524fec41b6aefc7048a54044a (base64: fh+PxInp6wPw9EYaPitvbUXCE9Uk/sQbau/HBIpUBEo=) |
| 2026-12-04 | Owner claimed via SetOwner | 1610031 | b8e58db0eb7c5e14df244b788087092db3df4fc4ab77b4a1fd455761946a2fcd (base64: uOWNsOt8XhTfJEt4gIcJLbPfT8Srd7Sh/UVXYZRqL80=) |
| 2026-12-04 | Vault funded with 10,000,000 ugnot (10 GNOT) | 1621027 | ae92b0977883e696bb82ac3fc0a2e8deecc8d432708ebddf68e56a026db45fe4 (base64: rpKwl3iD5pa7gqw/wKLo3uzI1DJwjr3faOVqAm20X+Q=) |
| 2026-12-08 | SetCapByName(nym-george123, 1 GNOT/tx, 2 GNOT/day) | 1710422 | 726de7ae593f68e40d9bb426da3852cd6b68404bcdb4e57b83635d7990c00384 (base64: cm3nrlk/aOQNm7Qm2jhSzWtoQEvNtOV7g2NdeZDAA4Q=) |
| 2026-12-08 | PayByName escrow 0.5 GNOT held (escrow 1) | 1711639 | a272fca8cca50448c3a42501ab47589e0933687d10eda5f776b4bf42f8b355d7 (base64: onL8qMylBEjDpCUBq0dYngkzaH0Q7aX3drS/QvizVdc=) |
| 2026-12-08 | ConfirmEscrow(1) released 500,000 ugnot | 1711651 | 32404db007cbad8ad6a0d7b7ca1443de9ec3e92638b24935a8072baf982eaa3f (base64: MkBNsAfLrYrWoNe3yhRD3p7D6SY4skk1qAcrr5guqj8=) |
| 2026-12-08 | Spend 10 GNOT → BLOCKED (exceeds per-transaction cap) | 1711657 | 27ff91bb1a30f36879bed8cf40df36d83df028198805e56e5427e6b9f0117882 (base64: J/+Ruxow82h5vtjPQN822D3wKBmIBeVuVCfmufAReII=) |
| 2026-12-08 | Spend 1 GNOT → allowed (data bundle purchase) | 1711660 | 32989ccbcc35af6f3e778f766b102ce8c762241c6a1cf6d4fefd1bce5d0ac6d8 (base64: Mpicy8w1r28+d492axAs6MdiJBxqHPbU/v0bzl0Kxtg=) |
| 2026-12-08 | Spend 1 GNOT → allowed (second purchase) | 1711663 | e552735006f934e9c984048bb7867f95c76a59690f93b02868918cf5cfdfbe95 (base64: 5VJzUAb5NOnJhASLt4Z/lcdqWWkPk7AoaJGM9c/fvpU=) |
| 2026-12-08 | Spend 1 GNOT → BLOCKED (exceeds daily cap) | 1711667 | d8b3b8d47ec5e8e92cf4fe8dd025ad26a8eb2ab110fe5a4e452bcda64a156873 (base64: 2LO41H7F6Oks9P6N0CWtJqjrKrEQ/lpORSvNpkoVaHM=) |
| 2026-12-08 | Attacker key funded with 200,000 ugnot gas float (dev → attacker, not from the vault) | 1711715 | 5646336dce81ce4792639a5adfa0ac94159c194462fa05c98b0bfa0c4860a876 (base64: VkYzbc6BzkeSY5pa36CslBWcGURi+gXJiwv6DEhgqHY=) |
| 2026-12-08 | Attacker Spend 500,000 ugnot → BLOCKED (no budget set for this agent); attacker vault take 0 ugnot | 1711720 | 09cd008f1eeacb54a1999502b02d7a977a9810eb3353b771a626486c2faac965 (base64: Cc0Ajx7qy1ShmZUCsC16l3qYEOszU7dxpiZIbC+qyWU=) |

Final state read back on-chain (2026-12-08): VaultBalance 7,500,000 ugnot;
TotalFunded 10,000,000; TotalSpent 2,000,000; EscrowedTotal 0; escrow 1
released; budget for `nym-george123` spentToday 2,000,000 of 2,000,000 daily
cap; 8 logged attempts (3 blocked). Attacker balance 84,600 ugnot (the
200,000 ugnot gas float minus its own 115,400 ugnot transaction cost); the
vault paid the attacker 0 ugnot.

Cost line: funding 10 GNOT cost 143,500 ugnot total (4,313,687 gas +
123,500 ugnot storage fee). A blocked spend still pays its own gas: the
refusal is a successful transaction that moves nothing, which is exactly why
it stays on the record.

## How it works

- **Owner** funds the vault (`Fund`, direct user call only: `IsUserCall` +
  `OriginSend` guard) and sets caps per agent (`SetCap`, `SetCapByName`).
  Re-setting caps preserves the day's spend; limits cannot be laundered away.
- **Agent** calls `Spend(amount, purpose)`. Identity comes from the live
  crossing frame (`cur.Previous()` under a `cur.IsCurrent()` guard), never
  from an address parameter. Over-cap spends return `false` with the reason
  and are logged: no panic, because a panicked tx would erase the evidence.
- **Pay by name:** `PayByName("nym-george123", …)` resolves through
  `r/sys/users` (current name only), holds the payment in escrow, and
  releases on `ConfirmEscrow` by the recipient or refunds to the owner after
  the deadline block.
- **The page is the product:** `Render` shows live budget bars, the spend
  log with blocked attempts, a guard report (blocked-by-reason counts),
  escrows, and the library import snippet. User strings are sanitized
  (`sanitize.InlineText` + pipe escape) before they reach a table cell.

Deterministic code owns the safety decision: `caps.CheckSpend` refuses; the
agent only proposes. The refusal path is `Spend` → `CheckSpend` → logged
`Attempt{Allowed: false, Reason: …}`.

## Import the cap library

```go
import caps "gno.land/p/g16740fm9kd28luuktn3g42jfq3r998fm35chclv/agentvault"

b := caps.NewBudget(perTxCap, dailyCap)
caps.RefreshDay(&b, time.Now().Unix())
allowed, reason := caps.CheckSpend(b, amount)
```

The package is pure (no realm state, no chain calls; time is an explicit
input), so the cap logic is unit-testable without a chain.

## Try it in two minutes

No install: open the [live realm page](https://latest.testnets.gno.land/r/g16740fm9kd28luuktn3g42jfq3r998fm35chclv/agentvault/v1)
and read the guard report and spend log: the blocked attempts are the demo.
With `gnokey`:

```bash
REMOTE=https://rpc.onyx.testnets.gno.land:443
REALM=gno.land/r/g16740fm9kd28luuktn3g42jfq3r998fm35chclv/agentvault/v1
gnokey query vm/qeval --remote $REMOTE --data "$REALM.Attempts()"
gnokey query vm/qeval --remote $REMOTE --data "$REALM.BudgetByName(\"nym-george123\")"
```

Run the tests (Gno v1.8.0):

```bash
cd caps && gno test .
cd ../realm && gno test .
```

25 tests pass (10 caps + 15 realm): cap boundaries, day rollover, escrow
release/refund paths, blocked-spend logging, name fallback.

A security audit on 2026-12-08 (see `SECURITY-AUDIT.md`) tightened the
refusal paths: forward-only day rollover (a backward clock can no longer
clear the day's spend), an overflow-safe daily-cap check, effects-first
escrow release, and a 200-byte cap on spend purposes. The suite now runs
25 tests (10 caps + 15 realm), all green. The live realm runs the code
that produced the arc above; the audit fixes are refusal-path tightening
that changes no arc behavior, and the audit file records the delta and
the known limitations (single-key owner, UTC day boundary, bootstrap
claim window) plainly.

## Judging criteria map

| Criterion | Weight | Where it is satisfied |
|---|---|---|
| Technical quality | 40% | Genuine realm + importable package; security-guide hardening (IsCurrent guards, IsUserCall+OriginSend, single-denom GetCoin, sanitized Render) plus a dated security audit with fixes (`SECURITY-AUDIT.md`); 25 passing tests; live on Onyx with real txs |
| User appeal | 20% | Render page is the product: budget bars, guard report, spend log readable with no install |
| Creativity | 20% | Spend-guardrails for AI agents as a Gno realm primitive; pay-by-name escrow via the real name registry |
| Docs and demo | 20% | This README (proof log, real-vs-simulated table, cost line) + demo video opening on the blocked 10× overspend |

## Repo layout

- `realm/`: the AgentVault realm (`vault.gno`, `render.gno`, tests).
  Deployed at `gno.land/r/g16740fm9kd28luuktn3g42jfq3r998fm35chclv/agentvault/v1`.
- `caps/`: the reusable spend-cap package (`caps.gno`, tests).
  Deployed at `gno.land/p/g16740fm9kd28luuktn3g42jfq3r998fm35chclv/agentvault`.
- `SECURITY-AUDIT.md`: the 2026-12-08 audit: findings, fixes with
  regression tests, reviewed-no-change reasoning, known limitations.

Built for the Gnome Tavern Hackathon (Gno.land × DoraHacks) by George Agbe
(georgeonweb3). $0 spent; Onyx testnet only.
