# Murmur

Talk to your Mac, and an agent does it. Murmur is a menu bar app: tap the right Command key, say what you want, and Claude Code works on it.

## Install

Open Terminal and paste:

```sh
curl -fsSL https://github.com/MatoMusha/murmur-releases/releases/latest/download/install.sh | bash
```

It downloads the latest Murmur, puts it in Applications and opens it. Run the same line again to update.

Or download `Murmur.dmg` from [Releases](https://github.com/MatoMusha/murmur-releases/releases/latest) and drag Murmur into Applications. Until Murmur is notarized, macOS then asks you once to allow it: System Settings > Privacy & Security > Open Anyway.

## Requirements

- macOS 26 or later, on Apple silicon.
- [Claude Code](https://docs.claude.com/en/docs/claude-code), installed and signed in: `curl -fsSL https://claude.ai/install.sh | bash`, then run `claude` once.
