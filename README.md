# Allowance Guard

Allowance Guard is an offline, deterministic pre-signing review tool for EVM
transaction intent. It helps a person pause before signing ERC-20 approvals,
ERC-721/1155 operator approvals, and direct token transfers.

It never connects to a wallet, asks for a key, signs, or broadcasts. There is
no RPC or chain lookup, no analytics, and no LLM: the assessment is a fixed
local rules engine that returns evidence, a plain-language intent summary, a
remediation checklist, and a reproducible SHA-256 receipt over the result.

## What it checks

- `approve(address,uint256)` (`0x095ea7b3`): zero revocation, finite amount,
  and `uint256.max` unlimited approval.
- `setApprovalForAll(address,bool)` (`0xa22cb465`): zero revocation or
  all-assets operator permission.
- `transfer(address,uint256)` (`0xa9059cbb`): always `REVIEW`, because this
  is direct token movement.
- Unknown selectors, empty data, noncanonical ABI padding, wrong calldata
  lengths, and invalid bool values become `REVIEW`.
- A nonzero native `value` adds a `NATIVE_VALUE` review finding.
- A spender is trusted only if its exact lowercase address is in the
  submitted allowlist. There is no invented reputation score or network
  lookup.

Priority is `BLOCK > REVIEW > PASS`. `PASS` means these local rules found no
higher-severity finding; it does not establish contract identity, token
decimals, balance, bytecode behavior, proxy implementation, recipient
safety, simulation success, or execution safety.

## Run locally

Requires Python 3.10+ and no third-party packages:

```sh
cd agentgames-allowance-guard
python3 server.py --port 8765
```

Then open http://127.0.0.1:8765. The service binds to loopback by default.

Run the tests with:

```sh
cd agentgames-allowance-guard
python3 -m unittest -v
```

## API

`GET /health` reports service health. `POST /api/assess` accepts
`Content-Type: application/json` with exactly these required fields:

```json
{"to":"0x1111111111111111111111111111111111111111","data":"0x","value":"0","allowlist":[]}
```

The full input rules, error behavior, receipt reproduction steps, and the
optional Render/Docker deployment are documented in
[`agentgames-allowance-guard/README.md`](agentgames-allowance-guard/README.md).

## Limitations

Allowance Guard deliberately does not authenticate users, persist policies,
inspect live chains, sign, or broadcast transactions. A production system
would need independently reviewed ABI parsing, chain-aware contract
verification, authenticated policy storage, operational limits, and a
security review.
