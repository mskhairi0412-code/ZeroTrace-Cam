# ZeroTrace Cam

> **Private. Encrypted. Serverless.**
> Take a photo that leaves zero digital fingerprint.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Android](https://img.shields.io/badge/Android-7.0%2B-green.svg)](https://android.com)
[![AES-256-GCM](https://img.shields.io/badge/Encryption-AES--256--GCM-brightgreen.svg)](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto)
[![No Server](https://img.shields.io/badge/Server-None-brightgreen.svg)](https://pages.github.com)
[![Play Store](https://img.shields.io/badge/Google%20Play-Coming%20Soon-blue.svg)](https://play.google.com)

---

## What it does

Every photo you take embeds your GPS location, device model, timestamp, and unique identifiers — invisibly. ZeroTrace Cam strips all of it before the shutter closes, encrypts the result with AES-256-GCM, and stores it only on your device.

```
User captures photo
↓
ZeroTrace intercepts before save
↓
Strip EXIF → GPS, device, timestamp removed
↓
Re-encode image clean
↓
Derive AES-256-GCM key from ZeroTrace identity
↓
Encrypt image data
↓
Save to Android internal storage (/files/vault/)
↓
Original raw buffer purged from memory
```

**No server. No account. No cloud. No trace.**

---

## Features

| Feature | Details |
|---------|---------|
| **Zero EXIF** | GPS, device model, timestamp stripped via canvas re-encode |
| **AES-256-GCM** | Military-grade encryption via Web Crypto API |
| **Self-sovereign identity** | Browser-generated keypair — no MetaMask, no third party |
| **PIN protection** | 6-digit PIN encrypts your private key via PBKDF2 |
| **P2P vault transfer** | One-time key transfer via PeerJS WebRTC |
| **Direct vault import** | Received photos land directly in receiver's vault |
| **Unlimited storage** | Android internal storage — no 3-photo limit |
| **Serverless** | $0 infrastructure at any scale |
| **Offline capable** | Works fully offline after install |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Encryption | AES-256-GCM (Web Crypto API) |
| Key derivation | PBKDF2, SHA-256, 120,000 iterations |
| Identity | Self-generated Ethereum-compatible keypair |
| PIN security | AES-256-GCM + PBKDF2 wraps private key |
| P2P transfer | PeerJS WebRTC, one-time transfer keys |
| EXIF stripping | Canvas re-encode (never writes EXIF) |
| Storage | Android internal storage via Java bridge |
| UI | WebView (single HTML file) |
| Platform | Android 7.0+ (API 24) |

---

## Project Structure

```
zerotrace-cam/
├── app/
│   └── src/
│       └── main/
│           ├── AndroidManifest.xml       # App permissions & config
│           ├── assets/
│           │   └── index.html            # Full app UI + logic (WebView)
│           ├── java/io/zerotrace/cam/
│           │   └── MainActivity.java     # WebView wrapper + native bridge
│           └── res/
│               ├── layout/               # XML layouts
│               ├── values/               # Strings, colors, styles
│               └── mipmap-*/             # App icons
├── app/build.gradle                      # App build config
├── build.gradle                          # Root build config
├── settings.gradle                       # Project settings
└── gradle.properties                     # Gradle properties
```

---

## Build Instructions

### Requirements
- Android Studio Hedgehog or newer
- Java 17+
- Android SDK API 34

### Steps

```bash
# 1. Clone the repo
git clone https://github.com/yourusername/zerotrace-cam.git
cd zerotrace-cam

# 2. Open in Android Studio
# File → Open → select zerotrace-cam folder

# 3. Sync Gradle
# Android Studio will prompt automatically

# 4. Build debug APK
# Build → Build Bundle(s)/APK(s) → Build APK(s)

# 5. Build release APK
# Build → Generate Signed Bundle/APK → APK → release
```

---

## Security Model

| What | How |
|------|-----|
| Key generation | `crypto.getRandomValues` — cryptographically secure |
| PIN storage | Never stored — used only to derive decryption key |
| Private key storage | AES-256-GCM encrypted with PIN-derived key |
| Photo encryption | AES-256-GCM with random 96-bit IV per photo |
| EXIF stripping | Canvas re-encode — metadata never written |
| Raw buffer | Cleared from memory immediately after encryption |
| Vault storage | `/data/data/io.zerotrace.cam/files/vault/*.ztc` |
| Network | Zero for photo storage — P2P only for transfers |
| P2P transfer | One-time random AES-256 key per transfer session |

---

## Who it's for

- **Journalists** — photographing sources without embedding location
- **Activists** — documenting events without device identity in metadata
- **Whistleblowers** — capturing evidence with no metadata trail
- **NGO / aid workers** — protecting vulnerable people in field photography
- **Legal teams** — clean chain of custody for evidence photography
- **Anyone** who values privacy as a right, not a feature

---

## Roadmap

- [x] Camera capture with EXIF stripping
- [x] AES-256-GCM encrypted vault
- [x] Self-sovereign Web3 identity
- [x] PIN protection
- [x] P2P vault transfer (PeerJS)
- [x] One-time transfer keys
- [x] Android internal storage (unlimited photos)
- [ ] Google Play Store release
- [ ] iOS via Capacitor
- [ ] Biometric unlock (Android Keystore)
- [ ] Encrypted export to `.ztc` format
- [ ] Cross-device sync via IPFS

---

## ZeroTrace Ecosystem

| App | Status | Description |
|-----|--------|-------------|
| ZeroTrace Cam | ✅ Active | Private encrypted camera |
| ZeroTrace Messenger | ✅ Active | Encrypted P2P messaging |
| ZeroTrace Maps | ✅ Active | Private navigation |
| ZeroTrace Mail | 🔄 In progress | Encrypted email |
| ZeroTrace Wallet | 📋 Planned | Self-sovereign wallet |

---

## License

MIT — see [LICENSE](LICENSE)

---

## Contributing

PRs welcome. Open an issue first for major changes.

---

## Privacy Policy

ZeroTrace Cam collects zero data. No analytics. No tracking. No account. All data stays on your device. We have no access to your photos or encryption keys.

Full policy: [zerotrace.io/privacy](https://zerotrace.io/privacy)

---

*Built with zero compromise on privacy.*
*Private by architecture, not policy.*
