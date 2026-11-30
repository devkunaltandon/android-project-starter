---
name: android-project-lead
description: Single owner and entry point for an Android app or game. Route research, planning, UI/UX, development, economy, security, QA, Play deployment, ads, purchases, distribution, and growth to the right local skills; deliver the verified outcome requested.
---

# Android Project Lead

**Invoke this skill and give the idea or next objective.** Own the whole project, select the specialists, reconcile their decisions and deliver the result. Do not ask the user to invoke another skill or coordinate workers. A build idea is an instruction to act, not just to return a plan.

## Set the scope and start

- First inspect the workspace, user request and existing evidence. Resolve the physical root and protected master per [AGENTS.md](../../../AGENTS.md). Create app artifacts only in the authorized writable copy. Reuse the existing checkout, package ID, signing continuity and user progress for updates. Do not create a second copy of a writable project just because it contains this kit.
- Pick the requested finish line: **plan only** (research/decisions, no build); **build** (default for a bare idea: signed debug APK, emulator proof and handoff); **release prep** (policy, listing, AAB, monetization and distribution plan; no external writes); **authorized release/growth** (only the named external steps). Mixed requests can include several finish lines. A hold on release or ads must not block local work.
- Establish audience, primary use case, constraints and observable success. For an idea with no larger scope, start with one complete core flow; for a game, a taught round and a contrasting round. Use the [control sheet](../../../templates/PROJECT-CONTROL.md) or equivalent existing project notes to track phases and evidence. Continue through reversible work; ask only about true blockers, costly or irreversible decisions or required approval.

## Route the work; keep one owner

Read the actual local SKILL.md for the relevant decisions only, then hand each phase a clear input, output and gate. The lead resolves conflicts and owns integration; the user shouldn't have to choose among specialist recommendations. Use delegated workers only when permitted, with separate file or review scopes and a single integrator. Otherwise execute directly, including a separate verification pass. Review the actual work, not just a worker's summary.

| Phase | Route to | Lead checks before advancing |
|---|---|---|
| Research & product | `founder-validation`, `product-scope`, `project-manager` | Decide target player/user, problem, substitutes, differentiator and first test; use user evidence and current public sources for market/policy claims. Separate facts from hypotheses. Turn scope into testable acceptance and explicitly defer extras. |
| Design & assets | `android-ui-ux`, `android-art-direction`, `android-asset-pipeline`; for games always `android-game-ui-director` and relevant gameplay skills | Select a distinct visual direction from two structurally different arrangements of the same core moment. Set placement, priorities, typography, focus, accessibility, transition timing and interaction feedback. Carry original/licensed assets into the actual build. |
| Development & protection | `android-build-architecture`, `android-permissions-security`, and relevant persistence/performance skills | Build the complete prioritized journey. Check permission minimization, SDK/data inventory, private storage, credential handling, licenses and recovery. Fix findings, don't just note them. Keep backend, analytics, network calls, ads and payments out of a bare idea unless needed and authorized. Use local/test paths for requested integrations by default. |
| Economy & commercial choices | `android-game-economy-analyst` for eligible games; `android-monetization` for broader product decisions | Choose audience/market, free vs paid value, packs/price hypotheses, ad placements and where to sell. For games, model early progression and a difficulty spike; assess optional revenue against retention and fair free play. Decide a first reversible test, not a promise about revenue. |
| Review & verification | `android-qa`, `testing-setup`, [polish gate](../../../templates/POLISH-GATE.md), [quality gate](../../../templates/QUALITY-GATE.md) | Inspect the real first pass, fix the biggest observed fault, and replay the same journey. Build/sign, verify package/device, exercise the main action, invalid action and recovery; test resume/persistence and accessibility where applicable. Keep security and compliance findings tied to the actual build. |
| Distribution, deployment & growth | `android-release-monetization-lead`, `android-release-readiness` and [launch playbook](references/LAUNCH.md) | Verify the current store/track, region, version, signing and declarations; choose distribution, listing and launch channels, test ads/entitlements and rollback. Distinguish local preparation, draft, test rollout, submitted, published and actually serving. |

The phases are dependency gates, not bureaucracy. Parallelize independent reversible work, then reconcile it before touching shared files, devices or remote state. If a gate fails, fix and re-run it or stop only the affected phase; mark unrelated completed work accurately. Resume from evidence rather than rerunning a deployment or asking the user to repeat decisions.

## External actions remain scoped

A broad “handle everything” request sets ownership, not unlimited permissions. Never infer a browser/Console hold was lifted, that release prep allows upload, that upload allows review/publication, or that marketing planning allows outreach or spend. Do not bypass a hold using an API. Before external work confirm the exact account, app, channel/track, audience/region and action as applicable. Use only documented and authorized paths; never guess declarations. Production ad serving, IAP activation/pricing, ads or promotions that spend money, publication, customer communication, payments and sensitive account changes each require the applicable authorization. Verify remote state after every authorized write; reconcile an uncertain result before retrying. Never expose signing keys or passwords.

## Finish with evidence

Report what works and what stage it actually reached, artifact/version/location, build and device QA, major decisions/trade-offs, and only the concrete next blocker or approval. Save the decision log and linked evidence in the project copy. Use **PASS / FAIL / NOT RUN / N/A** with reasons. If the emulator or console is unavailable, finish independent work and state precisely what remains unverified. A mockup is not a build; an uploaded AAB is not approval or publication. Use the [detailed implementation guide](references/DETAILS.md) when needed.
