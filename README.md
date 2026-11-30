# Android Project Starter

A copy-ready kit for native Android apps, games and prototypes. No source code, SDK, Gradle project, engine, dependency installation or account setup is included. Copy the folder with hidden files; `.agents/skills/` contains the installed skills.

**New here?** Start with the [quick-start guide](QUICKSTART.md) for download, skill activation, and copy-paste prompts.

## Start a project

1. If you are in the protected master, duplicate the folder including hidden files. Open the copy.
2. In Codex, give the idea with the build prompt below. The lead owns the project from research through the finish line you request, picks and coordinates relevant skills, and builds without pausing for routine signoffs.
3. Use the quality and polish gates before showing a build. Use release checks only if release is requested.

| Need | Start with |
|---|---|
| Product/founder validation | founder-validation, product-scope |
| Visual identity, asset licensing and production | android-art-direction, android-asset-pipeline |
| Android UI, accessibility and polish | android-ui-ux, edge-to-edge, adaptive, jetpack-compose-performance |
| Game screen decisions, HUD placement, states and motion | android-game-ui-director (uses game-ui-ux and game-feel as references) |
| Coins, hint costs, pack pricing and revenue experiments | android-game-economy-analyst |
| Play Console, AdMob and Play Billing execution | android-release-monetization-lead (only in the authorized scope) |
| Game mechanics, input and physics | game-mechanics, input-systems, physics-tuning, game-feel |
| Menu/HUD, levels, audio, progress | game-ui-ux, level-design, audio-design, save-systems |
| Native architecture and Android device QA | android-build-architecture, android-qa, testing-setup, android-permissions-security |
| Performance | performance-optimization, anr-audit-and-fix |
| Store, privacy and revenue | android-release-readiness, android-monetization |
| Ownership and parallel handoff | project-manager |

Use only the relevant genre skill; these are design references and do not choose or install an engine. Upstream Markdown is pinned and credited in [provenance](sources/PROVENANCE.md). Prefer the official live docs for policy and dependency versions.

### Build from an idea

In Codex, open the copied project folder. Type `$`, select the project-local `android-project-lead` skill, then add the idea on the same line. The prompt appears like this:

> $android-project-lead Ek offline Android puzzle game chahiye jisme player moving insects ko andar rakhte hue shape slice karke chhoti karta hai.

Replace the example idea with yours. In a writable copy, the skill builds in place, without asking for another clone or stopping at a plan. Use the [polish gate](templates/POLISH-GATE.md) to check the actual design and interaction before calling the local APK ready. No Play Store submission by default. The same skill also handles release, economy, ads, purchases and distribution when requested; you do not need to invoke another skill. For example:

> $android-project-lead Build an offline water-jug puzzle, verify it on the emulator, and prepare Play release, pricing and distribution. Do not submit or enable live monetization yet.

See the [project control sheet](templates/PROJECT-CONTROL.md) for what the lead tracks.

### Planning-only prompt in a new copy

> Read AGENTS.md and templates/PROJECT-BRIEF.md. Propose one Android vertical slice, the skills you need, the evidence that would pass or fail it, and any approvals. Do not build yet.

- **App route:** project-manager → product-scope → android-ui-ux → android-qa.
- **Game route:** android-project-lead → game-mechanics + android-game-ui-director → android-qa.
- **Economy route:** android-game-economy-analyst → review the free/paid progression and optional revenue tests → android-release-monetization-lead only for explicitly authorized setup.
- **Focused use:** `$android-game-ui-director` for HUD/motion redesign, `$android-game-economy-analyst` for economy decisions, and `$android-release-monetization-lead` for deployment/monetization with the target app, track and allowed operations. Default is local/test-only, not publication.
- **Idea still uncertain?** Start with founder-validation before either route.

Use the [visual and feedback brief](templates/VISUAL-BRIEF.md) and [gameplay sheet](templates/GAME-LOOP.md) only when relevant.

### Three focused prompt examples

> $android-game-ui-director Review this puzzle on a compact phone. Decide what goes where, simplify the active HUD, and implement hit, clear, fail, retry and next-level transitions. Verify the actual interactions in the authorized emulator.

> $android-game-economy-analyst Design a generous free coin path, hint and skip prices, and two optional packs for India. Simulate the first ten levels and a difficulty spike. Recommend the first revenue test. Local analysis only.

> $android-release-monetization-lead Prepare this package for Play internal testing. Build the AAB and draft the AdMob placements and Play Billing products. Dry run only; do not open or change Console.
