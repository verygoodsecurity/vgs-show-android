# AGENTS.md

This file is a repository-specific addendum for AI coding agents working in this monorepo.
Read `/AGENTS.md` in full first and treat it as the baseline policy for VGS Show integration behavior.
The canonical durable source of that policy is `skills/vgs-show-android-guide/references/AGENTS.md` (root `/AGENTS.md` points there).

## Scope
- Use `skills/vgs-show-android-guide/references/AGENTS.md` for SDK integration rules and security policy.
- Use this file for repository architecture, build/test workflow, and module-level conventions.
- If guidance conflicts, follow `skills/vgs-show-android-guide/references/AGENTS.md` for SDK behavior and this file for repo mechanics.
- When changing SDK integration behavior, public API surface, or integration examples, update `skills/vgs-show-android-guide/references/AGENTS.md` in the same change so downstream integration agents stay aligned.
- When implementing new features or changing behavior, explicitly check whether `skills/vgs-show-android-guide/references/AGENTS.md` and `/.github/AGENTS.md` need updates; include required doc updates in the same change.
- When implementing features or behavior updates, explicitly assess whether unit tests (`vgsshow/src/test/`) and UI tests (`app/src/androidTest/`) need updates; include applicable test changes in the same change.
- Consumer-facing guidance must be kept in sync with the public API; see "Consumer Guidance Sync (Required)" below.
- Use SKILLS/specialized agents when present and relevant; fall back to direct implementation only when no applicable SKILL is available.

## Consumer Guidance Sync (Required)
Consumer-facing files (shipped to and read by agents in downstream apps):
- `skills/vgs-show-android-guide/references/AGENTS.md` (canonical; root `AGENTS.md` is a symlink to it)
- `skills/vgs-show-android-guide/SKILL.md`

Contributor-facing files (this file, `CLAUDE.md`) must not leak into the skill bundle, and consumer files must not contain maintainer workflow.

Update the consumer-facing files in the same change on EVERY public API addition, change, deprecation, removal, or behavior fix visible to integrators. This includes:
- new/changed/removed public classes, methods, parameters, states, listeners, or Compose APIs (`VGSTextView`, `VGSPDFView`, `VGSImageView`, `VgsText`, `VgsImage`, `VgsPdf`)
- changed request, response, or error-handling behavior
- changed security/logging/redaction rules and integration examples
- SDK version bumps (update the `SDK Version` header)

Where to put it:
- SDK rules, API summaries, invariants, examples -> `references/AGENTS.md`.
- Routing, task types, version resolution, output contract, or new reference entries -> `SKILL.md`. Do not duplicate SDK rules there.
- `README.md` (human-facing docs): also update it in the same change on every public API addition, change, deprecation, removal, or integrator-visible fix, wherever its setup, usage, or examples are affected. Keep it consistent with `references/AGENTS.md`, but do not copy agent-only guidance into it.
- If the public skill path, name, or layout changes, update `.github/workflows/validate-skills.yml` and `.github/workflows/sync-private-skill.yaml` in the same change.

Checks:
- Run `skills-ref validate skills/vgs-show-android-guide` after editing the skill, if available.
- State in the final summary which consumer files and whether `README.md` were updated, or why none needed changes.
- Purely internal changes (refactors, tests, build/CI, demo app) with no integrator-visible effect do not require an update.

## 1. Core Concepts (Mental Model)
- This repository is the **VGS Show Android SDK** (`vgsshow/`) plus a sample host app (`app/`).
- Main shipping Android SDK module: `vgsshow/`.
- Sample host app for manual/instrumentation validation: `app/`.
- Shared analytics implementation lives in `vgs-sdk-analytics/VGSClientSDKAnalytics` (KMP), consumed by build type in `vgsshow/build.gradle`.

### Project Mental Model
- **Primary flow**: VGS Vault holds sensitive data → `VGSShow` makes a request to the VGS proxy → revealed data is rendered inside secure views (`VGSTextView`, `VGSPDFView`, `VGSImageView`) → app never receives raw sensitive values (per `skills/vgs-show-android-guide/references/AGENTS.md`).
- **Change surface map**:
  - SDK orchestration, request/response logic, view subscription: `vgsshow/src/main/`.
  - Secure widget behavior (`VGSTextView`, `VGSPDFView`, `VGSImageView`): `vgsshow/src/main/java/com/verygoodsecurity/vgsshow/widget/`.
  - Network layer, HTTP client, headers: `vgsshow/src/main/java/com/verygoodsecurity/vgsshow/core/network/`.
  - Manual verification / demo flows: `app/src/main/`.
- **Testing map**:
  - Fast regression tests for SDK behavior: `vgsshow/src/test/` (Robolectric / JUnit / MockK stack from `gradle/test-libs.versions.toml`).
  - Device / instrumentation checks for sample integrations: `app/src/androidTest/`.
- **Release-facing boundaries**:
  - Published Android artifact work centers on `vgsshow/`.
  - Shared analytics implementation is versioned in `vgs-sdk-analytics/VGSClientSDKAnalytics` and linked into `vgsshow` by build type.

## 1A. Environment Preconditions
- Java toolchain is pinned to JVM 1.8 for both `vgsshow/` and `app/` (`JavaVersion.VERSION_1_8`).
- Android SDK levels are currently `compileSdkVersion 36`, `targetSdkVersion 36`, `minSdkVersion 21` for `vgsshow/`; `minSdkVersion 23` for `app/`.
- Demo app runtime config is injected from `local.properties` via `vgsshow/build.gradle` (`VGS_VAULT_ID`).
- Never hard-code vault IDs or credentials in source; always read from `local.properties` or equivalent secure config.

## 2. Public Building Blocks (Summary Table)
- Module boundaries are defined in `settings.gradle`:
  - `:app`
  - `:vgsshow`
  - `:vgs-sdk-analytics:VGSClientSDKAnalytics`
- Dependency versions are centralized in `gradle/libs.versions.toml`; prefer version-catalog updates over inline versions.
- Test/debug-only catalogs are split into `gradle/debug-libs.versions.toml`, `gradle/test-libs.versions.toml`, `gradle/android-test-libs.versions.toml`.

### Core Project Architecture and Classes
- **SDK orchestration/API (`vgsshow/src/main/java/com/verygoodsecurity/vgsshow/`)**:
  - `VGSShow` – main entry point; manages vault connection, view subscriptions, and request dispatch.
  - `VGSEnvironment` – environment enum (`SANDBOX`, `LIVE`, and custom data-region variants).
  - `VGSHttpMethod` – HTTP method enum used when building requests.
  - `VGSRequest` / `VGSResponse` – request configuration and response models (`core/network/model/`).
  - `VGSOnResponseListener` – callback interface for request results (`core/listener/`).
- **Secure view widgets (`vgsshow/src/main/java/com/verygoodsecurity/vgsshow/widget/`)**:
  - `VGSTextView` – securely displays revealed textual data; supports transformation/redaction.
  - `VGSPDFView` – securely displays revealed PDF files (requires consumer to add the PDF-viewer dependency).
  - `VGSImageView` – securely displays revealed image data.
  - All widgets extend `VGSView` (`widget/core/VGSView.kt`).
- **Network layer (`vgsshow/src/main/java/com/verygoodsecurity/vgsshow/core/network/`)**:
  - `HttpRequestManager` / `IHttpRequestManager` – executes proxy requests.
  - `VGSHttpBodyFormat` – body format enum (JSON, URL-encoded).
  - `ProxyStaticHeadersStore` – manages static request headers.
  - OkHttp-based client with CNAME interceptor support.
- **Analytics & logging**:
  - `VGSAnalyticsClient` (via `VGSSharedAnalyticsManager`) – toggle analytics with `vgsShow.setAnalyticsEnabled(false)`.
  - `VGSShowLogger` – control log verbosity; keep at `.NONE` in production.
- **Sample app flows (`app/src/main/java/com/verygoodsecurity/demoshow/`)**:
  - Entry / navigation: `ui/MainActivity.kt`.
  - Collect + Show demos: `ui/activity/CollectAndShowActivity.kt`, `ui/activity/CollectAndShowFragmentActivity.kt`, `ui/activity/CollectAndShowViewPagerActivity.kt`.
  - PDF reveal demo: `ui/activity/PDFActivity.kt`.
  - Image reveal demo: `ui/activity/ImageActivity.kt`.
  - Compose demo: `ui/activity/ComposeActivity.kt`.
  - Apply-response demo (multi-fragment): `ui/activity/apply_response_demo/`.

## 4. View Setup & Configuration Pattern
- For real integration behavior and secure view usage patterns, use `skills/vgs-show-android-guide/references/AGENTS.md` section 4 as source of truth.
- In this repo, the sample wiring patterns are primarily under `app/src/main/` and should be used as runnable examples when validating behavior changes.
- `VGSImageView` follows the same `subscribe`/`contentPath` pattern as `VGSTextView` and `VGSPDFView`.

## 6. Submission APIs
- Keep submission API usage aligned with `skills/vgs-show-android-guide/references/AGENTS.md`.
- For SDK changes, validate with unit tests in `vgsshow/src/test/` before checking sample app behavior.
- Key test files:
  - `VGSShowTest.kt` – end-to-end SDK behavior.
  - `VGSTextViewTest.kt`, `VGSPDFViewTest.kt`, `VGSImageViewTest.kt` – per-widget behavior.
  - `HttpRequestManagerTest.kt` – network layer regression.

## 9. Analytics & Privacy
- `vgsshow` uses the local analytics module in debug and the published artifact in release:
  - `debugImplementation project(':vgs-sdk-analytics:VGSClientSDKAnalytics')`
  - `releaseImplementation(libs.vgs.sdk.analytics.android)`
- Preserve this split unless intentionally changing analytics integration strategy.

## 10. Logging & Redaction Policy
- Follow `skills/vgs-show-android-guide/references/AGENTS.md` redaction rules.
- CI runs include static analysis and test publishing; do not add logs that expose raw field values because reports/artifacts are uploaded.
- `VGSShowLogger` must be set to `.NONE` (or equivalent minimal level) in production builds.

## 11. Final Rule for Agents
- Prefer the narrowest module change that satisfies the task (e.g., `vgsshow/` only; avoid sample app edits unless needed for validation/demo).
- If updating dependency or SDK behavior, run the same core checks used in CI:
  - `./gradlew vgsshow:detekt --continue`
  - `./gradlew vgsshow:testDebugUnitTest --continue`
- For UI-test-related changes (release branches), CI assembles and runs instrumentation:
  - `./gradlew app:assembleDebug app:assembleAndroidTest`

End of .github/AGENTS.md
