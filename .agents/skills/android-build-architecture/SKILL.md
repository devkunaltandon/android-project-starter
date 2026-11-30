---
name: android-build-architecture
description: Choose a small maintainable native architecture and reproducible local build.
---

# Android Build Architecture

Choose Kotlin/Compose for a state-heavy UI or a tested rendering stack for a game only after comparing input, rendering and tooling needs. Keep gameplay/state separate from presentation and OS IO, choose persistence and upgrade story, and minimize dependency and permission surface. Pin SDK/tool versions after consulting official Android guidance. Verify the exact application ID, versions, launcher and debug-vs-release signing. Use safe storage for secrets and a documented recovery plan. Do not install any engine merely because a reference assumes one.
