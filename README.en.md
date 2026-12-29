[Русский](README.md) · **English**

# Space VPN — apps

Ready-to-install builds of the **Space VPN** apps for Android and Windows.
The source code is not published; this repository holds installation files only.

## Download

The latest version is on the [Releases](../../releases) tab.

| Platform | File | How to install |
|---|---|---|
| Android (phone, tablet, TV box) | `spacevpn-<version>.apk` | Download and open the file. Android will ask for permission to install from this source — allow it. |
| Windows 10 and 11 | `SpaceVPN-Setup-<version>.exe` | Run it and follow the steps. The installer sets up the service and the firewall rule for you. |

The app is not signed with a developer certificate, so on first run Windows shows an
“unknown publisher” warning: click “More info” → “Run anyway”.

## What this is

The client app for the Space VPN service. Access keys are issued by the bot — the app
itself sells nothing and keeps no accounts.

- Bot: [@spacevpnnbot](https://t.me/spacevpnnbot)
- Website: [spacevpn.space](https://spacevpn.space)
- Support: [@spacevpn_support](https://t.me/spacevpn_support)
- News: [@spacevpn_blog](https://t.me/spacevpn_blog)

## Third-party components

The builds include ready-made programs by other authors, under their own licences:

- [Xray-core](https://github.com/XTLS/Xray-core) (MPL-2.0) — the core on Android;
- [mihomo](https://github.com/MetaCubeX/mihomo) (MIT) — the core on Windows;
- country flags — [Twemoji](https://github.com/jdecked/twemoji) (CC BY 4.0).

Licence texts are installed alongside the program.
