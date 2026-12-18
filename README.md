# ultrafile
Transfer files ultra fast
# Ultrafile
<div align="center">

# ⚡ Ultrafile

**Transfer files ultra fast. Peer-to-peer or through a secure server. Always encrypted.**

[Features](#-features) · [How it works](#-how-it-works) · [Getting started](#-getting-started) · [Usage](#-usage) · [Security](#-security) · [Contributing](#-contributing)

</div>

---

## 🚀 What is Ultrafile?

Ultrafile is a program built for one job: moving files from point A to point B **as fast as possible**, without ever compromising your privacy.

Send directly to another device over **P2P**, or route the transfer through a **secure server connection** when a direct link isn't possible. Either way, your data is **end-to-end encrypted**.

No bloat, no accounts, no waiting around.

<!-- Relative path (image stored in repo) -->
![Logo](images/ultrafile.png)

## ✨ Features

- ⚡ **Ultra-fast transfers**: built to saturate your connection
- 🔗 **Peer-to-peer mode**: send directly between devices, no middleman
- 🛡️ **Secure server mode**: reliable fallback when P2P isn't available (strict NAT, firewalls, etc.)
- 🔐 **Encrypted by default**: all transfers are encrypted, in both modes
- 🧩 **Simple to use**: send and receive with a single command

## 🧠 How it works

Ultrafile supports two transfer modes:

| Mode | Path | Best for |
| --- | --- | --- |
| **P2P** | Sender ⟷ Receiver (direct) | Maximum speed and privacy, devices that can reach each other |
| **Server** | Sender ⟶ Secure server ⟶ Receiver | Restrictive networks, firewalls, or when the other side is offline-adjacent |

```
        P2P                                  Server
  ┌────────┐   encrypted   ┌──────────┐      ┌────────┐  encrypted  ┌────────┐  encrypted  ┌──────────┐
  │ Sender │ ════════════► │ Receiver │      │ Sender │ ══════════► │ Server │ ══════════► │ Receiver │
  └────────┘               └──────────┘      └────────┘             └────────┘             └──────────┘
```

## 📦 Getting started

### Installation

Install the latest build on the releases tab:
https://github.com/salvasdevwow/ultrafile/releases

We support Windows (.exe) and Linux (AppImage)

## 🔒 Security

- All data is encrypted in transit, whether you use P2P or the server mode.
- In server mode, the server only relays encrypted data.

Found a vulnerability? Please report a bug!

## 🗺️ Roadmap

- [ ] Resume interrupted transfers
- [ ] Progress bar and speed stats

## 🤝 Contributing

Contributions, issues and feature requests are welcome!

<div align="center">

Made with ⚡ by [salvasdevwow](https://github.com/salvasdevwow)

If Ultrafile helps you, consider leaving a ⭐

</div>
