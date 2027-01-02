tag: v2.8.1
name: v2.8.1
published_at: 2026-12-22T06:14:03Z
prerelease: False

## What's Changed
### Fixes:

- [Bug #3398](https://github.com/google/osv-scanner/pull/3398) Fix startup `SIGSEGV` crash on Apple M5 series Macs (resolves [#3397](https://github.com/google/osv-scanner/issues/3397), [google/osv-scalibr#2787](https://github.com/google/osv-scalibr/pull/2787)).
- [Bug #3408](https://github.com/google/osv-scanner/pull/3408) Match packages from custom `osv-scanner.json` inputs in ecosystems without a PURL type (resolves [#3222](https://github.com/google/osv-scanner/issues/3222)).
- [Bug #3379](https://github.com/google/osv-scanner/pull/3379) Report results for readable lockfiles when another `-L` path fails extraction (fixes [#3367](https://github.com/google/osv-scanner/issues/3367)).
- [Bug #3403](https://github.com/google/osv-scanner/pull/3403) Isolate and validate multiple `--x-exclude` glob and regex patterns (fixes [#3396](https://github.com/google/osv-scanner/issues/3396)).
- Prevent panics and unhandled errors on malformed or unreadable inputs across Rust DWARF analysis ([#3243](https://github.com/google/osv-scanner/pull/3243)), vendored code scanning ([#3372](https://github.com/google/osv-scanner/pull/3372)), and `yarn.lock`/`Gemfile.lock` parsing ([google/osv-scalibr#2802](https://github.com/google/osv-scalibr/pull/2802), [google/osv-scalibr#2803](https://github.com/google/osv-scalibr/pull/2803)).
- **Fixes via `osv-scalibr`**:
  - Recover `dev` dependency groups for pnpm v9 lockfiles ([google/osv-scalibr#2421](https://github.com/google/osv-scalibr/pull/2421), related to [#1298](https://github.com/google/osv-scanner/issues/1298)).
  - Normalize MSBuild `<PackageReference>` versions and skip versionless packages in offline matching to avoid NuGet false positives ([google/osv-scalibr#2797](https://github.com/google/osv-scalibr/pull/2797), [google/osv-scalibr#2799](https://github.com/google/osv-scalibr/pull/2799), related to [#3356](https://github.com/google/osv-scanner/issues/3356)).

## New Contributors
* @Aryan7098 made their first contribution in https://github.com/google/osv-scanner/pull/3379
* @LanZeroth made their first contribution in https://github.com/google/osv-scanner/pull/3243

**Full Changelog**: https://github.com/google/osv-scanner/compare/v2.8.0...v2.8.1