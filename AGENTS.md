# AGENTS.md — Guide for `linfini` (无尽)

`linfini` is a **methodology, harness, and template repository** — not a low-level API cheat sheet or scratchpad.

## Content Scope & Taste
1. **What belongs here**:
   - Cross-language, cross-project AI engineering playbooks (`playbooks/`).
   - Ready-to-copy project starter templates (`templates/`).
   - High-signal engineering & architecture case studies (`case-studies/`).
2. **What does NOT belong here**:
   - Low-level SDK/API bugs tied to a single app (keep those in each project's own `LESSONS.md`).
   - Raw link dumps or unverified "read later" bookmarks.
   - Private business logic, credentials, personal data (PII), or machine-local paths (`file:///Users/...`).

## Maintenance Rules
- **Concise & actionable**: Prefer 1–2 page playbooks with concrete checklists over long essays.
- **Public-safe anonymization**: Whenever distilling lessons from a private project into `linfini`, strip project-specific secrets, private filenames, and personal paths.
- **Keep the index synchronized**: Whenever adding, renaming, or removing a file in `playbooks/`, `templates/`, or `case-studies/`, update the directory tree in `README.md` in the same commit.
- **No `TODO:` / `FIXME:` stubs**: Ship complete, readable documents or omit them.
