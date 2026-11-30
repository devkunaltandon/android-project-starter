# Quick start: build an Android app with Codex

1. Choose **Code → Download ZIP** on GitHub, extract it, and rename the folder for your app. Or clone it:

   ```sh
   git clone https://github.com/devkunaltandon/android-project-starter.git my-android-app
   ```

   Keep the hidden `.agents/skills/` directory. On macOS, Finder shows hidden files with **Command + Shift + .**.
2. Open the new folder as a project in Codex. Type `$`, pick **android-project-lead**, and add your idea. If it doesn't appear in the picker, explicitly ask Codex to read and follow `.agents/skills/android-project-lead/SKILL.md`.
3. Start with a small, playable version. Replace the example idea in this prompt with yours:

   > $android-project-lead Build an offline water-jug puzzle. Use a clear tutorial, original visuals and satisfying pour animations. Build a debug APK, run it on the Android emulator, and show the home screen and one playable level. Keep everything local.

4. After testing, you can use the release skill in the app project:

   > $android-release-monetization-lead Prepare a Play Console internal-test checklist. Draft optional rewarded hints for AdMob and a one-time Remove Ads purchase through Play Billing. Dry run only: do not open a console, publish, or enable live ads or payments.

The kit contains skills and templates, not app code, an SDK, an emulator, or account setup. To build you need a writable workspace and an Android toolchain. Live publishing and monetization require your own configured accounts and explicit approval.
