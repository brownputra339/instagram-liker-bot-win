<h1 align="center">Instagram Liker Bot - Hashtag-Targeted Like Automation for Windows 10/11</h1>

<p align="center"><i>A desktop client that logs into Instagram sessions and applies likes to posts matched by hashtag, with per-session caps and a scheduling window. All automation runs locally on the Windows machine and writes activity records to disk.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-0a65c2?style=flat" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Instagram Liker Bot on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://brownputra339.github.io/instagram-liker-bot-win/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Overview

Instagram Liker Bot is a Windows desktop application that drives an authenticated Instagram session and applies likes to posts discovered through hashtag targeting. The client runs a scheduler that decides when a like batch fires, enforces a per-session cap so the run stops at a configured number, and appends each action to a local activity log. Hashtag lists, session limits, and the batch window are set by the operator before a run starts.

The build sits on the standard Windows desktop stack: it installs under `%LOCALAPPDATA%`, keeps its configuration in a roaming profile directory, writes rotating logs beside the cache, and registers a tray icon plus a startup entry that the user can disable from Task Manager. The product pre-configures the request pacing, the retry and backoff behaviour, and the log format. The user chooses the hashtags, the daily like ceiling, the active hours, and which accounts to attach.

## Capabilities

* Runs a background scheduler that fires like batches inside the active-hours window set in the profile.
* Applies likes through a stored authenticated session and reports the remaining per-session quota in the tray menu.
* Resolves hashtag targets to post URLs and deduplicates posts already liked by the same profile.
* Writes one line per action to a rotating log file with timestamp, target post, and outcome.
* Exposes a per-session cap and a daily total cap as separate counters, both editable without restarting the client.
* Registers a tray icon with pause, resume, and stop controls for the active run.
* Copies the current log tail to the clipboard from a tray context menu item for pasting into a report.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2 | Windows 11 23H2 |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz |
| RAM | 4 GB | 8 GB |
| Network | Stable 5 Mbps connection | Wired 25 Mbps connection |
| Storage | 300 MB free | 1 GB free on the system drive |
| Instagram session | One authenticated account | One authenticated account per managed profile |

## Mode Comparison

| Mode | Trigger | Like cap per session | Active hours | Log verbosity | When to pick |
|---|---|---|---|---|---|
| Manual batch | Tray menu or hotkey | 25 | Ignored | Standard | You want a single controlled run before a meeting or handover. |
| Scheduled window | Scheduler, fixed interval | 50 | 09:00 to 18:00 | Standard | You want likes spread across a working day on one profile. |
| Continuous | Scheduler, no interval floor | 120 | 24 hours | Verbose | You run a long unattended session and audit the log afterwards. |
| Hashtag sweep | Manual, single hashtag list | 80 | Ignored | Standard | You want coverage of a specific campaign tag once. |

Pick manual batch or hashtag sweep when the run needs to be observed, and scheduled window or continuous when the client should keep working while the machine is unattended.

## Configuration Reference

Paths are relative to the signed-in Windows user unless noted.

| Path | Purpose |
|---|---|
| `%APPDATA%\InstagramLikerBot\profiles\` | Per-account session and targeting profiles. |
| `%LOCALAPPDATA%\InstagramLikerBot\cache\` | Hashtag resolution cache and post deduplication index. |
| `%LOCALAPPDATA%\InstagramLikerBot\logs\` | Rotating activity logs, one file per day. |
| `%PROGRAMDATA%\InstagramLikerBot\pacing.json` | Machine-wide request pacing and retry policy. |
| `%APPDATA%\InstagramLikerBot\schedules\` | Saved active-hours windows and cap settings. |

## Everyday Usage

* Open the tray icon, select a profile, and confirm the remaining quota before starting a run.
* Add or remove hashtags in the targeting panel and save the profile so the scheduler picks up the change.
* Set the per-session cap in the profile tab, then start a manual batch from the tray menu.
* Export the day's log from the log viewer when a report needs the outcome list.

## FAQ

### How does the per-session cap interact with the daily total cap?
Both counters decrement independently. The run stops when either limit is reached, and the tray menu shows which one triggered the stop.

### Can I attach more than one Instagram account?
Yes. Each account gets its own profile directory under `%APPDATA%\InstagramLikerBot\profiles\`, and the scheduler runs one profile at a time.

### What happens when a hashtag returns no new posts?
The client records an empty result in the log and waits for the next scheduled interval rather than retrying immediately.

### Where does the client store the authenticated session?
Session data lives in the profile directory and is encrypted with the Windows data protection API tied to the current user account.

## Notes

Instagram is a trademark of Meta Platforms, Inc. This client is an independent desktop tool and is not affiliated with or endorsed by Meta. Behaviour of the Instagram service can change without notice and may affect automation.