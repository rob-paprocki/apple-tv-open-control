# Ship status

Last updated 2026-11-29, for 1.0.0 and the GCP driver 1.1.

This page records which drivers are ready to ship and what each one has actually run on. None of the runs below followed a formal measurement procedure; they were working sessions.

Every run used the same Apple TV: an AppleTV14,1 on tvOS 27.2.1.

| Platform | Ready to ship | What it has run on |
|---|---|---|
| Crestron SIMPL, 4-Series (`.clz` and `.usp`) | Yes | An RMC4 on firmware 2.8006, driven from a browser XPanel, Crestron Virtual Panel and a TSW-1070 panel |
| Q-SYS plugin (`.qplug`) | Yes, unverified on a Core | Q-SYS Designer 10.5.1 in emulation, talking to the real Apple TV from a PC |
| Extron ControlScript module (`.py`) | Yes, on Pro xi processors on firmware 1.8.10 or later | An IPCP Pro PCS1 xi on firmware 1.14 (Python 3.11.8), with a TLP Pro 1025T panel, deployed with the ControlScript Deployment Utility |
| Extron GCP driver (`.pkp`) | Yes, as 1.1, on Pro xi processors on firmware 1.8.10 or later | An IPCP Pro PCS1 xi on firmware 1.14 with a TLP Pro 1025T panel, through GCP 3.34.1: remote, power, transport, volume, now playing and AirPlay speakers |
| Crestron Home (`.pkg`) | No, and not in 1.0 | Nothing yet. It needs a CP4-R running Crestron Home (H-11) |
| AV Framework (`.zip`) | No, and not in 1.0 | An RMC4 with AV Framework 7.04: the driver imported but didn't load (H-12, below) |

## Crestron SIMPL

On the RMC4 the module paired from a PC credential file in `\user` (path A in the [install guide](install-crestron-simpl.md)). Power, navigation and now-playing feedback worked from the XPanel. Album art reached the panel both ways: from the module's own server on `Artwork_Port` and through the processor's HTTPS web server on `Artwork_Cws_Path$`.

On 2026-11-28 the current module and library ran on the same RMC4 from Crestron Virtual Panel: the remote, power feedback, now playing with cover art, and play and pause. `Pair_Start` made the Apple TV show its PIN, and `Pair_Cancel` brought the module back to Ready on its stored pairing. The Apple TV had moved to a new address since 11-21, so the program needed a new `Host` and a reload. Give the Apple TV a DHCP reservation. The module has also run on the RMC4 with a physical TSW-1070 panel.

Not run yet: the power cycle and the cable pull (H-10), a complete pairing on the processor (path B), AirPlay speakers (H-18) and a TSW panel showing the art (H-23).

## Q-SYS

In Designer the plugin paired with the Apple TV in about 6 seconds, then ran Pair-Verify, the remote keys and now playing, with progress and volume.

On 2026-11-28, build 0.2.0-rc.1 reconnected in Designer emulation after the Apple TV moved to a new address, on its stored credentials and without pairing again. Now playing with album art, play and pause, and `PairStart` up to the PIN on the TV all worked, and `PairCancel` brought the plugin back to OK.

A Core may behave differently, and none has run the plugin. The open items are Text control persistence and the socket limits (H-14), pairing time on a Core, which has to beat the Apple TV's 30-second idle limit (H-16), and album art on a Core's touch panel (H-21).

## Extron ControlScript module

The module ran on the PCS1 xi for about 15 minutes. It connected in about 2 seconds, and the main loop never stalled for more than 0.24 seconds. The remote keys, power, transport, volume (set and step) and now playing all worked, through track changes and album picks in Qobuz. In that run the crypto was pure Python, about 2 seconds per 64 KB, and now playing could fall a track behind. The module now uses the processor's OpenSSL, 1.9 to 4.3 ms per 64 KB on the PCS1 xi, and falls back to Python when it isn't there.

The credentials were pre-seeded as an `RFile` from the PC pairing tool. Not run yet: pairing on the processor, album art (it needs a TLP Pro 35 panel, H-20), AirPlay speakers, apps and the on-screen keyboard. The speaker scan has run on the same processor inside the GCP driver, which runs this module's code. The module is built for both the Python 3.5 and the Python 3.11 firmware, but only 3.11 has run.

## Extron GCP driver

Version 1.0 of the package ran on the PCS1 xi with a TLP Pro 1025T, loaded and uploaded through GCP 3.34.1. It reached Ready in about 1.3 seconds. The remote keys, power, transport, volume, now-playing text and time on panel labels, the connection and error statuses, credential import from a panel button, and the speaker scan all worked. Replace Driver from 0.111 to 0.112 kept every button and feedback mapping. Version 1.1 is the same driver with two additions: its communication sheet says which processors and firmware are supported, and on firmware before 1.8.10 it writes a warning to the processor log. The file is `apple_tv_4k_v1_1.pkp`.

Not run yet: pairing on the processor, the credential file across a processor reboot, AirPlay speaker grouping and per-speaker volume (H-18), and two Apple TVs on one processor (H-15). GCP shows no album art. The package is in `apple-tv-open-control-1.0.0-extron-gcp.zip` on the 1.0.0 release.

## AV Framework

On 2026-11-28 an RMC4 ran AV Framework 7.04. The driver zip imported, the device appeared, and its settings and PIN pages showed, with every on/off setting drawn as two separate toggles. At activation AV Framework logged `Unable to load Driver` for the driver DLL, then stopped at every start until a factory reset. A build with the engine merged into the driver DLL, whose Crestron references match the versions AV Framework ships, failed the same way. The cause is unconfirmed; AV Framework may load only drivers Crestron has signed. The other route, a SIMPL program beside AV Framework, hasn't been tried either.

## Limits found on hardware

- Two controllers using the same pairing knock each other off the Apple TV. The slower one never reaches Ready and loops through Backoff, with no error code. Pair each controller on its own.
- The Apple TV reports the volume only when it changes, so after a connect the driver shows 0 until the first change.
- Once on the PCS1, after an album pick in Qobuz, the title stayed blank until the next track. It has not happened again.
