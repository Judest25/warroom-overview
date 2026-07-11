# Safety Model

WARROOM's safety is **structural** — enforced in code and cryptography, not by policy or good intentions. The load-bearing floors:

## 1. Default-OFF, everywhere

Every dangerous or novel surface — active response, exploit execution, lateral movement, command-and-control emulation, red-team operations, fuzzing, firewall enforcement, autonomous learning, the command agent — is **inert until an explicit feature flag is set**. Importing a module subscribes to nothing, contacts no model, and touches no filesystem. The flags actually gate behavior; they are not decorative.

## 2. Inward-only leash

Offensive-looking capability is bound to the operator's **own** systems:

- Attack tooling validates every target against a **signed engagement scope** or the loopback interface **before** any subprocess spawns or network call is made — out-of-scope targets are refused, not warned about.
- Adversary emulation defaults to **dry-run**; live execution requires deliberate opt-in.
- The self-hardening engine patches **only WARROOM's own code**.

## 3. Human-in-the-loop by default

The one capability that could self-modify the platform — auto-applying its own patches — is built to a watertight standard but **ships parked**. The default path is: the engine proposes, a human reviews, a human applies. Unlocking autonomy requires several independent, deliberate operator settings.

## 4. Cryptographic provenance

Findings, patch proposals, re-verification closures, and human approvals are each **Ed25519-signed and domain-separated**, so no signature can be replayed as a different kind of record, and any tampering is detectable. Verification is **fail-closed**: an empty trusted-key set trusts nothing.

## 5. Local-first AI, on a leash

- The reasoning core runs on **self-hosted models** — no data egress to any cloud API.
- Model endpoints are **loopback-only**, validated before any call (no server-side request forgery).
- A **model-licensing guard** restricts attack/coding paths to permissively-licensed model families and refuses others, fail-closed.
- The agentic coding loop runs inside a **verified no-egress sandbox** (a network namespace proven to block egress before the session starts) with a stripped environment (no secrets reach the child), an isolated worktree, iteration and time caps, and a **≤10-second kill-switch** that reaps the entire process tree.

## 6. Least-authority operations

Mutating operations require the conjunction of: an explicit confirmation flag, strict per-action human approval, a signed in-scope engagement, and — for the highest-blast-radius actions — additional policy checks. Automated chaining is bounded and never bypasses per-step approval.

## 7. Secrets discipline

No credentials, keys, tokens, or connection strings live in the repository. Secrets are supplied only through the environment or a secret manager; signing keys live outside the tree; runtime state is written with restrictive file permissions.

---

The through-line: **the safe default is the enforced default.** A reviewer can verify each of these floors in code rather than trusting a promise — and the platform's own audit framework includes probes that assert these invariants hold and would fail if they were removed.
