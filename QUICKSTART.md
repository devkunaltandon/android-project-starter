# Quick start

[Download the ZIP](https://github.com/devkunaltandon/android-project-starter/archive/refs/heads/main.zip) and extract it into a new folder for your app, or run:

```sh
git clone https://github.com/devkunaltandon/android-project-starter.git my-android-app
```

Keep the hidden `.agents` directory. Open the extracted or cloned folder itself, not its parent. You need an Android toolchain to build and an emulator or device to run the app.

## Codex

Open the folder in Codex. Type `$`, select `android-project-lead`, then add your idea:

```text
$android-project-lead Build an offline water-jug puzzle with a short tutorial. Build the debug APK and show it running on the Android emulator. Keep everything local.
```

[Codex skills documentation](https://developers.openai.com/codex/skills)

## Claude Code

Run this once from the starter folder in macOS, Linux, or Git Bash:

```sh
mkdir -p .claude/skills
cp -R .agents/skills/. .claude/skills/
```

Start a fresh Claude Code session in that same folder, then enter:

```text
/android-project-lead Build an offline water-jug puzzle with a short tutorial. Build the debug APK and show it running on the Android emulator. Keep everything local.
```

`CLAUDE.md` loads the shared project instructions. [Claude Code skills documentation](https://code.claude.com/docs/en/skills)

## If the command doesn't appear

In either tool, send: “Read and follow `.agents/skills/android-project-lead/SKILL.md`. My app idea is: …”

## Play Store, ads, and purchases

In the app's project, use `$android-release-monetization-lead` in Codex or `/android-release-monetization-lead` in Claude Code. For a safe first pass, add:

> Prepare a Play internal-test checklist, draft optional rewarded ads for AdMob and a one-time Remove Ads product for Play Billing. Dry run only. Do not open a console or enable anything live.
