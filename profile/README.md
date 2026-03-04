# latens-zk

Bitcoin carries the deepest wealth signal in crypto. It also runs on a fully transparent chain. That combination creates a problem that no bridge, no wrapped asset, and no existing ZK scheme has cleanly solved: proving a fact about your Bitcoin balance to an on-chain system, without the act of proving it identifying you.

Latens is a verification layer that addresses this directly. It takes a snapshot of the Bitcoin UTXO set at a fixed block height, commits every address balance into a Poseidon Merkle tree, anchors the root on Starknet, and lets any wallet prove inclusion against that root — threshold satisfied, address never revealed.

The on-chain record after a successful verification: a commitment hash, a threshold, a block height, and a timestamp. No address. No balance. No UTXOs. The Bitcoin identity stays entirely off-chain.

---

## This Repository

Everything is in [`latens-zk/core`](https://github.com/latens-zk/core). The indexer that builds the snapshot, the Merkle and Poseidon engine, the FastAPI proof server, the three Cairo contracts, and the Next.js frontend are all there. The design is intentionally monorepo-flat — the full system is understandable in a single pass.

---

## How the System Works

A Bitcoin UTXO snapshot is taken at a specific block height. Balances are aggregated per address, sorted deterministically by address hash, and committed as Poseidon leaf hashes into a binary Merkle tree. The root — a single `felt252` — is published to `StateRootRegistry` on Starknet by an admin call.

From that point, any address that holds Bitcoin in the snapshot can generate a proof. The proof binds three facts together: that the prover knows the preimage of their commitment (`Poseidon(address_hash, salt)`), that their address-balance pair is a genuine leaf in the registered tree, and that their balance meets the declared threshold. All three are re-verified independently by the `BalanceVerifier` contract in Cairo, using the same Poseidon permutation.

The `DaoGate` contract sits on top of `BalanceVerifier` and adds nullifier-based replay prevention, so the same proof cannot be re-submitted to the same DAO or carried across different DAO contracts.

A detailed phase-by-phase trace of every state transition in the system — from snapshot bootstrap through on-chain verification — is in [Execution Flow](https://github.com/latens-zk/core/blob/main/docs/flow.md).

---

## Technical Documentation

**[System Architecture](https://github.com/latens-zk/core/blob/main/docs/architecture.md)**
The four layers: Bitcoin data sourcing, Poseidon-Merkle commitment structure, on-chain anchor contracts, and application surface. Covers how the Poseidon implementation is kept byte-identical between Python and Cairo, how the Merkle direction encoding is mirrored in the contract, and the staged path from trusted prover to full client-side ZK.

**[Cryptographic Specification](https://github.com/latens-zk/core/blob/main/docs/crypto-spec.md)**
Exact parameters for the Hades permutation used throughout the system (`t=3, RF=8, RP=83, alpha=3`, Stark prime `2^251 + 17·2^192 + 1`). Address-to-felt252 encoding, leaf construction, path direction conventions, and formal definitions of the three circuit constraints. The Python and Cairo test vectors that validate cross-system hash compatibility are documented here.

**[Contract Reference](https://github.com/latens-zk/core/blob/main/docs/contracts.md)**
Cairo interfaces, storage layouts, constructor parameters, event schemas, and revert conditions for `StateRootRegistry`, `BalanceVerifier`, and `DaoGate`. Includes the root TTL mechanism (1,008 blocks, roughly one week), the internal `compute_merkle_root` logic, and the full calldata encoding format for `verify_proof`.

**[API Reference](https://github.com/latens-zk/core/blob/main/docs/api.md)**
The FastAPI server endpoints: snapshot generation, live snapshot metadata, witness retrieval, and proof generation. Request and response schemas, error codes, rate limiting design, and the internal pipeline from address input to `starknet_calldata` array.

**[Security Model](https://github.com/latens-zk/core/blob/main/docs/security.md)**
A structured threat analysis covering fake root injection, proof replay, commitment substitution, Merkle path forgery, snapshot staleness abuse, backend address leakage, salt entropy failure, and Merkle ordering ambiguity. Each threat has a mitigation and a residual risk assessment. The known limitations of the current trusted-prover model are stated plainly alongside the production resolution for each.

**[Privacy Model](https://github.com/latens-zk/core/blob/main/docs/privacy.md)**
What each party in the system learns and provably cannot learn: client, backend, Starknet contracts, and chain explorers. Includes an honest accounting of the MVP's calldata privacy gap — `address_hash` appears in transaction calldata and is visible on-chain — along with the unlinkability property for repeated proofs from the same Bitcoin address using different salts.

**[Integration Guide](https://github.com/latens-zk/core/blob/main/docs/integration.md)**
Three integration paths: calling `BalanceVerifier` directly, deploying a `DaoGate`, and querying historical snapshots with `verify_proof_at_height`. Cairo code, frontend TypeScript wiring, satoshi threshold reference tiers, and worked patterns for anonymous lending, tiered airdrop eligibility, cross-chain reputation, and non-membership (compliance) proofs.

---

## Guarantees Worth Stating Explicitly

**Correctness is on-chain, not in the backend.** The backend runs constraint checks before producing calldata, but those checks are re-run independently by the Cairo verifier. A misconfigured or malicious backend cannot produce calldata that passes `BalanceVerifier` if the underlying Bitcoin constraints aren't satisfied.

**The same block height always produces the same Merkle root.** Snapshot construction is deterministic: lexicographic sort by address hash, same Poseidon constants, same padding rules. Anyone with access to the Bitcoin UTXO set can independently reproduce any registered root.

**Proofs age out.** Roots older than 1,008 Bitcoin blocks are rejected by `BalanceVerifier`. An address that emptied its wallet cannot re-use a proof generated before the transfer. Applications with tighter freshness requirements can deploy with a smaller TTL.

**Cross-DAO replay is structurally prevented.** The nullifier hash in `DaoGate` encodes the DAO's own contract address. The same proof submitted to a different `DaoGate` produces a distinct nullifier — the two memberships are independent, and neither reveals anything about the other.

---

## The Proving Model, Stated Plainly

The current build is a trusted-prover architecture. The backend verifies circuit logic in Python and returns calldata. There is no cryptographic ZK proof in the strict sense — the prover is trusted not to fabricate witnesses. The on-chain verifier enforces consistency, not soundness independent of the prover.

The architecture is designed so this assumption is isolated to one component. The `BalanceVerifier` interface does not change when the prover changes. The planned path:

| Stage | What changes |
|---|---|
| Current | Backend verifies in Python; returns calldata |
| S2 | TEE-hosted prover; address never logged; TLS attestation on witness delivery |
| S3 | Noir circuit compiled to WASM; prover runs in browser; Garaga SNARK verifier on-chain |

Protocols building on `BalanceVerifier` today are not affected by these transitions.

---

## Minimal Integration

```cairo
let verified = IBalanceVerifierDispatcher { contract_address: verifier_address }
    .verify_proof(address_hash, salt, balance, merkle_path, commitment, 100_000_000);
assert(verified, 'Proof of ≥ 1 BTC required');
```

Full ABI, struct definitions, nullifier design, and frontend wiring are in the [Integration Guide](https://github.com/latens-zk/core/blob/main/docs/integration.md).

---

MIT License · [`latens-zk/core`](https://github.com/latens-zk/core)
