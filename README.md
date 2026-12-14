# SLA Sentinel

SLA Sentinel attests SaaS uptime claims on-chain: validators fetch the vendor's public status page and reach consensus on SLA_MET, SLA_BREACHED or UNVERIFIABLE, creating a neutral record for SLA credit disputes.

## Contract
- Network: GenLayer Studio Next (chain 61997), RPC https://studio-dev.genlayer.com/api
- Address: `0x684A6b7dA1e636c3Eb3144784a0322a1043857b8`
- Explorer: https://explorer-studio-dev.genlayer.com/address/0x684A6b7dA1e636c3Eb3144784a0322a1043857b8
- Source: `contracts/`

## Methods
- `attest(status_url, claim)` write
- `get_attestation(idx)` / `get_count()` view

## Deploy
```bash
npm install genlayer-js
node deploy.mjs   # reads code, estimates fees (600/600 timeunits), deployContract, waits FINALIZED
```
Note: pin the runner header exactly as in the source; `py-genlayer:test/latest` are rejected.

## Expected verification result
Demo reads the live contract: records = 1, latest verdict `SLA_MET` for githubstatus.com.

## Trust model
Validators independently fetch the authoritative evidence and run the LLM
judgment; consensus is on a closed label only (leader/validator via
`gl.vm.run_nondet_unsafe`). External content is fenced as untrusted data to
resist prompt injection. The verdict + evidence URL are stored on-chain.
