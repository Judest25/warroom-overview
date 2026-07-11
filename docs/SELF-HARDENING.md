# The Self-Hardening Engine

The self-hardening engine is WARROOM finding and fixing weaknesses in **its own code** — an inward-bounded, AI-driven *find-and-fix* loop modeled on the DARPA AI Cyber Challenge. Its output is a signed, human-reviewable patch, never a portable exploit.

## The loop

```
  five find pillars ─▶ signed findings ledger ─▶ patch proposal ─▶ shadow re-verify ─▶ human applies
   (fuzz · SAST ·        (append-only,           (local LLM       (does the fix       (default path;
    DAST · dep/CVE ·      Ed25519-signed,         drafts a         actually close      auto-apply is
    logic)               tamper-evident)          minimal diff)    the finding?)       built but parked)
```

### 1. Find — five discovery pillars

- **Fuzzing** — API and signal-level input mutation to surface crashes, hangs, and auth/authz bypasses.
- **Static analysis (SAST)** — pattern-based scanning for insecure code (unsafe subprocess use, dangerous deserialization, disabled TLS verification, hardcoded secrets, etc.), with an operator-owned local ruleset.
- **Dynamic analysis (DAST)** — running-system probing.
- **Dependency / CVE scanning** — manifest drift plus known-vulnerability matching against a local knowledge cache.
- **Business-logic probing** — an LLM-driven pillar that reasons about logic flaws a pattern matcher misses.

Every finding lands in an **append-only, cryptographically signed ledger**. There is no silent finding: a finding is recorded *and* registered with the efficacy accounting in the same operation, and self-hardening findings are isolated from the live-detection metrics so soak volume can never distort the production detection gate.

### 2. Propose — a local coding agent drafts the fix

A finding becomes a prompt to a **local LLM coding agent** (self-hosted, loopback-only) that is instructed to draft the *smallest safe patch* to WARROOM's own code — explicitly inward-bounded, never an exploit. The resulting unified diff is:

- **confined to the finding's single target file** — a diff that touches any other file is rejected;
- **review-only** — it is *data*. The proposer runs no `apply`, writes to no tracked file, mutates no working tree. The only bytes written are a signed proposal artifact in a permission-locked store;
- **Ed25519-signed and domain-separated**, so a proposal signature can never be replayed as any other kind of record.

### 3. Re-verify — a shadow environment checks the fix

Before a fix is trusted, a shadow re-verification re-runs the relevant discovery pillar against the proposed change to confirm the finding is actually closed — and, critically, it **fails closed**: if the re-scan can't run, the closure is recorded as *not closed*, never silently as closed.

### 4. Apply — human by default, autonomous only if deliberately unlocked

The recommended and default path is **human-apply**: an operator reviews the proposal and its verified closure, then applies it through a fully audited gate.

Autonomous self-apply exists but is **parked by construction** (see [DESIGN-PHILOSOPHY.md](DESIGN-PHILOSOPHY.md)): with the default configuration nothing is auto-patchable, and unlocking it requires several independent, deliberate operator settings plus a positive path allow-list and pinned trusted keys.

## Why the design is interesting

- It treats *"the AI can rewrite the system's own code"* as the highest-risk capability in the whole platform and wraps it in the strongest controls — signing, single-file confinement, fail-closed re-verification, human approval, and a default-inert apply gate.
- The engine runs on a fast local mixture-of-experts coding model, so a find-to-proposal cycle completes in seconds while staying entirely on-device.
- Every part is default-OFF and independently gated, so the engine can run in a pure *observe/find* mode indefinitely before any fix is ever proposed, and in *propose-only* mode indefinitely before any fix is ever applied.
