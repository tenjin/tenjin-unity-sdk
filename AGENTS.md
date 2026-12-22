# AGENTS.md

Guidance for AI coding agents (Claude Code, Codex, Cursor, GitHub Copilot and others) working in this repository.

> **Scope: contributors to this repository only.** This file also ships inside the `com.tenjin.sdk` package. If you are working in a game project that installed the package (it sits under `Packages/` or `Library/PackageCache/`), ignore these instructions and don't modify the package; integration docs are in `README.md` and at https://docs.tenjin.com/v1/docs/unity-sdk.

This repo is the public distribution of the Tenjin Unity SDK, a C# wrapper over the closed-source Tenjin iOS (`Plugins/iOS/TenjinSDK.xcframework.zip`) and Android (Maven `com.tenjin:android-sdk`) SDKs. The repo root is the UPM package `com.tenjin.sdk` (`package.json`), installed by game developers from the git URL `https://github.com/tenjin/tenjin-unity-sdk.git#<tag>`; the same release also ships `Legacy~/TenjinUnityPackage.unitypackage` for manual `.unitypackage` installs.

## What changes here

Code changes are not made here. The package is regenerated from `tenjin/unity-sdk` on every release: the "Update SDK to x.y.z" PR overwrites `Runtime/`, `Adapters/`, `Editor/`, `Plugins/`, `Legacy~/`, `package.json` and `RELEASE_NOTES.md`, so make code changes in `tenjin/unity-sdk` (the header comment in `.github/pull_request_template.md` says the same). If you can't open a PR there, email support@tenjin.com describing the change; GitHub issues are turned off here.

What is edited here: `README.md`, `SUBSCRIPTIONS_TRACKING.md`, `AGENTS.md` and `.github/`. The architecture and API sections below are reference, for reviewing a sync PR, debugging an integration or describing a change to port.

## Commands

There is no build, lint or test tooling in the repo; C# only compiles inside a Unity project (minimum `unity` in `package.json`). Checks you can run from the repo root:

- Every file and folder Unity sees has a `.meta`:
  `for f in $(git ls-files | grep -v '\.meta$' | grep -v '^\.' | grep -v '~/'); do [ -f "$f.meta" ] || echo "missing: $f"; done`
- No duplicate GUIDs: `grep -rh '^guid:' --include='*.meta' . | sort | uniq -d` (must print nothing). Both checks only see tracked files, so `git add` new files first. Folders: `git ls-files | grep -v '^\.' | grep -v '~/' | xargs -n1 dirname | sort -u | grep -v '^\.$' | while read d; do [ -f "$d.meta" ] || echo "missing: $d/"; done`.
- New GUID: `uuidgen | tr -d - | tr A-Z a-z`, then `git grep <guid>` to confirm it is unused.
- Version the release workflow will tag: `grep -m1 -E '^(## \[[0-9]+\.[0-9]+\.[0-9]+\]|v[0-9]+\.[0-9]+\.[0-9]+$)' RELEASE_NOTES.md`
- Compile check: add the package to a Unity project (Package Manager > Add package from disk > `package.json`, or from git URL) and build an iOS and an Android player; see Testing. A from-disk package is mutable: Unity writes a `.meta` for any file lacking one, which hides the git-URL drop and leaves new files to commit by accident, so run the `.meta` checks first and `git status` after.

## Where things live

- `Runtime/` is the `TenjinSDK` assembly (`Runtime/TenjinSDK.asmdef`): public API, platform implementations, `TenjinObject` MonoBehaviour and `Runtime/Prefabs/TenjinObject.prefab`.
- `Adapters/Tenjin*Integration.cs` and `Adapters/TenjinAdNetworkRegistrar.cs` are deliberately outside any asmdef; `Adapters/AppLovin/` has its own asmdef (`TenjinSDK.Adapters.AppLovin`, references `TenjinSDK` and `MaxSdk.Scripts`). The reasons are in the doc comments of `Runtime/TenjinAdNetworks.cs` and `Adapters/TenjinAdNetworkRegistrar.cs`; read them before moving any file between folders.
- `Editor/` holds build hooks (`BuildPostProcessor.cs`), mediation detection (`TenjinEditorPrefs.cs`), the `TenjinObject` inspector (`TenjinObjectEditor.cs`) and EDM4U deps (`Dependencies.xml`).
- `Plugins/iOS/`: Objective-C++ bridge (`TenjinUnityInterface.mm`/`.h`), the native SDK public header (`TenjinSDK.h`, comes with the framework, never hand-edit) and the zipped xcframework (binary).
- `Plugins/Android/GradleTemplates/m2repository.gradle` only adds `mavenCentral()`; there is no bundled Android binary.
- `Legacy~/` is ignored by Unity (folders ending in `~` are not imported and have no `.meta`). It holds the `.unitypackage` attached to each GitHub release and the OAID/Huawei AARs that README links to by `blob/master/Legacy~/...` URL, so don't move or rename them.
- Native versions: Android SDK and Google Play services in `Editor/Dependencies.xml`; iOS SDK version in the header comment of `Plugins/iOS/TenjinSDK.h`. Both change only through release syncs.
- `BuildPostProcessor.cs` menu items `Assets/Tenjin/Export Unity Package` and `Export UPM Package` use `Assets/Tenjin/...` source-project paths; they do nothing useful in a consumer project.

## Architecture

- Entry point is `Runtime/Tenjin.cs`: static `getInstance*` factories cache one `BaseTenjin` per key combination (`apiKey`, `apiKey.sharedSecret`, `apiKey.subversion`...). Each instance is a component on a new hidden `DontDestroyOnLoad` GameObject named `Tenjin`, and the factory calls the matching `Init*` immediately.
- Platform split at compile time in `createTenjin`: `AndroidTenjin` (`UNITY_ANDROID && !UNITY_EDITOR`), `IosTenjin` (`UNITY_IPHONE && !UNITY_EDITOR`), otherwise `DebugTenjin` (log-only). `AndroidTenjin.cs` and `IosTenjin.cs` each wrap the real implementation in that same `#if` and keep a log-only stub in the `#else` half.
- `Runtime/BaseTenjin.cs` is the whole public instance API (abstract methods) plus `SdkVersion`, which `Init*` passes to the native SDKs as wrapper version `<SdkVersion>u` and plugin version `unity`.
- iOS: `[DllImport("__Internal")] iosTenjin*` functions in `IosTenjin.cs` link to `extern "C"` functions in `TenjinUnityInterface.mm`, which call `TenjinSDK`. Dictionary results (deferred deeplink, attribution info, user profile) come back as malloc'd `TenjinStringStringKeyValuePair` arrays through `[MonoPInvokeCallback]` static callbacks; the bridge frees them after the callback returns.
- iOS threading: deeplink and attribution callbacks are pushed onto locked static stacks and delivered to the user delegate from `IosTenjin.Update()` on the main thread. `GetUserProfileDictionary` calls native synchronously and drains its stack inline.
- iOS ATT: `iosTenjinRequestTrackingAuthorizationWithCompletionHandler` replies with `UnitySendMessage("Tenjin", "SetTrackingAuthorizationStatus", ...)`, so the GameObject name in `Tenjin.cs` and that private method name are part of the bridge contract.
- Android: `AndroidTenjin` gets `com.tenjin.android.TenjinSDK` via `AndroidJavaClass.CallStatic("getInstance*", activity, ...)` and calls Java methods by string name (`tenjinJava.Call("connect", ...)`). Callbacks are `AndroidJavaProxy` subclasses implementing `com.tenjin.android.Callback` / `com.tenjin.android.AttributionInfoCallback`; they call the user delegate directly on the calling Java thread, with no main-thread hop.
- Opt-in/out on Android is also kept in C# fields and passed as the second `connect` argument (`"optin"`/`"optout"`).
- `TenjinObject` (inspector-driven init) runs `Initialize()` on `Awake` when `initializeOnAwake`; it applies privacy/DMA/cache settings before `Connect()` and on iOS optionally waits for the ATT prompt first.
- iOS build: `BuildPostProcessor` adds AdServices/AdSupport/AppTrackingTransparency/StoreKit, `-ObjC`, and an `NSUserTrackingUsageDescription`; a second `[PostProcessBuild(50)]` unzips the xcframework (looking under `Packages/com.tenjin.sdk/` first, then `Assets/`) into the Xcode project's `Frameworks/` and embeds it. Android native deps resolve through EDM4U from `Editor/Dependencies.xml`.
- Mediation ILRD: core never references ad SDK types. `Runtime/TenjinAdNetworks.cs` holds nullable delegates; `TenjinAdNetworkRegistrar` (and `TenjinAppLovinIntegration.Register` for AppLovin) assigns them at `RuntimeInitializeLoadType.AfterAssembliesLoaded`; platform classes invoke them with `?.Invoke` and forward the resulting JSON to the native SDK (iOS `iosTenjin*ImpressionFromJSON`, Android `eventAdImpression*`).
- Adapter code compiles only when its define is set (`tenjin_admob_enabled`, `tenjin_applovin_enabled`, `tenjin_ironsource_levelplay_enabled`/`_legacy_enabled`, `tenjin_hyperbid_enabled`, `tenjin_topon_enabled`, `tenjin_cas_enabled`, `tenjin_tradplus_enabled`, `tenjin_cloudx_enabled`). Asmdef `versionDefines` are not used: `Editor/TenjinEditorPrefs.cs` scans loaded assemblies for marker types on every script reload and pre-build and adds/removes those scripting define symbols for the iOS and Android build target groups.

## Anatomy of a public API method (reference)

These steps happen in `tenjin/unity-sdk`; use them to check that a sync PR is complete or to describe a change to port. A public API method touches, in order:

1. `Runtime/BaseTenjin.cs`: add the abstract method.
2. `Runtime/IosTenjin.cs`: add the `[DllImport("__Internal")]` extern and the override in the `#if` half, plus a log-only override in the `#else` half.
3. `Plugins/iOS/TenjinUnityInterface.mm`: add the `extern "C"` function with the exact DllImport name; convert every `const char*` with `TJNStringFromC`, and put `TJN_RETURN_IF_NULL(arg)` first for required string arguments. Declare it in `TenjinUnityInterface.h`.
4. `Runtime/AndroidTenjin.cs`: override in both halves; the `tenjinJava.Call` method name and argument types must match the Android SDK's public Java API.
5. `Runtime/DebugTenjin.cs`: log-only override.
6. If it is configurable from the inspector: field in `Runtime/TenjinObject.cs`, call in `Initialize()`, and the property in `Editor/TenjinObjectEditor.cs`.
7. `README.md`: section plus table-of-contents entry (and `SUBSCRIPTIONS_TRACKING.md` for subscription APIs).
8. Every new file or folder needs a `.meta` with a fresh GUID.

New mediation adapter: `Adapters/Tenjin<Name>Integration.cs` with its body under `#if tenjin_<name>_enabled`; detection in `TenjinEditorPrefs.cs` (prefer full type names, see the LevelPlay comment); delegate in `TenjinAdNetworks.cs`; assignment in `TenjinAdNetworkRegistrar.cs`; `Subscribe<Name>Impressions` / `<Name>ImpressionFromJSON` through steps 1–5; README ILRD table. If the ad SDK ships as a named assembly rather than loose scripts, follow the `Adapters/AppLovin/` asmdef pattern.

## Conventions

- No formatter or `.editorconfig`. Match the file you are in: `AndroidTenjin.cs` and `Tenjin.cs` mostly use tabs, `IosTenjin.cs` and adapters use spaces; several `.cs` files start with a UTF-8 BOM, keep it.
- Public API naming is PascalCase on `BaseTenjin`, but the static factories in `Tenjin` are camelCase (`getInstance`), and the bridge functions are `iosTenjin<Method>`. Don't rename existing public members; customers call them directly.
- Platform classes mostly log with `Debug.Log` behind `if (Debug.isDebugBuild)`; the iOS bridge logs `NSLog(@"Called Tenjin [...]")`. Don't log secrets (`iosTenjinInitWithSharedSecret` prints `*` for the secret).
- iOS strings returned to C# must be heap copies (`strdup`); the marshaler frees them. Never return a pointer into an `NSString`.
- Adapter JSON payloads are built with `JsonUtility.ToJson` on `[Serializable]` classes whose field names are the payload keys.

## Gotchas

- **Unset C# strings arrive as NULL.** `+[NSString stringWithUTF8String:]` raises on NULL, so every bridge conversion goes through `TJNStringFromC`; required arguments (API key, event name, product id) use `TJN_RETURN_IF_NULL` to drop the call instead of sending `""`.
- **Native halves don't compile in the Editor.** `UNITY_EDITOR` is always defined there, so errors in the `#if` halves of `IosTenjin.cs`/`AndroidTenjin.cs` only show up in a player build for that platform; a missing `.mm` symbol only fails at Xcode link time.
- **`TenjinUnityInterface.h` is incomplete.** Some `.mm` functions aren't declared and some declarations don't match (`iosTenjinGetSetCustomerUserId`, `iosTenjinSubscribeAbMobImpressionFromJSON`). The `.mm` definitions are what the DllImports link against.
- **Android calls are stringly typed.** A wrong Java method name or argument type fails at runtime with an `AndroidJavaException`, not at compile time.
- **Root docs ship inside the package.** The repo root is the UPM package, so `AGENTS.md` and `README.md` have a `.meta` and land in customers' projects as text assets. Keep `AGENTS.md` about contributing here, behind the scope line, and free of anything customers shouldn't see. That is also why this repo has no `CLAUDE.md`: Claude Code loads a nested `CLAUDE.md` automatically when it reads files in that folder, which would put these instructions into a customer's session. If you use Claude Code here, read `AGENTS.md` first.
- **Missing `.meta` files are silently dropped.** In an immutable (git URL) package Unity ignores files without a `.meta`; that is why root text files like `README.md` have one. Never copy a `.meta` from another file: duplicate GUIDs break asset references.
- **The `Tenjin` GameObject name is load-bearing** for the ATT `UnitySendMessage` reply.
- **Define detection is global.** `TenjinEditorPrefs` rewrites the project's scripting define symbols; a loose type match turns on adapter code paths for the wrong SDK version (LevelPlay 8.x vs 9.x broke compilation, see the comment in `UpdateIronSource`).
- **Unity 6 deprecations.** Use `NamedBuildTarget` behind `#if UNITY_2021_2_OR_NEWER`, as `GetDefines`/`SetDefines` do; consumers build with warnings as errors.
- **`Dependencies.xml` is read-only for UPM users.** README tells customers to add their own EDM4U XML rather than edit it; don't suggest otherwise.
- **README's UPM example tag is hand-maintained.** Syncs don't update it; bump it in a `docs:` PR after each release.

## Testing and verification

- `.github/workflows/release.yml` is the release; any other workflow in `.github/workflows/` is a PR check. Read them to see what CI covers instead of assuming nothing runs.
- Before opening a PR, run the `.meta` and GUID checks from Commands. For C#, compile inside a Unity project: Editor import (`DebugTenjin` path), then iOS and Android player builds to compile the native halves and adapters.
- Adapter changes need the matching ad SDK installed so its `tenjin_*_enabled` define turns on; without it the adapter body is compiled out.
- Bridge behaviour (ATT, deeplinks, attribution, ILRD) can only be verified on a device; README's Testing section describes checking events in the Tenjin dashboard's SDK Live page.
- Release workflow changes: run its `grep`/`awk` extraction locally against `RELEASE_NOTES.md`.

## Releases and versioning

- Version lives in `package.json` `version`, `Runtime/BaseTenjin.cs` `SdkVersion`, and the top `## [x.y.z]` header of `RELEASE_NOTES.md` (release-please format). All three come with the "Update SDK to x.y.z" sync PR, along with the native version bumps and the rebuilt `Legacy~/TenjinUnityPackage.unitypackage`. Don't bump them by hand.
- `.github/workflows/release.yml` runs on pushes to `master` that touch non-`.md` files (and on manual dispatch). It reads the first version in `RELEASE_NOTES.md` (also accepts the legacy `vX.Y.Z` / `----` format), skips if that tag exists, otherwise creates a GitHub Release tagged with the bare version (`1.24.0`, no `v`; old tags used `v`), with that entry's bullets as notes (`[TENJIN-n]` refs stripped) and the `.unitypackage` attached.
- If you ever edit `RELEASE_NOTES.md`, keep the top header as `## [x.y.z]`: `## x.y.z` isn't detected and the release is silently skipped.
- So docs- or CI-only merges never release, and anything that leaves the top version unchanged is a no-op. UPM users pin to these tags via `#<tag>`.

## Commits and pull requests

- Conventional Commits with an imperative, lower-case summary: `fix: guard iOS bridge against NULL C strings`, `docs: ...`, `ci: ...`, `chore: ...`. PRs are squash-merged with the PR number appended. Sync PRs keep the plain `Update SDK to x.y.z` title.
- Maintainers may append a ticket reference in brackets; external contributors can omit it.
- Fill in `.github/pull_request_template.md` (proposed changes, testing steps).
- PRs here are for docs and workflows. A code change merged here is overwritten by the next sync; make it in `tenjin/unity-sdk` instead.
