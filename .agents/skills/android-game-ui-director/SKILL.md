---
name: android-game-ui-director
description: Own concrete Android game screen, HUD, element placement, states, transitions, motion and feedback decisions. Use for every new game and substantial game UI redesign, or directly for focused UI work.
---

# Android Game UI Director

Use the mechanic and screenshots/runtime, not generic app conventions, to decide each element. Read `game-ui-ux` for layout/focus implementation, `android-ui-ux` for Android accessibility, `input-systems` for gestures, `android-art-direction` for the visual vocabulary, and `game-feel`/`audio-design` for event feedback only as needed. This skill owns **what, where, when and why**. Other skills refine implementation. The project lead still owns scope and delivery.

## Choose and implement

1. Replay the flow or map a new one. Identify the first action, dominant gameplay information, one thing the user must notice next, and which parts must stay uncluttered during touch. Use the requested orientation and theme; no default dashboard over a playable board. Compare two **structurally different** arrangements at the same viewport, e.g. edge HUD vs inline cues. Select one based on clearer aim, valid targets, and next action. Preserve established controls and visual identity in a redesign unless the request changes them.
2. Make a one-page decision ledger in the working copy (`docs/GAME-UI-DECISIONS.md` is fine). For every visible element, record: screen/state, player question answered, primary/secondary/decoration, show/hide trigger, safe anchor and spacing/target, interaction and accessible semantics, small/large fallback, and keep/move/remove decision. Include absent controls with a reason if they are optional or distracting. Pick concrete alignment, order, type, sizes, colors and effect for the current design; don't return a menu of choices. If an element does not teach, steer, communicate state or provide a required control, cut it or move it out of active play.
3. Specify every state transition: source → event → destination, what animates and where it originates, input during it, completion/cancellation condition, and reduced-motion behavior. Decide Back, pause, background/resume and repeated input. Win and fail are outcomes, not the exact moment a physical effect ends. Do not layer overlays, spawn duplicate events, hide required information, or change physics to fit an animation. Test the interaction before making claims.

| Element | Starting decision; change only for a reason tied to play |
|---|---|
| Board / camera | Give the mechanic the largest uninterrupted area. If aim needs all the screen, use edge-to-edge art and an unclipped trajectory; keep interactive UI inside safe insets. Never start a swipe against the system gesture edge. Keep HUD clear of targets and finger occlusion. |
| Level / goal / progress | Keep a compact stable header, or put goal context beside its object if it reads faster. Keep only counters that alter the player's next choice. Status updates in place; fixed anchors for bottom tabs and controls even when content scrolls or jumps. |
| Primary / secondary actions | One dominant available action per state. Put frequent actions within reach; use a 48 dp minimum hit region for discrete controls as a starter default, even for a small icon. Use undo/retry without an unnecessary popup. Put shop, settings and low-frequency actions outside the core interaction. |
| Tutorial | Teach an actual safe first action with an anchored in-context cue. Remove it when action completes. Then change one condition without repeating the explanation. Avoid onboarding slides that can't be played. |
| Pause / result / selector | Pause restores the prior state; Back closes the top surface first and returns focus. Result shows a clear next/retry action without shifting permanent navigation. Use confirmation only for destructive or costly decisions. |
| Accessibility / adaptation | Use labels, shapes or text as well as color, don't convey outcome only by motion/sound, maintain contrast and focus. Fit compact and tall phones; test large font outside the board, relevant landscape/tablet, and gesture/cutout insets. Provide accessible equivalents for essential custom Canvas controls and precision gestures when feasible. |
| Ads / IAP surface | Reserve space only when necessary; no banner over a board or near active controls, no interruptions during active play, no layout jump on load/failure. Use the release/monetization lead for approved placement setup. |

## Motion decision defaults

- Use a clear sequence: ready → gesture/preview → commit → resolve → settle → outcome → retry/next. Acknowledge input immediately. Aim for short control responses (roughly 80–150 ms), local impact feedback (120–250 ms) and state transitions (180–320 ms); tune to the mechanic and device, not to these numbers. Use live motion only where it communicates direction, physical effect or state. Show persistent outcomes. Keep interactions responsive; guard duplicate commits without blocking cancel or retry.
- Design one primary event effect, then add sound or haptics as supporting cues. Start with localized effects and capped particles. Keep HUD readable during impact. Remove or reduce shake, zoom, trails and flashes under reduced motion; preserve information and the same state completion. Don't use motion to mask a stalled frame. Do not let a visual trail despawn mid-screen solely because the game is won.
- Example for a ricochet game: aim line stops at one reflection or its length limit; hit removes block fill, outline expands/fades at the collision point while ball and dotted trail continue, result appears only after exit/settle. Invalid swipe gets a local cue, keeps prior state and can be retried immediately. For a puzzle with slide actions, translate tiles with input direction and reveal the result at the target, not with an unrelated zoom.

## Evidence

Use the existing [Polish gate](../../../templates/POLISH-GATE.md) and [Quality gate](../../../templates/QUALITY-GATE.md). Show the same opening/gesture/result before and after where a baseline exists. Replay first action, valid/invalid action, win/fail, rapid retry, pause/resume and a responsive viewport change on the authorized emulator. Inspect compact and large views, large text and enabled/disabled motion; capture a short clip or timestamped frames where motion matters. Record constraints, biggest visible improvement, and missing tests. A mockup is not runtime evidence. Mark blocked tests NOT RUN; do not install an engine, publish or modify unrelated projects as part of this skill.
