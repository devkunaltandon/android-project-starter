# Evidence checklist

Minimum for a local demo: build/sign, install on an authorized Android target, verify the foreground package, then complete the main action, one invalid action and recovery. Check persistence if used. Additional device, upgrade, instrumentation, profiling and release checks depend on project risk and scope.

- [ ] Real APK/debug build opens via launcher. Record build identity and device.
- [ ] Main journey, one failure/recovery, pause/resume and progress persistence pass.
- [ ] Verify required orientation and viewport; large text, contrast, accessibility labels, safe areas and control hit targets.
- [ ] Review the opening and a meaningful action/result on a real render, not a mockup.
- [ ] Visuals and audio are coherent, original/licensed, with no accidental placeholders or unlicensed copies.
- [ ] Profile release-like performance on a representative device; report untested device coverage.
- [ ] Verify offline/network behavior, permissions, privacy and deletion or recovery paths where applicable.
- [ ] Only if authorized: verify signed bundle, policy/declarations, staged track, listing assets and approval/release state.

## Record the evidence

| Check | Context to record | Result (PASS / FAIL / NOT RUN) | Evidence |
|---|---|---|---|
| Build and artifact | revision, variant, package/version, Gradle/AGP/JDK/SDK pins, artifact/digest | | |
| Automated | lint, JVM, instrumented, deterministic seeds/boundaries for a game | | |
| Android launcher | emulator or hardware, API, viewport, accessibility settings | | |
| State | rotation, process death, resume, update over saved build | | |
| Runtime risks | offline path, permission denial if relevant, recovery | | |
| Touch and accessibility | TalkBack or switch navigation, 48dp targets, 200% type where applicable, Canvas alternatives, non-color and non-sound cues | | |
| Visual evidence | phone-size opening / action / result, short real motion clip where relevant; no placeholders | | |

Decision and owner: proceed / iterate / park. Record gaps as NOT RUN, not passed. A signed build, passing host tests, and a real-device playtest are separate claims.

For every baseline/final run record relative APK path, SHA-256, variant, application ID/version, device serial/API, viewport, checks actually observed and evidence files. Separate build, lint, JVM and instrumented results. Use N/A + reason for out-of-scope checks and NOT RUN + blocker for missing checks. If a build fails, report the failed command and no current APK; if it builds but was not launched, label runtime NOT RUN. Do not reuse old captures as current evidence.
