# Cryptarx

Offline password manager and TOTP authenticator for Android. No cloud, no accounts, no analytics: your data is encrypted and stays on your device.

The app has no `INTERNET` permission, so it cannot send anything anywhere.

## Features

- **Passwords and TOTP in one place**: logins, notes, tags, favorites and one-time codes (SHA-1/256/512, 5–8 digits, custom period, Steam Guard).
- **Strong encryption**: master password → Argon2id → AES-256-GCM.
- **Multiple databases**: create, rename, switch and delete databases inside the app.
- **Biometric unlock**: the key is kept in Android Keystore and is invalidated when biometric data changes.
- **Autofill service**: fills logins in apps and browsers, matches by website or Android package name.
- **Password generator**: configurable length and character sets, strength indicator.
- **Import / export**
  - KeePass `.kdbx` (KeePass, KeePassXC and compatible)
  - CSV (KeePass, KeePassXC, Bitwarden, Chrome, LastPass and own format)
  - `otpauth://` links and Google Authenticator migration (`otpauth-migration://`)
  - QR code scanning for TOTP secrets
- **Customization**: entry icon color (24-color palette), light/dark theme, Russian and English interface.
- **Privacy tools**: auto-lock by idle time and on screen off, clipboard auto-clear, screenshot and preview protection.

## Security model

| Part | Implementation |
| --- | --- |
| Key derivation | Argon2id |
| Encryption | AES-256-GCM |
| Storage | Local files in the app's private directory (`.bvlt`) |
| Biometrics | Android Keystore, key bound to enrolled biometrics |
| Network | None, no `INTERNET` permission |

There is no password recovery: without the master password the data cannot be opened.

## Screenshots

Add screenshots to `docs/screenshots/` and link them here.

## Build

Requirements: Android Studio (recent stable), JDK 17, Android SDK 35.

```
git clone <repository-url>
cd cryptarx
```

Open the project in Android Studio and run the `app` configuration, or build from the command line:

```
gradle assembleDebug
gradle assembleRelease
```

| Setting | Value |
| --- | --- |
| Application ID | `com.brandmauer.cryptarx` |
| minSdk / targetSdk / compileSdk | 26 / 35 / 35 |
| Language / UI | Kotlin, Jetpack Compose (Material 3) |

### Release signing

The release build is signed if a properties file is found. Lookup order:

1. the path from the `CRYPTARX_SIGNING_PROPS` environment variable
2. `keystore.properties` in the project root

File keys:

```
storeFile=path/to/keystore.jks
storePassword=...
keyAlias=...
keyPassword=...
```

Without the file the release build is produced unsigned. Never commit this file or the keystore.

## Tests

```
gradle testDebugUnitTest
```

Unit tests cover crypto, the database format, TOTP, the password generator, CSV/KDBX transfer and autofill logic.

## Dependencies

- [Jetpack Compose](https://developer.android.com/jetpack/compose), AndroidX Biometric, CameraX
- [Bouncy Castle](https://www.bouncycastle.org/) (Argon2id) — MIT
- [ZXing core](https://github.com/zxing/zxing) (QR decoding) — Apache 2.0
- Roboto Condensed font — SIL OFL 1.1

## License

Add a `LICENSE` file and state the license here.
