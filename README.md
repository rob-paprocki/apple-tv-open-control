# apple-tv-open-control

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Release: 1.0.0](https://img.shields.io/badge/release-1.0.0-blue.svg)](https://github.com/rob-paprocki/apple-tv-open-control/releases/tag/v1.0.0)
![Platforms](https://img.shields.io/badge/platforms-Crestron%20%7C%20Extron%20%7C%20Q--SYS-informational.svg)
![Apple TV: tvOS 15 or later](https://img.shields.io/badge/Apple%20TV-tvOS%2015%2B-black.svg)

IP control drivers for the Apple TV on Crestron 4-Series (SIMPL Windows and SIMPL# Pro), Extron Pro xi processors (Global Scripter and GCP) and Q-SYS Cores. The drivers talk to the Apple TV over the network the way Apple's own Remote app does. They carry the remote keys, power, transport, now-playing text, app launching, the on-screen keyboard and AirPlay speakers. The SIMPL, Global Scripter and Q-SYS drivers also fetch album art, though showing it on a panel is not yet tested. Extron GCP gets no album art. The Crestron Home and AV Framework drivers aren't in 1.0; the [ship status](docs/ship-status.md) page says why. The protocol work comes from the open-source pyatv project.

> [!IMPORTANT]
> Extron: a Pro xi processor (the IPCP Pro xi family, including Q xi) on firmware 1.8.10 or later, tested on a PCS1 xi running 1.14. Older xi firmware and processors without xi aren't supported; the Extron guides explain what still runs.

This project is independent. It is not a Crestron product, and it is not made, reviewed or endorsed by Apple, Extron, QSC or Crestron.

## What it looks like

An Extron TLP Pro 1025T running the GCP driver on an IPCP Pro PCS1 xi, next to the Apple TV's HDMI output, recorded live. Home wakes the Apple TV from its screensaver, the arrows move across the Home screen, and OK opens Settings. The pointer and the button highlights are the real presses.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/demo-dark.gif">
  <img alt="Presses on a TLP Pro 1025T remote page, with the Apple TV responding beside it" src="docs/images/demo-light.gif">
</picture>

The same panel's Remote and Now Playing pages. The status pills are the driver's feedback: `Ready`, `Awake` and `Playing`, with the title, artist, app and time as text.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/tlp-remote-dark.png">
  <img alt="The Remote page: power, direction pad, Back, Home, TV and keys" src="docs/images/tlp-remote-light.png" width="400">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/tlp-now-playing-dark.png">
  <img alt="The Now Playing page: title, artist, app, time and transport" src="docs/images/tlp-now-playing-light.png" width="400">
</picture>

## Start here

Pick the row that matches your job. Each install guide goes from a new Apple TV to a working room, step by step.

| If you want to | Read this guide | Every signal and setting | You install |
|---|---|---|---|
| I program SIMPL (SIMPL Windows with the SIMPL+ module, or a SIMPL# Pro program in C#) | [docs/install-crestron-simpl.md](docs/install-crestron-simpl.md) | [docs/reference/crestron-simpl.md](docs/reference/crestron-simpl.md) | `Apple TV Open Control v1.0.usp` and `AppleTvOpenControl.clz` |
| I program Extron in Global Scripter | [docs/install-extron-gs.md](docs/install-extron-gs.md) | [docs/reference/extron-gs.md](docs/reference/extron-gs.md) | `atvoc_mp_AppleTV_v1_0_0_0.py` |
| I program Extron in GCP (Global Configurator Professional) | [docs/install-extron-gcp.md](docs/install-extron-gcp.md) | [docs/reference/extron-gcp.md](docs/reference/extron-gcp.md) | `apple_tv_4k_v1_1.pkp` |
| I program Q-SYS | [docs/install-qsys.md](docs/install-qsys.md) | [docs/reference/qsys.md](docs/reference/qsys.md) | `AppleTvOpenControl.qplug` |
| I want to pair an Apple TV and get its credentials | [docs/pairing.md](docs/pairing.md) | | The pairing-tool zip. The tool runs on a PC with Python 3.11 |
| Something does not work | [docs/troubleshooting.md](docs/troubleshooting.md) | | |

## Where the project stands

- Release 1.0.0 has the driver files for SIMPL (SIMPL+ and SIMPL# Pro), Global Scripter, GCP and Q-SYS, and the PC pairing tool, on the [Releases page](https://github.com/rob-paprocki/apple-tv-open-control/releases/tag/v1.0.0). [Get the driver files](#get-the-driver-files) lists the zips.
- Four drivers have run on real controllers, in working sessions against one Apple TV 4K on tvOS 27.2.1: the SIMPL module on a Crestron RMC4, the Global Scripter module and the GCP driver 1.0 on an Extron IPCP Pro PCS1 xi with a TLP Pro 1025T, and the Q-SYS plugin in Designer's emulation. Crestron Home hasn't run on a processor, and AV Framework didn't load the driver (H-12), so neither is in 1.0. [docs/ship-status.md](docs/ship-status.md) says what ran where. Each part still untested on a real processor, Core or panel is marked unverified in the guides, with a hardware test number such as H-13.
- One real Apple TV has been tested, from a PC. Between 2026-11-15 and 2026-11-17 the Python core (with the pairing tool) and the Lua core (through a PC shim shaped like a Q-SYS Core) ran against an Apple TV 4K (AppleTV14,1, tvOS 27.2.1). Pairing, the remote and now playing worked. The bugs that session found are fixed in all three cores, including the C# core, which did not run against the real Apple TV itself. See [What real-hardware testing found](#what-real-hardware-testing-found).

## How a job goes

Every platform follows the same five steps. The install guide for your platform has the detail.

1. Set up the Apple TV. Give it a fixed IP address (a DHCP reservation or a static address). On the Apple TV open **Settings > AirPlay and HomeKit > Allow Access** and choose **Everyone on the Same Network**. Check that it runs tvOS 15 or later (**Settings > System > Software Updates**).
2. Pair it with the PC pairing tool. The Apple TV shows a four-digit PIN twice, once for control (Companion) and once for now playing (AirPlay). The tool prints two credential strings. See [Pair an Apple TV](#pair-an-apple-tv).
3. Get the driver file for your platform. See [Get the driver files](#get-the-driver-files).
4. Install the driver and give it the Apple TV's IP address. See [Where each file goes](#where-each-file-goes).
5. Load the two credential strings into the driver, then check that the connection state reads connected and the remote works.

### What you need

| Item | Detail |
|---|---|
| Apple TV | Apple TV HD or Apple TV 4K on tvOS 15 or later |
| Controller | A Crestron 4-Series processor (CP4, CP4N, CP4-R, RMC4; a VC-4 room in principle, untested); an Extron Pro xi processor (the IPCP Pro xi family, including Q xi) on firmware 1.8.10 or later, tested on a PCS1 xi running 1.14 (older xi firmware and processors without xi aren't supported; the Extron guides explain what still runs); or a Q-SYS Core |
| Network | The controller and the Apple TV on the same subnet, with no filtering between them. The drivers find the Apple TV's control port with a query that the Apple TV answers only from its own subnet. Across subnets you type the port by hand, as each guide explains |
| A PC for pairing | Windows, macOS or Linux, on the Apple TV's subnet, with Python 3.11 or later. The tool needs nothing outside the Python standard library |
| Someone at the TV | Each PIN appears on the TV screen and has to be typed within about 25 seconds |

## Pair an Apple TV

Do this first, before you set up any controller. Wake the Apple TV with its remote and leave it on the Home screen. Then download `apple-tv-open-control-1.0.0-pairing-tool.zip` from the release, unzip it, and run these from the unzipped folder:

```
python tools/pairing/atvoc_pair.py discover
python tools/pairing/atvoc_pair.py pair --host 192.168.100.50 --name "Living Room" --out living-room.json
```

`discover` lists the Apple TVs on the subnet with their addresses and ports. `pair` asks for the first PIN (`PIN shown on the Apple TV for Companion:`) and then the second (`PIN shown on the Apple TV for AirPlay:`). Type each four-digit PIN and press Enter within about 25 seconds of it appearing. The Apple TV closes a quiet connection after about 30 seconds, so a late PIN fails with a timeout or unreachable error. When both lines read `verified`, pairing is done.

The tool prints two compact credential strings:

| String starts with | Credential | What it unlocks in a driver |
|---|---|---|
| `ATVC1.` | Companion | Remote keys, power, app launch, keyboard and volume. Without it a driver does not connect |
| `ATVA1.` | AirPlay | Now playing (titles, play state, position, artwork), seek, shuffle, repeat and the AirPlay speakers |

**Treat the tool's output as a secret.** The compact strings and the bundle file (`living-room.json` above) hold private keys, and anyone who has them can control the Apple TV. Clear the window when you are done (`cls` on Windows, `clear` on macOS and Linux), and never paste a string into a ticket, a chat or a log.

The tool has six commands:

| Command | What it does |
|---|---|
| `discover` | Lists Apple TVs and AirPlay devices on the subnet, and says why a device cannot pair |
| `pair` | Pairs Companion and then AirPlay, writes the bundle file, prints the compact strings and checks both |
| `verify` | Checks both credentials in a bundle file. It may wake the Apple TV |
| `apps` | Lists the installed apps and user accounts. It may wake the Apple TV |
| `speakers` | Lists AirPlay speakers and prints the `Name=UID;` string you paste into a driver's speakers setting |
| `export` | Prints the compact strings from a bundle file again (`export living-room.json --compact`) |

Most drivers can also pair on the controller itself, with a PIN typed into a signal or a field. The PC tool is the tested path and the only way to get the speakers string. The full guide, with every option and error, is [docs/pairing.md](docs/pairing.md).

## Where each file goes

| Platform | File | Where it goes | Then |
|---|---|---|---|
| SIMPL Windows (SIMPL+) | `Apple TV Open Control v1.0.usp` and `AppleTvOpenControl.clz` | Both into the SIMPL+ user folder, `C:\Users\Public\Documents\Crestron\SIMPL\Usrsplus` | Convert the `.usp` to CRLF line endings, compile it for series 4, restart SIMPL Windows, then drag **User Modules > Apple TV Open Control > Apple TV Open Control v1.0** into the program |
| SIMPL# Pro | `AppleTvOpenControl.dll` (inside `AppleTvOpenControl.clz`) | A reference in your 4-Series SIMPL# Pro project | Create one `AppleTvDevice` per Apple TV in `InitializeSystem()` and call `Start()` |
| Crestron Home | `AppleTvOpenControl.VideoServer.pkg`, and `AppleTvOpenControl.NowPlaying.pkg` for now playing | By SFTP to `User/ThirdPartyDrivers/Import` on the processor | In Setup, **Pair Devices > Third Party Devices**, add **Apple TV**, then **Apple TV Now Playing** in the same room |
| AV Framework | `AppleTvOpenControl-AVF.zip` | **Driver Management > Manage Device Drivers > Add Driver** | Add the Apple TV device and give it the IP address |
| Extron Global Scripter | `atvoc_mp_AppleTV_v1_0_0_0.py` | The project's `modules/device` folder. Keep the file name exactly as it is | Give the processor the device alias `Processor`, then import the module in `main.py` as `modules.device` |
| Extron GCP | `apple_tv_4k_v1_1.pkp` | GCP's driver folder, `C:\Users\Public\Documents\extron\driver3` | Add an `Apple TV 4K` device with the Apple TV's address, and send both credential strings with `Import Credential` |
| Q-SYS | `AppleTvOpenControl.qplug` | `Documents\QSC\Q-Sys Designer\Plugins`, with Designer closed | Restart Designer and drag **Apple TV Open Control** from the Schematic Library. The block is named **Apple TV** |

Notes on the table:

- SIMPL+: the module shows in User Modules only after it has been compiled for series 4 in the `Usrsplus` folder. SPlusCC also needs the .NET Compact Framework 3.5 on the PC. The SIMPL guide covers both, and the line-ending check, in [SIMPL+ module](docs/install-crestron-simpl.md#simpl-module). The module opens its inputs and outputs with one `_SKIP_` row per parameter, 13 of each, so the first real signal sits on row 14 and SIMPL Windows shows every parameter name and every signal name.
- Q-SYS: the plugin has six pages: Remote (laid out like the Siri Remote), Now Playing, Setup, Apps, Speakers and Advanced. Credentials and on-Core pairing are on Setup.
- Extron: both Extron drivers run the same Python core. Global Scripter has every feature the GCP driver has. It adds app and user list refresh, and album art on Dynamic Images, which is unverified (H-20). Use GCP only when the project has to stay in GCP.

## Get the driver files

Download the zip for your platform from [release 1.0.0](https://github.com/rob-paprocki/apple-tv-open-control/releases/tag/v1.0.0). The SIMPL, Global Scripter and Q-SYS zips also hold that driver's help PDF.

| Platform | Zip | What's inside |
|---|---|---|
| SIMPL+ and SIMPL# Pro | `apple-tv-open-control-1.0.0-crestron-simpl.zip` | `Apple TV Open Control v1.0.usp` and `AppleTvOpenControl.clz`. The SIMPL# Pro `AppleTvOpenControl.dll` is inside the `.clz` |
| Extron Global Scripter | `apple-tv-open-control-1.0.0-extron-gs.zip` | `atvoc_mp_AppleTV_v1_0_0_0.py` |
| Extron GCP | `apple-tv-open-control-1.0.0-extron-gcp.zip` | `apple_tv_4k_v1_1.pkp`, the GCP driver 1.1. GCP lists it as `Apple TV 4K` from `Apple` |
| Q-SYS | `apple-tv-open-control-1.0.0-qsys.zip` | `AppleTvOpenControl.qplug` |
| The PC pairing tool | `apple-tv-open-control-1.0.0-pairing-tool.zip` | `tools/pairing/atvoc_pair.py` and the Python core it loads from `core/python/`. Keep the two folders as they unzip |

Crestron Home and AV Framework have no package in 1.0; [docs/ship-status.md](docs/ship-status.md) says why.

## Apple TV software versions

- tvOS 15 or later works. The Python and Lua cores were tested from a PC against tvOS 27.2.1.
- On an older Apple TV the driver refuses to connect. It shows error `tvos_too_old` (code 8) with the text `Update tvOS (15 or later required)`, and its connection state reads unsupported. Some drivers add the version they found, for example SIMPL+ shows `Update tvOS (15 or later required): this Apple TV reports <version>`. The pairing tool also refuses to pair it. Update tvOS on the Apple TV (**Settings > System > Software Updates**), then send any command or turn Monitor off and on.
- tvOS 27 needs nothing from you. It sends now-playing information only when the controller asks for artwork updates, and every driver already asks.
- After a major tvOS upgrade, check **Allow Access** again, because the upgrade can reset AirPlay permissions. If now playing stays empty, pair AirPlay again with `python tools/pairing/atvoc_pair.py pair --airplay-only --out <bundle file>` and load the new `ATVA1.` string.

## Monitor and waking the Apple TV

Every driver has a Monitor setting, and it is on by default. With Monitor on, the driver connects at start-up after a random wait of 0 to 10 seconds and stays connected, so feedback is always live and a key press never waits for a handshake.

The cost is that a processor or Core reboot, a program load or a reconnect after a network drop sends traffic to an Apple TV that may be asleep. That traffic can wake the Apple TV, and through HDMI-CEC it can turn on the TV and the receiver too. Which step of the connection does the waking has not been measured yet (hardware test H-1). If a wake at 3 a.m. after a power cut is not acceptable in the room, turn Monitor off.

With Monitor off, the driver connects only when it has a command to send, and it disconnects 5 minutes after the Apple TV reports that it is asleep. Feedback is live only while it is connected.

| Platform | How to turn Monitor off |
|---|---|
| SIMPL+ | Set the `Monitor_Default` parameter to `0`. Optionally wire the `Monitor` input to a room-on signal: high turns Monitor on, low turns it off |
| SIMPL# Pro | Set `Monitor = false` in `AppleTvConfig`, or set `AppleTvDevice.Monitor` while the program runs |
| Crestron Home and AV Framework | Set the `Monitor` attribute of the Video Server driver off |
| Extron Global Scripter | Pass `Monitor=False` to the constructor. `Set('Monitor', 'Off')` works while the program runs, but it is not saved across a restart |
| Extron GCP | Send `Monitor` `Off` each time the program starts. A processor reboot sets it back to `On` |
| Q-SYS | Switch the **Monitor** toggle on the Setup page off. It is saved with the design, and it has a pin for a script or schedule |

Two more facts about power, from testing on a real Apple TV:

- The power state is known as soon as a driver connects. Each driver asks the Apple TV for it during the connect. tvOS 26.5 may not answer, and the power state then stays unknown until the next power event.
- A power-on sent right after a power-off may be ignored while the Apple TV is still going to sleep. Wait a few seconds between the two.

## What has not been tested on real hardware

The project's automated tests run against fake Apple TVs and fake controller runtimes on one PC. On real hardware, the SIMPL module has run on a Crestron RMC4, and the Global Scripter module and the GCP driver on an Extron IPCP Pro PCS1 xi with a TLP Pro 1025T. Nothing has run on a Q-SYS Core, a Crestron Home processor or a TSW panel yet. Each guide marks those parts unverified and names the hardware test that will settle them.

The items that matter most on a job:

| Test | What is still untested | Affects |
|---|---|---|
| H-1 | Which connection step wakes a sleeping Apple TV and its TV | Every platform with Monitor on |
| H-10 | A power cycle and a cable pull on a 4-Series processor; the module itself runs on an RMC4 | SIMPL+ and SIMPL# Pro |
| H-11 | Importing the packages, the attribute UI and pairing in Crestron Home | Crestron Home |
| H-12 | Why AV Framework 7.04 won't load the driver; the import and the settings pages worked | AV Framework |
| H-13 | Pairing on the processor, and the credential file across a processor reboot under GCP | Global Scripter and GCP |
| H-14, H-16 | Credential strings surviving a Core reboot, and pairing time on a Core | Q-SYS |
| H-17 | Controlling a phone's AirPlay cast | Every platform |
| H-18 | AirPlay speakers: the list, grouping, volume and the speaker scan | Every platform |
| H-20, H-21 | Album art on Extron Dynamic Images and on a Q-SYS UCI | Global Scripter, GCP and Q-SYS |

Each install guide has a "Limits and unverified parts" section with the full table for its platform. That table is generated from the same feature registry the drivers are built from.

## What real-hardware testing found

The 2026-11-15 to 2026-11-17 session ran the Python and Lua cores from a PC against an Apple TV 4K on tvOS 27.2.1. It changed these things. All of them are fixed in the Python, C# and Lua cores, so every driver has them.

| Finding | What the drivers do now |
|---|---|
| tvOS 27 sends the playing state only to a controller that asks for artwork updates | Every core asks for artwork updates when it opens the now-playing connection |
| The power state was unknown until the Apple TV changed state | Every core asks for the power state as part of the connect |
| A controller with a wrong clock showed the wrong play position | The play position is counted on the Apple TV's own clock |
| The Apple TV closes a quiet control connection about 30 seconds after it shows a PIN | Type each PIN within about 25 seconds. Q-SYS pairing on a Core splits the pairing math into short bursts so it fits that window. On a Core it is still unverified (H-16) |
| A power-on right after a power-off can be ignored | Wait a few seconds between them |

## When something fails

Every driver reports the same error codes, 0 to 17, with the same standard text. [docs/troubleshooting.md](docs/troubleshooting.md) has one row per code with its meaning and the fix, where each platform shows the error, and the common problems that have no code. The most common ones:

| You see | Cause | Fix |
|---|---|---|
| `Set Allow Access to Everyone on the Same Network` (2) | Allow Access on the Apple TV is too strict | Set **Settings > AirPlay and HomeKit > Allow Access** to **Everyone on the Same Network**, then turn Monitor off and on |
| `Re-pair needed` (4) | Three refused credential checks in a row. The pairing was removed, or the credential belongs to another Apple TV | Pair again with `pair --host <ip> --force` and load the new strings |
| `Timed out` (7) or `Apple TV unreachable` (5) during pairing | The PIN was typed too late | Start again and type the PIN within about 25 seconds |
| `Port unknown: set the port or enable discovery` (6) | The controller is on another subnet, so discovery got no answer | Run `discover` on the PC and type its `companion=` port into the driver's Companion port setting |
| `No credential: pair or import one` (14) | No Companion credential is loaded, or the address is empty | Set the address, then pair or load the `ATVC1.` string |
| The SIMPL+ module is missing from User Modules | It has not been compiled for series 4 in the `Usrsplus` folder | See [the module is missing](docs/troubleshooting.md#the-module-is-missing-from-user-modules) |
| The Q-SYS plugin is missing from Designer | The file is in the wrong folder, or Designer was open | See [the plugin is missing](docs/troubleshooting.md#the-plugin-is-missing-from-q-sys-designer) |
| Now playing stays empty | No AirPlay credential, Allow Access too strict, or AirPlay permissions reset by a tvOS upgrade | See [no now-playing information](docs/troubleshooting.md#no-now-playing-information) |

## All the documentation

| Page | What it covers |
|---|---|
| [docs/install-crestron-simpl.md](docs/install-crestron-simpl.md) | SIMPL Windows and SIMPL# Pro: files, compiling, parameters, credentials, worked examples |
| [docs/install-extron-gs.md](docs/install-extron-gs.md) | Global Scripter: the module, `main.py`, constructor settings, album art, five worked examples |
| [docs/install-extron-gcp.md](docs/install-extron-gcp.md) | GCP: what has run, loading the package, Replace Driver, the rows GCP shows |
| [docs/install-qsys.md](docs/install-qsys.md) | Q-SYS: properties, the six pages, pairing on the Core, the Designer F6 dry run |
| [docs/pairing.md](docs/pairing.md) | The PC pairing tool: every command and option, the bundle file, the compact strings, the speakers string |
| [docs/reference/crestron-simpl.md](docs/reference/crestron-simpl.md) | Every SIMPL+ signal and the SIMPL# Pro API |
| [docs/reference/extron-gs.md](docs/reference/extron-gs.md) | Every Global Scripter command, status and qualifier |
| [docs/reference/extron-gcp.md](docs/reference/extron-gcp.md) | Every GCP command and status |
| [docs/reference/qsys.md](docs/reference/qsys.md) | Every Q-SYS control and property |
| [docs/troubleshooting.md](docs/troubleshooting.md) | Every error code and the problems with no code |
| [docs/ship-status.md](docs/ship-status.md) | Which drivers ship and what each one has run on |

## What is in this repository

This repository holds the documentation: the install guides, the references, the pairing guide and troubleshooting, all in `docs/`. The driver files and the pairing tool are the zips on the [release page](https://github.com/rob-paprocki/apple-tv-open-control/releases/tag/v1.0.0).

## License

MIT. See [LICENSE](LICENSE). Third-party parts keep their own licenses, listed in [NOTICE](NOTICE).
