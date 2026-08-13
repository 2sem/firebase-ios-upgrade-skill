---
name: firebase-ios-upgrade-skill
description: Bump firebase-ios-sdk version in an iOS project (Tuist, plain Xcode+SPM, or CocoaPods; especially a major bump, e.g. 11.x -> 12.x) and diagnose/fix the resulting linker errors — undefined GoogleAppMeasurement/GoogleUtilities/nanopb symbols caused by binary XCFrameworks not propagating through an intermediate dynamic wrapper framework/pod target. Use when a Firebase SDK version bump breaks the app-target link step, or before doing a Firebase major upgrade in a multi-target workspace of any build system.
---

# Firebase iOS SDK Upgrade

## When to use
- Bumping `firebase-ios-sdk` version (Tuist `Project.swift`, Xcode SPM package graph, or `Podfile`) — major version bumps are the common trigger
- App-target link fails after the bump with undefined symbols like `_APM*` (GoogleAppMeasurement), `_GUL*` (GoogleUtilities), `_FIR*`
- Workspace has a **dynamic wrapper framework/pod target** (e.g. `DynamicThirdParty`, a shared framework, a pod subspec) that owns the Firebase dependency, separate from the app target — applies regardless of build system

## Root cause

Firebase's iOS SDK ships high-level products (`FirebaseAnalytics`, `FirebaseCrashlytics`, ...) that transitively pull in binary XCFrameworks: `GoogleAppMeasurement`, `GoogleAppMeasurementIdentitySupport`, `GoogleUtilities` submodules (`GULAppDelegateSwizzler`, `GULMethodSwizzler`, `GULNSData`, `GULNetwork`), `nanopb`, `FirebaseInstallations`.

When only a dynamic wrapper target declares the Firebase package and the app target merely *links the wrapper*, a major SDK bump can break symbol propagation: SPM/Xcode doesn't reliably re-export a binary target's symbols through an intermediate dynamic framework. The result is undefined symbols at the **app target's** link step — not the wrapper's.

Confirmed case: realtornote, firebase 11.8.1 -> 12.17.0 (fix pattern matched `2sem/relatedstocks-app-ios#88`).

## Diagnosis

1. Bump the version (`Project.swift`, Xcode's Package Dependencies resolver, or `Podfile` + `pod update`).
2. Regenerate/resolve as your build system requires (`tuist generate --no-open`, or just let Xcode re-resolve packages, or `pod install`), then build/archive.
3. Undefined symbols (`_APM*`, `_GUL*`, `_FIR*`, ...) reported at the **app target's** link step, while the wrapper framework/pod itself builds fine → this pattern.

## Fix — same idea everywhere

Whatever the build system: (a) declare Firebase as a dependency of the **app target directly**, not only the wrapper, (b) make the full transitive product/pod chain an explicit dep of both targets, (c) force-link the binary frameworks most likely to drop. Pick the section below for the project's build system.

### Tuist (`Project.swift`)

1. Declare the `firebase-ios-sdk` package on the **app target** too (not only the dynamic wrapper target).
2. Add the full transitive product chain as explicit dependencies on **both** targets:
   - whatever high-level products you already use (`FirebaseCore`, `FirebaseCrashlytics`, `FirebaseAnalytics`, `FirebaseMessaging`, `FirebaseRemoteConfig`, ...)
   - `GoogleAppMeasurement`, `GoogleAppMeasurementCore`, `GoogleAppMeasurementIdentitySupport`
   - `FirebaseInstallations`
   - `GULAppDelegateSwizzler`, `GULMethodSwizzler`, `GULNSData`, `GULNetwork`
   - `nanopb`
3. Force-link on the app target:
   ```swift
   settings: .settings(base: [
     "OTHER_LDFLAGS": "$(inherited) -framework GoogleAppMeasurement -framework GoogleAppMeasurementIdentitySupport"
   ])
   ```
4. `tuist generate --no-open` again, rebuild, confirm symbols resolved.

**Gotchas**: new/changed target deps need `tuist generate --no-open` to take effect (skip it → stale "cannot find in scope" errors). A Firebase bump can also silently migrate unrelated entries in `.package.resolved` (e.g. a package moving from `remoteSourceControl` to a Tuist registry mirror) — diff it, split into its own commit if the project wants one-change-per-PR. Registry-mirrored (`tuist.dev`) product names must match the manifest exactly.

### Plain Xcode project, Swift Package Manager (no Tuist)

Same fix, done through Xcode UI / project settings instead of `Project.swift`:

1. Select the **app target** → *General* → *Frameworks, Libraries, and Embedded Content* (or *Package Dependencies* on the project level, then add products to the app target) → add the same product list as above directly to the app target, not just to whatever framework/embedded target currently owns them.
2. App target → *Build Settings* → *Other Linker Flags* (`OTHER_LDFLAGS`), add for all configs:
   ```
   -framework GoogleAppMeasurement -framework GoogleAppMeasurementIdentitySupport
   ```
3. If the intermediate framework target still needs the same products, add them there too — don't remove, just also add to the app target.
4. Clean build folder (Cmd+Shift+K) before rebuilding — stale module caches hide whether the fix worked.

### CocoaPods

1. In the `Podfile`, if Firebase pods are only in an intermediate framework pod's target, add the same pods (`GoogleAppMeasurement`, `GoogleUtilities/AppDelegateSwizzler`, `GoogleUtilities/MethodSwizzler`, `GoogleUtilities/NSData`, `GoogleUtilities/Network`, `nanopb`, `FirebaseInstallations`) to the **app target** block too.
2. If using `use_frameworks! :linkage => :static`, confirm the wrapper's pods are also built static — mixed static/dynamic across a framework boundary reproduces the same undefined-symbol pattern.
3. Add the linker flags to the app target's `OTHER_LDFLAGS` in the Podfile's `post_install` hook or directly in Xcode Build Settings, same flags as above.
4. `pod install`, clean build folder, rebuild.

## Gotchas (general)

- The error is always at the **app target's** link/archive step, not the wrapper's — that's the tell this pattern applies.
- Archive-time symbol drops that don't show in incremental/simulator builds are common — always verify with a real archive build (see Verification).
- Don't blanket-add every Firebase product to the app target "just in case" — only the transitive chain actually pulled in by the products you use. Over-adding bloats the binary and can mask the real dependency graph.

## Verification

- `xcodebuild build -scheme <AppScheme> -workspace <ws>.xcworkspace -destination 'generic/platform=iOS'` must succeed with zero undefined-symbol errors.
- Prefer the **archive** step (`tuist xcodebuild archive` / `xcodebuild archive`) as the real test — some symbol drops only surface at archive/thin-link time, not incremental build.
