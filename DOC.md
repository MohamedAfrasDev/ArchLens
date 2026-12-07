# ArchLens — Documentation Plan and Build Phases

## Overview

This plan covers the documents to write and the phases to build ArchLens between Dec 7 and Dec 22, 2026. The Devpost deadline is Dec 23, 1:30am Sri Lanka time, so Dec 22 is the last full day and Dec 21 is the target submission day.

Documentation is part of the judged product. Presentation (20%) and Design (20%) depend on what judges read and watch, and Technological Implementation (20%) depends on judges being able to verify your claims. Every document below exists for a specific judge, user or future-you reader.

- **Build model:** solo developer with AI coding agents, one pure TypeScript engine shared by every integration.
- **Scope tiers:** P0-A is the minimum viable submission: an installable Jira app, the engine, three contract types, ADR import and approval, the Sandbox, evidence with ADR traceability, and a basic graph. P0-B adds live Bitbucket enforcement, contract publication, Jira remediation and the baseline-versus-proposed graph. P1 is MCP and the Rovo agent.
- **App structure:** likely two Forge apps (Jira/Confluence, and Bitbucket), confirmed by the Day 1 spike.
- **Rule:** a phase is not done until the docs it lists exist. Docs cover only the implemented feature set, and a deferred feature is listed as out of scope.
- **Send today:** ask the Codegeist organizers whether one submission may include two Forge installation links. The rules do not answer this.

## Documentation principles

Write each document in the same commit as the code it describes, and claim only what you have measured. These six rules keep the docs honest and keep them from eating build time.

- **Write with the code.** Every phase lists its docs. Budget about 45 minutes a day, so Dec 20 and 21 are for polish, not for authoring.
- **Claim only what you measured.** Timings, parser coverage and accuracy come from recorded runs and go in the Test Report. Anything unmeasured is labelled a design target.
- **State limits openly.** Unsupported import patterns, repository size caps and Preview features such as `rovo:mcp` each get a stated limit. Judges ask whether the app is real, and honest limits answer that.
- **Dogfood the product.** Record ArchLens's own build decisions as ADRs in the format ArchLens imports. One contract can then protect the project itself: the `engine` package must not import any `@forge/*` module.
- **One source of truth.** The NovaCommerce fixture repo feeds the Sandbox, the Bitbucket demo repo, the tests and the screenshots.
- **Short beats complete.** A one-page doc that exists is worth more than a long one that doesn't. Open every doc with the sentence a reader can act on.

## Documentation inventory

Ten documents cover the project, and each is tied to the phase that writes it. Phase numbers match the build phases below. The budget is about 11 hours in total at 45 minutes a day, which is why related material is merged into fewer files.

| #   | Document                  | Audience                      | Contents                                                                                       | Location               | Written in                                                   |
| --- | ------------------------- | ----------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------- | ------------------------------------------------------------ |
| 1   | README                    | Everyone                      | Product introduction, quickstart, stack, navigation                                            | `README.md`            | Stub in Phase 1, final in Phase 7                            |
| 2   | Judge Guide               | Judges                        | Install, Sandbox scenarios, live setup (merge check and contract publication), troubleshooting | `INSTALL.md`           | Draft in Phase 2, live setup in Phase 3, verified in Phase 6 |
| 3   | Architecture Overview     | Judges, developers            | Components, the two apps, deployment, data flow, one diagram                                   | `docs/architecture.md` | Draft in Phase 0, final in Phase 4                           |
| 4   | ADRs                      | Team, judges, ArchLens itself | The eight build decisions, in the format ArchLens imports                                      | `docs/adr/`            | Phase 0 onward                                               |
| 5   | Contract Reference        | Architects                    | Schemas, lifecycle, approved versus published, package-specifier targets                       | `docs/contracts.md`    | Phases 1 and 2, publication in Phase 3                       |
| 6   | Engine Reference          | Developers, judges            | Parser coverage, algorithms, repository snapshot rules, limits, failure states                 | `docs/engine.md`       | Phase 1, updated in Phase 3                                  |
| 7   | Security and Threat Model | Judges, reviewers             | Scopes, roles, threats, mitigations, data handling                                             | `docs/security.md`     | Draft in Phase 3, final in Phase 6                           |
| 8   | Test Report               | Judges                        | Spike log, fixtures, benchmarks, test evidence                                                 | `docs/test-report.md`  | Spike entries from Phase 0, final in Phase 6                 |
| 9   | MCP and Agent Reference   | Agent builders                | Tools, permissions, admin enablement. Only if MCP is implemented                               | `docs/mcp.md`          | Phase 5, if implemented                                      |
| 10  | Demo and Submission       | You, judges                   | Demo script, shot list, Devpost text                                                           | `docs/demo.md`         | Draft in Phase 4, final in Phase 7                           |

## Document specifications

Each key document has a fixed outline so you can write it in one sitting. The Judge Guide and the Devpost text matter most, because judges read them first.

**Judge Guide**

1. The 60-second path: install, open ArchLens, open the Sandbox, run the direct-database-import scenario, inspect the violation, apply the sample fix, recheck.
2. Install steps with the exact install link and the Atlassian product it targets.
3. A table of the six Sandbox scenarios with the contract tested and the expected result.
4. The optional live path: the demo Bitbucket repo, enabling custom merge checks, marking the ArchLens check Required, and the expected block.
5. Contract publication: how an approved contract is exported and committed, and why approved does not yet mean published.
6. A plain statement of what is simulated (bundled files) and what is real (the engine and the merge check).
7. Three to five likely failures and their fixes. Someone else must complete this guide on a clean site before it counts as done.

**Architecture Overview**

- One diagram of the UI, resolvers, application services, engine, adapters and storage, split by app.
- The data flow for the Sandbox path and for the live pull-request path.
- Where contracts live and why, taken from the Phase 0 decision.
- The rule that the engine imports nothing from Forge, with a link to its ADR.

**Contract Reference**

- A schema and a YAML example for each of the three contract types.
- Targets may be repository paths or external package specifiers such as `@forge/**`. The evaluator matches the import specifier as well as the resolved path.
- The lifecycle: draft, approved, retired. Approved versions are immutable and a change creates a new version.
- Publication is tracked separately from approval. A contract approved in Jira is not active in Bitbucket until it is published.
- Who may approve, and the pattern syntax (glob patterns, module and layer definitions).
- The ADR import format, shown below.

**Engine Reference**

- A table of constructs and whether each is supported: static imports, re-exports, literal dynamic imports, literal `require`, `tsconfig` paths, workspace packages, type-only imports, computed dynamic imports.
- Size caps for files, changed files and repository size.
- Every cause of an Inconclusive result, including an unresolved internal import and a diverged destination branch.
- Snapshot rules: the source branch, the destination branch and the post-merge result are different states. Verification covers the merged result only when the destination has not diverged since the pull request was created.
- The result key that makes a verification reproducible: commits, contract snapshot and engine version.

**MCP and Agent Reference (only if implemented)**

- For each tool: purpose, input schema, output, errors and required permission.
- What agents cannot do: approve contracts, change policy, disable checks.
- How an admin enables external access, and the Preview status of `rovo:mcp`.
- One example agent transcript.

**Security and Threat Model**

- Each requested scope and why it is needed.
- The role table and the threat-and-mitigation table.
- What data is stored and what is logged.
- How untrusted repository content is handled (parsed, never executed).

**Test Report**

- A spike log with one entry per platform test: status, environment, expected behavior, observed behavior, evidence (screenshot, commit, timing), decision and remaining limits.
- The fixture list and a matrix of which fixture exercises which rule.
- Pass and fail results and a timing table for the engine locally and inside Forge.
- Every number carries a date and a commit hash.
- Known gaps, stated plainly.

**Demo Script and Shot List**

- Per scene: goal, screen, narration, data setup and a fallback take.
- The rules ask for under 5 minutes and say judges are not required to watch beyond that. Aim for the full story inside the first 3 minutes anyway: the violation, the contract, the failing pull request, the evidence, the Jira task and the passing fix, plus agent guidance if it was built.
- Use the remaining time for technical explanation and Sandbox instructions, with a total of at most 4 minutes 45 seconds.
- Record scenes separately so one failure never forces a full re-record.

**Devpost text (kept in `docs/demo.md`)**

- Problem, solution, how it works, and how it meets the Forge requirement (the modules used).
- Category and bonus-prize claims, written only for features that work.
- Links and what comes next. Reuse the README wording.

**Importable ADR template**

```yaml
decision_id: ADR-001
title: Service database ownership
status: accepted
owner: Platform Engineering
decision: Services must not access databases owned by other services.
contracts:
  - type: forbidden_dependency
    source: services/order/**
    target: services/payment/database/**
    approved_alternative: "@payment/api-client"
    severity: error
```

**The eight build ADRs**

1. ADR-0001: Pure TypeScript verification engine, protected by an ArchLens contract that forbids `packages/engine/**` from depending on `@forge/**`.
2. ADR-0002: Forge app registration and deployment structure.
3. ADR-0003: Contract storage and publication.
4. ADR-0004: Parser and supported syntax.
5. ADR-0005: Inconclusive verification policy.
6. ADR-0006: Immutable contract versioning.
7. ADR-0007: Repository snapshot and merge-state semantics.
8. ADR-0008: Agent authorization and trust boundaries.

Only decisions the dependency engine can check become contracts. The rest stay as plain records.

## Build phases at a glance

&#91;embedded content: build roadmap · 8 phases, 8 gates\]

The Dec 7–8 spike decides the plan, Phase 1 proves one rule end to end before any other rule is built, and the Dec 19 freeze protects the result. Dec 22 is a buffer day. P0-A (Phases 0–2) is the minimum submission, P0-B (Phases 3–4) adds live enforcement and remediation, and P1 (Phase 5) is conditional and cut first.

## Phase details

Each phase has a goal, its work, the docs it must produce, an exit gate and a cut rule. Do not start the next phase until the gate is met, unless a cut rule says to move on. Scope tiers: **P0-A** is an installable Jira app, the real engine, three contract types, ADR import and approval, the Sandbox, evidence with ADR traceability and a basic graph. **P0-B** is the live Bitbucket merge check, secure contract publication, Jira remediation and the baseline-versus-proposed graph. **P1** is MCP and the Rovo agent.

**Phase 0. Spike and decisions (Dec 7–8)**

- **Goal:** prove the riskiest assumptions before building anything else, and log every result in the spike log.
- **Work:**
  1. Deploy a minimal Bitbucket merge-check app, mark it Required in a test workspace, and confirm that a failing result blocks the merge and a passing one allows it. Record the plan and permissions the Required setting needs.
  2. Fetch pull-request metadata and a changed file's content through the Bitbucket API, and time it. Record exactly which commits the source and destination hashes point to, and what happens when the destination branch moves after the pull request is opened.
  3. Import `typescript` into a Forge function and record bundle size and cold-start time. If it is too heavy, test a type-stripper such as `sucrase` plus a lexer on fixtures. `es-module-lexer` may not handle TypeScript syntax, so do not assume it works.
  4. Deploy a Custom UI page that renders a React Flow graph.
  5. Create a Jira issue from a Forge resolver, to prove the permission path early.
  6. Deploy a minimal `rovo:mcp` module with one tool that returns a sample contract, and call it from an external MCP client. Record the admin steps needed.
  7. Choose the contract storage path (repo file versus shared backend) and install the app on a clean site.
  8. Confirm the workspace layout bundles with `forge deploy`, and create the repo with ADRs 0001 to 0003.
  9. Email the Codegeist organizers: can one submission include two Forge installation links?
- **Spike log format:** one entry per test with Status, Environment, Expected, Observed, Evidence, Decision and Limitations.
- **Docs:** spike log (started in `docs/test-report.md`), ADR-0002 and ADR-0003, Architecture draft.
- **Exit gate:** a Required check blocks a real pull request, the storage path is chosen, and the MCP and Jira spikes have a recorded result, pass or fail.

**Phase 1. Vertical slice and engine core (Dec 9–11)**

- **Goal:** one rule, the forbidden dependency, runs end to end inside the installed Jira app before any other rule is built.
- **Work:**
  1. Parser and resolver using `typescript` `createSourceFile` (or the fallback chosen in Phase 0): static imports, re-exports, literal dynamic imports, literal `require`, relative paths, `tsconfig` paths and external package specifiers. No hand-written tokenizer.
  2. Dependency graph: adjacency lists, incremental updates, serializable snapshots.
  3. Zod schema for the forbidden-dependency contract, the evaluator, evidence objects and the passed, failed and inconclusive states. Unresolved internal imports count as incomplete coverage and give Inconclusive.
  4. The NovaCommerce fixture repo with 20 to 40 files.
  5. The slice: a structured ADR is imported, an approved contract is created, the engine verifies a fixture in the Sandbox, evidence is shown, the fix is applied and the check is re-run to pass.
  6. After the slice works, add the layer-boundary and module-cycle rules with table tests.
- **Docs:** README stub, ADR-0001, ADR-0004, ADR-0005, first drafts of the Contract Reference and the Engine Reference.
- **Exit gate:** the single-rule slice works end to end in the installed app, and every fixture produces its expected result under Vitest with no Forge import in the engine.
- **Cut rule:** drop workspace-package resolution and rename handling before dropping any rule. If the slice is not working by Dec 10, stop adding rules until it is.

**Phase 2. Contract lifecycle and Sandbox, completing P0-A (Dec 12–14)**

- **Goal:** a judge can install ArchLens and run the full workflow without Bitbucket.
- **Work:** Contract Studio (draft, validate, preview matched files, approve, version, retire), the contract publication workflow (approve, export a versioned policy, commit it through an authorized workflow, verify against the protected revision), approved and published shown as separate states, structured ADR import from a Confluence page, the Overview and Contracts screens, a basic architecture graph, and a Sandbox that runs six scenarios through the real engine on bundled fixtures. Install into a clean test site. Manual export with admin-controlled publication is acceptable, and the docs say so honestly.
- **Docs:** Judge Guide draft (`INSTALL.md`), final Contract Reference, ADR-0006.
- **Exit gate:** someone other than you completes the 60-second path, and approved contract versions cannot be overwritten.
- **Cut rule:** keep import and edit, and drop manual-creation variants and the retire action.

**Phase 3. Live enforcement, first half of P0-B (Dec 15–16)**

- **Goal:** a real pull request is blocked and then passes after the fix.
- **Work:** the Bitbucket adapter (pull-request metadata, changed files, content at commit hashes), a cached baseline index, contract retrieval through the chosen path, and the merge-check adapter. The merge check returns success only when the status is passed, and Bitbucket's Required versus Not required setting controls blocking. Re-verify on merge, and build a demo repo with one violating and one corrected pull request.
- **Mandatory merge-state test:** verify against the source branch, the destination branch and the post-merge candidate separately. If the destination has diverged since the pull request was created, return Inconclusive rather than a pass.
- **Docs:** live setup section of `INSTALL.md`, security draft, Engine Reference updated with measured timings and snapshot rules, ADR-0007.
- **Exit gate:** the Required check blocks the violating pull request and passes the corrected one, the merge-state test passes, and both runs are recorded as fallback takes.
- **Cut rule:** if a full baseline scan exceeds limits, cap the supported repository size and cache the index. If the Required check is unavailable, ship the check as advisory and remove every merge-blocking claim from the docs, video and Devpost text.

**Phase 4. Graph, evidence and Jira (Dec 17–18)**

- **Goal:** the evidence story is complete and readable at a glance.
- **Work:** the React Flow architecture map with a baseline and proposed toggle, a violations filter and node and edge inspection; the Verifications screen with code evidence and the linked ADR; and Jira issue creation using a reservation record keyed on the violation fingerprint. The documented guarantee is that it prevents duplicate remediation issues during normal repeated requests and tracks unresolved creation attempts. Concurrent creation is a known edge case.
- **Docs:** final Architecture Overview, Demo and Submission draft.
- **Exit gate:** every P0-A and P0-B item works end to end.
- **Cut rule:** reduce graph interactions to select and filter.

**Phase 5. Agent layer (Dec 19, conditional)**

- **Goal (P1):** coding agents can fetch constraints and verify their work.
- **Work:** the Phase 0 spike already proved the MCP path, so this phase expands it. Expose `get_architecture_contracts`, `verify_proposed_change` and `explain_architecture_violation` through `rovo:mcp`, calling the same application services as the UI, and restrict agents to contracts they are authorized to see. Test with an external client. Add a Rovo agent only if time remains. A submission can win only one bonus prize, so do not spend time on both.
- **Docs:** MCP and Agent Reference (`docs/mcp.md`), ADR-0008. If MCP is cut, skip both and list MCP as out of scope.
- **Exit gate:** feature freeze at the end of the day, whatever state this phase is in.
- **Cut rule:** drop the Rovo agent first, then MCP if the external-client test fails twice.

**Phase 6. Harden and docs (Dec 20)**

- **Goal:** the product and its docs survive a first-time user.
- **Work:** run the 29-item test checklist, have a second person install on a clean site using the Judge Guide, record measured timings, run the security checks (roles, agents cannot edit policy, Inconclusive never passes, agents cannot read unauthorized contracts), and fix bugs only.
- **Docs:** final test report, final security and threat model, verified Judge Guide, final README. All documentation applicable to the implemented feature set must exist, and deferred features are explicitly out of scope.
- **Exit gate:** clean-site install works and no known blocker remains.

**Phase 7. Demo and submission (Dec 21–22)**

- **Goal:** submit on Dec 21, and keep Dec 22 as a buffer.
- **Work:** record the scenes separately (4 minutes 45 seconds at most, with the whole core story in the first 3 minutes), upload the video to YouTube as public, write the Devpost text, choose the category and bonus claims, and open every link in a private window. The deadline is Dec 23, 1:30am Sri Lanka time.
- **Docs:** final `docs/demo.md` (demo script, shot list, Devpost text) and final README.
- **Exit gate:** Devpost shows the submission as complete, and every link works logged out.

## Decision gates and cut rules

Seven gates decide whether to continue or cut, and the cut order is fixed in advance so you never debate it under pressure. Engine correctness, the Sandbox and honest Inconclusive handling are never cut.

| Gate | Date          | Question                                                                                                                             | If the answer is no                                                                                           |
| ---- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| G0   | End of Dec 8  | Does a Required check block a real pull request, is contract storage decided, and did the MCP and Jira spikes get a recorded result? | Ship live enforcement as advisory only, remove merge-blocking claims, and make the Sandbox the judged product |
| G1   | End of Dec 11 | Does one rule run end to end in the installed app, and do all three rules pass every fixture with no Forge import in the engine?     | Stop new work and fix the slice and the engine, which everything else depends on                              |
| G2   | End of Dec 14 | Is P0-A complete, and can someone else install and run the Sandbox end to end?                                                       | Cut Phase 5 now and use its day to fix install and Sandbox                                                    |
| G3   | End of Dec 16 | Does a real pull request fail and then pass after the fix, and does the merge-state test pass?                                       | Show the recorded takes in the demo and describe live enforcement as a configured option                      |
| G4   | End of Dec 18 | Is every P0-A and P0-B item working end to end?                                                                                      | Cut graph interactions to select and filter, and skip the Rovo agent                                          |
| G5   | End of Dec 19 | Is the feature set frozen?                                                                                                           | Freeze anyway and remove anything half-built from the UI                                                      |
| G6   | End of Dec 20 | Does a clean-site install work for a second person?                                                                                  | Spend Dec 21 morning on install fixes, and record the demo afterwards                                         |

**Cut order, first to last**

1. Rovo architecture agent.
2. MCP tools, if the external-client test fails twice.
3. Teamwork Graph and Marketplace submission, which are already out of scope.
4. Manual contract creation and the retire action in the Studio.
5. Graph interactions beyond select and filter.
6. Workspace-package resolution and rename handling in the engine.
7. Live Bitbucket as a judged path, keeping it as a demo-video scene only.

## Risk register and fallbacks

The two highest risks are contract sharing between the two apps and judges being unable to reach the live path, and both are tested in Phase 0. Likelihood and impact are my judgment, not measured values.

| Risk                                                                                                                                  | Likelihood | Impact | Early signal                                              | Fallback                                                                                                                                                        |
| ------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ------ | --------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Contracts cannot be shared between the Jira/Confluence app and the Bitbucket app, because Bitbucket is not in multi-app compatibility | High       | High   | Day 1 test shows no shared storage                        | Read contracts from a versioned file in the repo's protected destination branch; if that fails, a small Supabase backend that validates Forge Invocation Tokens |
| Codegeist accepts only one app or install link, or two Forge registrations affect eligibility                                         | Medium     | High   | Organizer reply, or the rules or hackathon manager say so | Make the Jira/Confluence app the judged product with the Sandbox, and show Bitbucket enforcement in the video                                                   |
| The merge check cannot fetch what it needs, or cannot block                                                                           | Medium     | High   | Day 1 spike fails                                         | Ship an advisory check, remove every merge-blocking claim, and keep the Sandbox as the judged path                                                              |
| The Required merge check is unavailable on the plan or with the permissions judges have                                               | Medium     | Medium | Spike log shows plan or admin limits                      | Document the limit, offer the advisory path, and rely on the recorded takes                                                                                     |
| Source and destination branches diverge, so the verified state is not the merged state                                                | Medium     | High   | The Phase 3 merge-state test fails                        | Return Inconclusive when the destination moved, and document it in the Engine Reference                                                                         |
| A contract is approved in Jira but never published to the repository                                                                  | Medium     | Medium | The check passes with no contract loaded                  | Show approved and published as separate states, and make the check report a missing contract as Inconclusive                                                    |
| The policy changes while a verification is running                                                                                    | Low        | Medium | Results cite two contract versions                        | Bind each verification to an immutable contract snapshot and record its version                                                                                 |
| Unresolved internal dependencies make a result look complete                                                                          | Medium     | High   | A fixture import fails to resolve                         | Report incomplete coverage and return Inconclusive                                                                                                              |
| An agent reads contracts it is not authorized to see                                                                                  | Low        | High   | An external client lists another project's contracts      | Authorize on the calling user, and add the agent-access check to Phase 6                                                                                        |
| Concurrent requests create duplicate Jira issues                                                                                      | Medium     | Low    | Two issues share one fingerprint                          | Use reservation records and document the guarantee as normal repeated requests, plus tracking of unresolved attempts                                            |
| A cached graph exceeds the storage limits                                                                                             | Medium     | Medium | Large fixture fails to save                               | Cap repository size, store compact snapshots, and rebuild asynchronously                                                                                        |
| Judges cannot install or follow the Sandbox                                                                                           | Medium     | High   | A second person gets stuck                                | Shorten the 60-second path, add in-app help, fix before any new feature                                                                                         |
| Scope creep from the blueprint                                                                                                        | High       | High   | A phase runs past its dates                               | Apply the cut order and the Dec 19 freeze                                                                                                                       |
| Inconclusive results block every pull request once the check is Required                                                              | Medium     | Medium | A demo repo is blocked with no violation                  | Keep the strict rule (success only on passed), make Inconclusive causes visible with a reason, and let the Required or Not required setting decide blocking     |
| The `typescript` package is too heavy for the bundle or cold start                                                                    | Medium     | Medium | Phase 0 bundle and timing numbers                         | Test a type-stripper such as `sucrase` plus a lexer on fixtures, and avoid a hand-written tokenizer                                                             |
| A full baseline scan exceeds invocation limits                                                                                        | Medium     | Medium | Scan time over the limit in Phase 3                       | Cap repository size, and build the cached index asynchronously on push                                                                                          |
| The workspace layout fails to bundle with `forge deploy`                                                                              | Medium     | Medium | Phase 0 deploy error                                      | npm workspaces, or build the engine to `dist` and depend on it locally                                                                                          |
| `rovo:mcp` is Preview and external access needs an admin switch                                                                       | Medium     | Low    | External client cannot connect in the Phase 0 spike       | Cut MCP, and claim nothing about it in Devpost                                                                                                                  |
| The pitch reads as a Sonar clone                                                                                                      | Medium     | Medium | Reviewers describe it as import checking                  | Lead with ADR-to-contract-to-Jira traceability in the README, demo and Devpost text                                                                             |

## Definition of done and submission checklist

The project is done when every box below is ticked, and a box is ticked only after someone has seen it work. Tick them as you go, not at the end.

**Product**

- [ ] P0-A: a judge can install the primary app without configuring Bitbucket.
- [ ] P0-A: the Sandbox runs the real engine on bundled files, and all six scenarios give their expected result.
- [ ] P0-A: all three contract types detect their intended violations.
- [ ] P0-A: authorized users can create and approve versioned contracts, and approved versions cannot be overwritten.
- [ ] P0-A: every violation links to its code evidence, contract version and source ADR.
- [ ] P0-A: incomplete verification, including unresolved internal imports, is never reported as passed.
- [ ] P0-B: contract publication works, and approved and published are shown as separate states.
- [ ] P0-B: a Required Bitbucket check blocks a violating pull request and passes the corrected one. If the Required check is unavailable, this item is removed and every merge-blocking claim is removed with it.
- [ ] P0-B: the merge-state test passes (source, destination and post-merge candidate).
- [ ] P0-B: a Jira remediation issue can be created, and repeated requests do not create duplicates.
- [ ] P1 (optional): MCP tools work from an external client, with agent access limited to authorized contracts.

**Documentation**

- [ ] All documentation applicable to the implemented feature set exists, and deferred features are explicitly out of scope. The MCP doc is required only if MCP shipped.
- [ ] Every performance or accuracy claim in the README and Devpost text matches a number in the Test Report, or is labelled a design target.
- [ ] A second person completed the Judge Guide on a clean site.
- [ ] Each of the eight build ADRs exists, and the dogfood contract for ADR-0001 runs against the repository.

**Submission**

- [ ] The demo video is under 5 minutes, public on YouTube, and shows the installed app.
- [ ] The install link opens in a private window.
- [ ] The category is selected, and bonus prizes are claimed only for features that work.
- [ ] The explanation of how the project meets the main technology requirement is written.
- [ ] The Devpost submission is complete before Dec 23, 1:30am Sri Lanka time, with Dec 21 as the target.
- [ ] A screenshot of the submission confirmation is saved.

## Appendix: repository layout and daily rhythm

This layout is provisional until the Phase 0 storage and two-app decisions are made. The one fixed rule is that `engine` never imports from Forge.

```text
archlens/
  packages/
    engine/          pure TypeScript, no @forge/* imports
      src/           parser, resolution, graph, rules, verification
      tests/         Vitest fixtures and table tests
    jira-app/        Jira and Confluence Forge app: resolvers, storage, adapters, MCP
    bitbucket-app/   Bitbucket Forge app: merge check, Bitbucket adapter
    ui/              Custom UI: React, Atlaskit, React Flow
  fixtures/
    novacommerce/    one source for Sandbox, tests, demo repo and screenshots
  docs/
    adr/             decision records in the importable format
  INSTALL.md         Judge Guide
  README.md
```

**Daily rhythm**

- **Start (30 minutes):** re-read the current phase gate and write down the day's three outcomes.
- **Build:** work in thin vertical slices and commit the matching doc change with the code.
- **Docs block (last 45 minutes):** update only the docs the current phase lists, and paste in any new measured numbers with the date and commit.
- **Close (15 minutes):** run the engine tests, note what failed, and write tomorrow's first task.
