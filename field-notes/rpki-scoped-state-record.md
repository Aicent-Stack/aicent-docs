# Offline-verifiable route-origin authorization state: the `rpki/*` scoped seal | Aicent Stack

23 Dec 2026 · Technical field note · Working demonstration at [rpki.com](https://rpki.com/) and [roa.rpki.com](https://roa.rpki.com/)

## The gap

RPKI binds an IP prefix to the autonomous system allowed to originate it. A relying party fetches resource certificates and route origin authorizations, validates them, and hands routers a validated origin: valid, invalid, or not found. For routing itself this works, because the router trusts its local relying party.

The gap appears when the question is evidence rather than routing. An auditor, regulator, or incident investigator asks: for this prefix at that moment, what was the authorization state, and which object was it based on? Today the answer comes from a relying-party cache or a third-party archive, so the reader must trust one more online source to reconstruct the claim. A valid state is not the same as a recheckable state.

This note describes a separate layer, not a replacement for RPKI. It asks how a stated authorization state can be carried as deterministic bytes and recomputed offline by anyone who holds them.

## What is sealed

A root-authorized `rpki/*` scoped Ed25519 key signs one declared state record. The canonical record binds five public fields: the prefix (from a documentation range), the declared origin AS, the authorization state (valid, invalid, or not-found), the ROA object reference (a sample digest), and the declaration time in UTC. The record also carries the credential serial, root epoch, the scoped key fingerprint, a nonce, the Ed25519 signature, and an `iqa://` address derived from the signed bytes.

The root public key is `80d93f1f86f0c5ce2d96cb6b8de758db749fcc3eaea5e6fab74b09a10507fd08` (root fingerprint `f8374788dde0036a`, root epoch `2026-12`). The Organ Authorization credential for this scope is `rpki-2026-12-22-01`, with scoped public key `d52806b11e3676efd638944b1ef038a0302be9de0cccafaf7931430734c64bc5`, scoped fingerprint `d0c27d59ec7afe1d`, valid from `2026-12-22T00:00:00Z` to `2027-06-22T00:00:00Z`. The public material is at [azuli.com/materials/rpki-2026-12-22-01.json](https://azuli.com/materials/rpki-2026-12-22-01.json) and indexed at [azuli.com/materials/index.json](https://azuli.com/materials/index.json).

A scoped key is an input to a signature, not a new authority. It is bound to the root by a credential with a declared scope and validity window; the root private key never leaves its signing host. A recorded seal proves that the declaration was signed inside that scope during that window and has not been altered. It says nothing about who allocated the prefix, or whether the state came from a real RPKI repository.

## Four offline steps

1. The root public key verifies the Organ Authorization credential's Ed25519 signature.
2. The scope, the scoped key fingerprint, and the subject gate the record; a subject outside `rpki/*` is refused.
3. The scoped public key verifies the canonical record's Ed25519 signature.
4. The `iqa://<sha256(canonical_record)[:32]>.forge.iqa` address is re-derived from the exact signed bytes.

Any failed step is a refusal (fail closed). The verifier makes no callback to the issuer, a relying party, or any online service. The four steps follow §8.2.1, §8.2.2, and §6.5 of [`draft-li-rttp-iqa-addressing-04`](https://datatracker.ietf.org/doc/html/draft-li-rttp-iqa-addressing-04) (54 pp., 2026-12-20, TXT sha256 `c2df169d67bf7a0688c5fbd1a2fac852511639f33d2e52b3863536792d678992`), an Independent Submission under ISE review, not an IETF standard. The two schemes are `rttp://` (IANA Provisional, CRI 27) and `iqa://` (IANA Provisional, CRI 28), both submitted and under review.

## Try it and recheck it

Declare a sample state at [roa.rpki.com](https://roa.rpki.com/), copy the returned sealed record, and paste it into [roa.rpki.com/verify](https://roa.rpki.com/verify). The same four steps can be recomputed from public bytes alone at the [AZULI open root verification station](https://azuli.com/verify), which is a convenience layer rather than the authority and holds no private key. The public-side declaration and verification program, its credential, the root public key, and a verified sample receipt are in [`Aicent-Stack/rpki`](https://github.com/Aicent-Stack/rpki) under `runtime/`; the early Aicent Stack narrative in that repository remains frozen in `archive/`.

## Boundary

This is a working demonstration on sample inputs, not a relying party. It does not issue real ROAs, does not act as a trust anchor, does not verify prefix allocation, and does not touch live routing. A seal proves only that a declaration was signed inside a scoped key's authority and has not been altered; it does not certify a network, an operator, or compliance with any regime. No standardization, adoption, or joint ownership is claimed, and the site carries no trademark mark.
