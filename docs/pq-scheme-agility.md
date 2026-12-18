# Post-Quantum Scheme Agility

---

## TL;DR

EIP-8130's current canonical set has no post-quantum authenticator. Its extensibility story is architectural: anyone can deploy an `IAuthenticator`, and since PR [#12204](https://github.com/ethereum/EIPs/pull/12204) (Aug 19) the activation question has an answer. On a base layer the enshrined canonical set changes only through a hard fork; other chains may extend it through the companion ERC; and a permissive chain can accept a non-canonical PQ authenticator on the transaction path within `MAX_AUTHENTICATION_GAS`, at metered rather than enshrined cost. "No hard fork required" is therefore false for L1 canonical status. Its sibling EIP-8430 is secp256k1-only on its own; a PQ signature reaches it only through the EIP-8130 integration, and open draft EIP-8388 would extend the same Keystore authentication to EIP-1559 and EIP-2930 transactions.

The most important comparison correction is EIP-8202. Its current canonical draft does **not** contain P-256 or Falcon-512. It defines secp256k1 plus `SCHEME_EPHEMERAL_K1`, a Merkle-committed sequence of single-use secp256k1 keys that the proposal describes as quantum-safe against retrospective key recovery. EIP-8141 takes another path: since December 5 a signature is proven in a `PROOF` frame by a pure-context verifier named by address, with a protocol leanSPHINCS verifier and any contract usable for other schemes, and the EIP-8288 aggregation sibling has been deferred past Hegotá.

## 1. EIP-8130: an extension point, not a PQ scheme

EIP-8130 separates authentication from authorization through one interface:

```solidity
interface IAuthenticator {
    function authenticate(bytes32 hash, bytes calldata data)
        external view returns (bytes32 actorId);
}
```

The base transaction does not need a new field for every signature algorithm. A new verifier can use the same `authenticator || data` encoding and return its own `actorId` derivation.

There are two adoption tiers:

1. **Deploy and register.** Contract deployment is permissionless, and an account admin can register the authenticator. It is always usable from EVM execution, such as a recovery flow, through any Keystore consumer.
2. **Permissive transaction path.** On a chain with a permissive acceptance policy, the authenticator can authenticate EIP-8430 transactions directly if its `STATICCALL` returns within `MAX_AUTHENTICATION_GAS` (suggested 100,000). That cap matters for PQ schemes with large keys and expensive verification.
3. **Canonical status.** Enshrined at constant cost on every native consumer: by hard fork on L1, by companion ERC elsewhere.

Because actors reference authenticators by address, an account adopts a newly canonical scheme by authorizing a new actor, with no migration or address change. The companion ERC is still not numbered.

## 2. What EIP-8130 does not yet provide

- **No canonical PQ algorithm.** The set contains k1, p256, passkey, and delegate.
- **No PQ wire format or `actorId` rule.** A future authenticator specification must define both.
- **No aggregation primitive.** Each transaction is authenticated independently.
- **No committed PQ gas schedule.** A non-canonical PQ authenticator must fit under `MAX_AUTHENTICATION_GAS`; a canonical one would need its own enshrined constant.
- **No fast L1 path to canonical PQ.** The process is now defined, but it is a hard fork.

Open extension EIP-8388 would let EIP-1559 and EIP-2930 transactions authenticate through the Keystore, so a future PQ actor could sign ordinary transaction types too. The first public experiment pairing the Keystore with PQ aggregation came from outside the EIP: sm-stack's November 2 [OP Stack proof of concept](https://ethresear.ch/t/its-time-to-scale-the-trust-eip-8288-on-op-stack/26208) for EIP-8288 runs on EIP-8130 and EIP-8430 and adds a "statement authenticator" whose actors bind a proving program's verifying key, a key, and a format tag, so the PQ signature stays out of the transaction and only aggregated statements reach the chain. It is a prototype, not a canonical authenticator.

`DEFAULT_EOA_REVOKED` is useful preparation, not cryptography. New and imported accounts do not retain an implicit secp256k1 self-actor unless they explicitly add one, which avoids accidentally leaving a classical fallback after a wallet chooses another authenticator.

## 3. EIP-8202: ephemeral secp256k1 in the current draft

EIP-8202's current `master` text defines two schemes:

| ID | Scheme | Mechanism |
|---|---|---|
| `0x00` | `SCHEME_SECP256K1` | Standard ECDSA with legacy address derivation |
| `0x01` | `SCHEME_EPHEMERAL_K1` | A Merkle root commits to single-use secp256k1 public keys; the account nonce selects the next leaf |

The ephemeral witness includes the Merkle root, one recoverable ECDSA signature, and a 20-level Merkle proof. The public key is recovered from the signature. The draft gives a 737-byte witness, a 43,008-gas calldata overhead relative to ordinary ECDSA under its uniform calldata floor, and a 5,000-gas scheme surcharge. A depth-20 tree supports `2^20` transactions before migration to a new account or scheme.

The security claim is specific. Once transaction `i` lands, learning its private key does not authorize nonce `i + 1`; an attacker would have to recover the unrevealed next public key from its Keccak-256 leaf. The draft still acknowledges a mempool exposure window: an attacker capable of breaking ECDSA within one block time could race the pending transaction.

P-256 and Falcon-512 appeared during PR #11438's development and in its original PR description, but the final merged commit removed both. They are listed only as possible future `scheme_id` additions. New IDs require a distinct EIP and protocol implementation, even though the outer envelope need not change.

## 4. EIP-8141 and EIP-8288

EIP-8141 dropped its outer signature list on December 5 (PR #12714). A transaction now proves each signature in a `PROOF` frame whose verifier, named by address, runs in a pure context that cannot read state; VERIFY code checks the proven claim with `HASCLAIM`. The protocol ships secp256k1 and leanSPHINCS verifiers at provisional devnet addresses (a P256 one was removed December 11), and leanSPHINCS was sized to fit the 100,000-gas `MAX_VERIFY_GAS`; forum measurements in December show LMS and SLH-DSA contract verifiers do not. The rationale rejects verifiers that return the key they authenticate, so EIP-8141 deliberately does not adopt EIP-8130's `IAuthenticator` shape, though the account-level keystore idea drew support at the December 15 PQAI call. ACDE #251 (December 17) left proposed native SLH-DSA, ML-DSA-44, and P-384/P-521 verifiers out of Hegotá by default and made a Keccak-f permutation opcode (EIP-8563) default-in as a cheaper primitive for hash-based contract verifiers, pending a final decision at the next call. The signing hash grew to 40 bytes to match leanSPHINCS' 160-bit security.

[PR #12011](https://github.com/ethereum/EIPs/pull/12011) had proposed a consensus scheme registry and closed without merging on July 29; verifiers named by address replace that idea.

EIP-8288 targets a different problem: aggregating PQ signatures and STARK proofs. It merged as a Draft on September 9 (PR #11772), and its dependency frame became mode `5` after proof frames took `3`; at the December 15 PQAI call it was moved to a fork after Hegotá. EIP-8397 (merged October 14) added an `authenticate(digest, proof) -> key_id` scheme, EIP-8130's interface without a canonical set, but it plugged into the signature list that no longer exists. Neither is deployed.

EIP-8175's current draft defines secp256k1 and Ed25519. Draft PR #11431 proposes Falcon-512, but it is not merged.

## 5. Comparison

| Proposal | Current draft's PQ mechanism | Adding another scheme | Aggregation |
|---|---|---|---|
| EIP-8130 | None in the canonical set | Deploying is permissionless; permissive chains accept it within a gas cap; canonical status takes a hard fork on L1 | None specified |
| EIP-8141 | leanSPHINCS protocol verifier in a `PROOF` frame; other schemes as pure contract verifiers | Any contract verifier by address; protocol verifiers by network upgrade | EIP-8288 aggregation, deferred past Hegotá |
| EIP-8175 | None; secp256k1 and Ed25519 only | New protocol signature type; Falcon-512 is an open draft PR | None specified |
| EIP-8202 | `SCHEME_EPHEMERAL_K1`, based on single-use Merkle-committed ECDSA keys | A distinct EIP registers another `scheme_id`; no envelope redesign | None specified |
| Tempo-like gist | None; secp256k1, P-256, and WebAuthn | Transaction-format change and client activation | None specified |

This table describes draft specifications, not deployed support.

## 6. What would change the assessment

The EIP-8130 analysis would materially change if any of the following lands:

- a numbered companion ERC with immutable canonical authenticator definitions;
- a concrete PQ authenticator with wire format, `actorId` derivation, test vectors, and gas analysis showing it fits `MAX_AUTHENTICATION_GAS`;
- a hard-fork proposal adding a PQ scheme to an L1 canonical set;
- a signature aggregation or proof-compression proposal for the Keystore path.

Until then, the accurate summary is: EIP-8130 has an interface and a defined governance path for a future PQ authenticator, not a PQ scheme or an aggregation system.

## Summary

EIP-8130 avoids baking algorithm-specific fields into any transaction envelope, which is useful scheme agility. Its direct path is permissionless only on permissive chains and only within a gas cap; canonical membership on L1 is fork-paced. EIP-8202 currently offers a concrete but unusual hash-based migration strategy through single-use secp256k1 keys, not Falcon-512. EIP-8141 offers programmable verification, permissionless EIP-8397 authenticators, and a merged aggregation draft. None of these proposals is active on Ethereum mainnet, and their different uses of “post-quantum” should not be treated as equivalent.
