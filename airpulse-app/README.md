# AirPulse

Universal cross-device peer-to-peer file sharing for Mobile, TV and Desktop.

## What it is

AirPulse lets you send any file between your phone, tablet, TV and computer directly — device-to-device over WebRTC. Files are never uploaded to a server, so there's no size limit beyond your own disk and connection.

## Features

- **Send & receive** tabs with big touch targets
- **6-character pairing code** shared verbally or by QR
- **Direct P2P transfer** (WebRTC) — no server middleman
- **Live progress & speed** with resume-friendly chunking
- **TV 10-foot UI** mode for Android TV / Fire TV
- **PWA-ready** manifest + SVG app icon for mobile home screen install

## Quick start

Open `airpulse-app/index.html` in any modern browser.

1. Open AirPulse on two devices on the same network.
2. The sending device shows a 6-character code — read it aloud or show the screen.
3. On the receiving device, open **Receive files** and type the code.
4. Drop files on the sender; they arrive instantly with progress.

## Design tokens

| Role | Value |
|------|-------|
| Brand cyan | `#0284c7` |
| Brand indigo | `#6366f1` |
| Surface ink | `#0f172a` |
| Muted text | `#64748b` |
| Border line | `#e2e8f0` |

## Brand assets

- `icon.svg` — app icon (512×512, gradient pulse marks)
- `manifest.webmanifest` — PWA manifest for mobile install

## Architecture

Single-file vanilla JS + PeerJS for WebRTC signaling. No build step, no backend to host — just static files you can serve from GitHub Pages, Netlify, or any static host.

## Repository

https://github.com/nobodys9299-byte/claude-new-project
