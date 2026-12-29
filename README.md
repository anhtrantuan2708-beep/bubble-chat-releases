Website: [bubbochat.pages.dev](https://bubbochat.pages.dev) · [Tiếng Việt](https://bubbochat.pages.dev/vi)

# Bubbo

Bubbo is a native macOS app that keeps your chats in floating bubbles at your screen edge so you can reply without switching windows.

![Bubbo floating chat heads and message preview on macOS](https://bubbochat.pages.dev/assets/poster-clip-02.webp)

## Install

Bubbo is in public alpha. See the [latest release](https://github.com/anhtrantuan2708-beep/bubble-chat-releases/releases/latest) for the current build and what changed.

### Quick install via Terminal (recommended)

```bash
curl -fsSL https://bubbochat.pages.dev/install.sh | bash
```

This script downloads the latest ZIP from GitHub Releases, verifies its SHA-256 checksum, installs `Bubbo.app` into `/Applications`, clears the macOS quarantine attribute, and launches the app.

GitHub raw mirror:

```bash
curl -fsSL https://raw.githubusercontent.com/anhtrantuan2708-beep/bubble-chat-releases/brian/install.sh | bash
```

The installer reports whether the install worked. To turn that off, run it with `BUBBO_SKIP_TELEMETRY=1`:

```bash
curl -fsSL https://bubbochat.pages.dev/install.sh | BUBBO_SKIP_TELEMETRY=1 bash
```

### Manual download (DMG or ZIP)

Download the `.dmg` or `.zip` from the [latest release](https://github.com/anhtrantuan2708-beep/bubble-chat-releases/releases/latest).

1. Quit any running copy of Bubbo first.
2. Open the DMG and drag **Bubbo** (`Bubbo.app`) into `/Applications`.
3. If you have an older `Bubbo 0.2.0.app` in `/Applications`, you can delete it. Your local conversations, drafts, and settings stay intact.

## What Bubbo does

- **Up to 8 chat networks in one place:** Connect Messenger, Zalo, Instagram, WhatsApp, Telegram, LINE, Discord (beta), and Slack. Free accounts connect up to 2 networks at a time; Pro unlocks all 8.
- **Floating chat heads at your screen edge:** Pin favorite conversations, tuck bubbles neatly against the edge of your display, and open a compact chat window over any app.
- **Inline replies from notifications:** Incoming messages group by sender so you can preview, react with emoji, or reply right from the notification card.
- **Keyboard quick switcher:** Press `Control + Option + K` (customizable) from anywhere on macOS to search chats and jump between networks.
- **Everyday messaging tools:** Send photos, files, GIFs, and voice notes with on-device speech-to-text, swipe to reply, react, and queue messages to send automatically when you reconnect.
- **Quiet hours and screen-share privacy:** Snooze notifications on a timer while still opening chats freely, and let Stealth Glass automatically blur sensitive previews (such as one-time codes) when sharing your screen.

## Requirements

- Apple Silicon Mac (`arm64`: M1, M2, M3, or M4). Intel Macs are not supported.
- macOS 14.0 (Sonoma) or newer.
- No Docker or external chat server needed. The local chat runtime is bundled inside `Bubbo.app`.
- A Bubbo account (sign in with Google or email) is used to manage your Free or Pro plan before connecting chat networks.

## If macOS blocks the first launch

Bubbo alpha builds are **not notarized by Apple yet**. If you install manually from the DMG or ZIP, macOS Gatekeeper may warn about or block `Bubbo.app` or its bundled local chat runtime.

Run this command once in Terminal, then open **Bubbo** from `/Applications`:

```bash
xattr -dr com.apple.quarantine "/Applications/Bubbo.app"
```

You can also allow the app under **System Settings → Privacy & Security → Open Anyway**, though clearing quarantine with the command above is recommended because it also covers the bundled local bridges. The Terminal quick installer runs this step automatically.

## Updates and troubleshooting

- **Automatic updates:** Bubbo checks for signed updates automatically using Sparkle and applies small delta updates when available. You can also trigger an update check from the app menu.
- **Meta sign-in helper:** When connecting Messenger or Instagram, Bubbo can download a dedicated sign-in browser helper on demand (checked with SHA-256 and code signature before launch), or you can use the built-in sign-in window.
- **Zalo is an unofficial connection:** Bubbo connects through Zalo Web, which Zalo does not officially support for other apps. Zalo could restrict your account.
- **Zalo single web session:** Zalo allows only one web session at a time. Opening Zalo Web in a browser will sign Bubbo out of Zalo until you reconnect.
- **Reset or completely uninstall:** Quit Bubbo, delete `/Applications/Bubbo.app`, and remove `~/Library/Application Support/BubbleChat`. Deleting `Bubbo.app` alone does not remove your local chat database or saved sessions.
- **Report a problem:** Use the in-app Feedback / Report a bug form in Settings, or open an issue on this repository. Never include cookies, tokens, or private message content in a bug report.

## Privacy

Bubbo is an independent third-party app and is not affiliated with or endorsed by Meta, Zalo, Telegram, Discord, Slack, or LINE.

- **Local chat runtime:** Chat bridges and your local message history run on your Mac. Bubbo does not run a chat relay server and does not upload your messages, contacts, or chat-network sessions.
- **Storage limits on your Mac:** Local messages and chat-network sessions (including cookies and bridge keys) are stored as plain files in `~/Library/Application Support/BubbleChat/runtime`. Bubbo does not add separate app-level encryption at rest, and bridges decrypt messages locally, so Bubbo does not claim end-to-end encryption equivalent to official chat apps. Turn on macOS **FileVault** to protect data on your Mac, and exclude `~/Library/Application Support/BubbleChat/runtime` from Time Machine if you do not want chat sessions included in backups.
- **Network connections:** Your Mac connects directly to the chat networks you link, to GIF providers when you search GIFs, to GitHub for app updates, and to Supabase for Bubbo account login and plan checks. The app also sends basic setup and usage counts: a random install ID, app version, macOS version, CPU type, and the names of connected networks. The Terminal installer sends its result with an ID hashed from your Mac's hardware ID and computer name. Neither includes messages, contacts, cookies, or tokens.

## Verify your download (SHA-256)

Every release publishes SHA-256 checksums in `.dmg.sha256` and `SHA256SUMS.txt` on the [latest release page](https://github.com/anhtrantuan2708-beep/bubble-chat-releases/releases/latest) (also mirrored in [`SHA256SUMS.txt`](SHA256SUMS.txt) in this repository).

After downloading the DMG or ZIP, compute its hash in Terminal and compare it with the published checksum:

```bash
shasum -a 256 Bubbo-*.dmg
```

## Sparkle update feed

```text
https://raw.githubusercontent.com/anhtrantuan2708-beep/bubble-chat-releases/brian/appcast.xml
```

The feed and release archives are signed with Sparkle Ed25519 (`SURequireSignedFeed` and `SUVerifyUpdateBeforeExtraction` are enabled in the app). The private signing key is kept outside this repository.
