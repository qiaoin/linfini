# L'Infini (无尽)

An **AI-Native Engineering Playbook & Harness Kit** — capturing what stays invariant when AI coding agents can rewrite implementations in hours.

> **Name origin**: Su Shi's *Former Ode on the Red Cliffs* (《前赤壁赋》):
> 「盖将自其变者而观之，则天地曾不能以**一瞬**（*L'Instant*）；自其不变者而观之，则物与我皆**无尽**（*L'Infini*）也。」
>
> In the AI Agent era, implementations are ephemeral (*the changing*). What endures (*the invariant*) is **problem clarity, semantic contracts, verification harnesses, and architectural taste**.

---

## Core Philosophy (01 · 02 · 03)

AI coding agents act as a **bidirectional amplifier**: clear thinking is amplified into leverage; sloppy thinking is amplified into debt. Human engineers focus on three invariant responsibilities:

1. **01 · Define the Problem & Invariants** — Clarify what must never break (semantic contracts, immutable history, explicit risk boundaries) before writing code.
2. **02 · Build the Harness & Verification Gates** — Replace manual line-by-line code review with fast static guardrails, deterministic tests, property-based tests, differential oracles, real-world replay gates, and performance baselines.
3. **03 · Review Direction & Subtract** — Periodically audit real usage, graduate solved pitfalls into mechanical checks, retire temporary scaffolds, delete dead code outright, and swap external building blocks only when real bottlenecks emerge.

---

## Repository Structure

```text
linfini/
├── README.md                                  # Philosophy and living index
├── AGENTS.md                                  # Contribution & anonymization contract
├── playbooks/                                 # Cross-language AI engineering methodology
│   ├── 01-problem-and-3-tier-boundary.md      # 01. Problem framing & 3-Tier boundary model
│   ├── 02-harness-and-verification.md         # 02. Harness architecture & verification pyramid
│   └── 03-subtraction-and-seams.md            # 03. Subtraction, SCAFFOLD retirement & seam design
├── templates/                                 # Copy-and-go starter kit for new projects
│   ├── AGENTS.md.tmpl                         # Universal AI coding agent contract
│   ├── LESSONS.md.tmpl                        # Rule-of-Three graduated lessons log
│   └── verify-guards.sh.tmpl                  # Portable Stage 1 static guardrails script
└── case-studies/                              # Dissections of real-world builders & systems
    └── 2026-12-tyrchen-microscope.md          # Tyr Chen's 2026 year & open-source harness audit
```

---

## How to Use This Repo

- **Starting a new project**: Copy `templates/AGENTS.md.tmpl`, `templates/LESSONS.md.tmpl`, and `templates/verify-guards.sh.tmpl` into the new repo and tailor the 3-Tier boundaries in 5 minutes.
- **After hitting a project milestone**: Extract proven, project-agnostic engineering patterns back into `playbooks/` (keep low-level API quirks inside each project's own `LESSONS.md`).
- **Studying great builders**: Add concise architecture & harness dissections to `case-studies/`.
