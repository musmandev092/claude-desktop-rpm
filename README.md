# Claude Desktop for Fedora — RPM (unofficial)

Anthropic's official Claude Desktop for Linux, as a normal **dnf** package for Fedora.
Install once; updates arrive with `sudo dnf upgrade`.

> **On Ubuntu or Debian, use [Anthropic's official `.deb`](https://code.claude.com/docs/en/desktop-linux) instead.**

## Install

```sh
sudo dnf config-manager addrepo --from-repofile=https://musmandev092.github.io/claude-desktop-rpm/claude-desktop.repo
sudo dnf install claude-desktop
```

dnf asks you to trust the repository key once. Its fingerprint is
`9A67 6112 64AD 5938 3EFA 3AA1 E0B0 E56D CFAE 37BB`.
