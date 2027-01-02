# MyPhone

**The world's first voice-orchestrated agentic smartphone.**

MyPhone is a security-first mobile computing platform built from the ground up on a formally verified microkernel. It is designed to resist advanced threats while remaining genuinely usable as a daily driver.

<img width="1665" height="945" alt="0MyOS2" src="https://github.com/user-attachments/assets/48210052-4026-4c86-ba4f-ac1ac505ab2b" />
<!--<img width="1024" height="1024" alt="MyPhone" src="https://github.com/user-attachments/assets/94af0190-ab6d-4d56-bf38-d8abbd813f31" />-->

## Why MyPhone Exists

Every other smartphone is built on tens of millions of lines of code that cannot be audited, formally verified, or meaningfully secured. MyPhone starts over.

```
< 100,000 lines of trusted code.
A formally verified microkernel.
From zero to practical invulnerability.
```

The seL4 microkernel at the core of MyPhone carries a mathematical proof of memory isolation and access control. Security-critical services run in isolated compartments that a compromised application layer cannot reach.

```
🌐 Global Compatibility  |   🧠 Agent Orchestrator (Muse | Ergo)
📵 Offline-First         |   📡 Navigate anywhere with GPS + preloaded vector tiles
🛠️ Repairable Design     |   📞 Encrypted Wi-Fi Calling & Messaging
🆓 No Telemetry          |   🛡️ State-of-the-Art Threat Resistance
```

## Security Architecture

MyPhone treats the application layer as permanently compromised. Biometric templates, and secure operations live in hardware-isolated compartments that no app, no exploited driver, and no compromised OS can reach.

| Layer                       | Component                                | Security property                                                                         |
|-----------------------------|------------------------------------------|-------------------------------------------------------------------------------------------|
| **Hardware root of trust**  | Qualcomm SPU + Infineon OPTIGA TPM EAL4+ | Keys never leave secure silicon. Dual-chip redundancy. Post-quantum firmware update path. |
| **Microkernel**             | seL4 (~10K lines)                        | Mathematical proof of memory isolation and access control. AArch64 proof completed 2024.  |
| **Hypervisor isolation**    | seL4 as Type-1 hypervisor                | Security compartments (biometrics) provably isolated from the Linux VM.                   |
| **3-Factor Authentication** | Face + fingerprint + pin                 | All three factors verified inside the SPU. Nothing passes through the OS.                 |
| **KYC device binding**      | Socure Predictive DocV                   | Only the identity-verified purchaser can activate the physical device.                    |
<!--| **No baseband**             | No integrated modem in v1                | Entire baseband attack surface eliminated. All voice over SIP/Matrix on Wi-Fi.            |-->

## SIM-Free Telephony

MyPhone uses your Wi-Fi connection for all calls and messages. No carrier required.

- **Primary number** — A Telnyx mobile-classified number. Treated as wireless by carrier databases. E911 with dynamic GPS location. TLS + SRTP encrypted to the Telnyx backbone.
- **MyPhone-to-MyPhone** — Calls and messages route automatically via Matrix E2EE. Zero PSTN exposure.

## Secure Browser

A hardened Firefox ESR fork following the GrapheneOS/Vanadium model.

|                  | Standard browser                   | MyPhone browser                                                   |
|------------------|------------------------------------|-------------------------------------------------------------------|
| **JIT engine**   | Enabled (JIT spray attack surface) | Disabled by default · allowlist-based                             |
| **WebGL**        | Enabled                            | Disabled by default                                               |
| **DNS**          | Plaintext                          | DNS-over-HTTPS + Encrypted Client Hello                           |
| **WebRTC**       | IP leak risk                       | IP leak prevention enforced                                       |
| **Tracking**     | Extensive                          | Certificate pinning · HTTPS-only · no autoplay · no link previews |
| **Breach scope** | Full OS access                     | Isolated in Linux VM · biometrics unreachable                     |

## Voice Orchestration

Every function on MyPhone is accessible by voice. The voice orchestrator runs entirely on-device.

```
[ You      ] "Navigate to the nearest hardware store."
[ MyPhone  ] Opens offline maps → routes via GPS, no internet required.

[ You      ] "Send an encrypted message to Alex."
[ MyPhone  ] Routes via Matrix E2EE → green lock confirmed.

[ You      ] "Invite Jordan to play."
[ MyPhone  ] Sends Netplay session link via Matrix E2EE → Jordan's device auto-connects.
```

## Offline-First Navigation

```
📶  Download maps over Wi-Fi before you go
🗺️  Full offline routing via Valhalla — no cell signal needed
🔄  Intelligent prefetch of regions around frequent destinations
```

OpenStreetMap vector tiles. No tracking. No location data sent to any server. Your maps, on your device, forever.

## Media Center

A unified offline library covering every media type in a single voice-searchable collection. No streaming required.

|    | Feature             | Description                                                                                                    |
|----|---------------------|----------------------------------------------------------------------------------------------------------------|
| 🎵 | **Audio Player**    | Music, podcasts, audiobooks. Gapless playback, smart playlists, background playback with lock-screen controls. |
| 🎬 | **Video Player**    | Hardware-decoded video. Subtitles, A-B repeat, picture-in-picture, chapter navigation.                         |
| 🖼️ | **Photo Gallery**   | Timeline view, RAW editing, EXIF strip on share, secure delete.                                                |
| 📄 | **Document Viewer** | PDF, EPUB, MOBI, Markdown, code files. Full-text search across your entire library.                            |

## Gaming

MyPhone transforms into a dedicated handheld gaming console through an integrated digital controller or the optional GamerOne physical controller. 

<img width="1765" height="918" alt="Screenshot From 2026-12-07 13-58-16" src="https://github.com/user-attachments/assets/63f5cf88-ae55-4580-a156-d3899bdf93aa" />

| Mode    | How it works |
|---------|--------------|
| Solo Retro | On-device retro emulation via RetroArch. Landscape lock, digital controller, physical controller support and performance mode. |
| Phone to Phone | Local peer-to-peer multiplayer over Wi-Fi Direct. Target support for up to 8 players, depending on the game. Encrypted communication without internet access. |
| Cross Device | RetroArch Netplay across MyPhone, Compact Tablet, Tablet PC and MyTV. Each device renders the game locally, synchronizing gameplay inputs and state rather than streaming video. Session invitations via Matrix E2EE. |

### Digital Controller

A native touchscreen gaming controller built directly into MyOS.

- Dual virtual analog joysticks.
- Precision directional pad.
- A, B, X, Y action buttons.
- L1/L2 and R1/R2 shoulder controls.
- Multitouch and haptic feedback.
- Adjustable opacity, positioning and button size.
- Customizable game-specific control profiles.
- Automatically appears when no physical controller is connected.

### Physical Controller

A telescopic gaming controller that securely holds MyPhone horizontally, transforming it into a handheld gaming console.

| Component | Specification |
|---|---|
| Connection | Direct USB-C + Bluetooth LE |
| Joysticks | Dual Hall-effect analog sticks |
| Triggers | Hall-effect analog L2/R2 |
| Controls | D-pad, ABXY, L1/R1, programmable rear buttons |
| Haptics | Dual vibration actuators |
| Charging | USB-C PD passthrough |
| Audio | 3.5mm headphone output |
| Design | Ergonomic grips, telescopic aluminum bridge |
| Finish | Obsidian Black / Titanium Silver |
| Compatibility | MyPhone, Compact Tablet, Tablet PC and MyTV |
| Firmware | Signed firmware, no telemetry, standard HID protocols |

<img width="1672" height="941" alt="0ART_GHOSTEXODUS6" src="https://github.com/user-attachments/assets/d1ed13d4-13b4-424f-be3c-acf041fd0c83" />
<img width="1672" height="941" alt="0ART_GHOSTEXODUS2" src="https://github.com/user-attachments/assets/28ebcbe6-fbac-4855-9437-fcbc87d4dc00" />
<img width="1442" height="1091" alt="0ART_GHOSTEXODUS7" src="https://github.com/user-attachments/assets/0909406d-dc52-4833-936a-2f564f92a8f6" />
<img width="1447" height="1087" alt="0ART_GHOSTEXODUS16" src="https://github.com/user-attachments/assets/7a056ed8-d893-40bc-964b-3627a03e366b" />
<img width="1671" height="941" alt="0ART_GHOSTEXODUS10" src="https://github.com/user-attachments/assets/a85d3d88-82e5-4032-af7d-bff431333bbb" />
<img width="1768" height="889" alt="0ART_GHOSTEXODUS12" src="https://github.com/user-attachments/assets/9eae8003-3fcb-496f-8881-7a9b1458c772" />
<img width="1672" height="941" alt="0ART_GHOSTEXODUS20" src="https://github.com/user-attachments/assets/701d8038-cac3-4416-87f5-5a4a26112282" />
<img width="1671" height="941" alt="0ART_GHOSTEXODUS9" src="https://github.com/user-attachments/assets/246ea301-0fe0-4aab-bdba-7aaacabea5ce" />

<!--
Three non-overlapping gaming modes. No third-party gaming accounts. No cloud gaming services.

| Mode               | How it works                                                                                                                         |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| **Solo Retro**     | On-device retro emulation from a built-in library. Landscape lock, controller overlay, performance mode.                             |
| **Phone-to-Phone** | P2P mesh via Wi-Fi Direct. Up to 8 players. AES-256-GCM encrypted. No internet required.                                             |
| **Cross-Device**   | RetroArch Netplay with a paired large-screen device. Controller input only — no video streaming. Session invitation via Matrix E2EE. |

<img width="1536" height="1024" alt="controller_layout" src="https://github.com/user-attachments/assets/8c21d736-5842-45ba-be43-a96ce426fcab" />
<img width="1536" height="1024" alt="controller_layout_2" src="https://github.com/user-attachments/assets/230d445e-59eb-4628-91b7-df7c12291588" />

---

<img width="831" height="461" alt="Screenshot From 2026-12-07 13-25-58" src="https://github.com/user-attachments/assets/3236150e-45ad-4fb1-ab3a-ff8cec1477b1" />
<img width="1195" height="791" alt="Screenshot From 2026-12-07 08-55-31" src="https://github.com/user-attachments/assets/742f1ac2-b067-407d-8b17-41555b10584e" />
-->

## MyWallet + MyPay

A hardware-isolated, self-custody crypto vault designed to protect your wealth against advanced threats.

MyWallet uses a **Cold Vault / Hot Wallet** architecture. MyWallet protects your long-term Bitcoin and crypto holdings, while MyPay provides everyday spending, payments and financial services. Neither MyPay, MyCloud nor any third party controls your vault keys.

<img width="1536" height="1024" alt="0MYWALLET" src="https://github.com/user-attachments/assets/fae86c48-1b5b-4ef1-8647-c7f026b243a3" />

### How It Works

- **Hash-Protected Vaults** — Bitcoin rests behind hashed public keys using fresh native SegWit addresses, minimizing unnecessary public-key exposure.
- **One-Time Keys** — Fresh receiving and change addresses prevent address reuse and minimize exposure to future quantum attacks.
- **Quantum Defense** — ML-KEM-1024, ML-DSA-87 and SLH-DSA-256f protect supporting recovery and authentication systems, with a migration path to future Bitcoin-native quantum-resistant cryptography.
- **Hardware-Isolated Signing** — The Qualcomm SPU, Infineon OPTIGA TPM and seL4 security architecture are designed to isolate private keys and transaction authorization from the untrusted operating system.
- **Offline Signing** — Vault mode disables network connectivity through trusted hardware controls. Transactions are independently verified and signed offline, then broadcast only when authorized. Dedicated air-gapped signing is also supported as a design target.
- **Three-Factor Authorization** — Face recognition, fingerprint and PIN through a trusted display and input path. No application, remote service or AI agent can independently authorize a spend.
- **Tamper Resistance** — Verified boot, hardware-backed key protection, signed firmware, rollback protection and independent transaction verification.
- **AI Isolation** — AI agents may prepare transaction proposals but have no access to private keys, recovery secrets or signing authority.

### MyPay Integration

The physical MyPay card features a secure QR or Data Matrix recipient credential, bridging cold Bitcoin storage and everyday spending.

Scan the card, verify a fresh MyPay funding request, authorize the amount and sign inside MyWallet's offline vault. The signed transaction is subsequently broadcast to the Bitcoin network, with MyPay credited following the required confirmations.

The card contains no private keys, recovery secrets or spending authority. Copying its barcode cannot authorize a transaction.

### Social Recovery & Inheritance

Lost your device? Optional social recovery uses Shamir's Secret Sharing (default 3-of-5), with individual shares protected using ML-KEM-1024 encryption.

An advanced recovery policy targets a Bitcoin-enforced 90-day recovery and cancellation mechanism, subject to independent cryptographic validation.

Personal recovery, guardian recovery and inheritance remain independent of MyPay, MyCloud and the device manufacturer.

### Security by Design

MyWallet minimizes quantum exposure, isolates signing operations and supports future cryptographic upgrades. Its hardware security and recovery mechanisms are subject to independent verification, while full quantum-resistant Bitcoin transactions depend on future Bitcoin consensus upgrades.
<!--
## MyPay

MyPay provides everyday spending, payments and financial services. 

The physical MyPay card features a secure QR, bridging Bitcoin storage and everyday spending.

Scan the card, verify a fresh MyPay funding request, authorize the amount and sign inside offline vault. The signed transaction is subsequently broadcast to the Bitcoin network, with MyPay credited following the required confirmations.

The card contains no private keys, recovery secrets or spending authority. Copying its barcode cannot authorize a transaction.
-->
<img width="1671" height="941" alt="0MYPAY28" src="https://github.com/user-attachments/assets/c75a14b3-8827-494c-bc73-d8739775d642" />

## Tech Specs

```yaml
Processor:    Qualcomm QCS8550 (Snapdragon 8 Gen 2 silicon)

Security:     Qualcomm SPU (FIPS 140-2 validated)
              Infineon OPTIGA TPM SLB 9672 

Memory:       12GB LPDDR5X RAM
Storage:      512GB UFS 4.0 · expandable via 2TB MicroSD 

Display:      6.5" IPS FHD+ 120Hz · Gorilla Glass 5

Camera:       Front - 50MP Sony IMX766 · 3D structured-light face recognition
              Rear - 50MP Sony IMX586

Biometrics:   3D structured-light face + Qualcomm 3D Sonic Max ultrasonic fingerprint

Battery:      5600 mAh · 45W USB-C PD fast charge

Connectivity: Wi-Fi 6E (802.11ax 6GHz) · Bluetooth 5 · GPS

Form Factor Options: Compact Tablet, Tablet PC

Accessories:  Bose headphones · Protective case · GamerOne controller
```
<!--
---

## MyCloud Subscription

MyPhone is fully functional with no account. The MyCloud subscription unlocks internet-dependent services at a single flat rate, covering all features across all your enrolled devices.

| Feature                                   | Without subscription | With MyCloud subscription |
|-------------------------------------------|----------------------|---------------------------|
| Local media, voice control, retro gaming  | ✅                   | ✅                        |
| Screen cast and local network features    | ✅ Local network     | ✅                        |
| Matrix E2EE video calling (1:1 and group) | —                    | ✅                        |
| MyCloud media sync (client-side E2EE)     | —                    | ✅                        |
| Cross-device Netplay via internet relay   | —                    | ✅                        |
| Encrypted settings and profile backup     | —                    | ✅                        |
| MyCloud App Store                         | —                    | ✅                        |
| OTA updates via MyCloud CDN               | Public repository    | MyCloud CDN               |

See [MyCloud](https://github.com/ccnfac/MyCloud) for more info.

# MyPhone
**The World’s First Voice Orchestrated Agentic Smartphone**

MyPhone is a mobile computing platform powered by open source Linux, designed for privacy, offline navigation, and peer-to-peer gaming.

<img width="1024" height="1024" alt="ChatGPT Image Jun 20, 2025, 05_24_59 PM" src="https://github.com/user-attachments/assets/94af0190-ab6d-4d56-bf38-d8abbd813f31" />

## Features


```
🚫 No SIM Required      |    🆓 Secure Wifi Calling & Messaging
🌐 Global Compatibility |    📦 Works Right Out of the Box
🛠️ Repairable design    |    🧠 Voice Orchestrator  
```

## Offline First Navigation

* 📶 Download maps over Wi-Fi before you need them
* 📡 Navigate anywhere with GPS + preloaded maps (no internet needed)

## Media Center

| Feature            | Description                          | ✅ |
| ------------------ | ------------------------------------ | -  |
| 🎵 Audio Player    | Music, podcasts, and voice playback  | ✅ |
| 🎬 Video Player    | Watch movies and clips offline       | ✅ |
| 🖼️ Photo Gallery   | Organize and view photos             | ✅ |
| 📄 Document Viewer | Open PDFs, text, and docs            | ✅ |

## Gaming Powerhouse

| Feature           | Description          | ✅ |
| ----------------- | -------------------- | -  |
| 🎯 P2P Gaming     | Wi-Fi / Direct       | ✅ |
| 🔄 Landscape Mode | Console like play    | ✅ |
| 👾 Retro Library  | Classics built-in    | ✅ |

## Secure Browser

| Feature    | Traditional      | MyPhone         |
| ---------- | ---------------- | --------------- |
| Banking    | 🔴 Multiple Apps | 🟢 All-in-One   |
| Privacy    | 🔴 Tracked       | 🟢 No Tracking  |
| Utilities  | 🔴 Multiple Apps | 🟢 Agentic      |

## MyCryptoWallet

MyCryptoWallet is a quantum resilient vault grade Bitcoin custody system built directly into MyPhone. It uses an offline first signing model, one time sweep keys, and post quantum recovery paths to minimize exposure to future quantum attacks. No address reuse. No exposed resting keys. No custodians.

### Key Principles

- **Hash‑Locked Vaults** — Funds rest behind hashed public keys (no exposed pubkeys at rest)
- **One‑Time Sweep Keys** — Every spend moves through an ephemeral address
- **Minimal Exposure Window** — Pubkeys exist on‑chain only while funds are already moving
- **Post‑Quantum Recovery** — PQ signature path with timelock fallback
- **Offline Signing** — Vault mode disables radios, QR transfer only

## Tech Specs

```yaml
Processor:
  Qualcomm QCS8550 Snapdragon

Memory:
  RAM: 12GB
  Storage: 512GB
  Expandable: 2TB MicroSD

Display:
  6.5" FHD+ (2400x1080)
  IPS, 120Hz, Gorilla Glass 5

Camera:
  Front: 50MP Sony IMX766 Camera CMOS
  Rear:  50MP Sony IMX586 MIPI FPC Camera Module

Battery:
  4500mAh, 45W fast charge USB-C PD

Connectivity:
  WiFi 6, GPS, Single SIM
  3.5mm Jack, Stereo Speakers

Accesories:
  WiFi Direct Headphones, Protective Case
```
-->

---

**Built with ❤️ for creators, powered by blockchain technology, designed for the Future of technology**
