# Changelog

## Unreleased

- Docs: the `canopy.json` summary now says "get" only (the capability never had a setter; setting
  brightness needs `WRITE_SETTINGS` and is out of scope).
- `BrightnessModule.java`: removed the leftover `gen-capability` scaffold header and the debug
  `Log.i` on every `get` call. No wire or API change.
- Migration: none.
