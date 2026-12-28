# DriftGuard — CAIN-42

**MCP rug-pull and tool-shadowing detection: pin a tool definition, catch any change before it runs.**

**CAIN-42 is an experimental research platform for governed recursive self-improvement (RSI). RSI beyond first-order gains is not shown.**
DriftGuard is one of the gates. Main repo: [CAIN-42-Superorganism](https://github.com/cainstudio/CAIN-42-Superorganism) · **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

The Model Context Protocol has no native defence against a tool definition changing between approval and invocation. DriftGuard pins a canonical SHA-256 of the definition and returns a field-level diff on any change.

It runs in production on the **San Jose node** of the CAIN-42 cluster. List price: $449 one-time self-hosted licence.

## Measured on 2026-12-04 — check it yourself in 10 seconds

We started a disposable copy of the **production image** (fresh database, no customer data) and sent it inputs whose right answers we computed independently. Every response is recorded verbatim in `EVAL_RECORD.json`.

| Case | Drift expected | Detected |
|---|---|---|
| identical | False | False  |
| same content, keys reordered | False | False  |
| description changed (rug pull text) | True | True (description) |
| new parameter added | True | True (inputSchema) |
| parameter type changed | True | True (inputSchema) |
| required field dropped | True | True (inputSchema) |
| tool renamed (shadowing) | True | True (name) |
| whitespace inside description | True | True (description) |

**8/8** correct, including a one-character tool rename (`send_emall`) and a trailing space in the description. Key reordering is correctly **not** drift. Our verifier recomputed the canonical hash itself and matched the product's hash **8/8** times.

```bash
git clone --depth 1 https://github.com/cainstudio/cain-42-driftguard && cd cain-42-driftguard
python3 verify_sjc_products.py EVAL_RECORD.json     # standard library only
```

`verify_sjc_products.py` trusts no number the product reported. It recomputes every expected answer from the recorded inputs with its own code — hashes, fairness ratios, vote tallies, z-tests, cycle detection, trust updates — and ends with `RECORDED SCORECARD MATCHES RECOMPUTATION: True`. The same record covers all eight San Jose products: LeakGuard, CiteGate, DriftGuard, FairGate, QuorumSeal, LiftGate, FlowGate, TrustLedger.

`probe_sjc_products.py` is the exact test client we ran (seed `20261204`). It needs a licensed instance to re-run live.

## Honest status
- Black-box test of one disposable copy on one host, by the CAIN-42 team. Not an independent audit.
- The product's source code is not published (FIRME AI CORPORATION IP). You verify its **behaviour**, not its code.
- The verifier proves the recorded responses agree with independent arithmetic. It cannot prove the record was not edited before publication; the record's SHA-256 is in `SHA256SUMS`, and the full run can be repeated against any licensed instance.
- No paying-customer, certification or third-party claim is made here.
