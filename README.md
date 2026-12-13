# HermesBot desktop releases

[Download the latest release](https://github.com/rubengarciajr/hermesbot/releases/latest)

This private repository distributes desktop builds. Keep your own Hermes configuration, model choices and gateway sign-ins on your device.

## First installation

Choose the file for your computer from the release assets. The automatically generated source archives contain this guide only.

- **Apple Silicon Mac** — Extract the Mac ZIP. Move HermesBot.app to /Applications and open it. This is an ad hoc signed test build. It has no Apple notarization.
- **Omarchy on Intel or AMD** — Install the .pkg.tar.zst file with `sudo pacman -U ./hermesbot-VERSION-1-x86_64.pkg.tar.zst`, substituting the version in the filename. The package uses HermesBot release verification and has no separate Arch packager signature.
- **Linux user installation** — Alternatively, unpack the .tar.gz on x86-64 Linux, review the README and run `./install.sh` for a per-user installation. The desktop dependencies listed there must already be present.

## Updates

Install [GitHub CLI](https://cli.github.com/) and run `gh auth login --hostname github.com` once with an account that has read access to this repository. You can check your access with `gh auth status`. Never send your password or access token to the developer.

Open **App settings → Updates**. HermesBot checks on launch and every four hours when automatic updates are enabled. You can check manually at any time. Only published stable releases with a newer version and a valid signed manifest are eligible. HermesBot verifies the signature and the selected file's SHA-256 before installation.

For a system-wide Linux package, select **Authorize update** and approve the system prompt. The installer uses polkit and pacman. A running chat stays open. Quit and reopen HermesBot after installation to use the new build.

## Reporting a problem

Include the app version, platform and redacted error. Keep tokens, private URLs, project files and chat history out of reports.
