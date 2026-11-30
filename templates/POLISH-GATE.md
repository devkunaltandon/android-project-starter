# Product polish gate

Copy this sheet into the app's working docs as evidence, not as a mandatory large design document. Scope the release to one complete, polished core flow before adding more features or levels.

| Gate | What must be visible in the build | Evidence and PASS / FAIL / NOT RUN |
|---|---|---|
| Visual identity | The interaction is identifiable with the app name hidden and the color desaturated. Composition, key assets or control behavior are specific to the product. A stock layout with changed colors, fonts, copy or particles fails. Show a structural difference and clearer action or outcome. | |
| First use | One obvious first action; the opening explains the goal in context. The user can see valid/invalid states and a route to recover. For a game, teach with a safe first action, then vary one condition and let the player apply the rule unprompted. | |
| UI decisions for games | Core mechanic has the largest uninterrupted space; each visible element has a purpose, a stable anchor and a visibility rule. The outcome follows the action/animation, not an arbitrary overlay timer. Link the UI director decision ledger or attach equivalent notes. | |
| Designed feedback | Ready → touch/preview → success or rejection → recovery are visibly different. A game demonstrates directional or material response to the gesture, not a generic fade. Change a real input and show how its response changes. Replay that action muted and with reduced motion; state is legible without sound, motion or red/green alone. | |
| Fit and readability | Purposeful typography, spacing, tokens and controls; no clipping or placeholder art. Inspect the main viewport and one constrained viewport or larger font size. Confirm insets and touch targets where applicable. | |
| Playability and stability | Real inputs on an Android device or emulator; complete the main journey and test one bad action and recovery. Confirm motion doesn't swallow input or obscure the outcome. Record device, viewport and exact APK. | |
| Iteration | The early and final renders represent the same beats. Identify concrete observed faults, what changed in the build, and whether the retest fixed them. | |

Minimum evidence: opening, primary interaction/result and recoverable failure. For a motion-led game, capture a brief real recording of the gesture and response; compare frames or playback rather than inferring motion from source. If recording or runtime access is blocked, preserve the artifact and label the missing proof.

When a baseline is provided, record an A/B check: compare the same round, viewport and introductory state without filenames. Describe a visible advantage, a trade-off and any unresolved sameness. This is a review judgment, not measured user preference. Optional reviewers may assess aspects independently where authorized; they do not replace runtime proof.
