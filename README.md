<p align="center">
  <img src="assets/icon-animated.svg" width="128" height="128" alt="Switchyard">
</p>

<h1 align="center">Switchyard</h1>

<p align="center">
  <b>Your company VPN, without losing the rest of your internet.</b><br>
  A small menu bar app for FortiGate, GlobalProtect and Cisco AnyConnect.
</p>

<p align="center">
  <a href="https://github.com/i5lamios/switchyard-releases/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/i5lamios/switchyard-releases?label=download&color=1D9E75&style=for-the-badge"></a>
</p>

<p align="center">
  <img src="assets/screens/status.png" width="820" alt="Switchyard's Status page with two connected VPNs">
</p>

## Why Switchyard

Most VPN apps send **everything** through the company network: video calls lag,
streaming breaks and websites think you are in another country. Switchyard
sends only work traffic through the VPN. Everything else goes the way it
always does.

- **Only work traffic goes through the VPN.** Switchyard uses the networks and
  names your company VPN gives it. Nothing to set up by hand.
- **Several VPNs at once.** Office, a client and a lab, side by side, each with its own switch.
- **Signs in for you.** Password, one-time codes or approval on your phone.
  Saved passwords are unlocked with Touch ID.
- **Stays connected.** If the connection drops, Switchyard reconnects by itself and lets you know.
- **Shows what is happening.** See which VPN handles which address, how fast
  the connection answers, and when it dropped today.

## See where your traffic goes

The Routes page draws your Mac's traffic as a rail yard: one track per VPN,
plus one for your normal internet. Type any address to see which VPN handles it.

<p align="center">
  <img src="assets/screens/routes.gif" width="760" alt="Animated map of routes: trains run along each connected VPN's track">
</p>

## Everything from the menu bar

<table>
  <tr>
    <td width="36%" valign="top"><img src="assets/screens/menu.png" alt="The menu bar panel"></td>
    <td valign="top">
      <img src="assets/screens/connections.png" alt="Setting up a connection">
      <p>Connect, see how long you've been on, and switch single routes on
      or off without opening the window.</p>
      <p>Adding a connection takes a name, the address of your VPN and your
      username. <b>Detect</b> works out which kind of VPN it is, and every
      field has a <b>?</b> that explains it.</p>
    </td>
  </tr>
</table>

## Install

1. Download **Switchyard-<i>version</i>.dmg** from the [latest release](https://github.com/i5lamios/switchyard-releases/releases/latest).
2. Open it and drag **Switchyard** to **Applications**.
3. Open Switchyard. The first time, macOS asks you to confirm: go to
   **System Settings → Privacy & Security** and click **Open Anyway**.
4. Click the fork icon in the menu bar and choose **Set Up**. Confirm with
   Touch ID or your password. That's the only time Switchyard asks.

Everything Switchyard needs is inside the app. There's nothing else to install.

**Needs:** a Mac with Apple silicon (M1 or newer) and macOS 14 Sonoma or later.

## Updates

Switchyard checks for new versions once a week and offers them on its
**Updates** page. One click installs it, with no password. You can turn the
check off in Settings.

Each release lists three files. **You only need the `.dmg`.** The `.zip` and
`.sig` are what Switchyard downloads when it updates itself. The `.sig` proves
the update really comes from here, and Switchyard refuses any update without
it.

## Privacy

Switchyard has no account, no analytics and no tracking. The weekly update
check asks GitHub for the latest version number and sends nothing about you,
your Mac or your VPNs. Your passwords stay on your Mac, sealed by its Secure Enclave.

---

<p align="center"><sub>What's new in each version: <a href="CHANGELOG.md">CHANGELOG.md</a></sub></p>
