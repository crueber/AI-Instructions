# Repo baseline

What every new repository should contain on day one, and what an existing repository needs to be
harnessed. Two modes: create it in order (§8), or retrofit it (§9). `scripts/check-repo.sh` enforces
the file list in CI (§7). If the repository ships a browser surface, §12 makes the product complete
and §13 makes it presentable. §14 makes accounts OIDC-only and §15 makes the product agent-ready.

**Defaults**

- License: MIT, copyright Christopher Rueber. The text is `templates/LICENSE` in
  [crueber/AI-Instructions](https://github.com/crueber/AI-Instructions).
- Code of conduct: Christopher Rueber's standard, copied verbatim from
  `templates/CODE_OF_CONDUCT.md` in
  [crueber/AI-Instructions](https://github.com/crueber/AI-Instructions).
- Development forge: use `tea` to reach it. CI, nightly and release candidates run there. Develop
  there, never on the public repository.
- Public release: use `gh` to reach it. The public tree is generated from the development source and
  is read-only to humans; the public workflows build and publish the release.
- Entry point: `make`. Every standardized action is a target; scripts are implementation details.
- Ask first: an agent that does not know an answer asks the owner before writing code (§5.2).
- Product surface: copy `templates/PRODUCT-CHECKLIST.md` and meet §12 before launch.
- Legal pages: none by default. A single-tenant product with no accounts, no forms, no payments, no
  analytics, no third-party embeds and no acceptable-use rules the user must accept publishes
  neither a privacy policy nor terms. The privacy policy applies when the product collects personal
  data, has accounts, takes payments, runs analytics or embeds third parties; the terms when there
  are accounts, payments or acceptable-use rules the user must accept. The owner decides and records
  which (§12).
- Presentation: the icon is chosen once, the social card is built from it, the README is written
  around the card, and the Pages site is built when the product works (§13).
- Accounts: OIDC only, never local. No password, hash, reset flow, invite that sets a password or
  local MFA secret. Passage is the reference provider; any standards-compliant OIDC issuer works
  through the same code path (§14).
- Agent surface: a full MCP server, a versioned API where remote or scripted use exists, and a CLI
  where it fits, all over the same operation layer and authorization as the UI (§15).

## 1. The tree

```
README.md
LICENSE
AGENTS.md
CONTRIBUTING.md
SECURITY.md
CHANGELOG.md
CODE_OF_CONDUCT.md
NOTICE                      # if you redistribute third-party work
PRODUCT-CHECKLIST.md        # if the product has a browser surface
Makefile                    # the only entry point: dev / test / check / product-check / repo-check;
                            # social-card and site render the presentation
.env.example
.editorconfig
.gitattributes
.gitignore
.dockerignore               # if you build images
docs/
  ARCHITECTURE.md
  OPERATIONS.md
  DECISIONS/0001-....md
  PLANS/0001-....md         # when an initiative needs one
assets/                     # if public product
  brand/icon.svg            # the master; every icon and the card's mark come from it
  social/card.svg           # source of the 1200x630 card
  social/card.png           # rendered by make social-card
  screenshots/              # current UI, 2x and compressed
site/                       # GitHub Pages marketing site, once the product works
.github/
  workflows/ci.yml
  workflows/release.yml
  workflows/nightly.yml
  PULL_REQUEST_TEMPLATE.md
  ISSUE_TEMPLATE/bug.yml
  ISSUE_TEMPLATE/feature.yml
  CODEOWNERS
  dependabot.yml
.forgejo/
  workflows/ci.yml
  workflows/release.yml
  workflows/nightly.yml
scripts/
  check-repo.sh
  release.sh
src/
tests/
```

## 2. Files

| Path | Required | Minimum content |
|---|---|---|
| `README.md` | yes | What it is, who it is for, how to run, how to verify, status. Card and screenshots first, developer section below the rule (§13.3). Test on a clean machine. |
| `LICENSE` | yes | MIT, copyright Christopher Rueber. Copy `templates/LICENSE`; any other license is an explicit decision. |
| `AGENTS.md` | yes | The rules in §5. |
| `CONTRIBUTING.md` | yes | Setup, gate, commit rules, review expectations, decision process. |
| `SECURITY.md` | yes | Report path, response window, supported versions, scope. |
| `CHANGELOG.md` | yes | User-visible changes per version, with an Unreleased section. |
| `CODE_OF_CONDUCT.md` | yes | Christopher Rueber's code of conduct, copied verbatim from `templates/CODE_OF_CONDUCT.md`. |
| `NOTICE` | if redistributing | Third-party names, versions, licenses, URLs. |
| `PRODUCT-CHECKLIST.md` | if browser surface | The twenty requirements and their standards, with the answers and the numbers. |
| `assets/brand/icon.svg` | if public product | The icon master. Favicons, app icons and the card's mark are generated from it (§13.1). |
| `assets/social/card.svg` | if public product | Source of the 1200x630 card; `card.png` is rendered by `make social-card` and committed (§13.2). |
| `assets/screenshots/` | if public product | Current screenshots of the shipped UI, 2x and compressed, used by the README and the site (§13.3). |
| `site/` | if marketing site | Static Pages site: landing, support, changelog, 404, and legal pages only when they apply (§13.4). |
| `Makefile` | yes | The only entry point. The targets in §6; the same targets CI runs. |
| `.env.example` | yes | Every variable, safe defaults, no real secrets. OIDC issuer, client, redirect and scopes when accounts exist. |
| `.editorconfig` | yes | Indent, charset, final newline. |
| `.gitattributes` | yes | Line endings, binary types, generated files marked. |
| `.gitignore` | yes | Build output, dependencies, local config, secret files. |
| `.dockerignore` | if container | Build context exclusions. |
| Toolchain pin | yes | `go.mod`, `.nvmrc`, `.python-version`, `rust-toolchain.toml`, or `.tool-versions`. |
| Lockfiles | yes | One per ecosystem, committed. |
| `docs/ARCHITECTURE.md` | yes | Shape, request lifecycle, storage, trust boundary, dependency direction, the OIDC flow, and the API/MCP/CLI surfaces. |
| `docs/OPERATIONS.md` | yes | Install, configure, back up, restore, upgrade, roll back, monitor, rotate the OIDC client secret. |
| `docs/DECISIONS/0001-*.md` | yes | The first ADR: the stack, and why. |
| `docs/PLANS/*.md` | when needed | Scope, phases, gates, rejected alternatives, what is unverified. |
| `.github/PULL_REQUEST_TEMPLATE.md` | if contributors | What changed, why, how it was verified, what is unverified. |
| `.github/ISSUE_TEMPLATE/*.yml` | if public | Bug (version, steps, expected, actual) and feature (problem, not solution). |
| `.github/CODEOWNERS` | if contributors | Real paths with real owners. |
| `.github/dependabot.yml` | GitHub | Ecosystem, schedule, grouping, security updates. Use `renovate.json` if you need one config for both forges. |
| `scripts/check-repo.sh` | yes | The assertions in §7. |
| `scripts/release.sh` | yes | Build and publish from a tag. |

## 3. Workflows

Forgejo runs GitHub Actions syntax. Development happens on the development forge; use `tea` to reach
it. The public repository is the release target; use `gh` to reach it. It is a generated mirror,
read-only to humans, where the release workflows run. A change starts on the development forge, never
on the public repository. Keep the two copies identical except for runner labels, artifact action
versions and token contexts. Never hand-maintain two divergent CI files: generate the second, or keep
a diff check.

| Workflow | Where | Trigger | Jobs |
|---|---|---|---|
| `ci.yml` | both forges | push, pull request, dispatch | format, lint, test, build; 15-minute budget |
| `nightly.yml` | both | schedule, dispatch | slow, race, performance; upload reports |
| `release.yml` | both | tag `v*` | build from the tag, checksums, publish |
| `publish-github.yml` | Forgejo | dispatch | rewrite the tree, run the gate, push the public mirror |
| `docker-image.yml` | GitHub | tag `v*` | build and push the image |
| `pages.yml` | GitHub | push to main, dispatch | build `site/` and deploy it from the artifact; only after primary functionality is complete (§13.4) |

The templates ship `ci.yml`, `nightly.yml` and `release.yml` for both forges. Add the optional mirror,
image and pages workflows when their triggers apply. `pages.yml` is a §13.4 trigger: it waits for
primary functionality, never the first commit.

Rules:

- Every job declares `runs-on`, `timeout-minutes` and `steps`. Parse every workflow file in the gate;
  an unparsable file fails every run in 0 seconds.
- Pin runner images and third-party actions by commit SHA. Pin tools from the repository, not the
  runner's defaults.
- Default `permissions: contents: read`. Grant write only in the job that needs it. Keep release
  secrets in an environment with required reviewers.
- No secrets on `pull_request` from forks. No `pull_request_target` that checks out untrusted code.
- Cancel superseded runs per branch. Never cancel a release run.
- The release builds from the tag, never from the branch head. A published tag is never moved.
- Nightly runs what the gate cannot afford. It reports and fails; it never blocks a merge.
- Publish artifacts with checksums and a retention period. A failed release publishes nothing: create
  a draft, upload, verify, then publish.
- On Forgejo: `tea actions workflows dispatch <file> --ref main --input key=value`.
  On GitHub: `gh workflow run <file> -f key=value`.

## 4. Repository settings

- Protect the main line: no force push, no deletion, required checks, and required review when there
  is more than one maintainer.
- Choose one merge strategy and write it in `CONTRIBUTING.md`: merge commit for history-as-changelog,
  or squash for one commit per change. Do not allow both.
- Protect tags. Only maintainers create them, and a published tag never moves.
- Enable secret scanning and push protection. Enable dependency alerts and security updates.
- Restrict Actions to selected actions, with a read-only default token. Grant write per job.
- Keep release secrets scoped to the release job, with required approval. No other job can read them.
- Disable the wiki and projects unless they are used. Docs live in the repo.
- Enable the issue and pull request templates. Create every label the templates use.
- Set the default branch, draft releases by default, and a retention period for workflow artifacts.
- If the repository is a mirror, make it read-only to humans. Every change goes through the source
  repository.

## 5. AGENTS.md

A ready copy is in `templates/AGENTS.md` of
[crueber/AI-Instructions](https://github.com/crueber/AI-Instructions).

### 5.1 Structure

- Three lines: what the repo is, the stack, where the docs live.
- Commands: the standard targets in §6.
- Questions: the decisions only the owner can answer.
- Invariants: the rules that settle arguments.
- Working rules: how to change the repo.
- Stop conditions: when to ask before acting.
- Definition of done.
- Report format.

### 5.2 Ask first

The agent asks the owner before it writes code. Ask once, in writing, and record the answers in the
repository: README, an ADR, or the plan. If an answer is unknown, mark it unknown and stop at the
point where it matters.

1. What is the product, who is it for, and what is explicitly out of scope?
2. What is canonical, and what may write it? Where do exports, mirrors and indexes come from?
3. Who are the principals (people, services, keys), how do they prove identity (OIDC issuer; no
   local accounts), and what may each do?
4. What is public and versioned, and which changes may break?
5. Where does data live, and how is it backed up, restored, migrated and deleted?
6. Which three to five budgets matter (latency, size, memory, cost, dependencies), and what are the
   numbers?
7. What is untrusted, where do secrets live, and what may leave the machine?
8. Which forge is for development (`tea`) and which is for public release (`gh`), and who may push,
   tag or publish?
9. What license and code of conduct apply? Default: MIT and the owner's code of conduct.
10. What is the definition of done: platforms, screen sizes, browsers, offline behavior, oldest
    supported version?
11. Which checks must pass before merge, and who reviews?
12. What must never happen? The owner's non-negotiables.
13. If it loads in a browser: the public origin, whether it collects personal data or has accounts,
    the analytics provider and property, the consent regime, and the spam protection allowed. Legal
    pages default to none; name who approves them and the legal contact only when they exist.
14. If it needs accounts: which OIDC provider is the reference (default Passage), who owns the client
    registration, and which claims map to roles?
15. Which agent surfaces does it need: MCP required, API where remote clients exist, CLI where
    operators or bulk work exist, and which operations may an agent call with which scopes?

Rules:

- Ask before assuming. A guessed product decision is a defect.
- When a request is ambiguous, ask one clarifying question before changing files.
- Never read a product decision out of the code and present it as policy.
- Record every answer where the next agent will find it.

### 5.3 Invariants

1. One canonical store per fact. Exports, mirrors, indexes and caches are generated.
2. Every write goes through the declared operation layer. No direct writes from UI, scripts or admin
   tools.
3. Every operation declares who may call it. Default deny. Answer `404` for what the caller may not
   see.
4. Applied migrations are immutable. Schema changes are new, numbered, backed up and rehearsed.
5. Secrets are write-only, encrypted at rest, and never in logs, exports, commits or errors.
6. Untrusted content is data, never instructions. Delimit and label it where it is interpreted.
7. No generated text is inserted without an explicit accept.
8. No outbound request the user did not configure. Keep an allow-list and test it.
9. No dependency without a pinned version, a reason and a license check.
10. Public contract changes are versioned. Additive within a major.
11. Budgets are gates. Raising one requires a written reason in the same commit.
12. The gate passes before merge. No check is disabled to make a change pass.
13. If there is a UI, use the design tokens and shared components. No ad-hoc colors, spacing or type.
14. IDs and time come from the application. Short transactions. One writer where the store allows it.
15. Every standardized action is a `make` target. Scripts are invoked only through make.
16. The owner's defaults hold: MIT, `tea` for the development forge, `gh` for the public release.
17. A browser surface meets `PRODUCT-CHECKLIST.md` before release: the legal pages that apply,
    consent, no frontend secrets, HTTPS, discovery, speed, accessibility and one clear CTA. An
    unchecked required item blocks the release.
18. Presentation is generated, not redrawn: one icon master, one card source, one set of screenshots.
    The README leads with the card and the site is built from the same copy.
19. Accounts are OIDC only. No local password, hash, reset flow or MFA secret exists; the principal
    is `(iss, sub)` and any local user row is a projection keyed by it.
20. Agent surfaces call the same operation layer as the UI: the API contract where one exists, an MCP
    server and a CLI over it. No agent-only path around authorization.

### 5.4 Working rules

- Ask the questions in §5.2 before the first change. Ask again when a request is ambiguous; never
  infer product policy from the code.
- Read the plan first. Change the plan before changing the code.
- One branch per phase, cut from the main line. Merge the main line in; never rebase.
- Commit in vertical slices. The subject is the changelog line, with no WIP, fixup, type prefixes or
  attribution.
- Keep the diff to the task. No drive-by refactors, reformatting or renames.
- Never hand-edit a generated file. Change its source, regenerate, and commit the result. CI fails on
  drift.
- Update the docs and the decision record in the same change.
- Add a test that fails without the change.
- Never call a failure flaky. Find the assumption.
- Never store a credential. Accounts are OIDC only; a password column, reset flow or local MFA is a
  defect to remove, not a feature to extend.
- Build the agent surfaces on the declared operation layer where each applies; keep one
  authorization model and one audit trail.
- Do not push to the main line, tag, release or force-push unless explicitly asked.
- Report: commits, before/after numbers, what you saw, what is unverified.

### 5.5 Stop conditions

Ask before:

- deleting or migrating data;
- rotating, reading or printing secrets;
- changing auth, permissions or the public contract;
- force-pushing, moving a tag, publishing a release;
- publishing or changing legal text, analytics, cookies or consent behavior;
- adding local accounts, passwords, MFA or a second identity store;
- widening an agent surface beyond what the UI may do, or adding a tool that writes outside the
  operation layer;
- adding a dependency with an unknown or copyleft license;
- disabling or weakening a check.

### 5.6 Definition of done

- The gate passes locally and in CI.
- A test fails without the change.
- Docs and generated files are current.
- It works on the smallest supported screen or terminal, with the keyboard, offline, and on the
  oldest supported version.
- A browser surface meets `PRODUCT-CHECKLIST.md` and records its performance and accessibility
  numbers.
- The README leads with the current social card and current screenshots, the developer section below
  the rule is true, and the Pages site is rebuilt when what the user sees changes.
- Accounts are OIDC only, tested against Passage and one other issuer; no local credential exists.
- The MCP server, and the API and CLI where present, pass one end-to-end call each against the mock
  issuer, with the same authorization as the UI.
- The recovery path is exercised if data changed.

### 5.7 Report format

- Commits, with hashes and subjects.
- What changed and why.
- Before and after numbers for every budget touched.
- What was verified, and what was not.
- Open risks.

## 6. Makefile

- Every standardized action is a target. Scripts are implementation details; nobody runs them
  directly.
- `make` with no target prints `help`, and `help` is the index of every target.
- The standard targets: `dev`, `fmt`, `fmt-check`, `lint`, `test`, `test-slow`, `bench`, `build`,
  `check`, `product-check`, `repo-check`, `social-card`, `site`, `api`, `mcp`, `cli`, `release`,
  `publish`.
- `check` is the gate. It runs format, lint, tests, `repo-check` and `product-check` in a fixed
  order; `product-check` skips when there is no checklist and fails until it is wired when there is.
- CI calls the same targets. It never calls a script that make does not expose.
- A new script lands with a target in the same change.
- `social-card` renders the committed `assets/social/card.png` from its source; `site` builds the
  Pages artifact from `site/`. `repo-check` fails when the card render is missing (§13).
- `api`, `mcp` and `cli` run the agent surfaces locally against the development issuer (§15). `api`
  is absent when the app has no HTTP API; `mcp` and `cli` are absent only when an ADR records that
  the app has none.
- Docs and `AGENTS.md` name targets, not script paths.
- Targets fail closed, print what they are doing, and work from any subdirectory.

## 7. Make the baseline self-checking

`scripts/check-repo.sh` (run as `make repo-check` and in CI) asserts:

- every required file exists and is non-empty;
- `LICENSE` names an SPDX identifier; `NOTICE` exists if third-party work is bundled;
- every workflow parses, and every job has `runs-on`, `timeout-minutes` and `steps`;
- every command CI runs exists in `Makefile`;
- the local gate and the CI gate use the same commands;
- `AGENTS.md` contains the invariants, working rules and definition of done;
- generated files are current;
- no local credential store, password hash, reset flow or MFA secret exists; OIDC is the only sign-in
  path;
- every MCP tool and CLI command maps to a declared operation, and the API contract is current;
- no secret pattern appears in the tree;
- lockfiles exist and are current;
- documentation links and examples resolve;
- every `CODEOWNERS` path exists;
- every dependency is on the allow-list and has a known license.

Run it on every push. An unchecked baseline drifts. The starter in `templates/scripts/check-repo.sh`
covers presence and workflow shape; extend it to the full list above.

## 8. Greenfield order

1. Create the repo. Add `LICENSE` (MIT), `CODE_OF_CONDUCT.md`, `README.md`, `.gitignore`,
   `.editorconfig`, `.gitattributes`.
2. Add `AGENTS.md` and `CONTRIBUTING.md` with the commands and the rules.
3. Add the toolchain pin, lockfiles, and a `Makefile` with `dev`, `test`, `check`.
4. Add `ci.yml` for both forges from one source. Add the workflow parse check.
5. Protect the main line, require CI, enable secret scanning and push protection.
6. Add `docs/ARCHITECTURE.md`, `docs/OPERATIONS.md`, and `docs/DECISIONS/0001`.
7. Add `scripts/check-repo.sh` and run it in CI.
8. Add `release.yml`. Cut a tag. Verify the artifacts and checksums.
9. Add nightly when the full gate passes 15 minutes.
10. Add the mirror workflow only when there is a public target.
11. If it ships a browser surface, copy `templates/PRODUCT-CHECKLIST.md` to `PRODUCT-CHECKLIST.md`,
    work §12, and wire `make product-check` before the first public deploy.
12. Choose the icon once (§13.1): `assets/brand/icon.svg`, the brand ADR, and every favicon generated
    from it.
13. Build the social card (§13.2), then write the README in the §13.3 order: card and screenshots
    above the rule, developer section below it.
14. When primary functionality is complete and a version is tagged, build `site/` and `pages.yml`
    (§13.4), and run `make product-check` against the deployed origin.
15. If it needs accounts, add OIDC-only sign-in before any user table or signup form (§14). Test
    Passage first, then one other issuer.
16. Add the API where the app has remote or scripted use, the MCP server and the CLI over the same
    operation layer (§15); wire `make api`, `make mcp` and `make cli`.

## 9. Retrofit order

1. Add `LICENSE`, `README.md`, `AGENTS.md`, `CONTRIBUTING.md`.
2. Protect the main line. Require the checks that already exist.
3. Add the missing forge workflow. Make both parse.
4. Add `scripts/check-repo.sh` and fix what it finds.
5. Add release-from-tag. Stop releasing by hand.
6. Add `docs/OPERATIONS.md` and `docs/DECISIONS/`.
7. Add nightly. Move slow checks out of the gate.
8. Delete checks and docs that no longer apply.
9. If it ships a browser surface, copy `templates/PRODUCT-CHECKLIST.md`, fix what §12 requires, and
   wire `make product-check`.
10. Choose the icon master and generate the favicon set from it (§13.1); then build the social card
    (§13.2).
11. Rewrite the README in the §13.3 order. When the core path is complete, build the Pages site
    (§13.4) and run the checklist against the deployed origin.
12. If accounts exist, replace the local credential code with OIDC-only sign-in and delete the
    password columns and flows in the same change (§14). Test Passage first.
13. Add the API where the app has remote or scripted use, the MCP server and the CLI over the
    operation layer; remove any second authorization path (§15).

## 10. Optional by trigger

| Trigger | Add |
|---|---|
| Second contributor | `CODEOWNERS`, PR template, required review |
| Public distribution | `NOTICE`, signed releases, mirror workflow, icon master, social card, marketing README (§13) |
| Core path complete | GitHub Pages marketing site, `pages.yml` (§13.4) |
| Accounts | OIDC-only sign-in, no local credential code (§14) |
| Agent or automation use | MCP server, `make mcp`; API where remote clients exist; CLI when operators or bulk work exist (§15) |
| Long-lived data | Backup and restore drill, migration checksums, upgrade rehearsal |
| Compliance | Audit log, data map, retention policy, access review |
| Security-sensitive | SAST, dependency review, signed commits, threat model |
| Container | `Dockerfile`, `.dockerignore`, image scan, pinned base |
| Library | Semver policy, API docs, deprecation policy |
| Browser surface | `PRODUCT-CHECKLIST.md`, `make product-check`, §12 |

## 11. License hygiene

- MIT is the default. Copy `templates/LICENSE` from `crueber/AI-Instructions`. Any other license is an
  explicit decision, recorded in an ADR.
- Add `NOTICE` when you redistribute third-party code or assets; list name, version, license and URL.
- Keep a third-party licenses file if the build vendors code.
- Check every new dependency's license in CI. Fail on unknown or incompatible.
- Never copy code from the internet without a license and attribution.
- A license change applies forward only; note it in the changelog.

## 12. Product baseline

The earlier sections make the repository complete. This one makes the product complete. It applies
to every repository that ships a browser surface: a web app, a marketing site, a docs site, a
storefront, a dashboard, an Electron renderer.

The canonical list is [templates/PRODUCT-CHECKLIST.md](templates/PRODUCT-CHECKLIST.md), copied into
the repository as `PRODUCT-CHECKLIST.md`. It holds twenty requirements with their acceptance
standards, the questions only the owner can answer, and the place to record the numbers:

1. Privacy policy
2. Terms & conditions
3. Cookie consent banner
4. Analytics setup
5. Remove frontend secrets
6. Enforce HTTPS
7. Meta titles and descriptions
8. Social preview image, built from the icon master (§13.2)
9. Favicon, generated from the icon master (§13.1)
10. Sitemap and robots.txt
11. Image alt text
12. Image compression
13. Page load speed check
14. Color contrast fixes
15. Mobile responsiveness
16. Custom 404 page
17. Broken link fixes
18. Form validation
19. Spam protection
20. Single clear CTA

The build order is §13 — icon, favicon set, social card, README, site. The numbered list is the
checklist order, not the build sequence.

Rules:

- Legal text is owner-supplied. An agent never invents, paraphrases or copies a privacy policy or
  terms from elsewhere; it drafts only when asked, marks unknowns as unknown, and records the
  owner's approval before publishing. The approved text is versioned in the repository or its
  declared source of truth.
- Legal pages default to none. A single-tenant product with no accounts, no forms, no payments, no
  analytics, no third-party embeds and no acceptable-use rules the user must accept publishes
  neither policy; `N/A` with that reason completes the item. The privacy policy applies when the
  product collects personal data, has accounts, takes payments, runs analytics or embeds third
  parties; the terms when there are accounts, payments or acceptable-use rules the user must accept.
  The owner supplies the text and records which applies. This baseline assumes a single-tenant
  product, not a multi-tenant SaaS.
- Presentation is part of the product. The icon, the card, the README and the site come from one
  source and change together (§13). The README and the site are checked in their rendered form, on
  both forges, before a release.
- Accounts are OIDC only (§14). A password field, hash, reset flow, local MFA or second identity
  store fails the checklist regardless of every other item.
- Nothing secret ships to the browser. Only explicitly public configuration reaches the client;
  privileged calls go through the server.
- HTTPS is mandatory on every host: permanent redirect, HSTS, no mixed content, monitored renewal.
- Consent precedes every non-essential script. No analytics, pixel or embed loads before an
  affirmative choice where the law requires one, and the cookie inventory is written down.
- The budgets are gates: LCP 2.5 s, INP 200 ms, CLS 0.1, WCAG 2.2 AA. Raising one needs a written
  reason in the same change.
- The automatable checks run as `make product-check` inside `make check` and CI, and in nightly when
  slow: artifacts, links, Lighthouse, axe. The rest are recorded in the checklist.
- A required item is done when it is checked against production, or marked `N/A` with a reason. An
  unchecked required item is a release blocker.
- Re-run the checklist for a new page, form, script or dependency, not only at launch. Read it top
  to bottom against production before the first launch and after every redesign.

## 13. Presentation: icon, social card, README, site

§1–§7 make the repository complete and §12 makes the product complete. This section makes it
presentable, and the order is fixed: the icon is chosen once, the social card is built from it, the
README is written around the card, and the Pages site is built last, when the product works. Each
step consumes the one before it; never start a later step on a placeholder.

### 13.1 Choose the icon once

- The icon is an owner decision. Ask (§5.2), record it in `docs/DECISIONS/000N-brand.md` with the hex
  colors, the typeface and the clear space, and do not revisit it without a reason.
- One vector master, `assets/brand/icon.svg`, on a square canvas: no text, no thin strokes, no
  gradient that dies at small sizes. It reads at 16 px, in one color, on light and dark chrome.
- If 16 px needs a different drawing, that drawing is a second master (`icon-small.svg`), chosen
  once. Never redraw the icon per size.
- Generate every derivative from the master: `favicon.svg`, `favicon.ico` (16/32/48),
  `apple-touch-icon.png` (180), the 512 maskable icon in `site.webmanifest`, the app icon, and the
  mark on the social card. A file with the icon drawn again by hand is a defect.
- Do not build the card, the README hero or the site on a placeholder icon; all three are rebuilt
  when it changes.

### 13.2 Build the social card

- One source, `assets/social/card.svg`: 1200x630, the icon, the
  product name, a one-line description of six words or fewer, and the origin. Text stays inside the
  middle 940x470 so every platform crop is safe, and nothing is smaller than 28 px at full size.
- Render it with `make social-card` — headless browser, exact 1200x630 viewport, output committed at
  `assets/social/card.png`, under 300 KB, PNG or high-quality JPEG. No window chrome, no cursor, no
  tiny UI text, and no screenshot of the app.
- The same source exports the GitHub repository preview at 1280x640, uploaded by hand in Settings →
  Social preview, and any per-page card at `assets/social/<page>.png`.
- Tags, absolute and verified in the served HTML: `og:image` with `og:image:width` and
  `og:image:height`, `og:image:alt`, `og:title`, `og:description`, `og:url`,
  `twitter:card=summary_large_image` and `twitter:image`. Relative URLs are ignored by the
  platforms.
- Verify with the platforms' preview tools after deploy (X, LinkedIn, Slack, Discord, Facebook).
  Their caches are long: when the card changes, bump `?v=N` on the image URL and check again.
- Regenerate when the icon, the name or the positioning changes. The PNG is generated output and is
  committed with its source.

### 13.3 Write the README as the marketing page

Best-of-breed order, top to bottom. A user can stop at the first rule and still succeed; a developer
starts there.

1. Hero: the social card, centered and full width, with real alt text. Product name, the one-sentence
   positioning, and the badges a stranger needs: build, latest version, license, supported platforms.
2. The problem in two or three sentences, then what the product does about it. No feature list yet.
3. One primary screenshot or a ten-second GIF directly under the hero, of the current version, at 2x
   and compressed. Screenshots live in `assets/screenshots/` and are referenced relatively; never
   hotlink, and never ship one older than the latest release.
4. The features that matter to the user, three to seven bullets, benefit first. Link the full list.
5. Quick start: install, one command to run, how to verify. Copy-pasteable and tested on a clean
   machine, on the OS most users have.
6. One primary call to action — download, try, read the docs — repeated in the hero and at the end.
   No competing primary buttons and no dead ends.
7. A horizontal rule, then **For developers**: prerequisites, `make dev`, `make test`, `make check`,
   the tree in five lines, the architecture link, `CONTRIBUTING.md`, `SECURITY.md`, the license and
   the changelog.

Rules:

- The card is the first image; every image has alt text; the README, the card and the site use the
  same words; links are absolute where GitHub renders them; check the rendered view on both forges,
  not the source.
- Every screenshot and claim matches the tagged release. A README that describes a future version is
  wrong the day it merges.

### 13.4 Build the GitHub Pages marketing site when the product works

- Trigger: primary functionality is complete — the core user path works end to end on the main line,
  `make check` is green, and a version is tagged. A site before that sells a product that does not
  exist yet, and every screenshot on it is wrong.
- Static and generated from the repository: `site/`, plain HTML and CSS or one generator, no backend
  and no runtime secrets. Reuse the README hero copy, the card and the screenshots; keep one source
  for the words wherever the generator allows it.
- Pages: `/` landing, `/support` (or contact), `/changelog`, `/404.html`, and `/privacy` and `/terms`
  only when §12 says they apply — the default is none. The landing page carries the same single CTA
  as the README.
- The site is a browser surface: `PRODUCT-CHECKLIST.md` applies in full — the legal pages that apply,
  consent, meta and Open Graph, the favicon set, sitemap and robots, alt text, compression,
  Lighthouse, contrast, responsiveness, the 404, links, forms and the CTA. Run `make product-check`
  against the deployed origin.
- Deploy with `pages.yml` on the public GitHub repository from the built artifact, never from a
  branch directory. `CNAME` for a custom origin, HTTPS enforced, previews blocked from indexing.
- Order: card, README, site, then the checklist against production. Update the site when the README's
  positioning or screenshots change, and at every release that changes what the user sees.
- Point the repository's Website field at the deployed site and its social preview at the card.

## 14. Accounts: OIDC only

An application that needs accounts uses an OIDC provider. It never has local accounts: no password
column, no hash, no reset flow, no invite that sets a password, no local MFA secret. This is an owner
decision (§5.2); an app that needs accounts without a chosen issuer stops and asks.

- Any standards-compliant OIDC provider works through the same code path, configured by environment:
  `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET` (server only), `OIDC_REDIRECT_URI` and
  `OIDC_SCOPES`. Discovery comes from `/.well-known/openid-configuration`; endpoints are never
  hardcoded per vendor.
- Passage is the reference provider: every account flow is tested against it first, then against one
  other issuer. Provider differences live in one claims-mapping table, not in branches through the
  auth code.
- Authorization Code flow with PKCE. No implicit flow, no password grant, no client secret in the
  frontend. `state` and `nonce` are single-use and checked; redirect URIs are an exact allow-list.
- Verify the ID token: signature against the issuer's JWKS, `iss`, `aud`, `exp`, `iat` and `nonce`.
  Trust `email` only with `email_verified`; never use an unverified email for linking or
  authorization.
- The principal is `(iss, sub)`. A local row may project profile and authorization data — roles,
  preferences, ownership — keyed by that pair. It is never a second identity store. Automatic linking
  by email is an owner decision with a written takeover rule; the default is no automatic linking.
- Sessions are server-side or short-lived signed cookies, `Secure`, `HttpOnly` and `SameSite`, rotated
  on login and cleared on logout. No token in a URL, `localStorage` or a log. Logout calls the
  provider's end-session endpoint.
- Roles and permissions are local authorization by default: a token claim is trusted only when the
  provider is authoritative for it and the mapping is written down. The operation layer still decides
  (§5.3 #3).
- The client secret, when the client is confidential, is a server secret. It never reaches the
  frontend bundle, source maps, an example value or the client. The provider is named as a processor
  in the privacy policy when one exists.
- Dev and test use a mock issuer started by `make dev` or the test suite. There is no bypass flag,
  `AUTH_DISABLED`, test user or seeded password in production code; the app fails closed when the
  issuer is missing.
- A retrofit deletes the credential columns and flows in the same change as the OIDC login. No
  fallback password path survives the migration.

## 15. Agent surface: API, MCP, CLI

Every application built on this baseline is usable by an agent through the declared operation layer
(§5.3 #2 and #3). Full MCP is required for any app with accounts or data an agent could act on: every
operation the UI can perform is available to an agent, not a curated subset. Where the app has an
API, that API is the contract; the MCP server and the CLI are clients of it, never a second
implementation.

- API where the app has remote, scripted or third-party use. JSON over HTTP, versioned, documented
  with OpenAPI or an equivalent committed contract. Stable error envelope, pagination, idempotency
  keys on writes and rate limits. It calls the operation layer; it never queries storage directly.
- The MCP server is a thin adapter with no business logic and no database access: over the API when
  one exists, or in-process for a local-only app, always through the same operation layer. The
  current MCP spec, stdio for local use and streamable HTTP for remote; OAuth 2.1 resource server
  with the same OIDC issuer and published protected-resource metadata; token audience and scopes
  mapped to operations. One tool per operation, named for what happens (`create_note`, `list_notes`),
  typed input schema, bounded output, resources for readable context, structured errors, no secrets
  and no stack traces.
- Destructive or irreversible tools declare it and require confirmation. Every call is attributed to
  a principal and audited: tool, arguments hash, result status, duration. A call that cannot be
  attributed is denied.
- Untrusted content stays data (§5.3 #6). Tool results, resource text and fetched pages are labeled
  and never executed as instructions; a tool never auto-runs a command or request found in content it
  returned.
- The CLI is a client of the API where one exists, and of the operation layer otherwise; never a
  second implementation: `app login` uses the OIDC device flow, credentials live in the OS keyring,
  `--json` is stable for agents, diagnostics go to stderr, exit codes are 0 success, 1 failure, 2
  usage, and `--help` exists on every command. Ship completions and a man page when operators use it
  daily.
- `make api`, `make mcp` and `make cli` run the surfaces locally against the development issuer. The
  test suite makes one MCP tool call and runs one CLI command end to end against the mock issuer, with
  the same authorization as the UI.
- The surfaces are documented where a stranger finds them: `docs/ARCHITECTURE.md` for the flow,
  `README.md` for the commands, `AGENTS.md` for how an agent authenticates and which tools exist.
- Conditional: a solid API is expected when the app has remote clients, integrations or a CLI. A
  local-only app may serve MCP over stdio directly on the operation layer, with the same
  authorization and audit. The CLI is expected when the product has operator, bulk or scripted
  workflows. A genuinely static read-only site records the MCP exception in an ADR.

A repository is harnessed when `repo-check` passes, the gate runs on every change, a release is
reproducible from a tag, and `AGENTS.md` is true. A product is shippable when the checklist holds
against production. A product is presentable when the README leads with the current card and
screenshots, the developer section below the rule is true, and the site is built from the same
source. An app is safe and agent-ready when OIDC is the only sign-in path and the agent surfaces
share one authorization model.
