# Panelv4 — AI Product Builder

![Panelv4 — AI Product Builder](assets/banner.png)

I build intelligent products, agentic systems, experimental technology and developer tools. My work spans Python, TypeScript, Kotlin/Android, deterministic rule engines, neural-signal research prototypes and application security.

[Portfolio](https://panelv4.github.io/) · [OpsPilot demo](https://opspilot-brown-five.vercel.app/) · [GitHub](https://github.com/Panelv4)

## Featured work

| Project | What is implemented | Status and verification |
| --- | --- | --- |
| [TIP](https://github.com/Panelv4/TIP) | Android spatial computing with Camera2, OpenCV visual odometry, MediaPipe hand tracking and a permission-controlled spatial agent. | Kotlin/Android prototype. Android CI passes; physical-device tracking, latency and model redistribution terms still need validation. |
| [Project-life / HandTrace](https://github.com/Panelv4/Project-life) | Two-device stereo hand capture, camera calibration, reconstruction, session export and virtual interaction. | Kotlin/Android research prototype. CI builds and tests pass; no physical two-device measurement is claimed. |
| [Nayaya](https://github.com/Panelv4/Nayaya) | Deterministic Rules-as-Code legal analysis: statute packs, exhaustive fact-space checks, amendment impact and a citizen-case portal prototype. | Python standard-library engine plus Flask portal. 83 library tests and 142 portal tests passed in this audit; encoded law is unreviewed and not legal advice. |
| [neurocore](https://github.com/Panelv4/neurocore) | Synthetic neural-signal simulation, processing, feature extraction and machine-learning experiments through NSC and NeuroCore. | Python research prototypes with an Android source skeleton. 65 tests passed in this audit; NeuroCore is synthetic-only, and real EEG hardware and clinical use are not validated. |
| [aegisreview-ai-v2](https://github.com/Panelv4/aegisreview-ai-v2) | Offline deterministic static analysis with 53 rules, taint traces, risk scoring, SARIF export and a CI policy gate. | Adapted from Eagle-AS0/aegisreview-ai; upstream/collaboration attribution needs review. 151 tests passed and the sample SARIF output validated. |
| [ProofDesk](https://github.com/Panelv4/ProofDesk) | A single-user epistemic evidence workbench with an Express/SQLite API, React client and deterministic claim/contradiction analysis. | TypeScript prototype; 5 tests and both builds passed. Its README and licensing metadata still need cleanup. |

### OpsPilot

The [hosted OpsPilot demo](https://opspilot-brown-five.vercel.app/) is a product preview for an agency workflow, using fictional data and no live charges. The older `ops` repository is an early Flask/SQLite prototype, not the same audited implementation and not production-ready. The `OPS-prod` and `OPS-system` source repositories referenced by the previous profile were not publicly accessible during this audit, so this profile does not make source-level claims about them.

## Selected security research

Dhairya Sharma (`Panelv4`) has public reporter credit on these maintainer-published advisories:

- [CVE-2026-120213 / GHSA-h3vp-4jfr-v364](https://github.com/fastify/fastify-http-proxy/security/advisories/GHSA-h3vp-4jfr-v364) — critical, CVSS 9.1; reporter `Panelv4`; remediation credits `UlisesGascon` and `mcollina`; fixed in `11.6.6`.
- [CVE-2026-117518 / GHSA-vp2r-3vgv-32g9](https://github.com/fastify/fastify-reply-from/security/advisories/GHSA-vp2r-3vgv-32g9) — high, CVSS 8.2; reporter `Panelv4`; remediation developer `mcollina` and reviewer `UlisesGascon`; fixed in `12.8.1`.
- [CVE-2026-116592 / GHSA-mqg3-3v4r-cm32](https://github.com/nodejs/undici/security/advisories/GHSA-mqg3-3v4r-cm32) — high, CVSS 7.4; reporters `Panelv4`, `w116tjb` and `sshcurity`; remediation credits `mcollina` and `UlisesGascon`; fixed in `7.30.2` and `8.12.4`.

CVSS scores, affected/fixed ranges and credits were checked against the GitHub Security Advisory API on 2026-12-18. Each advisory page labels its report as AI-assisted. The [CVE research index](https://github.com/Panelv4/CVE-Research-Dhairya-Sharma) contains the technical write-ups and responsible-disclosure notes. Private reports and unconfirmed lab observations are not presented as CVEs.

## Technology and current interests

- **Agentic systems:** typed actions, explicit permissions, human approval and verifiable execution.
- **Deterministic tools:** Rules-as-Code, static analysis, evidence evaluation and reproducible tests.
- **Applied AI research:** synthetic neural simulation and decoding experiments, clearly separated from real EEG and clinical use.
- **Developer security:** proxy/cache boundaries, URL normalization, authorization and responsible disclosure.
- **Product engineering:** Python, TypeScript, React, Flask, SQLite/PostgreSQL and Kotlin/Android, with each claim tied to an accessible repository.

### Product and verification map

```mermaid
flowchart LR
  I[Ideas and requirements] --> A[Agentic systems]
  I --> D[Deterministic tools]
  I --> R[Applied AI research]
  A --> P[Permissions and human approval]
  D --> T[Tests, traces and SARIF]
  R --> E[Synthetic data and held-out evaluation]
  P --> V[Verified, documented prototypes]
  T --> V
  E --> V
```

AI-assisted development has contributed to several projects. Third-party components and upstream work are credited in their repositories; adapted and forked projects are identified where known. No production readiness, customer adoption, legal correctness, security certification or clinical validation is implied.

## Collaboration and responsible reporting

For product or engineering collaboration, use the [portfolio contact route](https://panelv4.github.io/#contact) or open an issue on a project. For a suspected vulnerability, please use a private GitHub Security Advisory rather than a public issue; see [Nayaya's security policy](https://github.com/Panelv4/Nayaya/security/policy) and [AegisReview's security policy](https://github.com/Panelv4/aegisreview-ai-v2/security/policy).

[Repository audit](REPOSITORY-AUDIT.md) · [Discovery plan](DISCOVERY-PLAYBOOK.md) · [Attribution records](ALIASES.md)
