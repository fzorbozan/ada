# Ada

Live activities in your MacBook’s notch, with a floating island for external displays. Hover over the notch for a closer look, or leave Ada in the background until something happens.

**[Download Ada for Apple Silicon](https://github.com/fzorbozan/ada-releases/releases/latest/download/Ada-arm64.zip)** · [Release notes](https://github.com/fzorbozan/ada-releases/releases/latest)

Requires an Apple Silicon Mac and macOS 14 or later. Free to download and use.

## What Ada shows

- Now Playing with artwork, playback progress, and media controls.
- Volume, brightness, and battery feedback. The optional brightness and media-key HUD uses macOS Accessibility permission.
- Activity from Codex, Claude Code, and Antigravity after you set up their integrations in Ada.

Settings are available in English and Turkish. Open them from Ada’s menu bar icon.

## Install

1. Download `Ada-arm64.zip` above and open it in Finder.
2. Move `Ada.app` to **Applications**, then double-click it. Look for Ada in the menu bar.
3. If macOS blocks the first launch, open **System Settings → Privacy & Security**. If **Open Anyway** appears for Ada, select it and confirm. This build is ad hoc signed and hasn’t been notarized by Apple. [Apple’s instructions](https://support.apple.com/en-us/102445)

### Install with an AI assistant

Paste this into an assistant that can work on your Mac.

```text
Install Ada from https://github.com/fzorbozan/ada-releases/releases/latest.
Check that this Mac has Apple Silicon and macOS 14 or later. Download Ada-arm64.zip
and Ada-arm64.zip.sha256 from the same GitHub release. Verify the ZIP against the
SHA-256 file before unpacking it. Move Ada.app to Applications, asking me before
replacing an existing copy. Let me handle any macOS security approval myself.
```

## Update Ada

Quit Ada, download the latest ZIP from the same link, and replace `Ada.app` in Applications. Ada keeps its preferences. macOS may ask you to approve the new copy or grant Accessibility permission again.

## Why I made it

I’m Furkan. I got tired of paying for apps that make the MacBook notch useful, so I built my own. Ada is a little side project I keep tinkering with, and you’re welcome to try it for free.

If something goes wrong, tell me your Ada version, macOS version, Mac model, and what you were doing. [Report an issue](https://github.com/fzorbozan/ada-releases/issues)

Ada uses `mediaremote-adapter` under the BSD 3-Clause License. Its license is in **Settings → About & Help**. [mediaremote-adapter](https://github.com/ungive/mediaremote-adapter)
