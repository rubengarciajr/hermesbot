# HermesBot

**Desktop beta for Apple Silicon and x86-64 Linux**

Chat with your Hermes agents, switch gateways, and review project changes in one place. Start with the local demo or connect a [Hermes Agent](https://github.com/NousResearch/hermes-agent) gateway you already use. Downloads and updates require no GitHub account.

## Download

| Computer | HermesBot v0.16.1 | First installation |
| --- | --- | --- |
| Mac · Apple Silicon | **[Download for Mac ↓](https://github.com/rubengarciajr/hermesbot/releases/download/v0.16.1/HermesBot-0.16.1-Mac-Apple-Silicon.zip)** | Extract the ZIP and move HermesBot.app to Applications. |
| Omarchy · Intel or AMD | **[Download for Omarchy ↓](https://github.com/rubengarciajr/hermesbot/releases/download/v0.16.1/hermesbot-0.16.1-1-x86_64.pkg.tar.zst)** | Open a terminal in Downloads and run the command below. |
| Linux · Intel or AMD | **[Download portable archive ↓](https://github.com/rubengarciajr/hermesbot/releases/download/v0.16.1/HermesBot-0.16.1-omarchy-x86_64.tar.gz)** | Extract the archive, review the included README and run `./install.sh` inside the folder. |

For a system-wide Omarchy installation, run

```sh
sudo pacman -U ./hermesbot-0.16.1-1-x86_64.pkg.tar.zst
```

Choose one Linux installation method. The portable version installs under your home directory and requires the desktop dependencies listed in its README.

The Mac beta is ad hoc signed and has no Apple notarization. macOS may block first launch. The Omarchy package has no separate pacman signature. You can compare your download’s SHA-256 with the [release manifest](https://github.com/rubengarciajr/hermesbot/releases/download/v0.16.1/HermesBot-update.json).

## Get started

1. Open HermesBot. Try the demo or open **App settings → Connection** to connect your gateway.
2. Select a bot and send a message. Your gateway manages its own models and sign-in.
3. Open **Menu → Updates** to check for a new version. Automatic checks run at launch and every four hours. HermesBot verifies each update before installation. Choose **Restart HermesBot** when ready.

### Upgrading from an older build

If version 0.13.0 or earlier asks for a GitHub login, install the current download once. Future versions update directly in the app. System-wide Linux installations still require local approval.

[Latest release notes](https://github.com/rubengarciajr/hermesbot/releases/latest) · [All releases](https://github.com/rubengarciajr/hermesbot/releases)

This repository distributes compiled desktop builds and an optional gateway connector. GitHub’s source archives contain this guide. When reporting a problem, include the app version, operating system and a redacted error. Keep passwords, access tokens, private gateway addresses and conversations out of public reports.
