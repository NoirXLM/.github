# NoirXLM

**Private transfers on Stellar, powered by Noir and UltraHonk proofs.**

NoirXLM is an open-source research and MVP ecosystem for a depth-20 BN254 Poseidon2 shielded pool on Stellar/Soroban. It separates the cryptographic circuit, smart contracts, relayer infrastructure, and wallet experience into independently buildable repositories.

## Repositories

| Repository | Purpose |
| --- | --- |
| [`noirxlm`](https://github.com/NoirXLM/noirxlm) | Monorepo containing the Noir circuit, Soroban pool contract, original frontend, and deployment documentation |
| [`noirxlm-backend`](https://github.com/NoirXLM/noirxlm-backend) | Standalone Express.js relayer, Soroban event indexer, SQLite store, and Merkle proof server |

## Architecture

```mermaid
flowchart LR
    Browser[Freighter + WASM Prover] -->|Commitment| Pool[Soroban ShieldedPool]
    Pool -->|ShieldEvent| Indexer[Backend Event Indexer]
    Browser -->|Merkle path request| Backend[Express Relayer API]
    Browser -->|UltraHonk proof| Backend
    Backend -->|Simulate + sign + submit| Pool
    Pool -->|Cross-contract verification| Verifier[UltraHonk Verifier]
```

## Protocol

- BN254 scalar field
- Poseidon2 width `3` for 2-to-1 Merkle commitments
- Poseidon2 width `2` for nullifiers
- Depth-20 incremental Merkle tree
- Noir withdrawal circuit with UltraHonk proofs
- Soroban ShieldedPool with a circular root buffer and persistent nullifier storage
- Express.js relayer for simulation, signing, submission, and Merkle inclusion proofs

## Project Status

NoirXLM is an MVP and research project, not an audited production privacy system.

Before Testnet or mainnet use:

- Verify exact Noir and Soroban Poseidon2 constants and field encodings.
- Compile the Noir circuit and generate the verification key.
- Deploy and test the audited UltraHonk verifier contract.
- Match the contract event topics and `unshield` argument order exactly.
- Complete independent cryptographic, contract, and operational security reviews.

## Contributing

Contributions are especially welcome in:

- Poseidon2 parameter alignment and cross-language test vectors
- Noir withdrawal constraints and witness generation
- Soroban storage, Merkle, fee, and verifier behavior
- Event indexing and database synchronization
- Relayer simulation, confirmation, retry, and security controls
- Frontend wallet and Web Worker proof workflows
- Testing, documentation, deployment automation, and privacy review

Read each repository's `CONTRIBUTING.md` and `SECURITY.md` before submitting changes. Do not report exploitable cryptographic or key-handling defects through public issues.

## Wave Program

Maintainers use scoped GitHub issues for sprint cycles. Issues may cover bug fixes, features, documentation, tests, cryptographic validation, security hardening, infrastructure, and developer experience.

## Security Notice

Losing a secret note prevents recovery of the corresponding shielded deposit. A relayer may observe timing and destination metadata and must not be treated as a cryptographic custodian.
