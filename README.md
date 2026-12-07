<p align="center">
  <img src="assets/icon.png" width="128" height="128" alt="Switchyard icon">
</p>

<h1 align="center">Switchyard</h1>

<p align="center">
  A macOS menu bar app for company VPNs that sends only company traffic through the tunnel.<br>
  FortiGate · GlobalProtect · Cisco AnyConnect · several at once
</p>

<p align="center">
  <a href="https://github.com/i5lamios/switchyard-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/i5lamios/switchyard-releases?label=download&color=1D9E75"></a>
  <img alt="macOS 26 or later" src="https://img.shields.io/badge/macOS-26%2B-0C447C">
  <img alt="Apple Silicon" src="https://img.shields.io/badge/Apple%20Silicon-arm64-444441">
</p>

---

This repository holds the signed builds of Switchyard. Installed copies check it
once a week (you can turn that off) and offer new versions on their **Updates**
page.

## Download

1. Download **`Switchyard-VERSION.dmg`** from the [latest release](https://github.com/i5lamios/switchyard-releases/releases/latest).
2. Open it and drag **Switchyard** to **Applications**.
3. Open Switchyard. The first time, macOS blocks it because it is not signed with
   an Apple Developer ID: open **System Settings → Privacy & Security** and click
   **Open Anyway** next to the Switchyard message.
4. Click the fork in the menu bar, then **Set Up**. macOS asks for Touch ID or your
   password once to install the network helper.

The VPN engine (a patched [openconnect](https://www.infradead.org/openconnect/))
is inside the app: nothing else to install, no Homebrew needed.

## What it does

| | |
|---|---|
| **Split tunneling** | Only the networks the VPN announces go through it, never your whole internet. If the gateway announces none, Switchyard routes the private network its DNS servers are in. |
| **Split DNS** | Names under the VPN's domains are asked of its DNS servers; everything else uses your normal DNS. |
| **Several VPNs at once** | Each with its own routes, DNS and switch. |
| **Sign-in** | Password, one-time codes (made from a saved TOTP secret), codes appended to the password, or approval on your phone. |
| **Touch ID** | Saved passwords are sealed by the Mac's Secure Enclave and unlocked with Touch ID. |
| **Stays connected** | Reconnects after drops; keeps GlobalProtect HTTPS tunnels up through rekeys and hourly HIP checks. |
| **Routes page** | Every route with its own switch and a reachability check. |
| **Log** | Filters, copy and export; kept for the time you choose. |

## Release files

Each release has three files:

| File | What it is |
|---|---|
| `Switchyard-VERSION.dmg` | For installing on a Mac |
| `Switchyard-VERSION.zip` | What installed copies download when they update |
| `Switchyard-VERSION.zip.sig` | Ed25519 signature of the zip |

An update is installed only if the zip's signature matches the key built into
Switchyard. The helper checks the signature again before it replaces itself, so
updates need no administrator password.

### Checking a download yourself

The public key is

```
b9LMjz40bT5BGnwsDciUXkQgr6SPDqDfYRkSduFhJxE=
```

To check a zip against its signature:

```sh
cat > verify.swift <<'SWIFT'
import CryptoKit; import Foundation
let a = CommandLine.arguments
let key = try Curve25519.Signing.PublicKey(rawRepresentation: Data(base64Encoded: "b9LMjz40bT5BGnwsDciUXkQgr6SPDqDfYRkSduFhJxE=")!)
let sig = Data(base64Encoded: try String(contentsOfFile: a[2], encoding: .utf8).trimmingCharacters(in: .whitespacesAndNewlines))!
print(key.isValidSignature(sig, for: try Data(contentsOf: URL(fileURLWithPath: a[1]))) ? "Signature OK" : "Signature does NOT match")
SWIFT
swift verify.swift Switchyard-VERSION.zip Switchyard-VERSION.zip.sig
```

Each release's notes also list the SHA-256 of its files (`shasum -a 256 FILE`).

## Privacy

The update check is one request to the GitHub API for the latest release. It
carries no identifier, nothing about your VPNs, and no usage data. Nobody counts
installs.

## Requirements

- macOS 26 or later
- Apple Silicon (M1 or newer)

See [CHANGELOG.md](CHANGELOG.md) for what changed in each version.
