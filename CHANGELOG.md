# Changelog

## 1.1.0 (unreleased)

- **The Canopy API now lives in this package** (CONSOLIDATION W2-4, rules R1 and R2). The module
  is `Brightness` (was `Native.Brightness` in canopy/native 0.1.0, which no longer exposes it as of 0.2.0).
  Same functions, types and wire contract.
- `BrightnessModule.java` completes every call through the host runtime's `com.canopyhost.ModuleReply`
  (CONSOLIDATION W2-3); its private resolve/reject copies are gone. No wire change.
- Added `tests/Test/Brightness.can` (device-free contract tests on `Native.Testing.Host`) and the
  `canopy/test` test dependency. Depends on canopy/native 0.2.0 or later.
- Migration: depend on `canopy/brightness` and replace `import Native.Brightness` with `import Brightness`
  (`Native.Brightness.get` becomes `Brightness.get`).

## 1.0.1 (unreleased, folded into 1.1.0)

- Docs: the `canopy.json` summary now says "get" only (the capability never had a setter; setting
  brightness needs `WRITE_SETTINGS` and is out of scope).
- `BrightnessModule.java`: removed the leftover `gen-capability` scaffold header and the debug
  `Log.i` on every `get` call. No wire or API change.
- Migration: none.
