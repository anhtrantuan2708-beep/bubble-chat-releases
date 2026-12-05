# Bubbo releases

Binary releases and the signed Sparkle feed for **Bubbo**'s local macOS alpha (formerly Bubble Chat).
The product's development repository is private.

## Quick Install (1-Line Terminal Command — Recommended)

Install **Bubbo 0.2.0 (build 289)** directly into `/Applications` with automatic SHA-256 & code-signature verification (no Gatekeeper prompt on first launch):

```bash
curl -fsSL https://bubbochat.pages.dev/install.sh | bash
```

(Direct GitHub raw mirror: `curl -fsSL https://raw.githubusercontent.com/anhtrantuan2708-beep/bubble-chat-releases/brian/install.sh | bash`)

## Manual Download (DMG / ZIP)

Current app: **Bubbo 0.2.0, build 289**.

Build 289 introduces a Per-Sender Stacked Notification Deck with a continuous 120Hz Breathing-Sheet morph, anti-auto-expand and intentional `220ms` hover guards, Stealth Glass privacy protection (Auto-Stealth Radar, on-device OTP masking with 1-click Copy OTP, and optional Camouflage Mode), a clean Option C Right-Click Mini-Chat Preview, a pure borderless Bubbo Menu Bar icon, a fix for macOS Focus `"while UI locked"` false-muting plus Sleep/Wake mascot voices, the ability to open bubbles and chat freely while notifications are snoozed alongside a bottom Wake & Adjust dock, and a new 120Hz Top-Center Quick Action Dock (`Unread · Search · Read all · Stealth · No share`).

[Download the macOS installer (DMG)](https://github.com/anhtrantuan2708-beep/bubble-chat-releases/releases/download/local-alpha-0.2.0-289/Bubbo-0.2.0-build289-arm64.dmg)

Open the DMG and drag **Bubbo** to Applications. Quit any existing copy of Bubble Chat or Bubbo before replacing it (you may remove any older `Bubbo 0.2.0.app` from `/Applications`). The [release page](https://github.com/anhtrantuan2708-beep/bubble-chat-releases/releases/tag/local-alpha-0.2.0-289) also provides a ZIP and SHA256 checksums.

The Facebook/Instagram sign-in browser is downloaded automatically on demand with SHA-256 and code-signature verification when connecting Meta networks. Existing local account data, conversations, drafts, and settings (`local.bubblechat.native`) are preserved across the upgrade.

Requires an Apple Silicon Mac running macOS 14 or newer.
These alpha builds are signed for development and are not notarized.
If macOS blocks first launch after manual DMG installation, either run `xattr -cr "/Applications/Bubbo.app"` in Terminal or use **System Settings → Privacy & Security → Open Anyway**.

The chat runtime runs on the user's Mac; no hosted chat server or Docker is required.
Starting with build 143, Sparkle checks the signed HTTPS feed here for subsequent updates.
Older builds without a feed need one manual installation.

## Feed

https://raw.githubusercontent.com/anhtrantuan2708-beep/bubble-chat-releases/brian/appcast.xml

The feed and release archives are signed using Sparkle Ed25519.
The private signing key stays in the maintainer's macOS Keychain.
