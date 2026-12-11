# Dystopiq

Dystopiq builds post-quantum hybrid smart accounts (ECDSA + ML-DSA-44, NIST FIPS 204) for Elysium, the Hyperliquid L2 by Kinetiq. Every account keeps a single deterministic address across key rotations, verifies ML-DSA-44 signatures directly on-chain without precompiles, and supports optional daily-limited classic transfers, scoped expiring session keys, and delayed guardian recovery.

## Repositories

| Repository | What It Proves |
| --- | --- |
| [dystopiq-quantum/dystopiq](https://github.com/dystopiq-quantum/dystopiq) | Full protocol live on Elysium Mainnet (Chain ID 99901, `v0.3.0`) with 44 contract tests, Anvil deploy + SDK end-to-end tests in CI, and verified deployment addresses. |
| [dystopiq-quantum/mldsa-evm](https://github.com/dystopiq-quantum/mldsa-evm) | Standalone EVM ML-DSA-44 verifier and SHAKE128/256 with NIST ACVP FIPS 204 conformance, FIPS 202 vectors, differential fuzzing against `@noble/post-quantum`, and CI gas benchmarks. |
| [dystopiq-quantum/dystopiq-security](https://github.com/dystopiq-quantum/dystopiq-security) | Threat model, formal account invariants, stateful Foundry invariant tests (5/5 passing in CI), and Slither static analysis report + triage. |
| [dystopiq-quantum/quantum-exposure](https://github.com/dystopiq-quantum/quantum-exposure) | Reproducible EVM RPC scanner measuring addresses with exposed secp256k1 public keys and their current native balances, with checkpoint/resume tests in CI. |
| [dystopiq-quantum/dystopiq-web](https://github.com/dystopiq-quantum/dystopiq-web) | Dystopiq static website, role-based app interface, documentation, proof page, and zero-dependency Node.js server verified in CI. |

## Links

- Website: https://dystopiq.xyz
- X: https://x.com/Dystopiq_
- Documentation: https://github.com/dystopiq-quantum/dystopiq#readme
- Security & Threat Model: https://github.com/dystopiq-quantum/dystopiq-security
