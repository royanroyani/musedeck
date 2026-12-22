# MuseDeck

**English** · [Bahasa Indonesia](README.id.md)

**All your accounts, one place.**

MuseDeck is a third-party Android app for managing multiple Muse accounts in one place. Each account has a separate login session, so you can switch accounts without repeatedly signing out and back in.

> MuseDeck is independently developed by **Royan Royani** and is not affiliated with Meta.

## Screenshots

The latest release is **MuseDeck 2.0.2**. Screenshots are available on the **Releases** page.

## Main features

- **Multiple accounts with separate sessions** — each account's cookies and login session are stored separately on your device.
- **Warm tabs** — recently opened accounts stay ready and can be resumed quickly.
- **Broadcast** — send the same message to multiple accounts, with message templates, delays between accounts, and delivery status for each account.
- **Muse Talk (Premium)** — send a message from one Muse account to another Muse account you manage.
- **Auto Approve (Premium)** — helps approve clearly safe requests, with safety guardrails and an audit log. Risky actions such as deleting, paying, transferring, or entering a password are never approved automatically.
- **Monitor & Sessions** — view activity, connected accounts, active tabs, history, notifications, and downloads from real on-device data.
- **Account groups, labels, and notes** — organize accounts for work, personal use, clients, or your own custom categories.
- **App lock** — PIN and supported device biometrics, automatic locking, and protection against repeated PIN attempts.
- **Backup & restore** — save a MuseDeck data backup and restore it when needed. WebView login sessions do not move to another device.
- **Network (Beta)** — IP checker, free public VPN servers, manual VPN configurations, proxy for all accounts, and per-account proxy (Premium). Free server speed and availability are not guaranteed; check your IP after connecting and do not use public servers for sensitive matters.
- **Premium customization** — accent colors, built-in app icons, wallpapers, icon shapes, font size, and display density.
- **8 languages** — Indonesian, English, Spanish, Brazilian Portuguese, Japanese, Korean, Arabic (RTL), and Hindi, with country flags in the language picker. Follows your system language by default and can be changed manually.
- **Updates from GitHub** — Check for Updates inside the app downloads a new APK, verifies its checksum when available, then opens the Android installer for your approval.
- **Update notifications** — MuseDeck checks for a new release when the app opens (at most once every 12 hours) and notifies you once per new version. Tap the notification to read the changelog, download, and install.
- **Changelog in the app** — Settings > About & Help > Changelog, readable offline.
- **Save & Log In** — adding an account goes straight to that account's Muse login with a separate session.
- **Log out everywhere** — logging out of all accounts also deletes the account list and usage data; Settings and Premium stay safe.

## Free and Premium

|  | Free | Premium |
| --- | --- | --- |
| Accounts | Up to 2 accounts | Up to 100 accounts |
| Multiple accounts & separate sessions | Yes | Yes |
| Broadcast | Yes | Yes |
| Muse Talk | No | Yes |
| Auto Approve | No | Yes |
| Appearance & icon customization | No | Yes |
| Per-account proxy (Beta) | No | Yes |
| App updates | Yes | Yes |

**Premium: Rp49,000 in Indonesia / US$3 abroad, one-time payment forever** — not a subscription.

- Free Premium trial for **7 days**, once per device.
- Sales policy: one activation key for **one device** (issued for your device ID, one free transfer via the developer). MuseDeck works offline without a server, so this is a policy, not full technical enforcement; backups do not transfer Premium.
- One free device transfer through the developer.
- **7-day money-back guarantee**.
- Order through the WhatsApp or Telegram button on the Premium page inside the app. Your device ID is shown on that page so you can send it to the developer.

## How to install

MuseDeck is distributed as a direct APK from this repository's Releases page, not through the Google Play Store.

1. Download the latest MuseDeck APK from the **Releases** page.
2. Tap the APK file and allow installation from that source if Android asks.
3. Open MuseDeck, read and accept the Privacy Policy, then add your account.
4. Only download MuseDeck from this official repository to make sure you get the developer's original APK.

Minimum Android version: **8.0**.

## How to update

Open **Settings > Check for Updates** or **About App > Check for Updates**. If a new version is available, MuseDeck downloads it inside the app, verifies the file, then shows the **Install Update** button. Final approval is still given by you in the Android installer.

Free users can also update the app, while keeping Free plan limits.

## Security & privacy

- Account sessions and cookies are stored locally on your device and are not sent to a developer server.
- Sensitive data is protected with on-device encryption.
- Camera, microphone, and location are requested only when Muse inside an account actually needs them, with an explanation of which account and site is asking.
- MuseDeck does not display remaining Muse tokens because there is no official way to read them; displayed numbers come from real on-device activity.
- Broadcast depends on the muse.ai message box layout and on accounts already being signed in. If sending fails, MuseDeck shows the reason for each account.
- Scheduled Broadcast shows a notification to tap; it does not send silently while the app is closed.

## Official APK verification

SHA-256 fingerprint of the official MuseDeck release signing certificate:

```text
AD:45:87:77:3F:89:A3:32:B0:DB:83:FA:68:DE:43:B5:CF:28:A8:A9:5B:57:60:3C:88:BA:9A:EE:82:94:B7:C7
```

SHA-256 checksum of `MuseDeck-2.0.2.apk` is listed in the v2.0.2 release notes.

## Support & developer contact

- Telegram: [@royan_royani](https://t.me/royan_royani)
- GitHub: [github.com/royanroyani](https://github.com/royanroyani)
- Email: [royanroyani@outlook.com](mailto:royanroyani@outlook.com)
- WhatsApp: through the Contact Developer button inside the app

For bug reports, use **Help > Report a Bug** inside the app so your app version and device ID are filled in automatically.

## Copyright

© Royan Royani. MuseDeck is a third-party app and is not affiliated with Meta. Muse names and trademarks belong to their respective owners.
