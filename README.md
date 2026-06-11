# Homebrew Tap

Homebrew formulae for [oerd](https://github.com/oerd)'s personal forks of CLI tools.

These are forks maintained for fixes and features not yet in upstream. Each
formula points at the corresponding `oerd/*` fork's release, not the original
project.

## Available Formulae

| Formula | Alias | Binary | Description | Status |
|---------|-------|--------|-------------|--------|
| `bitbucket-cli` | `bkt` | `bkt` | CLI for Bitbucket Cloud — fork with public (PKCE-only) OAuth consumer support | _pending first fork release_ |

> **Note:** the `bitbucket-cli` formula is added once the [`oerd/bitbucket-cli`](https://github.com/oerd/bitbucket-cli)
> fork is tagged/released. Homebrew formulae are generated from release
> artifacts (URL + SHA256), so the formula lands here when the fork publishes
> its first release. Until then, `Formula/` is intentionally empty.

## Installation

Once a formula is published:

```bash
# Install Bitbucket CLI fork (either works)
brew install oerd/tap/bitbucket-cli
brew install oerd/tap/bkt  # alias
```

Or tap first, then install:

```bash
brew tap oerd/tap
brew install bitbucket-cli
```

## Updating

```bash
brew update
brew upgrade bitbucket-cli
```

## Uninstalling

```bash
brew uninstall bitbucket-cli
brew untap oerd/tap  # optional
```

## Links

- [bitbucket-cli fork on GitHub](https://github.com/oerd/bitbucket-cli) — forked from [avivsinai/bitbucket-cli](https://github.com/avivsinai/bitbucket-cli)

## Security

This repository uses [gitleaks](https://github.com/gitleaks/gitleaks) for secret scanning to prevent accidental credential exposure.

## License

MIT
