# apple-tv-open-control

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Release: 1.0.0](https://img.shields.io/badge/release-1.0.0-blue.svg)](https://github.com/rob-paprocki/apple-tv-open-control/releases/tag/v1.0.0)
![Platforms](https://img.shields.io/badge/platforms-Crestron%20%7C%20Extron%20%7C%20Q--SYS-informational.svg)
![Apple TV: tvOS 15 or later](https://img.shields.io/badge/Apple%20TV-tvOS%2015%2B-black.svg)

Apple TV drivers for Crestron, Extron and Q-SYS. They control the Apple TV over the network, the way Apple's Remote app does:

- remote keys, power, transport and the on-screen keyboard
- now playing: title, artist, app, time and album art
- app launching and AirPlay speakers

They run on Crestron 4-Series (SIMPL Windows and SIMPL# Pro), Extron Pro xi (ControlScript and GCP) and Q-SYS. Crestron Home and AV Framework aren't in 1.0; [ship status](docs/ship-status.md) says why. The protocol work comes from the open-source pyatv project. This project is independent: Apple, Crestron, Extron and QSC don't make, review or endorse it.

> [!IMPORTANT]
> Extron needs a Pro xi processor (the IPCP Pro xi family, including Q xi) on firmware 1.8.10 or later.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/demo-dark.gif">
  <img alt="Presses on a TLP Pro 1025T remote page, with the Apple TV responding beside it" src="docs/images/demo-light.gif">
</picture>

A TLP Pro 1025T running the GCP driver, next to the Apple TV's HDMI output. Below, the same panel's Remote and Now Playing pages.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/tlp-remote-dark.png">
  <img alt="The Remote page: power, direction pad, Back, Home, TV and keys" src="docs/images/tlp-remote-light.png" width="400">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/tlp-now-playing-dark.png">
  <img alt="The Now Playing page: title, artist, app, time and transport" src="docs/images/tlp-now-playing-light.png" width="400">
</picture>

## Start here

Everything is on the [1.0.0 release page](https://github.com/rob-paprocki/apple-tv-open-control/releases/tag/v1.0.0). Download the zip for your platform and the pairing tool, then follow your install guide.

| If you want to | Download | Read |
|---|---|---|
| I program SIMPL (SIMPL Windows or SIMPL# Pro) | `apple-tv-open-control-1.0.0-crestron-simpl.zip` | [Install guide](docs/install-crestron-simpl.md), [reference](docs/reference/crestron-simpl.md) |
| I program Extron in ControlScript | `apple-tv-open-control-1.0.0-extron-gs.zip` | [Install guide](docs/install-extron-gs.md), [reference](docs/reference/extron-gs.md) |
| I program Extron in GCP | `apple-tv-open-control-1.0.0-extron-gcp.zip` | [Install guide](docs/install-extron-gcp.md), [reference](docs/reference/extron-gcp.md) |
| I program Q-SYS | `apple-tv-open-control-1.0.0-qsys.zip` | [Install guide](docs/install-qsys.md), [reference](docs/reference/qsys.md) |
| I want to pair an Apple TV | `apple-tv-open-control-1.0.0-pairing-tool.zip` | [Pairing guide](docs/pairing.md) |
| Something doesn't work | | [Troubleshooting](docs/troubleshooting.md) |

## Set up a room

1. **Set up the Apple TV.** Give it a fixed IP address, and set **Settings > AirPlay and HomeKit > Allow Access** to **Everyone on the Same Network**. It needs tvOS 15 or later.
2. **Pair it** from a PC on the same subnet, with Python 3.11 or later. Unzip the pairing tool and run this from the unzipped folder:
   ```
   python tools/pairing/atvoc_pair.py pair --host 192.168.100.50 --name "Living Room" --out living-room.json
   ```
   The TV shows a PIN twice. Type each one within about 25 seconds. The tool prints two credential strings: `ATVC1.` for control and `ATVA1.` for now playing.
3. **Install the driver.** For ControlScript, `atvoc_mp_AppleTV_v1_0_0_0.py` goes in the project's `src/modules/device` folder, and CSDU deploys the project. For GCP, `apple_tv_4k_v1_1.pkp` goes in GCP's driver folder. The SIMPL and Q-SYS guides cover theirs.
4. **Give the driver the Apple TV's address and the two strings.** Check that the connection state reads connected and the remote works.

> [!WARNING]
> The credential strings and the bundle file hold private keys. Anyone who has them can control the Apple TV, so keep them out of tickets, chats and logs.

## Good to know

- Monitor is on by default, so the driver stays connected and feedback is always live. After a power cut or a reboot that can wake the Apple TV, and the TV with it over HDMI-CEC. If that's a problem in the room, turn Monitor off; each install guide shows how.
- Put the controller and the Apple TV on the same subnet. Across subnets you type the port by hand, as the guides explain.
- Below tvOS 15 the driver won't connect and shows `Update tvOS (15 or later required)`.
- Tested so far: the SIMPL module on a Crestron RMC4 with a TSW-1070 panel, the ControlScript and GCP drivers on an Extron PCS1 xi with a TLP Pro 1025T, and the Q-SYS plugin in Designer's emulation, all against one Apple TV 4K on tvOS 27.2.1. Nothing has run on a Q-SYS Core yet. The guides mark the untested parts unverified, and [ship status](docs/ship-status.md) has the details.

## All the documentation

| Page | What it covers |
|---|---|
| [docs/install-crestron-simpl.md](docs/install-crestron-simpl.md) | SIMPL Windows and SIMPL# Pro |
| [docs/install-extron-gs.md](docs/install-extron-gs.md) | Extron ControlScript |
| [docs/install-extron-gcp.md](docs/install-extron-gcp.md) | Extron GCP |
| [docs/install-qsys.md](docs/install-qsys.md) | Q-SYS |
| [docs/pairing.md](docs/pairing.md) | The PC pairing tool: every command and option |
| [docs/troubleshooting.md](docs/troubleshooting.md) | Every error code and its fix |
| [docs/ship-status.md](docs/ship-status.md) | What ships and what each driver has run on |
| `docs/reference/` | Every signal, command and setting, one page per driver |

## License

MIT. See [LICENSE](LICENSE). Third-party parts keep their own licenses, listed in [NOTICE](NOTICE).
