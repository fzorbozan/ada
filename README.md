# Ada

Ada brings music controls, a focus timer and live AI sessions to your MacBook’s notch. On displays without a notch, Ada appears as a floating island.

**[Download Ada for Apple Silicon](https://github.com/fzorbozan/ada/releases/latest/download/Ada-arm64.zip)** · [Release notes](https://github.com/fzorbozan/ada/releases/latest) · [SHA-256](https://github.com/fzorbozan/ada/releases/latest/download/Ada-arm64.zip.sha256)

Requires an Apple Silicon Mac and macOS 14 or later. Free to download and use.

## Using the island

- **Music.** Hover to see what’s playing, seek through a track or choose your Mac’s audio output. When Apple Music or Spotify is playing, click the cover in Ada for a vinyl record view. Ada remembers the layout you choose.
- **Focus.** Click the idle notch to set a timer. The countdown sits beside your music. Click it to pause or add time, then take a five-minute break when you finish.
- **AI sessions.** Set up Codex, Claude Code or Antigravity in **Settings → AI Agents**. See active tasks and approval requests as they happen. Hover over the idle island to check quota when available.
- **System feedback.** See volume, brightness and battery changes. The optional brightness and media-key controls use macOS Accessibility permission.

Swipe sideways with two fingers, drag with the mouse or right-click the expanded island to switch cards. Open Settings from Ada’s menu bar icon. Ada is available in English and Turkish.

## Install

1. Download `Ada-arm64.zip` above and open it in Finder.
2. Move `Ada.app` to **Applications**, then double-click it. Look for Ada in the menu bar.
3. If macOS blocks the first launch, open **System Settings → Privacy & Security**. If **Open Anyway** appears for Ada, select it and confirm. This build is ad hoc signed and hasn’t been notarized by Apple. [Apple’s instructions](https://support.apple.com/en-us/102445)

### Install with an AI assistant

Paste this into an assistant that can work on your Mac.

```text
Install Ada from https://github.com/fzorbozan/ada/releases/latest.
Check that this Mac has Apple Silicon and macOS 14 or later. Download Ada-arm64.zip
and Ada-arm64.zip.sha256 from the same GitHub release. Verify the ZIP against the
SHA-256 file before unpacking it. Move Ada.app to Applications, asking me before
replacing an existing copy. Let me handle any macOS security approval myself.
```

## Update Ada

Quit Ada, download the latest ZIP from the same link, and replace `Ada.app` in Applications. Ada keeps its preferences. macOS may ask you to approve the new copy or grant Accessibility permission again.

## Why I made it

I’m Furkan. I got tired of paying for apps that make the MacBook notch useful, so I built my own. Ada is a little side project I keep tinkering with, and you’re welcome to try it for free.

If something goes wrong, tell me your Ada version, macOS version, Mac model, and what you were doing. [Report an issue](https://github.com/fzorbozan/ada/issues)

Ada uses `mediaremote-adapter` under the BSD 3-Clause License. Its license is in **Settings → About & Help**. [mediaremote-adapter](https://github.com/ungive/mediaremote-adapter)
