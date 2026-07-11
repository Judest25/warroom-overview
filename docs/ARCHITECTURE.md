# Architecture

A conceptual map of WARROOM's subsystems. (Operational details, source, and infrastructure are intentionally omitted; this is an overview.)

## 1. Detection & Response

A correlation engine consumes signals from ~20 detection sources and drives incident response.

- **Sensors** — HTTP / DNS / proxy / auth log analytics (signature + rule based), firewall-flow inspection, endpoint telemetry (process/exec, file-integrity, host queries, kernel-level eBPF events), binary and memory-forensics scanning, and statistical analytics for beaconing, DNS-tunnelling, long-window recon, insider-threat, and anti-forensics patterns.
- **Correlation** — signals feed a single incident engine that fuses detections, applies tunable suppression, and maintains rolling behavioral baselines (short-window and 60-day) per asset.
- **Response** — incidents route to notifiers (chat, paging, e-mail, ticketing, SIEM) and to an **approval-gated** firewall / quarantine control plane. Enforcement actions are reversible, time-boxed, and audited.
- **Threat intelligence** — a local CVE + MITRE ATT&CK knowledge cache with offline-snapshot support; no mandatory external calls.

## 2. Autonomous Red-vs-Blue Range

An isolated virtual-machine lab where the platform tests its own detection under realistic attack.

- **Red** — an orchestrator emulates published adversary playbooks (mapped to MITRE ATT&CK techniques) with adaptive evasion and command-and-control emulation, driven by a local LLM. It is scope-signed, dry-run by default, and target-validated against the isolated range.
- **Blue** — a defensive agent detects and responds inside the same range.
- **Efficacy accounting** — every red action and every detection is signed and recorded. A **60-day detection-efficacy gate** computes rolling detection rates across four threat tiers — commodity ("script-kiddie"), organized-crime, AI-agent, and nation-state — each with its own bar, and gates production cutover on the measured number.

The range is the feedback loop that turns "we think we'd detect this" into "we measured that we detect this N% of the time."

## 3. Self-Hardening Engine

Inward-bounded find-and-fix of WARROOM's own code. Five discovery pillars → a signed findings ledger → an LLM-drafted, single-file-confined patch proposal → shadow re-verification → human-apply. Covered in detail in **[SELF-HARDENING.md](SELF-HARDENING.md)**.

## 4. AI Reasoning Core

Local, self-hosted language models provide the reasoning for both red emulation and blue repair:

- **Served on-device** — an OpenAI-compatible local inference server; no cloud egress.
- **Agentic coding loop** — for the self-hardening blue path, a coding agent reads, reasons, and drafts patches through a tool interface, inside the no-egress sandbox described in the [safety model](SAFETY-MODEL.md).
- **A fast mixture-of-experts coding model** keeps the find-to-proposal cycle to seconds while remaining fully local.
- **Guardrails** — loopback-only endpoints, a model-licensing guard on attack/coding paths, and the sandbox floor.

## 5. Platform & Operations

- A service-oriented deployment (containerized services for the API, inference, detection, monitoring, and datastore layers) with health surfacing, metrics, and scheduled maintenance.
- **Multi-tenancy, SSO/OIDC + MFA, offsite encrypted backup, disaster-recovery rehearsal, and compliance control mappings** (e.g., PCI-DSS, HIPAA, SOC 2, GDPR) as auditor-readable surfaces.
- An **audit framework** of read-only probes that assert the platform's safety invariants hold — and are written so they would *fail* if an invariant were removed.

## Engineering discipline

- ~5,700 automated tests across unit, integration, failure-injection, and chaos suites.
- Every capability ships **default-OFF** behind an explicit flag.
- Every change is **adversarially audited before merge** — independent review that assumes the change is wrong until proven otherwise.
- Supply-chain hygiene: exact-pinned dependencies, a documented accepted-risk ledger, and SHA-pinned CI actions.
