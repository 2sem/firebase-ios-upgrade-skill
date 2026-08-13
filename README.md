# firebase-ios-upgrade-skill

A [Claude Code skill](https://docs.claude.com/en/docs/claude-code) for bumping `firebase-ios-sdk` in an iOS project — Tuist, plain Xcode+SPM, or CocoaPods — and diagnosing/fixing the linker errors a major version bump commonly causes.

## Problem it solves

Firebase's iOS SDK ships high-level products (`FirebaseAnalytics`, `FirebaseCrashlytics`, ...) that transitively pull in binary XCFrameworks (`GoogleAppMeasurement`, `GoogleUtilities` submodules, `nanopb`, `FirebaseInstallations`). When only a **dynamic wrapper framework/pod target** declares the Firebase dependency and the app target merely links the wrapper, a major SDK bump can break symbol propagation — undefined symbols (`_APM*`, `_GUL*`, `_FIR*`) show up at the **app target's** link step, not the wrapper's.

This skill diagnoses that pattern and applies the fix (declare the full transitive product chain as an explicit dependency of the app target too, plus force-linking) across Tuist, plain Xcode/SPM, and CocoaPods setups.

## Install

Copy `SKILL.md` into your skills directory, e.g.:

```bash
mkdir -p ~/.agents/skills/firebase-ios-upgrade-skill
cp SKILL.md ~/.agents/skills/firebase-ios-upgrade-skill/
ln -s ../../.agents/skills/firebase-ios-upgrade-skill ~/.claude/skills/firebase-ios-upgrade-skill
```

## Use

Trigger it in Claude Code before or after a `firebase-ios-sdk` major version bump, or when an app-target link step fails with undefined `GoogleAppMeasurement`/`GoogleUtilities`/`nanopb` symbols after such a bump.

See [`SKILL.md`](./SKILL.md) for the full diagnosis and fix steps.
