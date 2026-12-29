# Portnado

[![CI](https://github.com/marcel-breuer/portnado/actions/workflows/ci.yml/badge.svg)](https://github.com/marcel-breuer/portnado/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/marcel-breuer/portnado)](https://github.com/marcel-breuer/portnado/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Portnado gives your local development servers stable names. Instead of remembering whether the app runs on port 5173 or 5174 today, you open the same address every time:

```text
http://app.my-project.localhost:4780
```

A small daemon finds running services and suggests names for them. You approve the routes you want in the menu bar app or CLI, and Portnado forwards requests to the current port.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/menu-bar-dark.png">
  <img src="docs/images/menu-bar-light.png" width="396" alt="Portnado menu bar panel. The daemon is running, docs-site and shop-api are listed as suggested routes with Approve and Copy buttons, and docs-site is a confirmed route with Disable and Copy buttons.">
</picture>

The screenshot shows the development version with sample services.

## Features

- Finds Docker Compose services with published ports, and local Node.js, PHP, Python, Go, and Java processes
- Routes HTTP, WebSocket, streaming, and raw TCP connections
- Activates a route only after you approve it
- Works from the menu bar and the `portnado` command line tool
- Optional `.portnado.yml` for project names and services that cannot be detected
- Listens on `127.0.0.1` only and collects no telemetry

## Installation

You need macOS 14 or newer and a Mac with Apple silicon.

```bash
brew install --cask marcel-breuer/tap/portnado
```

> [!NOTE]
> Portnado is not notarized by Apple yet, so macOS may block the first launch. See the [installation guide](docs/installation.md) for details. Portnado is at an early stage; please read the [known limitations](docs/release/known-limitations.md).

## Quick start

Start the daemon:

```bash
/Applications/Portnado.app/Contents/Resources/bin/portnado-daemon
```

In a second terminal, scan your project and approve a suggested route:

```bash
portnado scan --root "$PWD"
portnado list
portnado route approve <suggestion-id>
```

Open the host name of the route on port `4780`, or copy the address from the menu bar app.

To start the daemon at login, preview the change first and then apply it:

```bash
portnado setup --dry-run
portnado setup --launch-at-login --daemon-path /Applications/Portnado.app/Contents/Resources/bin/portnado-daemon --yes
```

## Commands

| Command | Purpose |
| --- | --- |
| `portnado status` | Show whether the daemon is running |
| `portnado scan` | Search for running services |
| `portnado list` | List services and suggestions |
| `portnado route approve <suggestion-id>` | Create a route from a suggestion |
| `portnado route list` | List routes; add `--json` for scripts |
| `portnado route enable <route-id>` / `disable <route-id>` | Switch a route on or off |
| `portnado init` | Create a `.portnado.yml`; an existing file is not overwritten |
| `portnado config validate .portnado.yml` | Check a configuration file |
| `portnado doctor` | Diagnose problems |
| `portnado setup` / `uninstall` | Change system integration; use `--dry-run` to preview |

## Project configuration

Add a `.portnado.yml` if a service is not detected or you want to share names with your team:

```yaml
version: 1
project:
  name: my-project
services:
  app:
    protocol: http
    route:
      host: app.my-project.localhost
    target:
      discovery: manual
      preferredPort: 5173
```

All options are listed in the [configuration schema](docs/architecture/configuration-schema.md).

## Troubleshooting

Run `portnado doctor`. It checks name resolution, the daemon socket, the database, the proxy, Docker, and the login item.

If a route does not respond, make sure that the service is still running, the route is approved and enabled, and you use the address shown in the menu bar. The [troubleshooting guide](docs/troubleshooting.md) covers more cases.

## Uninstall

```bash
portnado uninstall --dry-run
portnado uninstall --yes
brew uninstall --cask portnado
```

Add `--delete-state` to the second command to delete your routes and settings as well. Your `.portnado.yml` files are always kept.

## Security and privacy

Portnado has no account, cloud service, analytics, or telemetry. The daemon runs as your user, stores its data in a local SQLite database, and is controlled through a Unix socket that belongs to your user. See the [privacy notes](PRIVACY.md), [threat model](docs/security/threat-model.md), and [security review](docs/security/security-review.md).

## Development

The daemon and CLI are written in Go, the menu bar app in SwiftUI.

```bash
make phase7-hardening-check   # Go tests, fuzzing, and documentation checks in Docker
make swift-build              # menu bar app, macOS only
make swift-test
make verify                   # all local checks
```

Start with the [development guide](docs/development.md) and the [architecture overview](docs/architecture/overview.md). Release packaging is described in the [release strategy](docs/release/release-strategy.md).

## Contributing

Contributions are welcome. Help is especially useful with testing on clean Macs and with [open limitations](docs/release/known-limitations.md). Read [CONTRIBUTING.md](CONTRIBUTING.md) before you open a pull request.

## License

[MIT](LICENSE)
