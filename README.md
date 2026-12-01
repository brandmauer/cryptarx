<div align="center">

<img src="screenshots/logo.png" alt="Cryptarx">

**An offline password and 2FA manager for Android with no internet access and open source code.**
Argon2id + AES-256-GCM, autofill, TOTP codes, biometrics, KeePass import.

[English](README.md) | [Русский](README.ru.md)

<table>
<tr><td align="center" valign="top"><img src="screenshots/sc.main.jpg" width="230"><br><sub>Entries</sub></td><td align="center" valign="top"><img src="screenshots/sc.edit.jpg" width="230"><br><sub>Entry</sub></td><td align="center" valign="top"><img src="screenshots/sc.totp.jpg" width="230"><br><sub>TOTP codes</sub></td></tr>
<tr><td align="center" valign="top"><img src="screenshots/sc.lmain.jpg" width="230"><br><sub>Entries, light theme</sub></td><td align="center" valign="top"><img src="screenshots/sc.ltotp.jpg" width="230"><br><sub>TOTP codes, light theme</sub></td><td align="center" valign="top"><img src="screenshots/sc.lsettings.jpg" width="230"><br><sub>Settings, light theme</sub></td></tr>
</table>

</div>

Cryptarx is a password manager you do not have to take on trust. The app **has no INTERNET permission**, so Android will not let it open a single network connection, and the **source code is open**, so anyone can read it, build it and check. Your vault is one encrypted file on your device. No server, no account, no cloud.

## Security first

- **No internet access.** The manifest has no `INTERNET` permission. The app cannot send your data anywhere, even by mistake. Check it in Android app settings or in `AndroidManifest.xml`.
- **Open source.** All code is here: encryption, storage, autofill, import. Read it, audit it, build the APK yourself.
- **Standard cryptography.** **Argon2id** (64 MiB, 3 passes) derives a 256-bit key from your master password. **AES-256-GCM** encrypts the vault and verifies its integrity. The library is Bouncy Castle; no home-made ciphers.
- **No recovery backdoor.** A forgotten master password cannot be recovered. That is the price and the proof of real encryption.
- **No cloud copies.** Android auto-backup and device-to-device transfer are disabled for all app data.
- **Keys do not linger.** Keys are wiped from memory when the vault locks. The biometric key lives in Android Keystore, needs a fingerprint or face (Class 3) and is invalidated when a new biometric is enrolled.
- **Safe writes.** The vault is saved atomically: a crash or power loss does not corrupt the file.
- **Tested.** Unit tests cover encryption, storage, password change, TOTP, autofill and import/export.
- **Screen protection.** Optionally block screenshots and the recent-apps preview.
- **Clipboard hygiene.** Copied secrets are marked sensitive and cleared after 10-60 seconds.

## Why Cryptarx

- **Private:** nothing leaves the device, because nothing can.
- **Simple:** one list, one entry screen, one settings screen.
- **Complete:** passwords, TOTP codes, autofill, generator, import and export in one app.
- **Clean:** dark Material design, light theme too, English and Russian.

## What you get

**Entries**
- Title, username, password, website, Android package, TOTP secret, tags, notes.
- Favorites, tags with filtering, custom icon color.
- Search by title, username, address and tags.
- Sort by title, last access, modification or creation date.
- Duplicate an entry, select several and delete in one go.
- Passwords hidden by default; optional masking in lists.

**TOTP and 2FA**
- Codes live next to passwords, with a countdown.
- SHA-1, SHA-256, SHA-512, 5-8 digits, period 1-300 s, **Steam Guard**.
- Add by QR from the camera or from an image, by `otpauth://` link or Base32 secret.

**Autofill**
- Android autofill service for apps and browsers.
- Entries matched by web domain or app package; choose another entry by hand.
- Unlock right from the autofill prompt; save new entries.

**Password generator**
- 8-64 characters, lowercase, uppercase, digits, symbols.
- Excludes look-alike characters (Il1O0o); uses `SecureRandom`.
- Strength meter for the master password.

**Vaults**
- Several databases with separate master passwords: switch, rename, delete.
- Change the master password: the vault is re-encrypted.
- Auto-lock after 15 s, 30 s, 1, 5, 15 min, never, or when the screen turns off.

**Import and export**

| Format | Import | Export |
|---|---|---|
| Cryptarx backup `.bvlt` | yes | yes |
| KeePass `.kdbx` (KeePass 2, KeePassXC, key file) | yes | yes (KeePass, KeePassXC, KeePassDX) |
| CSV (KeePass, KeePassXC, Bitwarden, Chrome, LastPass) | yes | yes (unencrypted, with a warning) |
| `otpauth://`, Google Authenticator migration | yes | `otpauth://` list in `.txt` |

## What makes it unique

Many managers promise privacy. Cryptarx makes it **verifiable**.

- No network permission: no sync, no telemetry, no "optional" analytics.
- Open code and a small dependency list: Jetpack Compose, AndroidX Biometric, CameraX, ZXing and Bouncy Castle.
- Passwords, 2FA codes and autofill in one app, so there is no second authenticator to trust.
- Moves in and out freely: KeePass and CSV in, KeePass and encrypted backup out.

## Privacy

- **No ads, no tracking, no telemetry, no accounts.**
- **Works offline:** the app has no internet access at all.
- **Minimal permissions:** camera for QR codes, biometrics for unlock; the package list is used only to name apps in autofill.
- **Your data stays with you:** the vault is a single file in app-private storage; backups are made only by you.

## Quick start

1. Download the APK from **Releases** and install it (Android 8.0+).
2. Choose a master password: at least 8 characters, it cannot be recovered.
3. Add entries, or import a KeePass / CSV / `.bvlt` file.
4. Settings -> **Autofill** to fill logins in other apps; **Biometric unlock** to open with a fingerprint.

Add a TOTP code: open the TOTP screen -> scan button -> QR code, image or manual entry.

## Screenshots

<table>
<tr><td align="center" valign="top"><img src="screenshots/sc.settings.jpg" width="170"><br><sub>Settings</sub></td><td align="center" valign="top"><img src="screenshots/sc.unlock.jpg" width="170"><br><sub>Unlock</sub></td><td align="center" valign="top"><img src="screenshots/sc.locked.jpg" width="170"><br><sub>Locked</sub></td><td align="center" valign="top"><img src="screenshots/sc.about.jpg" width="170"><br><sub>About</sub></td></tr>
</table>

## Permissions

Camera (QR scanner, optional), biometrics (unlock, optional), list of installed apps (to name an app when saving an autofill entry). **No internet permission.**

## Build from source

Android Studio, JDK 17, `compileSdk 35`, `minSdk 26`. Open the project, sync Gradle and run the `app` module. Release signing is read from `keystore.properties` if present; without it the release build is unsigned.

## Acknowledgements

[Bouncy Castle](https://www.bouncycastle.org/) (MIT) for Argon2id, [ZXing](https://github.com/zxing/zxing) for QR codes, AndroidX and Jetpack Compose, Roboto Condensed (SIL OFL 1.1).
