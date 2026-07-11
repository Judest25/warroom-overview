# WARROOM

**An AI-native defensive security platform built on a deliberate constraint: it can find and fix weaknesses in its own systems, but has no capability to weaponize them against anyone else. The *absence* of an outward exploit-development engine is the security guarantee.**

> This repository is an **architecture and design overview** of WARROOM. The platform itself is a private, proprietary codebase; the full source is available to reviewers on request. Nothing here includes offensive tooling — it documents *what was built and why*.

---

## What it is

WARROOM is a self-hosted, AI-driven defensive security platform that unifies three subsystems:

1. **A detection-and-response stack** — a correlation engine fed by ~20 detection sources, routing incidents to notifiers and an approval-gated firewall / quarantine control plane.
2. **An autonomous red-vs-blue range** — an isolated VM lab where local LLM agents emulate real nation-state adversary playbooks against the platform's *own* infrastructure, while a blue agent detects and responds. A **60-day detection-efficacy gate** measures detection rates across threat tiers and gates production cutover on a measurable bar.
3. **A self-hardening engine** — modeled on DARPA's AI Cyber Challenge (find-*and*-fix): it autonomously discovers vulnerabilities in WARROOM's *own* code and drafts patches for human review.

Everything runs on **local, self-hosted language models** — no data leaves the machine — with hard safety rails around every AI-driven action.

## The core idea: capability-absence as a security guarantee

Most security tooling is judged by what it *can* do. WARROOM is designed around what it deliberately *cannot* do.

- **There is no vulnerability-research or exploit-development engine that produces portable weapons** against arbitrary software — and there is not meant to be.
- Every offensive-looking capability is **inward-bounded**: it operates only against the operator's *own* isolated range or *own* code, and its output is always a **finding** or a **patch**, never a portable exploit.
- The one autonomous capability that could cause real harm — a system that applies fixes to its own source — is engineered to a watertight standard (adversarially pre-fire-audited over five hardening rounds, six review dimensions) yet ships **deliberately inert**, gated behind explicit human authorization. The default and recommended path is human-in-the-loop.

This is capability control applied to offensive security: build the system powerful enough to be genuinely useful, but *structurally* incapable of the dangerous thing. See **[docs/DESIGN-PHILOSOPHY.md](docs/DESIGN-PHILOSOPHY.md)**.

## Architecture at a glance

```
            ┌──────────────────────────────────────────────┐
            │                 WARROOM                        │
            ├──────────────┬───────────────┬────────────────┤
   sensors ─▶ Detection &  │  Autonomous   │  Self-Hardening │
             │  Response    │  Red vs Blue  │  Engine         │
             │  (correlate, │  Range        │  (find → propose│
             │  notify,     │  (emulate →   │  → re-verify →  │
             │  respond)    │  detect →     │  human-applies) │
             │              │  measure)     │                 │
            ├──────────────┴───────────────┴────────────────┤
            │   Local LLM reasoning core + hard safety rails  │
            │   (no-egress sandbox · loopback-only models ·   │
            │    signed scopes · approval gates · kill-switch)│
            └──────────────────────────────────────────────┘
```

Full breakdown: **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**.

## Highlights

- **Self-Hardening Engine** — five discovery pillars (fuzzing, static analysis, dynamic analysis, dependency/CVE scanning, business-logic probing) feed a cryptographically signed findings ledger; a local LLM coding agent proposes a minimal, single-file-confined patch; a shadow environment re-verifies it; a human applies it. Every artifact is Ed25519-signed and tamper-evident. → **[docs/SELF-HARDENING.md](docs/SELF-HARDENING.md)**
- **AI reasoning core with hard rails** — local models drive both red emulation and blue repair through an agentic coding loop, constrained by a no-network sandbox, loopback-only model endpoints, a model-licensing guard, per-step approval, signed engagement scopes, and a ≤10-second kill-switch. → **[docs/SAFETY-MODEL.md](docs/SAFETY-MODEL.md)**
- **Measured, not assumed** — a 60-day detection-efficacy gate scores detection across threat tiers (commodity → organized-crime → AI-agent → nation-state) and gates go-live on a real number.
- **Engineering discipline** — ~5,700 automated tests; every capability ships **default-OFF** behind an explicit feature flag; every change is adversarially audited before merge.

## Safety model

The platform's safety is structural, not advisory. A short list:

- **Default-OFF everywhere** — dangerous surfaces are inert until an explicit flag is set; importing a module does no I/O.
- **Inward-only** — offensive capability is leashed to the operator's own signed range/scope; the self-hardening engine patches only WARROOM's own code.
- **Human-in-the-loop by default** — autonomous self-modification is built but parked; humans approve.
- **Cryptographic provenance** — findings, patch proposals, re-verifications, and approvals are all signed and domain-separated.
- **Local-first** — the AI reasoning core is self-hosted; no data egress.

Details: **[docs/SAFETY-MODEL.md](docs/SAFETY-MODEL.md)**.

## Status

A serious, actively-validated research platform — running toward its 60-day detection-efficacy cutover gate. Much of it ships default-OFF pending staged operator enablement. It is not a shipped commercial product; it is a working demonstration of AI-driven defensive security with capability control as a first-class design goal.

## Access

The full source is a private, proprietary codebase. **Read access is available to reviewers on request** — open an issue or reach out.

*Built by [@Judest25](https://github.com/Judest25).*
