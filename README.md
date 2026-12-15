# tokener-cli

`tokener` is the command-line client and coding-agent launcher for the
Tokener.ai Console Management API (`https://console.tokener.ai`). It
authenticates with a Tokener.ai management personal access token (`tkr_pat_`)
and manages API keys, credit balances, usage, and the public model catalog.

This repository hosts public `tokener` release archives and the Homebrew
formula (`Formula/tokener.rb`).

## Install

Install the latest release (or prerelease when no stable release exists) on
macOS or Linux:

```sh
curl -fsSL https://tokener.ai/install.sh | sh
```

Install a specific version or prerelease:

```sh
curl -fsSL https://tokener.ai/install.sh | TOKENER_VERSION=v0.0.3-beta.1 sh
```

Install a stable release with Homebrew:

```sh
brew tap langgenius/tokener https://github.com/langgenius/tokener-cli
brew install langgenius/tokener/tokener
```

Windows, Linux, and macOS archives are available on the
[GitHub Releases](https://github.com/langgenius/tokener-cli/releases) page.

## Usage

```sh
tokener auth login
tokener auth status
tokener commands --json
tokener keys list -o json
tokener billing balance -o json
tokener agent --help
```
