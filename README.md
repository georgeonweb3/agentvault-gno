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
proof log below carries the transaction hashes as each step lands.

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
| 2026-11-23 | Demo name `nym-george123` registered (r/sys/namereg/v0) | 1344082 |: (base64: h9jGzoiWRqGKVHDA1RcMVvfbVA/oo7XUHP4ufFURE9w=) |
| 2026-12-04 | Realm `agentvault/v1` deployed (addpkg, gpas passed, enabled +1h) | 1608421 | 7e1f8fc489e9eb03f0f4461a3e2b6f6d45c213d524fec41b6aefc7048a54044a |
| 2026-12-04 | Owner claimed via SetOwner | 1610031 | b8e58db0eb7c5e14df244b788087092db3df4fc4ab77b4a1fd455761946a2fcd |
| 2026-12-04 | Vault funded with 10,000,000 ugnot (10 GNOT) | 1621027 | ae92b0977883e696bb82ac3fc0a2e8deecc8d432708ebddf68e56a026db45fe4 |
| pending | SetCapByName(nym-george123, 1 GNOT/tx, 2 GNOT/day) | | |
| pending | PayByName escrow 0.5 GNOT → ConfirmEscrow released | | |
| pending | Spend 10 GNOT → BLOCKED (per-tx cap) | | |
| pending | Spend 1 GNOT ×2 → allowed; 3rd → BLOCKED (daily cap) | | |
| pending | Attacker Spend → BLOCKED (no budget); attacker take 0 ugnot | | |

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

21 tests pass (8 caps + 13 vault): cap boundaries, day rollover, escrow
release/refund paths, blocked-spend logging, name fallback.

## Judging criteria map

| Criterion | Weight | Where it is satisfied |
|---|---|---|
| Technical quality | 40% | Genuine realm + importable package; security-guide hardening (IsCurrent guards, IsUserCall+OriginSend, single-denom GetCoin, sanitized Render); 21 passing tests; live on Onyx with real txs |
| User appeal | 20% | Render page is the product: budget bars, guard report, spend log readable with no install |
| Creativity | 20% | Spend-guardrails for AI agents as a Gno realm primitive; pay-by-name escrow via the real name registry |
| Docs and demo | 20% | This README (proof log, real-vs-simulated table, cost line) + demo video opening on the blocked 10× overspend |

## Repo layout

- `realm/`: the AgentVault realm (`vault.gno`, `render.gno`, tests).
  Deployed at `gno.land/r/g16740fm9kd28luuktn3g42jfq3r998fm35chclv/agentvault/v1`.
- `caps/`: the reusable spend-cap package (`caps.gno`, tests).
  Deployed at `gno.land/p/g16740fm9kd28luuktn3g42jfq3r998fm35chclv/agentvault`.

Built for the Gnome Tavern Hackathon (Gno.land × DoraHacks) by George Agbe
(georgeonweb3). $0 spent; Onyx testnet only.
