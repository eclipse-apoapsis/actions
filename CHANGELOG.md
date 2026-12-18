# Changelog

## [1.0.1](https://github.com/eclipse-apoapsis/actions/compare/v1.0.0...v1.0.1) (2026-12-18)


### Bug Fixes

* **setup-osc:** Extract the OSC ZIP archive with Windows' own `tar.exe` ([20c1fdc](https://github.com/eclipse-apoapsis/actions/commit/20c1fdc72b9bfa791aa113d231c580fd30510e42))

## 1.0.0 (2026-12-02)

This is the first release of the `setup-osc` action. Use it via the major version tag, `eclipse-apoapsis/actions/setup-osc@v1`, or pin it to a commit SHA.

### Features

* **setup-osc:** Set up the [ORT Server Client (OSC) CLI](https://eclipse-apoapsis.github.io/ort-server/docs/user-guide/cli/getting-started) and add it to `PATH`. Works on Linux, macOS (Intel and ARM) and Windows runners, including self-hosted runners.
  * Choose the OSC version with `osc-version`: `server` (default) matches the version of the configured ORT Server instance, `latest` uses the newest release, or give a specific version like `0.54.0`.
  * Authenticate against an ORT Server instance with either `username` and `password`, or a `token` generated in the ORT Server UI. `token-url` and `client-id` are only needed for a custom Keycloak setup.
  * Cache the downloaded OSC between runs. The outputs `osc-cached` and `server-version` report whether a cached OSC was used and which server version was detected.
