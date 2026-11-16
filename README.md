# BotHub Code

The AI coding agent on [BotHub](https://bothub.chat) models, in your terminal and on your desktop.

This repository publishes the builds. Download them from [Releases](https://github.com/bothubcode/Code/releases).

## Install in the terminal

```bash
# macOS and Linux (on Alpine, first: apk add libstdc++ libgcc)
curl -fsSL https://github.com/bothubcode/Code/releases/latest/download/install | bash

# npm, Yarn or Bun, on any system
npm install --global bothub-code
yarn global add bothub-code
bun add --global --trust bothub-code

# Homebrew
brew install bothubcode/tap/bothub-code
```

Then run `bothub-code` and connect your BotHub API key. Create a key at
[bothub.chat/profile/for-developers](https://bothub.chat/profile/for-developers).

`bothub-code upgrade` updates a copy installed any of these ways.

## Desktop app

Download the installer for your system from the
[latest release](https://github.com/bothubcode/Code/releases/latest). The Mac app is signed and notarized by Apple, so
it opens like any other app. The Windows installer is not signed yet, so Windows may warn you when you first run it:
click More info, then Run anyway.

If macOS says BotHub Code is damaged, which 1.0.2 and earlier do, install the latest version, or run this once in
Terminal:

```bash
xattr -dr com.apple.quarantine "/Applications/BotHub Code.app"
```

## Links

- [BotHub API documentation](https://bothub.chat/api/documentation)
- [Support](https://t.me/BotHub_Tech_Support_bot)
