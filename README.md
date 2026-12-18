# SwarmApp

**Repository:** `davealone69-gif/swarm-app`  
**Default branch:** `main`  
**Source commit reviewed:** `375675097de5dea3e60fa4785e916f321d7ab7cc`  
**Review date:** 2026-12-19

## What this app is

SwarmApp is currently a generic Jetpack Compose Android starter shell. The reviewed main screen displays a local interaction counter and four generic feature cards: Dashboard, Profile, Notifications and Settings.

It does **not** currently contain an AI swarm engine, agent runtime, task delegation, model connection, persistent swarm database or build orchestration.

## Source structure

- `app/src/main/java/com/swarm/swarmapp/MainActivity.kt`
- `app/src/main/java/com/swarm/swarmapp/ui/screens/MainScreen.kt`
- Compose theme and resource files.
- Root/app Gradle configuration and version catalog.
- `.github/workflows/android-apk.yml` and a full-audit workflow.

The top-bar overflow action is still a TODO. The feature cards open simple informational dialogs; they are not connected to real user/account/backend features.

## APK download link

The previous README exposed this release URL:

[Download latest debug APK](https://github.com/davealone69-gif/swarm-app/releases/latest/download/app-debug.apk)

It is a debug/test APK link, not a production-signed release. The workflow source exists, but no current successful workflow run or downloadable artifact was verified during this review. Treat the link as **UNVERIFIED** until the release asset is checked.

## Honest verification status

| Area | Status | Evidence boundary |
|---|---|---|
| Compose starter UI | **REAL + VERIFIED (source inspection)** | MainActivity and MainScreen source exist. |
| Real swarm/agent functionality | **MISSING** | No agent runtime or swarm backend found in the reviewed tree. |
| Dashboard/profile/notifications/settings | **PARTIAL** | Generic cards and informational dialogs only. |
| Automated tests | **MISSING from reviewed tree** | No test sources were found in the inspected tree. |
| Android Gradle wrapper | **MISSING** | No wrapper scripts or wrapper JAR in the tracked tree. |
| GitHub APK workflow | **PARTIAL** | Workflow source exists; no current successful run was verified. |
| APK/release asset | **UNVERIFIED** | No current artifact was downloaded or hashed. |
| Samsung phone runtime | **UNVERIFIED** | No install/launch evidence was checked. |

## Build

Open the project in Android Studio with a compatible JDK and allow Gradle sync, or use a separately installed compatible Gradle distribution. The repository does not include a complete Gradle wrapper, so wrapper-based reproducibility is not currently available.

Do not describe this starter shell as a working swarm app until the actual agent engine and backend are integrated, built and tested.
