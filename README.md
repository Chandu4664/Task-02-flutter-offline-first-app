# Offline-First Mobile Product Slice

A 3-screen Android mobile workflow (**Field Records**) built with **Kotlin, Jetpack Compose, Room, and `SavedStateHandle`** that remains usable through slow networks, lost connectivity, and Android lifecycle interruptions.

## Included Proof & Structure
- `app/src/main/assets/offline-field-records.json` — Seed records (`FR-001`, `FR-002`, `FR-003`) for offline, pending, and conflict testing.
- `app/src/main/java/com/example/offlineslice/data/` — Room entities, DAO, `SeedLoader.kt`, and `FieldRepository.kt`.
- `app/src/main/java/com/example/offlineslice/ui/` — `FieldViewModel.kt` (process-death safe) and 3-screen Compose UI (`AppScreens.kt`).
- `docs/state-flow.md` — Three-screen Mermaid state-flow diagram.
- `docs/test-matrix.md` — Narrow Android viewport & network throttling test matrix.
- `proof/VIDEO_SCRIPT.md` — 60–90s offline demo recording checklist (drop your `.mp4` here).

## How to Run
1. Open the project in Android Studio (Koala or newer).
2. Sync Gradle with the dependencies in `app/build.gradle.kts.snippet`.
3. Run on a narrow emulator (`360x800 dp`).
4. Toggle Offline mode in the top bar or enable Airplane Mode to test persistence, retry, and conflict resolution.
