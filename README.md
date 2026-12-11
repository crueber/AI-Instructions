# AI Instructions

The owner's baseline for a new repository and product, and the harness for an existing one.

- [REPO-BASELINE.md](REPO-BASELINE.md) is the instruction: files, both forge workflows, repository
  settings, the agent rules, the make entry point, the self-check, the product baseline, the icon,
  card, README and Pages presentation order, the OIDC-only accounts rule, the agent surfaces, and the
  greenfield and retrofit orders.
- [templates/](templates/) holds the files to copy into a new repository: the agent file, the license,
  the code of conduct, the product checklist, the make entry point, the self-check script, and the
  CI, nightly and release workflows for both forges.

## Defaults

- License: MIT. The text is [templates/LICENSE](templates/LICENSE).
- Code of conduct: [templates/CODE_OF_CONDUCT.md](templates/CODE_OF_CONDUCT.md), Christopher Rueber's
  standard.
- Development forge: use `tea` to reach it.
- Public release: use `gh` to reach it.
- Entry point: `make`. Every standardized action is a target; scripts are implementation details.
- Ask first: [templates/AGENTS.md](templates/AGENTS.md) tells the agent to ask the questions in its
  "Ask first" section before writing code.
- Product surface: if it loads in a browser, copy
  [templates/PRODUCT-CHECKLIST.md](templates/PRODUCT-CHECKLIST.md) and meet the twenty requirements
  in §12 of the baseline before launch.
- Legal pages: none by default. A single-tenant product with no accounts, forms, payments, analytics,
  third-party embeds or acceptable-use rules the user must accept publishes neither a privacy policy
  nor terms; when any of those exist, the owner decides which applies (§12).
- Presentation: choose the icon once, build the social card from it, write the README around the
  card, and build the GitHub Pages site once the core path works (§13).
- Accounts: OIDC only, never local. No password, hash, reset flow, password-setting invite or local
  MFA secret. Passage is the reference provider; any OIDC issuer works through the same code path
  (§14).
- Agent support: a full MCP server, a versioned API where remote or scripted use exists, and a CLI
  where it fits, over the same operation layer and authorization as the UI (§15).

## Use it

1. Read [REPO-BASELINE.md](REPO-BASELINE.md).
2. Copy the contents of `templates/` into the new repository root, including the dotfiles, but leave
   `PRODUCT-CHECKLIST.md` out unless the product has a browser surface.
3. Replace every `TODO` and `<!-- Replace ... -->` placeholder.
4. Complete the project-specific files the baseline lists: README, CONTRIBUTING, SECURITY, docs/.
5. If it loads in a browser, copy `templates/PRODUCT-CHECKLIST.md`, fill in the answers, and wire
   `make product-check`. The copy makes the gate require it.
6. Present it in the §13 order: choose the icon, build the social card, write the README around it
   with the developer section below the rule, and build the Pages site once the core path works.
7. If it needs accounts, add OIDC-only sign-in before any user table, test Passage first, and keep
   no local credential code (§14).
8. Add the MCP server, plus the API and CLI where they apply, over the operation layer with one
   authorization model (§15).
9. Run `make check`.

## This repository

This repository is the source of the templates and has no build of its own. The templates' Makefile
is the entry point once they are copied.
