# canopy/brightness

Read the system screen brightness, normalised to 0.0..1.0. Reading needs no permission; setting it (Android `WRITE_SETTINGS`) is out of scope.

Under CONSOLIDATION rule R1 (`canopy/native/plans/CONSOLIDATION.md`) the package owns every part
of the capability:

| Part | File |
|---|---|
| Canopy API | `src/Brightness.can` (module `Brightness`) |
| Android impl | `native/android/BrightnessModule.java` |
| iOS impl | `native/ios/CanopyBrightnessModule.mm` ([MAC-VALIDATE]: not compiled on a Mac yet) |
| Autolink manifest | `native.json` (module `Brightness`, kind `jni`) |

## Usage

Add `canopy/brightness` to the app's dependencies and import the module:

```elm
import Brightness
import Task

Task.attempt GotBrightness Brightness.get
```

`canopy-native` finds the package in the dependency graph, adds its `native/android` and
`native/ios` sources to the app build and generates the `registerModule("Brightness")` call. No edits to
`canopy/native` or the host shell are needed. Without the native module linked (a web build) the
call fails with `Native.Module.ModuleNotFound "Brightness"`.

## Wire contract

| Method | Args | Reply |
|---|---|---|
| `get` | `{}` | `{"level": Float}` (0.0 darkest .. 1.0 brightest) |

Errors use the shared `{"code", "message"}` shape (`com.canopyhost.ModuleReply`), which
`Native.Module` reports as `Rejected "code:message"`.

## Tests

```sh
canopy test tests/
```

`Native.Testing.Host` (canopy/native) stands in for the host dispatcher: the tests check the
module and method names, the args JSON, the reply decoding, a rejection and the
`ModuleNotFound` failure.
