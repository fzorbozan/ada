<p align="center">
  <img src="images/icon.png" width="84" alt="Ada app icon">
</p>

<h1 align="center">Ada</h1>

Hi, I’m Furkan. I made Ada for people who code with **Codex**, **Claude Code** or **Google Antigravity**.

You can leave a few agents running and get back to your editor. Your MacBook’s notch tells you when a task finishes or Claude needs your OK. Open the AI card to see your sessions and any available quota.

<p align="center">
  <strong><a href="https://github.com/fzorbozan/ada/releases/latest/download/Ada-arm64.zip">Download Ada for Apple Silicon</a></strong><br>
  Free · macOS 14 or later · English and Turkish<br>
  <a href="#install">Install guide</a>
  · <a href="https://github.com/fzorbozan/ada/releases/latest">Release notes</a>
  · <a href="https://github.com/fzorbozan/ada/releases/latest/download/Ada-arm64.zip.sha256">SHA-256</a>
</p>

## Example sessions

I used sample data for these screenshots. The first shows three projects. The second shows two chats in one project.

<p align="center">
  <img src="images/sessions.png" width="372" alt="Example sessions in three sample folders. Claude is waiting for approval, Codex and Antigravity are working.">
  <img src="images/quota.png" width="372" alt="Two example Codex chats called Refactor and Tests, with sample quota and reset times">
</p>

`sample-site`, `sample-app` and `sample-docs` are folder names. Claude is waiting for approval in `sample-site` while the other two agents keep working.

**Refactor** and **Tests** are example Codex chat titles. The percentages and reset times are sample values too.

<p align="center">
  <img src="images/working.png" width="372" alt="Example of three active sessions on a display without a notch">
  <img src="images/done.png" width="372" alt="Example notification when Codex finishes in the sample-app folder">
</p>

The **3** is the number of active sessions. Tasks that finish together share one notification.

<details>
<summary><strong>How do I get back to a chat or approve a request?</strong></summary>

Click a session to return to its desktop app when Ada recognizes it. For supported Codex sessions, this opens the chat itself.

If you see **Waiting for approval**, respond in Claude Code. **Reviewing permission** can be an automatic check.

</details>

### Quota

Click the arrow next to **Codex** to check your remaining quota and reset times. You can refresh it manually. Ada shows **Claude Code** quota only when Claude sends it with a task. **Antigravity** doesn’t report quota to Ada.

In **Settings → AI Agents**, you can get alerts when quota runs low or goes back up. Select **Enable local usage history** to see 7 or 30 days of changes on this Mac.

### Connect an agent

1. Open **Settings → AI Agents** from Ada’s menu bar icon. Turn on the agents you use. They’re off by default on a fresh install.
2. Choose **Install integration…** and check the preview. Ada backs up any existing configuration and checks for changes before saving.
3. If prompted, review Ada’s hooks in Codex Desktop under **Settings → Hooks** or run `/hooks` in the CLI. After approval, click **Refresh** in Ada and start a new task.

<details>
<summary><strong>Why can’t I see my Claude chat?</strong></summary>

Ada follows Claude Code in the terminal, supported IDE extensions and the **Code** tab in Claude Desktop. Regular chat tabs don’t run the hooks Ada uses.

</details>

<details>
<summary><strong>What does Ada save on my Mac?</strong></summary>

Ada’s hooks use `/usr/bin/python3` to save the session ID, folder name, model, status, time and any reported quota on your Mac. They don’t save prompts, replies or tool arguments.

Ada looks up chat titles in the local Codex index while the AI card is open. It never saves titles or puts them in alerts. If it can’t find a title, you’ll see the folder or provider name.

Turning off a provider stops its current hooks from recording new events, even when Ada is closed. Existing files stay on your Mac. You can remove the integration separately.

At 1 MiB, the event file stops accepting entries until Ada frees up space. That limit doesn’t cover older files, private backups or optional quota history.

Using a custom `CODEX_HOME`? Start Ada and Codex with the same absolute path. Ada ignores other profiles. If you switch profiles, reopen Ada and check your settings.

</details>

## Music and video

In this example, you can see Codex working on `sample-app` just below the player. Claude’s approval requests appear in the same spot.

![Ada’s vinyl player with a sample song and an example Codex session in sample-app](images/ada.png)

If you use Apple Music or Spotify, click the cover in Ada to switch to vinyl. The record coasts to a stop when you pause. Ada remembers your choice.

<p align="center">
  <img src="images/music.png" width="372" alt="Sample song with a Claude approval notice for the sample-site folder">
  <img src="images/video.png" width="372" alt="Sample video with ten-second skip buttons">
</p>

Click the title to go back to the player, or hover to read a long title. You can also drag the timeline or switch audio outputs. On videos that support seeking but have no track buttons, you can skip ten seconds either way.

## Horizon and Focus

Hover over the idle notch to open **Horizon**. Try pointing at 6 PM on the timeline. The light over the lake changes and the clock shows the time difference. Move off the timeline to return to the clock.

<p align="center">
  <img src="images/horizon.png" width="372" alt="Horizon under the MacBook notch at 9:41 AM">
  <img src="images/dusk.png" width="372" alt="Horizon on a display without a notch at 7:15 PM">
</p>

Click the idle notch to open **Focus**. Set a timer for 1 to 60 minutes. You can pause it, add five minutes or take a five-minute break when it ends. You can see the countdown next to your album art.

<p align="center">
  <img src="images/timer.png" width="372" alt="Setting a 25-minute Focus timer">
  <img src="images/focus.png" width="372" alt="A running timer with controls to add five minutes, end or pause">
</p>

Swipe sideways with two fingers, drag with the mouse or right-click the open panel to switch cards. VoiceOver can switch cards and adjust the time preview in five-minute steps.

## Around the notch

If you run `caffeinate` to keep your Mac or display awake, you might spot a little cup after three seconds. It’s just a reminder. Ada hides it when space is tight and leaves your sleep settings alone.

<p align="center">
  <img src="images/idle.png" width="372" alt="A coffee cup beside the curved lights on the idle notch">
  <img src="images/compact.png" width="372" alt="Album art and the Focus countdown on a display without a notch">
</p>

You can turn off the lights in **Settings → Appearance → Idle edge lights**. On screens without a notch, Ada floats near the top. In **Settings → Displays**, you can have it follow your pointer between screens.

Ada also shows volume, brightness and charging changes. The volume icon matches your audio output when macOS can identify it.

<p align="center">
  <img src="images/volume.png" width="372" alt="Example volume indicator for AirPods Pro at 64%">
  <img src="images/battery.png" width="372" alt="Example charging notice with the battery at 74%">
</p>

## Install

You’ll need an Apple Silicon Mac running macOS 14 or later.

1. [Download the ZIP](https://github.com/fzorbozan/ada/releases/latest/download/Ada-arm64.zip) and open it in Finder.
2. Move `Ada.app` to **Applications** and double-click it. Look for Ada in the menu bar.

**Ada is ad hoc signed and hasn’t been notarized by Apple.** If macOS blocks the first launch, read [Apple’s instructions](https://support.apple.com/en-us/102445). Only choose **Open Anyway** for Ada in **System Settings → Privacy & Security** if you trust the download.

<details>
<summary><strong>How do I update?</strong></summary>

Updates are manual. [Download the latest release](https://github.com/fzorbozan/ada/releases/latest), quit Ada and replace `Ada.app` in Applications. Quitting ends a running Focus timer. macOS may ask you to approve the new copy or grant Accessibility access again.

Upgrading from 0.5.0 or earlier? Check **Settings → AI Agents**. If you have a separate copy of an old hook, choose **Reinstall integration…**. Review the changes and any new hook requests in Codex. Ada ignores Codex events without a matching profile.

</details>

<details>
<summary><strong>Which permissions do I need?</strong></summary>

**Accessibility** lets Ada replace the macOS volume and brightness indicators and check whether the focused window is full screen. Music and volume feedback work without it.

For Apple Music favorites, right-click the song title or artist in Ada and choose **Enable Apple Music favorites…** when available. macOS will ask for **Automation** access.

</details>

<details>
<summary><strong>Install with an AI assistant</strong></summary>

If your assistant can work on your Mac, you can give it these instructions.

```text
Install Ada from https://github.com/fzorbozan/ada/releases/latest
Check for Apple Silicon and macOS 14 or later. Download Ada-arm64.zip and
Ada-arm64.zip.sha256 from the same release. Verify the ZIP against the checksum
before unpacking it. Move Ada.app to Applications. Ask before replacing an
existing copy. Let me handle any macOS security approval myself.
```

</details>

## Found a bug?

[Open an issue](https://github.com/fzorbozan/ada/issues) and tell me what you were doing, which Mac you’re using and your macOS and Ada versions.

Ada uses [mediaremote-adapter](https://github.com/ungive/mediaremote-adapter). You’ll find its BSD 3-Clause license in **Settings → About & Help**.
