# Eclipse Apoapsis GitHub Actions

[![Release](https://img.shields.io/github/v/release/eclipse-apoapsis/actions.svg)](https://github.com/eclipse-apoapsis/actions/releases/latest)

## Versioning

The actions in this repository are released together and follow [Semantic Versioning](https://semver.org/). Use the major tag, for example `v1`, to get compatible updates automatically, or pin a release or its commit SHA for full control. The changes of each release are listed in the [changelog](CHANGELOG.md).

## `setup-osc`

This action provides an easy way to use the [ORT Server Client (OSC) CLI](https://eclipse-apoapsis.github.io/ort-server/docs/user-guide/cli/getting-started) in a GitHub workflow.

### Usage

```yaml
steps:
- name: Setup OSC
  uses: eclipse-apoapsis/actions/setup-osc@v1
  with:
    token: ${{ secrets.ORT_SERVER_TOKEN }}
```

### Download

`osc-version`: The version of OSC to set up. Supported values:
  - "server" (default): Automatically downloads the OSC version matching the configured ORT Server instance.
  - "latest": Downloads the latest released version of OSC.
  - A specific version, e.g. "0.54.0".

#### Configuration

The action can be configured to use authentication with the ORT Server instance using the following options:

- `url`: The base URL of the ORT Server instance (optional). Defaults to `https://api.ocaas.bosch.tech`.
- `username`: The username to use for authentication.
- `password`: The password to use for authentication.
- `token`: The token to use for authentication, as an alternative to `username` and `password`.
           Tokens can be generated in the profile section of the ORT Server UI.
- `token-url`: The URL to request a token for the ORT Server instance (optional).
               Only required if using a custom Keycloak instance.
- `client-id`: The client ID to use for authentication (optional).
               Only required if using a custom Keycloak instance.
- `github-token`: The github.com token to override the usage of `${{ github.token }}` (optional).
