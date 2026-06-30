# Secret Wallet

**Your keys. Your crypto.**

Secret Wallet is a self-custody EVM wallet. Your recovery phrase is generated and stored entirely on your device — never on a server. No account. No email. No middleman.

---

## Overview

Secret Wallet puts you in full control of your crypto. When you create a wallet, your recovery phrase is generated locally and stored in your device's hardware-backed secure storage. It is never uploaded, backed up to any server, or recoverable by anyone but you.

Built on open **BIP-39 / BIP-32** standards, so your phrase is compatible with other wallets — you're never locked in.

---

## Features

| # | Feature | Description |
|---|---------|-------------|
| 01 | **Send & Receive** | Send to any address or saved contact, share a QR code to receive, and keep frequent recipients in a built-in address book. |
| 02 | **Swap Tokens** | Trade tokens inside the wallet with smart routing and a clear review screen before anything is signed. |
| 03 | **Bridge Across Chains** | Move assets between supported networks with a guided flow and end-to-end transfer status tracking. |
| 04 | **Transaction History** | Every send, receive, swap, and bridge in one timeline — each linked to the network's block explorer. |
| 05 | **Custom Tokens** | Add any token by contract address and manage which assets appear in your list. |
| 06 | **Multiple Wallets** | Keep separate wallets for separate purposes and switch between them in a single tap. |

---

## Supported Networks

- Base
- Polygon
- Arbitrum
- Optimism
- BNB Chain

---

## Security

Secret Wallet is built to keep your custody hard to take away.

- **App lock with PIN & biometrics** — Set a PIN and unlock with fingerprint or face ID. The wallet re-locks automatically when you step away.
- **Hardware-backed key storage** — Keys are stored in the device's secure keystore, inaccessible even to the OS in the clear.
- **Protected recovery phrase** — Your phrase is hidden behind the app lock; it cannot be viewed without passing authentication.
- **Review before you sign** — Every send, swap, and bridge ends on a plain-language confirmation screen so you know exactly what you're approving.

### Self-Custody at a Glance

| | Status |
|-|--------|
| Recovery phrase generated on-device | ✅ Local |
| Stored in hardware-backed keystore | ✅ Encrypted |
| Unlock with PIN or biometrics | ✅ On |
| Phrase uploaded to a server | ❌ Never |
| Account or email required | ❌ None |

---

## Getting Started

**Step 1 — Create or import**
Start a brand-new wallet, or bring an existing one in with your recovery phrase or private key.

**Step 2 — Back up your phrase**
Write the recovery phrase down and store it offline. It is the only way to restore your wallet — guard it carefully.

**Step 3 — Set your lock**
Add a PIN and enable biometrics. You're now ready to send, receive, swap, and bridge.

---

## Important Disclosures

Secret Wallet is a self-custody wallet. You — and only you — hold the recovery phrase. We cannot see it, reset it, or recover it. **If you lose your recovery phrase, your funds cannot be restored by anyone.**

Digital assets are volatile and can lose value, including all of it. Nothing in this repository or the associated app constitutes financial, investment, legal, or tax advice. Do your own research and only use funds you can afford to lose. Network fees and third-party services (such as swap and bridge providers) apply when you transact.

---

## Tech Stack

- Pure HTML, CSS, and JavaScript — single-file, no build step
- Fonts: [Archivo](https://fonts.google.com/specimen/Archivo), [Hanken Grotesk](https://fonts.google.com/specimen/Hanken+Grotesk), [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) via Google Fonts
- EVM-compatible via BIP-39 / BIP-32 key derivation standards

---

## License
