<p align="center">
  <img src="images/icon.png" width="84" alt="Ada app icon">
</p>

<h1 align="center">Ada — Your coding agents at a glance</h1>

<p align="center">
  A live view of your AI coding sessions in the MacBook notch.
</p>

## Who is Ada for?

Ada is for developers and indie makers who code with **Codex**, **Claude Code** or **Google Antigravity**. While you review a diff, a glance at the notch tells you which agents are still working, which task just finished and when a request needs your attention.

Running several agents in parallel? Open the **AI** card to find the right conversation and check remaining quota where available. Review approvals in the agent’s own app.

<p align="center">
  <strong><a href="https://github.com/fzorbozan/ada/releases/latest/download/Ada-arm64.zip">Download Ada for Apple Silicon</a></strong><br>
  <a href="#install">Install guide</a>
  · <a href="https://github.com/fzorbozan/ada/releases/latest">Release notes</a>
  · <a href="https://github.com/fzorbozan/ada/releases/latest/download/Ada-arm64.zip.sha256">SHA-256</a>
  <br>
  Free · macOS 14+ · English and Turkish
</p>

![Ada at the top of a MacBook display, with a vinyl record above a live Codex task and its remaining quota](images/ada.png)

## Know when an agent needs you

When a task starts, the ring spins up and settles into a steady rhythm over three seconds. Ada counts active sessions and names the project when a task finishes. Tasks that finish together share a notification.

<p align="center">
  <img src="images/working.png" width="372" alt="The compact island shows three active sessions">
  <img src="images/done.png" width="372" alt="Codex finished work on Atlas">
</p>

Open the **AI** card to see sessions grouped by provider. Here, Claude Code is waiting for approval on Studio. Review the request in Claude Code while Atlas and Orbit keep running. A brief **Reviewing permission** message can also mean an automatic check is underway.

<p align="center">
  <img src="images/sessions.png" width="372" alt="Claude is waiting for approval on Studio while Codex and Antigravity keep working">
  <img src="images/quota.png" width="372" alt="Two Codex chats, Nightfall and Design review, below the five-hour and weekly quota details">
</p>

**Tell conversations apart.** When two Codex chats share a project, Ada shows their titles if available. Click a session to return to its desktop app when Ada can identify it. Supported Codex sessions open the matching thread.

**Check your quota.** Click a provider’s chevron to see remaining limits and reset times. From the idle notch, hover to open Horizon, then swipe to AI when available. You can refresh Codex manually. Claude Code shows quota when it provides that data. Antigravity doesn’t report quota to Ada.

Under **Settings → AI Agents**, turn on low quota or replenishment alerts. Select **Enable local usage history** to review 7 or 30 days of quota changes on this Mac.

### Connect an agent

1. Open Ada from the menu bar and go to **Settings → AI Agents**. New providers start off. Enable the ones you want to follow.
2. Choose **Install integration…** and review the changes. Ada makes a private backup of an existing configuration and checks that the file still matches your preview before writing.
3. If Codex asks for approval, review Ada’s hooks in **Settings → Hooks** or run `/hooks` in the CLI. After approval, click **Refresh** in Ada and start a new task.

<details>
<summary><strong>What does Ada record?</strong></summary>

Ada’s hooks use `/usr/bin/python3` to save local event details such as the session ID, project folder name, model, status, time and any reported quota. They don’t save prompts, replies or tool arguments.

While the AI card is visible, Ada looks up active conversation titles in the local Codex index. Ada doesn’t save those titles or show them in alerts. If there’s no match, you’ll see the project or provider name.

With current hooks, switching off a provider stops new events even when Ada is closed. The new event file stops accepting events at 1 MiB until Ada can reclaim space. Older files, backups and optional quota history are separate. Disabling a provider leaves its files in place. You can remove the integration separately.

If you use a custom `CODEX_HOME`, launch Ada and Codex with the same absolute directory. Ada ignores Codex events from other profiles. After switching profiles, relaunch Ada and check your integration and consent settings.

</details>

## Music and video

When a task finishes or Claude Code needs approval, a message appears below the open player. You can keep using the controls.

<p align="center">
  <img src="images/music.png" width="372" alt="A Claude approval request for Studio appears below the music controls">
  <img src="images/video.png" width="372" alt="Video player with buttons to go back or forward ten seconds">
</p>

**Click the cover** in Ada while Apple Music or Spotify is playing to reveal the vinyl record. It coasts to a stop when you pause. Ada remembers your layout. Hover over a long title to read the rest, or click the title to return to the player.

**Skip ten seconds** in either direction on supported videos. These buttons appear when the player supports seeking and has no previous or next track controls. You can also drag the timeline or switch your Mac’s default audio output.

## Horizon

Hover over the idle notch to see your local time and date. Move the pointer along the timeline in five-minute steps to see how long until a meeting and watch the light change over the lake. Move off the timeline to return to now. VoiceOver can adjust the time preview too.

<p align="center">
  <img src="images/horizon.png" width="372" alt="Horizon at 9:41 AM with sunlight on the lake beneath the notch">
  <img src="images/dusk.png" width="372" alt="Horizon at 7:15 PM with a crescent moon on a display without a notch">
</p>

## Focus

**Click the idle notch** to set a timer for 1–60 minutes. The countdown stays visible beside your music. Click it to pause or add five minutes. When time is up, start a five-minute break if you like.

<p align="center">
  <img src="images/timer.png" width="372" alt="Set a 25-minute focus timer with the dial or choose a preset">
  <img src="images/focus.png" width="372" alt="Focus with 18 minutes and 31 seconds remaining and controls to add time, pause or end">
</p>

To switch between playback, AI and Focus, swipe sideways with two fingers, drag with the mouse or right-click the expanded island. VoiceOver offers previous and next card actions.

## Around your Mac

Two lights trace the lower corners of the idle notch. Turn them off in **Settings → Appearance → Idle edge lights**. On a display without a notch, Ada floats near the top. In **Settings → Displays**, you can have live activities follow your pointer across screens.

**Keeping your Mac awake during a long build?** A coffee cup can appear when your own `caffeinate` command has prevented the Mac or display from sleeping while idle for at least three seconds. The cup is a status indicator. It leaves sleep settings alone and gives way to other activities when space is tight.

<p align="center">
  <img src="images/idle.png" width="372" alt="Curved lights frame the idle notch with a small coffee cup on the right">
  <img src="images/compact.png" width="372" alt="A floating island shows album art and 18 minutes 31 seconds left in Focus">
</p>

See volume, brightness and charging changes at a glance. The volume icon follows your audio output when macOS identifies it.

<p align="center">
  <img src="images/volume.png" width="372" alt="AirPods Pro volume at 64% in the floating island">
  <img src="images/battery.png" width="372" alt="Ada shows that power is connected and the battery is charging at 74%">
</p>

## Install

1. [Download Ada for Apple Silicon](https://github.com/fzorbozan/ada/releases/latest/download/Ada-arm64.zip) and open `Ada-arm64.zip` in Finder.
2. Move `Ada.app` to **Applications**, then double-click it. Look for Ada in the menu bar.
3. Ada is ad hoc signed and hasn’t been notarized by Apple. If macOS blocks first launch, follow [Apple’s instructions](https://support.apple.com/en-us/102445). Choose **Open Anyway** for Ada in **System Settings → Privacy & Security** only if you trust the download.

<details>
<summary><strong>Install with an AI assistant</strong></summary>

Paste this into an assistant that can work on your Mac.

```text
Install Ada from https://github.com/fzorbozan/ada/releases/latest.
Check that this Mac has Apple Silicon and macOS 14 or later. Download Ada-arm64.zip
and Ada-arm64.zip.sha256 from the same GitHub release. Verify the ZIP against the
SHA-256 file before unpacking it. Move Ada.app to Applications, asking me before
replacing an existing copy. Let me handle any macOS security approval myself.
```

</details>

## Quick answers

<details>
<summary><strong>How do I update Ada?</strong></summary>

Download the [latest release](https://github.com/fzorbozan/ada/releases/latest), quit Ada and replace `Ada.app` in Applications. Quitting ends any running focus timer. macOS may ask you to approve the new copy or grant Accessibility permission again.

Upgrading from 0.5.0 or earlier? Check **Settings → AI Agents**. Confirm which providers you want enabled. A separate copy of an old hook needs **Reinstall integration…** to receive the new protections. Review the proposed changes and any new hook prompts in Codex. Older Codex events without a matching profile are ignored.

</details>

<details>
<summary><strong>Which permissions do I need?</strong></summary>

With **Accessibility** access, Ada can replace the macOS volume and brightness indicators and check whether the focused window is full screen. Music and volume feedback work without this permission. To use the heart on supported Apple Music tracks, right-click the title or artist and choose **Enable Apple Music favorites…** when offered. macOS will ask for **Automation** permission.

</details>

<details>
<summary><strong>Why isn’t my Claude conversation showing up?</strong></summary>

Claude Code works in the CLI, supported IDE extensions and the **Code** tab of Claude Desktop. Regular chat tabs don’t send the events Ada uses.

</details>

## Why I made it

I’m Furkan. I got tired of paying for apps that make the MacBook notch useful, so I built my own. Ada is a little side project I keep tinkering with, and you’re welcome to try it for free.

[Report an issue](https://github.com/fzorbozan/ada/issues) with your Ada version, macOS version, Mac model and what you were doing.

_The images show Ada with sample projects, music and quota data._

Ada uses [mediaremote-adapter](https://github.com/ungive/mediaremote-adapter) under the BSD 3-Clause License. Its license is in **Settings → About & Help**.
