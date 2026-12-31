# Vaulthalla Homebrew tap

The Homebrew casks of [Vaulthalla](https://vaulthalla.io), for Macs with Apple Silicon. Each release updates them.

| Cask | Installs | For |
|---|---|---|
| `vaulthalla/tap/vaulthalla` | Server + Desktop | local-first use on this Mac, the full experience (macOS 27 or later) |
| `vaulthalla/tap/vaulthalla-server` | Server only | headless and self-hosted Macs (macOS 14 or later) |
| `vaulthalla/tap/vaulthalla-desktop` | Desktop only | managing Vaulthalla nodes on other machines (macOS 27 or later) |

## Install

Server and Desktop together. Homebrew loads the two casks it depends on only from a trusted tap, so trust the tap once:

```sh
brew trust vaulthalla/tap
brew install --cask vaulthalla/tap/vaulthalla
```

One of them alone needs no `brew trust`: name it in full and Homebrew taps `vaulthalla/tap` and trusts that cask.

```sh
brew install --cask vaulthalla/tap/vaulthalla-server
brew install --cask vaulthalla/tap/vaulthalla-desktop
```

See [Install On macOS](https://vaulthalla.io/docs/server/macos/installation) for the rest, including the installer
package, upgrades and removal.

## Installed from `valkyrianlabs/tap`?

The casks lived there until 2026-12-31. `brew update` moves an existing install here; trust this tap once so that
Homebrew keeps upgrading it:

```sh
brew trust vaulthalla/tap
brew update
```

`valkyrianlabs/tap` stays the home of Valkyrian Labs' other tools.
