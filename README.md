<p align="center"><img src="icon.png" width="128" height="128" alt=""></p>

<h1 align="center">EZProxy</h1>

<p align="center">A Mac menu-bar app that turns a proxy on and off for the whole Mac, and connects to OpenVPN
servers with two-factor sign-in.</p>

<p align="center"><b><a href="https://github.com/biozalp/ezproxy-releases/releases/latest/download/EZProxy.dmg">Download EZProxy</a></b>
· <a href="../../releases">All versions</a></p>

## Install

1. Open `EZProxy.dmg` and drag EZProxy onto Applications.
2. Open EZProxy. It has no window: click its icon in the menu bar, at the top of the screen.
3. Paste a proxy (`host:port` or `host:port:user:password`) and switch it on, or import an OpenVPN profile
   (`.ovpn`). The first VPN connection asks you to allow EZProxy's VPN helper in System Settings ▸ General ▸
   Login Items & Extensions.

Needs macOS 14 or later, on Apple silicon or Intel.

## Updates

EZProxy checks this repository for a new version once a day and offers to install it. **Check for Updates…**
in its panel checks right away. Versions before 1.1.4 don't update themselves; install 1.1.4 or later by hand
once.

## About this repository

This is where EZProxy is published. The app's source code is in a separate, private repository.

- Each [release](../../releases) has `EZProxy.dmg` and its release notes.
- [`appcast.xml`](appcast.xml) is the update feed the app reads.
- The app is signed with an Apple Developer ID and notarized by Apple. Each update is also signed with an
  EdDSA key that the app checks before installing it.
- EZProxy includes OpenVPN, which is licensed under the GNU GPL version 2. Each release also has
  `OpenVPN-sources.tar.gz`, the source code of the OpenVPN inside that version and how it's built.
