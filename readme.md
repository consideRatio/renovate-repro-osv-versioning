# An OSV rule from one manager sets another manager's versioning

`serde_json` 1.0.154 has OSV advisories (RUSTSEC-2026-0649 and RUSTSEC-2026-0650), fixed in 1.0.157. This repository holds it twice:

- `Cargo.toml`: `serde_json = "1.0"`, read by the `cargo` manager with `cargo` versioning, locked at 1.0.154.
- `Cargo.lock`: 1.0.154, read by a regex custom manager (`custom.regex`) with `semver` versioning. It stands in for any second manager that holds the same package with a different versioning.

With `osvVulnerabilityAlerts`, Renovate makes an OSV rule for each, which allows only fixed versions and sets the versioning of the dependency it was made for.

## Current behavior

The OSV rule made for the `custom.regex` dependency also matches the cargo dependency, and is added last (custom managers' rules come after cargo's), so the cargo dependency gets `semver` versioning. `1.0` is not a semver version, so the cargo dependency is skipped with `skipReason: invalid-value` and gets no security update.

## Expected behavior

The cargo dependency keeps `cargo` versioning and gets an update to 1.0.157.

## How to see it

Run Renovate on this repository with `LOG_LEVEL=debug` and `RENOVATE_DRY_RUN=lookup`, and find the `Cargo.toml` entry for `serde_json` in the `packageFiles with updates` debug message. Without the fix it has `versioning: semver` and `skipReason: invalid-value`; with the fix it has `versioning: cargo` and an update to 1.0.157.

## Link to the Renovate PR

https://github.com/renovatebot/renovate/pull/48718
