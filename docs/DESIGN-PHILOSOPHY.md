# Design Philosophy — Capability-Absence as a Security Guarantee

WARROOM's defining idea is that **the most important security property of a powerful system can be a capability it deliberately does not have.**

## The problem with "offensive security" tooling

A tool that can discover a vulnerability is, mechanically, most of the way to a tool that can exploit one. The industry's usual answer is *policy*: "use it responsibly," "only against authorized targets," access controls, EULAs. Policy is a control you can violate. WARROOM's position is that for the dangerous capabilities, the control should be **structural** — the system should be built so the dangerous action is *inexpressible*, not merely disallowed.

## The line: inward vs. outward

WARROOM draws one bright line:

- **Inward** (built): discover weaknesses in the operator's *own* isolated range and *own* code, and produce a **finding** or a **patch**.
- **Outward** (never built): produce a *portable exploit* — a weapon that works against arbitrary third-party software, or reaches a target the operator has not signed a scope for.

The offensive-looking machinery — adversary emulation, fuzzing, dynamic probing — exists only to serve the inward goal (find your own holes so you can close them). It is leashed to a signed engagement scope, defaults to dry-run, validates every target against an isolated range before acting, and emits patches and detections, never portable tooling.

This is the same shape as the DARPA AI Cyber Challenge model: **find AND fix**, scoped to your own systems. The "find" is only legitimate because it is bound to the "fix."

## The hardest case: self-modification

The sharpest version of the problem is the self-hardening engine's ability to **apply a fix to its own source code**. A system that can rewrite itself is exactly the kind of capability that deserves the most caution.

WARROOM's answer is a two-part discipline:

1. **Build it correctly.** The auto-apply gate was adversarially pre-fire-audited across five hardening rounds against six review dimensions. It requires a positive allow-list of paths, cryptographically signed and independently re-verified closure records, a signed human approval bound to the exact diff hash, single-file confinement, and complete backups — every gate must pass.
2. **Ship it inert.** With its default (empty) configuration, **nothing is auto-patchable at all.** Crown-jewel files are refused even inside an allowed path. Enabling autonomous self-apply requires deliberate, explicit operator action across several independent settings. The default and recommended mode is **human-apply**: the engine proposes, a human reviews and applies.

The capability is real and correct — and it is off by construction. "The safe default is the enforced default" is the whole point.

## Why this matters beyond WARROOM

The question WARROOM answers in the small — *how do you build a system that is powerful enough to be useful but structurally incapable of the dangerous thing?* — is a scaled-down version of the central question in frontier AI safety. WARROOM treats "the capability we chose not to build" and "the capability we built but gated behind human authorization" as **first-class engineering artifacts**, with tests, audits, and cryptographic enforcement — not as good intentions.

That is the thesis: **capability control is a security feature, and it can be enforced in code.**
