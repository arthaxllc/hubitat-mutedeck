# MuteDeck Webhook Receiver for Hubitat

This Hubitat app receives webhook events from **MuteDeck** (<https://mutedeck.com>) and exposes meeting state (mute, in-call, video, screen sharing, recording) to Hubitat as standard device events using **Switches**.

Current version: **1.0.5** (released 2026-06-05, from `packageManifest.json`). Latest change: updated handling of mic muting and triggers during active calls.

---

## What This App Does

When MuteDeck sends a webhook update, this app can:

- Turn **Switches ON/OFF** based on:
  - Mute state
  - In-call / meeting state
  - Camera (video) state
  - Screen sharing state
  - Recording state
- Turn video, screen sharing, and recording switches off automatically when a call ends (they are only allowed ON during an active call)
- Optionally track system microphone mute/unmute state even when not in a call
- Drive automations from Rule Machine, dashboards, indicators, or lighting scenes
- Keep all logic local to your Hubitat hub (the local endpoint is used by default)

Example use cases:

- Turn on a key light when your camera is active
- Show mute / in-call status on a dashboard tile
- Trigger a "do not disturb" lighting scene when a meeting starts

---

## Requirements

- Hubitat Elevation hub, platform 2.3.0 or later (`minimumHEVersion` in the package manifest)
- MuteDeck running on a machine that can reach the hub (same LAN for the local endpoint)
- One or more **Switch** devices in Hubitat (for example, Virtual Switches)

---

## Installation

### Hubitat Package Manager

1. Install **Hubitat Package Manager** (HPM)
2. Choose **Install**, then either search for **MuteDeck Webhook Receiver** or use **From a URL** with:
   `https://raw.githubusercontent.com/arthaxllc/hubitat-mutedeck/main/packageManifest.json`
3. Complete installation

### Manual

1. In Hubitat, open **Apps Code** and choose **New App**
2. Paste the contents of [`apps/MuteDeckWebhookReceiver.groovy`](apps/MuteDeckWebhookReceiver.groovy) (or use **Import** with the raw URL of that file) and **Save**
3. Click **OAuth**, enable it, and save again. OAuth is required: the webhook endpoint does not work without it, even on the LAN.

---

## Configuration

1. Add the app under **Apps > Add User App**
2. Select the Switches you want to map to each MuteDeck state
3. (Optional) Enable **Update mute switches when not in a call** (off by default)
4. (Optional) Enable **Allow external access via Hubitat Cloud endpoint** (off by default)
5. (Optional) Enter **Allowed source IPs**, comma-separated
6. Copy the generated webhook URL from the app page
7. Paste the URL into **MuteDeck > Settings > Notifications > Webhook**

Changes take effect immediately.

The webhook URL includes the app's OAuth access token. Treat it like a password and do not post it in issues or screenshots.

---

## Switch Semantics

The selected Hubitat switches represent the state itself:

| State | Switch ON Means |
|-------|-----------------|
| Mute | Microphone is live (unmuted) |
| Call | Active meeting/call |
| Video | Camera enabled |
| Share | Screen sharing active |
| Record | Recording active |

---

## Cloud / External Access (Optional)

- The app can expose a **Hubitat Cloud endpoint** so MuteDeck can reach the hub from outside the LAN
- Cloud access is disabled unless you turn it on in the app

---

## Notes & Limitations

- The app does **not** create devices. Create Switch devices (for example, Virtual Switches) in Hubitat first.
- The webhook endpoint (`/mutedeck`) accepts `POST` for MuteDeck events and `GET` for a status page that shows the last payload received
- IP allow-listing may not work as expected in Cloud mode, because cloud calls arrive from Hubitat relay IPs
- Debug logging is on by default; turn it off in the app's **Logging** section once things work

---

## Repository Layout

```text
apps/MuteDeckWebhookReceiver.groovy   The Hubitat app
packageManifest.json                  Hubitat Package Manager manifest (version, release notes)
docs/agent-contract.md                Rules for automated agents working in this repo
readme.md                             This file
```

There is no build step or automated test suite. Changes are checked by reviewing the Groovy source and the package manifest; real behavior needs a Hubitat hub and MuteDeck.

When releasing, update `version`, `dateReleased` and `releaseNotes` in `packageManifest.json`.
