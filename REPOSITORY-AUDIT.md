# Panelv4 repository audit

**Audit date:** 2026-12-18

**Scope:** the 20 public repositories visible to the configured GitHub connection. The connection showed no private repositories. Each accessible default branch was cloned read-only into a temporary audit workspace; tracked files, documentation, source/configuration, tests, CI and license/dependency manifests were inspected. Unsafe legacy code was read only for classification and was not executed.

## Access limitations

- `Panelv4/CRADEL`, `Panelv4/OPS-prod` and `Panelv4/OPS-system` returned public 404s and were not accessible through the connection. They were **not** inspected and are not treated as verified flagship source.
- The hosted [OpsPilot demo](https://opspilot-brown-five.vercel.app/) was reachable and describes a product preview. It is not evidence that the inaccessible source repositories contain the features shown on the demo.
- The GitHub connection has repository read/admin visibility but received `403 Resource not accessible by integration` when attempting repository metadata updates. No remote description, topic or homepage changes were applied by this audit.
- This was a current-tree audit, not a complete Git-history secret scan, a production penetration test, or a license clearance opinion. No credentials are reproduced here. Complete tracked file trees were inventoried; documentation and relevant source/configuration/tests/CI/license/dependency files were reviewed, with the remaining limits listed below.

### Requested flagships that could not be verified

| Requested repository | Audit status |
| --- | --- |
| `Panelv4/CRADEL` | Inaccessible (public 404 through the connection). AI-agent/Android automation/permission-controlled execution claims were **not** verified against code. TIP is a separate repository and is not a substitute for CRADEL. |
| `Panelv4/OPS-prod` | Inaccessible (public 404 through the connection). The hosted OpsPilot preview was reviewed, but its source and production-readiness claims were not verified. |
| `Panelv4/OPS-system` | Inaccessible (public 404 through the connection). No claim is made about its architecture or implementation. |

A public 404 does not establish deletion or an outage. Provide repository access or an approved archive before auditing or promoting these projects.

## Local deliverables completed on this branch

- Rewrote `README.md` around verified AI Product Builder work, accessible products, prototype limitations, official advisory credits, and a collaboration route.
- Updated `assets/banner.svg` and regenerated `assets/banner.png` with the same AI Product Builder positioning; no vanity metrics or fabricated badges were added.
- Corrected the local undici co-reporter lists in `ALIASES.md` and `FINDINGS.md` to include `sshcurity`. The signed `IDENTITY-ATTESTATION.md` was **not** changed and needs owner review.
- Added this per-repository audit and the approval-gated `DISCOVERY-PLAYBOOK.md`.
- Preserved a value-omitting audit bundle outside the profile repository at `/home/user/Panelv4-audit/`, including `repository-inventory.json`, `SECURITY-REVIEW-INDEX.md`, `VALIDATION-SUMMARY.md`, the reviewed metadata plan, and a sanitized SARIF sample. Raw credential scans and raw SARIF were not copied.

These are local branch changes, not evidence that GitHub metadata or other repositories were updated.

## Inventory and classification

“Original” below means not marked as a fork by GitHub; it is not a legal authorship determination. AI-assisted and adapted work is called out where the repository provides evidence.

| Repository | Classification | Implementation and provenance | Audit findings |
| --- | --- | --- | --- |
| [TIP](https://github.com/Panelv4/TIP) | Flagship candidate | Original Kotlin/Android spatial-computing prototype; Camera2, OpenCV, MediaPipe, OpenGL and a local/optional remote agent. | Detailed architecture/testing docs and Android CI. Current main CI passed. Physical-device validation is absent; the bundled hand-model redistribution terms are explicitly unresolved. |
| [Project-life](https://github.com/Panelv4/Project-life) | Supporting / flagship candidate | Original HandTrace Kotlin/Android stereo hand-tracking and virtual-interaction system. | Large JVM test suite, architecture/limitation docs and Android CI; current main CI passed. No physical two-device measurement. Model/license and release-signing review needed. |
| [Research](https://github.com/Panelv4/Research) | Experiment / educational prototype | Original static HTML interactive masterbooks on memory, artificial life and interstellar exploration. | Three substantial pages with synthetic examples and browser-local state; README is empty and there are no tests/CI. Source review is needed before calling the content validated research. |
| [neurocore](https://github.com/Panelv4/neurocore) | Flagship | Original synthetic neural-signal and decoder research; Python, Kotlin/Android skeleton, JavaScript/HTML/CSS. AI-assisted contributor is present. | NSC and NeuroCore are distinct prototypes. 65 tests passed in this audit. Synthetic-only NeuroCore claims are clear; real EEG hardware, Android build and clinical use are not validated. No CI was found; large generated artifacts are tracked. |
| [Game](https://github.com/Panelv4/Game) | Supporting creative project | Original NIGHTFALL web game with Three.js, Vite and Capacitor Android shell; third-party models/audio/voice assets are credited. | Web production build passed. Microphone analysis is local in the inspected module. No license file or main-branch workflow was found; third-party asset rights and dependency advisories need review. |
| [aegisreview-ai](https://github.com/Panelv4/aegisreview-ai) | Supporting fork | GitHub-marked fork of `Eagle-AS0/aegisreview-ai`; React, FastAPI, SQLAlchemy/Alembic and PostgreSQL. | 30 backend tests and the frontend build passed. Upstream MIT license/copyright is preserved. Optional AI review is disabled by default and requires consent; fork attribution must remain visible. |
| [ops](https://github.com/Panelv4/ops) | Security/privacy review; early prototype | Original Flask/SQLite OpsPilot concept with CRM, HR, finance, inventory, attendance and task modules. | A hard-coded JWT signing secret is present at `auth/jwt_handler.py:4`. Tracked SQLite databases/backups, bytecode, a scaffold ZIP and a source backup are present. Requirements omit imported Flask/PyJWT dependencies; CI is failing/template-like; no formal tests. Do not deploy or treat as the hosted OpsPilot implementation. |
| [Pishing](https://github.com/Panelv4/Pishing) | Legacy / security review | Original fake-login credential-capture experiment. | Contains credential-logging and social-engineering instructions. It was not run. Archiving, privatizing, sanitizing or deleting requires explicit approval. |
| [ProofDesk](https://github.com/Panelv4/ProofDesk) | Supporting prototype | Original TypeScript/React/Express/SQLite epistemic evidence workbench; AI-assisted contributor is present. | 5 tests and API/client builds passed. README is effectively empty, no CI or license file was found, and `package.json` declares ISC without a corresponding license file. The API is documented as single-user/no authentication. |
| [panelv4.github.io](https://github.com/Panelv4/panelv4.github.io) | Supporting presence | Original static portfolio HTML with two near-duplicate pages. | Pages contain outdated repository counts and links to inaccessible repositories. HTML/source edits require approval; metadata can be corrected separately when permission is available. |
| [Deface-Webdav](https://github.com/Panelv4/Deface-Webdav) | Legacy / security review | GitHub-marked fork of `spyschools/Deface-Webdav`; Python 2 WebDAV upload/defacement script. | Unsafe legacy tooling and third-party attribution; no tests or license file. Do not run or promote. Manual cleanup/visibility decision required. |
| [ScriptDefaceV10](https://github.com/Panelv4/ScriptDefaceV10) | Legacy / security review | GitHub-marked fork of `RamaFounderNCS/ScriptDefaceV10`; defacement HTML. | Unsafe legacy material, no README or license file. Do not run or promote. Manual cleanup/visibility decision required. |
| [Dhairya-subdoamin](https://github.com/Panelv4/Dhairya-subdoamin) | Legacy scratchpad | Original two-file static HTML placeholder. | Description says “Archived” but GitHub does not mark it archived. Rename/archive/delete decisions require approval. |
| [app.run](https://github.com/Panelv4/app.run) | Experiment / security review | Original early Flask asset/login-page experiment. | Uses unrestricted ZIP extraction and debug server settings; README has only a title and no dependency manifest. Not suitable for deployment or discovery promotion without review. |
| [Social-Application-](https://github.com/Panelv4/Social-Application-) | Supporting / privacy review | Original Flask/SQLite physiotherapy website prototype. | Local route and fictional-data workflow smoke tests passed. Default administrator/secret configuration is present in `App.py:43-46`; business content and default credentials need review before deployment. An empty `database.db` is tracked; there are no formal tests/CI. |
| [Light](https://github.com/Panelv4/Light) | Experiment / security and repository review | Adapted flat workspace snapshot from `agent-sprite-forge` (per `SOURCE.md`), with React/TanStack and generated assets. | No README; `npm ci` fails because the lockfile is out of sync, and package scripts expect `scripts/` and `src/` paths that are absent in this flat snapshot. A workspace ZIP, generated bundles/images and prompt-injection/offensive-instruction text are present in `Light.txt`, `system-prompt.ts`, `wake-screen.tsx` and generated route bundles. Not suitable for promotion until cleaned and reviewed. |
| [aegisreview-ai-v2](https://github.com/Panelv4/aegisreview-ai-v2) | Flagship; adapted — collaboration unresolved | Python/FastAPI deterministic SAST with vanilla JS dashboard. Substantial adaptation of `Eagle-AS0/aegisreview-ai`; 35 of 54 files were byte-identical to the upstream tree inspected, including the unchanged Eagle-AS0 MIT license. | 151 tests passed; sample SARIF 2.1.0 parsed successfully; current main CI passed. Attribution must explicitly disclose the upstream provenance and any collaboration; the exact contributor relationship was not independently established, so sole original authorship is not claimed. Deliberately vulnerable samples are test fixtures. |
| [Nayaya](https://github.com/Panelv4/Nayaya) | Flagship | Original deterministic Python Rules-as-Code engine and Flask citizen-case portal prototype; MIT license names NYAYA-RAC contributors. | 83 library tests, 142 portal tests and pack checks passed; current main CI passed on Python 3.10/3.12. Encoded statutes are unreviewed and not legal advice. Demo/test credentials are isolated to demo/test paths and must never be reused in production. |
| [CVE-Research-Dhairya-Sharma](https://github.com/Panelv4/CVE-Research-Dhairya-Sharma) | Supporting security research | Original documentation/write-ups for three public advisories. | Official advisory credits were checked. Local profile attribution copies were corrected on this branch to include `sshcurity`; the separate CVE repository and signed attestation remain pending owner review. No code/tests. |
| [Panelv4](https://github.com/Panelv4/Panelv4) | Profile / documentation | Original profile README and attribution documents. | Previous README emphasized AppSec identity, contained stale repository counts and referenced inaccessible projects. The assigned-branch README has been rewritten around verified AI Product Builder work. |

## Flagship positioning decisions

1. **TIP is not CRADEL.** TIP is a separate accessible Android spatial/agent prototype. It must not be presented as the inaccessible CRADEL repository or as a validated production SLAM system.
2. **Neurocore is synthetic research.** NeuroCore uses simulated signals. NSC has acquisition abstractions, but real EEG hardware and clinical capability were not validated.
3. **Nayaya is deterministic, not an AI/legal-advice system.** Its strength is exhaustive analysis over explicitly declared fact spaces; the encoded law remains unreviewed.
4. **AegisReview v2 needs provenance disclosure.** The code and unchanged upstream license show adaptation from Eagle-AS0/aegisreview-ai. The README should name that upstream and avoid sole-authorship claims.
5. **OpsPilot is not ready for flagship source positioning.** The hosted demo is reachable, but `ops` has security/privacy/maintenance problems and the two newer source repositories were inaccessible.

## Security, privacy, licensing and maintenance findings

### Immediate manual review

- **OpsPilot credential:** `ops/auth/jwt_handler.py:4` contains a hard-coded JWT signing secret. If it has been used anywhere, rotate it and review active sessions/tokens. Remove the literal and clean history only with approval; do not reuse the value.
- **OpsPilot data/artifacts:** `ops/opspilot.db`, `ops/opspilot.db.backup`, `ops/OpsPilotAI_scaffold.zip`, `ops/main.py.backup` and tracked `__pycache__` files need provenance/privacy review. The databases contain rows, including a user and operational records; their origin was not established. Do not publish or delete them until the owner approves.
- **Clinic prototype:** `Social-Application-/App.py:43-46` contains non-empty fallback secret/administrator configuration. Rotate any reused credentials and replace defaults before deployment. Review consent and accuracy of the business/doctor content in `clinic_data.py`.
- **Unsafe legacy repositories:** `Pishing`, `Deface-Webdav` and `ScriptDefaceV10` contain credential-capture or defacement material. `app.run` also has unrestricted ZIP extraction, debug mode and all-interface binding at `Aap.py:18,236`. None was executed. Archiving, making private, deleting, renaming or sanitizing requires explicit approval.
- **Light workspace:** prompt-injection and offensive-instruction text was found in the listed files, alongside a generated workspace archive and incomplete flat package layout. The 322-entry workspace ZIP was listed but not fully secret-scanned. Quarantine/cleanup and source review are required; do not run the workspace as a trusted application.
- **Demo credentials:** `Nayaya/seed.py:25` and `aegisreview-ai-v2/aegis/api/app.py:622` contain deliberate demo credentials, with additional test-only fixtures. They are not evidence of a production secret, but must remain non-production and be rotated if reused. In contrast, `Nayaya/server.py:86` has an empty environment fallback and Aegis `repofetch.py:157` reads its token only from the environment.
- **UI/process review:** first-party UI code has `innerHTML`/template-rendering leads in Game, Nayaya, ops, neurocore and Aegis; these are not confirmed XSS findings without an escaping/trust-boundary review. Direct AST review found no first-party Python `eval`/`exec` calls, while rule definitions and deliberately vulnerable samples contain such examples. Aegis `repofetch.py` uses an argument list, timeout and environment-only token rather than `shell=True`; Light's FFmpeg call also uses an argument list. Indirect/dynamic execution and archive handling still need review.

### Licensing and attribution

- No license was added or changed. Adding a license is an approval-required decision.
- `TIP` and `Project-life` bundle a hand-landmarker model whose redistribution terms are not settled in the inspected documentation. Resolve this before distributing an APK/source archive.
- `Game` needs a license and third-party asset/voice/model rights review. Its README’s general licensing credit is not a complete clearance.
- `aegisreview-ai` and `aegisreview-ai-v2` retain Eagle-AS0 copyright/license text. `Light` retains the upstream `0x0funky` MIT license and identifies adaptation in `SOURCE.md`.
- `ops` has an MIT badge but no license file; `ProofDesk` declares ISC in `package.json` but has no license file. Reconcile these deliberately rather than adding a license blindly.
- The official undici advisory credits `sshcurity` as an additional reporter. The local `ALIASES.md` and `FINDINGS.md` copies were corrected on this branch with a note that the signed attestation predates the correction. The separate CVE repository and signed identity attestation remain approval-required review items; the signed attestation was not changed.

## Validation performed

| Repository | Safe validation and result |
| --- | --- |
| Nayaya | `python3 tests/test_nyayacode.py`: **83 passed**. `python3 tests.py`: **142 passed**. `python3 -m nyayacode check`: passed. Current main GitHub Actions: Python 3.10 and 3.12 passed. |
| aegisreview-ai-v2 | `pytest tests/ -q`: **151 passed**. Rule inspection confirmed 53 rules, 43 CWEs and 22 declared languages. Sample scan produced parseable SARIF 2.1.0 with 30 results. Current main CI passed. |
| neurocore | `pytest tests/ tests_neurocore/`: **65 passed**. No repository CI was found. Android and real-hardware validation were not performed. |
| ProofDesk | `npm test`: **5 passed**. `npm run build:api` and the client production build passed. |
| aegisreview-ai | Backend `unittest discover`: **30 passed**. Frontend production build passed. |
| Game | `npm run build`: passed. `npm audit --omit=dev` reported **5 dependency vulnerabilities** (1 critical, 1 high, 3 moderate) in the Capacitor CLI dependency tree; review/update is proposed, not applied. |
| Social-Application- | Seven GET routes returned 200 in a temporary copy. Fictional-data appointment, contact and admin-login smoke tests passed; no real data was used. |
| ops | Import succeeded only after manually supplying Flask/PyJWT. Temporary-copy smoke tests returned 200 for the home, dashboard, login and dashboard APIs; `/api/system/health` returned 404 because its blueprint is not registered. Existing CI runs are failing. |
| TIP / Project-life | Local Android builds were not run because JDK/Android SDK are unavailable. Current main GitHub Actions Android build/test jobs passed. |
| Light | `npm ci` failed with lockfile/package.json mismatch; no successful build is claimed. |
| Research / legacy / profile documentation | No applicable automated tests. Unsafe legacy code was not executed. Portfolio and OpsPilot pages were retrieved successfully with the web reader. Profile Markdown/local links and SVG XML passed local checks; GitHub browser rendering of the new Mermaid diagram was not tested because this branch is not published. |

## Proposed metadata (not applied)

The following descriptions/topics were prepared from the inspected implementation. They are proposals until a GitHub connection with repository-administration write permission is available. No homepage was changed for a project without a verified demo. Audit-state keywords and unsupported topics were removed from the earlier draft.

| Repository | Proposed description | Proposed topics |
| --- | --- | --- |
| [Panelv4](https://github.com/Panelv4/Panelv4) | AI Product Builder building agentic systems, deterministic developer tools and application-security research. | `ai-product-builder`, `agentic-ai`, `developer-tools`, `appsec`, `security-research`, `python`, `android`, `rules-as-code` |
| [TIP](https://github.com/Panelv4/TIP) | Android spatial-computing prototype with Camera2, OpenCV visual odometry, MediaPipe hand tracking and a permission-controlled spatial agent. | `android`, `kotlin`, `spatial-computing`, `camera2`, `opencv`, `mediapipe`, `agentic-ai`, `prototype` |
| [Project-life](https://github.com/Panelv4/Project-life) | HandTrace: stereo Android hand tracking, calibration, reconstruction and virtual interaction; research prototype with synthetic validation. | `android`, `kotlin`, `hand-tracking`, `stereo-vision`, `computer-vision`, `mediapipe`, `research-prototype` |
| [Research](https://github.com/Panelv4/Research) | Three offline interactive HTML research masterbooks on memory, artificial life and interstellar exploration, using synthetic examples. | `html`, `education`, `interactive`, `science`, `research`, `synthetic-examples` |
| [neurocore](https://github.com/Panelv4/neurocore) | Synthetic neural-signal simulation, processing and machine-learning research prototypes in Python; includes NSC and NeuroCore. Not real EEG or clinical software. | `python`, `machine-learning`, `signal-processing`, `synthetic-data`, `neuroscience-research`, `spiking-neural-network`, `research-prototype` |
| [Game](https://github.com/Panelv4/Game) | NIGHTFALL: a Three.js stealth-action game with local microphone-driven NPC hearing and a Capacitor Android shell. | `game`, `threejs`, `javascript`, `vite`, `capacitor`, `android`, `prototype` |
| [aegisreview-ai](https://github.com/Panelv4/aegisreview-ai) | Fork of Eagle-AS0/aegisreview-ai: React/FastAPI project-review platform with role-based access, archive analysis and optional consented AI review. | `aegisreview`, `fastapi`, `react`, `static-analysis`, `postgresql`, `prototype` |
| [ops](https://github.com/Panelv4/ops) | Early Flask/SQLite OpsPilot prototype for CRM, HR, finance, inventory and tasks; not production-ready and pending security/privacy review. | `flask`, `python`, `sqlite`, `crm`, `erp`, `hrms`, `prototype` |
| [ProofDesk](https://github.com/Panelv4/ProofDesk) | Full-stack epistemic evidence workbench with Express/SQLite API, React client and deterministic claim analysis; single-user prototype. | `typescript`, `react`, `express`, `sqlite`, `research`, `evidence`, `prototype` |
| [panelv4.github.io](https://github.com/Panelv4/panelv4.github.io) | Portfolio and public security-research index for Panelv4, with project links and selected maintainer-published CVE advisories. | `portfolio`, `appsec`, `security-research`, `responsible-disclosure`, `cve`, `panelv4` |
| [Dhairya-subdoamin](https://github.com/Panelv4/Dhairya-subdoamin) | Minimal static HTML scratchpad and early placeholder; legacy material, not an active project. | `html`, `scratchpad`, `legacy` |
| [app.run](https://github.com/Panelv4/app.run) | Early Flask asset/login-page experiment with unsafe archive extraction and debug settings; not for deployment. | `flask`, `python`, `experiment`, `prototype` |
| [Social-Application-](https://github.com/Panelv4/Social-Application-) | Flask/SQLite physiotherapy website prototype with appointment booking, blog, contact form and admin dashboard; review before deployment. | `appointment-booking`, `flask`, `healthcare`, `prototype`, `python`, `sqlite`, `website` |
| [Light](https://github.com/Panelv4/Light) | Experimental React/TanStack app-builder workspace snapshot; incomplete and pending repository/security cleanup review. | `react`, `typescript`, `tanstack-router`, `prototype`, `workspace-snapshot` |
| [aegisreview-ai-v2](https://github.com/Panelv4/aegisreview-ai-v2) | Adapted from Eagle-AS0/aegisreview-ai: offline deterministic SAST with 53 rules, taint traces, SARIF export and a CI policy gate. | `sast`, `static-analysis`, `security`, `python`, `sarif`, `cwe`, `ci` |
| [Nayaya](https://github.com/Panelv4/Nayaya) | Deterministic Rules-as-Code legal analysis engine in Python, with statute packs, amendment impact analysis and a citizen-case portal prototype. | `bns-2023`, `deterministic`, `flask`, `legal-tech`, `python`, `research-prototype`, `rules-as-code`, `amendment-analysis` |
| [CVE-Research-Dhairya-Sharma](https://github.com/Panelv4/CVE-Research-Dhairya-Sharma) | Public security research and maintainer advisories for selected CVEs, with responsible-disclosure notes and attribution records. | `appsec`, `cve`, `responsible-disclosure`, `security-research`, `fastify`, `undici`, `ghsa` |

No metadata proposal was made for `Pishing`, `Deface-Webdav` or `ScriptDefaceV10`; their existing descriptions already warn about legacy/unsafe material, and further changes should wait for the owner’s cleanup decision.

The machine-readable reviewed plan is preserved outside the profile repository at `/home/user/Panelv4-audit/metadata-plan.reviewed.json`; the original draft is retained as `metadata-plan.original.json`.

## Approval-required next actions

1. Rotate the OpsPilot JWT secret if used; review the tracked databases and approve removal/cleanup of credentials, databases, backups and generated artifacts, including history where necessary.
2. Decide whether to archive, make private, sanitize or delete `Pishing`, `Deface-Webdav`, `ScriptDefaceV10`, `app.run`, `Dhairya-subdoamin` and the `Light` workspace artifacts.
3. Approve source/dependency/CI changes for `ops`, `Light`, `Game` and the clinic prototype; none were made in this audit.
4. Approve license choices and third-party asset/model clearance for projects without clear licensing.
5. Approve portfolio HTML updates and the separate CVE-repository/signed-attestation corrections, including review of the omitted undici co-reporter. Local profile attribution copies already include the correction and a review note.
6. Reconnect GitHub with repository-administration write permission to apply the proposed metadata, or apply cross-repository README/metadata changes in their own approved branches/sessions.
7. Provide access to CRADEL, OPS-prod and OPS-system, or approve removing their stale references. Until then, do not claim their features.

## Proposed README work

The assigned-branch profile README is complete. Cross-repository README edits were not pushed because this session is restricted to one branch. The next documentation pass should rewrite, in each repository’s own approved branch:

- `ProofDesk`: a real title/opening, features, setup, API example, test evidence, single-user limitation, roadmap and license/attribution status.
- `Research`: an index of the three interactive masterbooks, synthetic-data/education scope, usage and source/attribution notes.
- `Light`: only after cleanup, a truthful workspace/appBuilder README with install/build instructions and security/provenance disclosures.
- `ops`: remove unsupported AI/payroll/production claims, document actual routes and dependencies, and add security/privacy warnings after remediation.
- `Social-Application-`: replace default-credential instructions, clarify fictional/demo content and add testing/deployment limitations.
- `TIP`, `Project-life`, `neurocore`, `Nayaya` and `aegisreview-ai-v2`: retain their strong technical docs but add/refresh concise opening positioning, current verification links, architecture visuals where available, contribution guides and accurate attribution. Do not fabricate screenshots, hardware results, benchmarks or production readiness.
