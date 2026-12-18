# Organic discovery playbook

**Status:** planning only. No post has been published, scheduled or sent to a community. External publication requires the owner’s approval and a project-specific review of the current community rules.

## Principles

- Lead with a working artifact, a precise problem and an honest limitation—not a growth hack.
- Use GitHub topics only for implementation that exists. Do not add trending keywords to an unrelated repository.
- Do not buy stars, automate follows, create fake accounts, or coordinate engagement.
- Ask before posting to Reddit, Hacker News, DEV Community, Discord, X, LinkedIn or a technical blog.
- A “Show HN”/showcase post is appropriate only when the visitor can evaluate a real demo or reproducible source. A prototype should say so.
- Measure useful signals: relevant issues, pull requests, reproductions, maintainer conversations and genuine stars. Do not report fabricated adoption.

## Repository-specific plans

### TIP — Android spatial computing and permission-controlled agents

- **Primary keywords:** Android spatial computing, Kotlin camera tracking, permission-controlled AI agent, OpenCV visual odometry.
- **Secondary keywords:** MediaPipe hand tracking, computer-vision prototype, typed agent actions, human approval.
- **Topics to use when metadata permission is available:** `android`, `kotlin`, `spatial-computing`, `camera2`, `opencv`, `mediapipe`, `agentic-ai`, `prototype`.
- **Relevant communities:** GitHub `android`/`computer-vision` topics, r/androiddev and r/computervision, and Android developer communities that explicitly allow project showcases.
- **Article subjects:** “A permission-bounded spatial agent on Android”; “Why monocular visual odometry should report arbitrary map units”; “Testing camera/IMU timestamp alignment.”
- **Collaboration/evaluation targets:** [OpenCV](https://github.com/opencv/opencv), [MediaPipe](https://github.com/google-ai-edge/mediapipe), and [LangGraph](https://github.com/langchain-ai/langgraph) only if a typed-action integration is actually designed. No integration is claimed now.
- **Evidence to include:** current Android CI link, architecture document, and the hardware-validation worksheet with unmeasured fields left blank.

### Project-life / HandTrace — calibrated stereo hand tracking

- **Primary keywords:** stereo hand tracking, Android camera calibration, triangulation, WebSocket hand capture.
- **Secondary keywords:** computer vision, virtual interaction, synthetic validation, metric reconstruction.
- **Topics:** `android`, `kotlin`, `hand-tracking`, `stereo-vision`, `computer-vision`, `mediapipe`, `research-prototype`.
- **Communities:** r/computervision, r/androiddev and relevant computer-vision research discussions.
- **Article subjects:** “Calibration and uncertainty in two-device hand capture”; “Why synthetic ground truth is not a physical-device benchmark.”
- **Targets:** OpenCV and MediaPipe; evaluate dataset/protocol interoperability only after the owner approves.
- **Evidence to include:** CI result and the explicit no-physical-two-device-validation statement.

### neurocore — synthetic neural-signal research

- **Primary keywords:** synthetic neural signal processing, spiking neural network decoder, Python signal analysis, held-out evaluation.
- **Secondary keywords:** BrainFlow, synthetic data, neuroscience research, feature ablation, reproducible machine learning.
- **Topics:** `python`, `machine-learning`, `signal-processing`, `synthetic-data`, `neuroscience-research`, `spiking-neural-network`, `research-prototype`, `neural-signal-processing`.
- **Communities:** GitHub scientific-computing/machine-learning topics, r/MachineLearning and r/Python where synthetic research showcases are allowed. Do not post as a clinical or real-EEG result.
- **Article subjects:** “Encoder independence in a synthetic neural decoder”; “Held-out topology evaluation without label leakage”; “Designing negative controls for simulation research.”
- **Targets:** [BrainFlow](https://github.com/brainflow-dev/brainflow), [MNE-Python](https://github.com/mne-tools/mne-python), [scikit-learn](https://github.com/scikit-learn/scikit-learn). These are evaluation/collaboration candidates, not claimed integrations.
- **Evidence to include:** test command/result, synthetic-data label, limitations and the phase reports that actually exist.

### Nayaya — deterministic Rules-as-Code

- **Primary keywords:** Rules-as-Code, deterministic legal analysis, statute encoding, amendment impact analysis.
- **Secondary keywords:** Python rules engine, explainable systems, legal technology, exhaustive fact-space testing.
- **Topics:** `bns-2023`, `deterministic`, `flask`, `legal-tech`, `python`, `research-prototype`, `rules-as-code`, `static-analysis`, `amendment-analysis`.
- **Communities:** GitHub `legal-tech`/`rules-as-code` topics, r/Python and legal-technology communities with suitable self-promotion policies.
- **Article subjects:** “Exhaustive fact-space checks for statute encoding”; “Measuring the impact of an amendment without sampling”; “Why encoded law is not legal advice.”
- **Targets:** [NodalStudio/Clausal](https://github.com/NodalStudio/Clausal), [gvdgdo/uladdl](https://github.com/gvdgdo/uladdl), [PolicyEngine](https://github.com/PolicyEngine/policyengine-us), and [GoRules Zen](https://github.com/gorules/zen) as projects to evaluate for comparison or collaboration. Do not imply compatibility or endorsement.
- **Evidence to include:** 83 library tests, 142 portal tests, pack-check output and the `encoded_unreviewed` warning.

### aegisreview-ai-v2 — deterministic SAST and SARIF

- **Primary keywords:** static application security testing, deterministic SAST, SARIF, CWE, CI security gate.
- **Secondary keywords:** taint tracing, security baselines, offline source analysis, Python security tooling.
- **Topics:** `sast`, `static-analysis`, `security`, `python`, `sarif`, `cwe`, `ci`.
- **Communities:** GitHub security/static-analysis topics, r/cybersecurity and r/Python where tool showcases are permitted.
- **Article subjects:** “A deterministic SAST pipeline with baselines and SARIF”; “Designing false-positive regression tests for a rule engine”; “Why a CI gate should fail only on new findings.”
- **Targets:** [GitHub Code Scanning](https://github.com/github/codeql-action), [Semgrep](https://github.com/semgrep/semgrep), and [Bandit](https://github.com/PyCQA/bandit). Compare formats and evaluation methods rather than claiming equivalence.
- **Evidence to include:** 151 passing tests, valid SARIF example, current CI link, limitations, and explicit adaptation from Eagle-AS0/aegisreview-ai.

### OpsPilot — only after source/access review

- **Primary keywords:** agency management SaaS, CRM and invoicing workflows, client-to-payment operations.
- **Secondary keywords:** business workflow automation, receivables, agency operations, multi-tenant prototype.
- **Topics:** use only after the actual source is available and verified; do not transfer keywords from the demo to the unrelated `ops` prototype.
- **Communities:** relevant SaaS/agency-operations discussions and GitHub business-software topics, only with owner approval.
- **Article subjects:** “From client brief to outstanding balance: an agency workflow prototype”; “Designing a disposable demo without live charges.”
- **Targets:** [ERPNext](https://github.com/frappe/erpnext), [SuiteCRM](https://github.com/SuiteCRM/SuiteCRM), and [InvoicePlane](https://github.com/InvoicePlane/InvoicePlane) for workflow comparison, not claimed integration.
- **Hold condition:** `OPS-prod` and `OPS-system` were inaccessible during this audit. Resolve source access and security/readiness review before a source-based showcase.

### ProofDesk — supporting discovery candidate

- **Keywords:** epistemic evidence workbench, claim verification, contradiction detection, reproducible research workflow.
- **Topics:** `typescript`, `react`, `express`, `sqlite`, `research`, `evidence`, `prototype`.
- **Communities/article:** research-methodology and developer-tool discussions; article idea “An audit trail for claim verification without overstating AI confidence.”
- **Hold condition:** README, license metadata and single-user security model need cleanup before promotion.

## Draft posts — NOT PUBLISHED

These are starting points only. Each requires owner approval, a final link check and adaptation to the destination’s rules.

### TIP draft

> I built TIP, an Android spatial-computing prototype using Camera2, OpenCV and MediaPipe. It includes touch and hand interaction plus a typed spatial agent whose actions require local verification and approval for destructive operations. Android CI passes; physical-device tracking and performance still need validation. I would welcome feedback on the architecture and test plan.

### HandTrace draft

> HandTrace is a research prototype for calibrated two-device stereo hand capture, reconstruction and virtual interaction. It includes protocol, calibration and dataset tests plus Android CI. No physical two-device measurement is claimed yet; the current validation limits are documented in the repository.

### neurocore draft

> Neurocore is a synthetic-only neural-signal simulation and decoding research prototype. It includes simulator/observation separation, held-out evaluation, negative controls and 65 passing tests in the audit environment. It is not real EEG, a medical device or a mind-reading system. I would be interested in feedback on evaluation design.

### Nayaya draft

> Nayaya encodes statutes as deterministic rules and checks the entire declared fact space, including amendment impact and undeclared conflicts. The audit run passed 83 library tests, 142 portal tests and all pack checks. The encoded law is unreviewed and the project is not legal advice. I would welcome review of the rule format and test methodology.

### AegisReview draft

> AegisReview v2 is an adapted, offline deterministic SAST project with 53 rules, taint traces, risk scoring, SARIF export and a CI policy gate. The audit run passed 151 tests and validated a SARIF 2.1.0 sample. Upstream adaptation from Eagle-AS0/aegisreview-ai is disclosed in the repository audit; feedback on precision and CI baselines is welcome.

### OpsPilot draft — hold for source approval

> I have a hosted OpsPilot preview for an agency client-to-invoice workflow, using fictional data and no live charges. I am looking for feedback on the workflow and demo design. Source-level claims are on hold until the corresponding repositories are accessible and reviewed.

## Suggested distribution sequence

1. Finish the repository’s README, license/attribution and security review.
2. Apply accurate topics/description with a write-capable GitHub connection.
3. Add one reproducible demo or test command and verify every link.
4. Obtain approval for one destination and one post at a time.
5. Respond to technical questions without spamming or repeated self-promotion.
6. Record genuine outcomes and revisit the project only when there is new engineering evidence.
