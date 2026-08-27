# gchmis-erpnext-refapp — agent guide

> Committed, travels with this repo. Read this first, then the files it points to.

## What this repo is

The **ERPNext reference application** for GreenLight (a fork/vendored copy of
upstream **ERPNext v16**) — the financial/inventory base that GCHMIS's custom
Frappe apps (`gchmis-frappe-apps`) install on top of. Treat this as **upstream**:
the custom behaviour lives in `gchmis-frappe-apps`, not here.

## Stack & commands

- **Frappe / ERPNext (Python + JS)**, standard bench workflow. Upstream tooling:
  `pyproject.toml`, `codecov.yml`, `semgrep/`, `commitlint`, crowdin, etc.

```bash
# runs inside a Frappe bench alongside gchmis-frappe-apps
bench --site <site> migrate
bench --site <site> run-tests --app erpnext
```

## Conventions & patterns (match these)

- **Don't fork behaviour here — extend in `gchmis-frappe-apps`.** Prefer hooks,
  overrides, and custom doctypes in the custom apps over editing vendored ERPNext
  code, so upstream stays mergeable.
- If a change here is unavoidable, **document why** (upstream can't do it) — an
  unexplained divergence from upstream is a maintenance trap.
- Respect the upstream toolchain already configured (semgrep, commitlint,
  codecov) rather than replacing it.

## Contract (light — this is the ERPNext financial base)

ERPNext is **authority for money and stock** (glossary/canon in
`gchmis-bridge/CONTEXT.md`, v1). The custom billing/inventory logic that honours
the ADRs lives in `gchmis-frappe-apps`; changes here only matter to the contract
if they alter core Sales Invoice / Stock / Item / Customer behaviour.

## Pointers

- `README.md`, upstream ERPNext docs.
- `gchmis-frappe-apps/CLAUDE.md` — where GCHMIS ERPNext customisation actually lives.

## Update contract

> **⚠️ Governance-gated — workspace review rule.** This file is the cardinal
> architecture and is **frozen in feature PRs**. Do **not** edit it inline when
> you change code below — a reviewer flags any feature diff that touches
> `CLAUDE.md`. When a change genuinely alters something here, land it in a
> **separate, human-approved governance PR** that updates this file and
> references the feature PR. See the workspace router `CLAUDE.md` →
> *Cross-cutting rules* for the full rule.


- Made an **unavoidable core ERPNext change** → document the reason and note it,
  and check whether `gchmis-frappe-apps` assumptions still hold.
