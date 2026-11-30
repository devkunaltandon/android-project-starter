# Optional gameplay acceptance sheet

- Loop: verb → readable state change → meaningful result → retry or advance.
- Rules/content version, seed, initial state and expected score/result, including boundary tolerance:
- Inputs and replay: tick-indexed action list plus observed outcome or retry trace.
- Frame independence: compare the same replay at 30/60/120 Hz where available; resume after pause without a catch-up burst. Record observed differences; do not promise cross-engine bitwise results.
- Puzzle evidence: reachability and a legal solution path, difficulty/variety checks and regression seeds. For arcade progression, hand-play representative levels; don't imply they are all solved by a solver.
- Input and feedback: cancellation, second finger, edge gestures, audio focus loss, mute, reduced motion and haptics off. Show a non-color, non-audio outcome cue.

Mark test, version, device, result and evidence in QUALITY-GATE.md. For generated levels start with game-mechanics and the relevant genre, then consult the chosen engine’s official docs. Engine adapters referenced in upstream skills are optional.
