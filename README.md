# Aicent Stack — Docs

A curated index of the reading line. Every entry below is a pointer: a title, a date, a short description, and a link to the full article at [blog.aicent.com](https://blog.aicent.com). No full texts are mirrored here.

The active line of this organization is the **two-pillar protocol**:

- **RTTP** (Resonant Time Transfer Protocol) — `rttp://` — [rttp.com](https://rttp.com) — IANA Provisional CRI Scheme Number 27
- **IQA** (Identity Quality Assurance) — `iqa://` — [iqa.org](https://iqa.org) — IANA Provisional CRI Scheme Number 28

The combined specification is [`draft-li-rttp-iqa-addressing-04`](https://datatracker.ietf.org/doc/draft-li-rttp-iqa-addressing/) (54 pp., 2026-12-20, TXT sha256 `c2df169d67bf7a0688c5fbd1a2fac852511639f33d2e52b3863536792d678992`), an independent submission under ISE review. It is not an IETF standard. Revision -03 (44 pp., 2026-11-21) remains a submitted historical snapshot.

One sentence carries the division of labor:

> rttp resolves where & when; iqa states whether — and where the two agree, action begins.

## The index

| Folder | What it holds | Echoes |
| :--- | :--- | :--- |
| [`naming/`](naming/) | Where each of the sixteen pillar names comes from, plus the landscape piece that froze the narrative | The sixteen pillar sites, AICENT-000..015 |
| [`reading-the-draft/`](reading-the-draft/) | Article-by-article readings of the merged specification and the threads around it | The I-D, rttp.com and iqa.org foundations pages |
| [`conformance/`](conformance/) | The conformance runs, the lab, and the sealed run records | [`Aicent-Stack/conformance`](https://github.com/Aicent-Stack/conformance) and [iqa.org/conformance/](https://iqa.org/conformance/) |
| [`doctrine/`](doctrine/) | The design doctrine of the two pillars: derivation, leases, the envelope, the security ledger | rttp.com and iqa.org |
| [`field-notes/`](field-notes/) | The industry as it happens: protocols, registries, incidents, and the wire | The broader agent-protocol landscape |

## Vertical scenarios & open verification (2026-12-22)

The two pillars are the horizontal base; the other sites and pillar lines are vertical scenarios. Each live scenario is one `xxx/*` scoped key delegated by an Organ Authorization credential under one root epoch (`2026-12`) and one root fingerprint (`f8374788dde0036a`). The complete index is at [iqa.org/landings/](https://iqa.org/landings/); every live case is a demonstration sample, not an operated business.

| scenario | status | scope | public entry |
| :--- | :--- | :--- | :--- |
| AZULI — open root verification station | LIVE | root directory | [azuli.com](https://azuli.com/) · [verify](https://azuli.com/verify) · [materials](https://azuli.com/materials/index.json) |
| Aicent Compute — per-task metered inference | LIVE | platform receipt | [compute.aicent.com](https://compute.aicent.com/) · [verify](https://compute.aicent.com/verify/) |
| Carbon footprint — two editions, one scoped key | LIVE | `meter/*` | [tanzuji.com/Demo/](https://tanzuji.com/Demo/) · [verify](https://demo.tanzuji.com/meter/verify.php) |
| GTIOT — one machine, one code | LIVE | `robot/*` | [robot.gtiot.com](https://robot.gtiot.com/) · [verify](https://robot.gtiot.com/verify) |
| iqa-mcp — attestation primitives as MCP tools | LIVE | tools | [iqa.org/MCP/](https://iqa.org/MCP/) |
| RPKI — declared route-origin authorization state | LIVE | `rpki/*` | [roa.rpki.com](https://roa.rpki.com/) · [verify](https://roa.rpki.com/verify) |
| CMTN — tenant hosting declaration | LIVE | `cmtn/*` | [cmtn.com/seal/](https://cmtn.com/seal/) · [verify](https://cmtn.com/seal/verify) |
| tanzuji.org — standard and method declaration | LIVE | `tanzuji-org/*` | [tanzuji.org/seal/](https://tanzuji.org/seal/) · [verify](https://tanzuji.org/seal/verify) |
| SASCAR — sealed evidence for a vehicle state change | PLANNED | — | [sascar.com](https://sascar.com/) — direction only, no live deployment and no receipt exists yet |
| ZCMK — sealed clearing record for compute settlement | PLANNED | — | [zcmk.com](https://zcmk.com/) — direction only, no live deployment and no receipt exists yet |

Five public Organ Authorization credentials are listed in the [AZULI material directory](https://azuli.com/materials/index.json): `robot-2026-12-22-01` (`robot/*`), `rpki-2026-12-22-01` (`rpki/*`), `meter-2026-12-21-01` (`meter/*`), `cmtn-2026-12-22-01` (`cmtn/*`) and `tanzuji-org-2026-12-22-01` (`tanzuji-org/*`). The station holds public bytes only: no private key, no signing, no grading, no callback. Each scene's own verifier remains canonical; the four-step offline verification is specified in [draft-li-rttp-iqa-addressing-04](https://datatracker.ietf.org/doc/html/draft-li-rttp-iqa-addressing-04) (§8.2.1, §8.2.2 and §6.5), an Independent Submission under ISE review, not an IETF standard. No entry above asserts standardization, adoption, or joint ownership, and no trademark mark is carried here.

Technical field note: [Offline-verifiable route-origin authorization state — the `rpki/*` scoped seal](field-notes/rpki-scoped-state-record.md) describes the evidence gap, the four-step offline chain, the public credential, and the demonstration boundary.

## House rules

- Pointers only. The articles live on the blog; this repository holds no copies.
- English entries; each links both the English and the Chinese version of the piece where one exists.
- No new claims are made in this repository. Facts belong to the sealed artifacts they came from.
