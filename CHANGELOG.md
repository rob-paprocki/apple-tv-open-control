# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.0] - 2026-11-29

**Upgrading:** this is the first release with drivers, so there is nothing to upgrade from. Download the zip for your platform and the pairing tool from this release. Pair each Apple TV once with the pairing tool, then give the credentials it prints to the driver. The install guide for each platform is in `docs/`. Crestron Home and AV Framework have no package in this release: Crestron Home hasn't run on a processor yet, and AV Framework doesn't load the driver (see the ship status page).

### Added

- A help document for each driver, in the form that platform's own drivers ship with: an Extron communication sheet for the Global Scripter module, a Crestron Module Help for the SIMPL+ module, and a Q-SYS plugin help file. Each is generated from the driver's source, so its tables match the code, and each platform's download carries its own. The GCP driver's communication sheet is inside the package, where GCP shows it.
- The Q-SYS install guide shows the plugin running in Designer emulation against the Apple TV: pairing up to the PIN on the TV, plus the Now Playing page with album art and the Remote page, in light and dark versions.
- The SIMPL install guide shows the demo panel running against an RMC4: pairing up to the PIN on the TV, the Now Playing page with cover art and the Remote page, in light and dark versions.
- The README shows the driver running: a recording of presses on a TLP Pro 1025T panel with the Apple TV's output beside it, and the panel's Remote and Now Playing pages, in light and dark versions.
- Three cores that speak the Apple TV protocols, one per platform language: Python for Extron, C# for Crestron and Lua for Q-SYS. All three pass the same test vectors. Each sends remote, power and app commands over Companion and reads now-playing through MRP inside the AirPlay tunnel.
- PC pairing tool, in a download of its own: unzip it and run `tools/pairing/atvoc_pair.py` from the unzipped folder. It finds the Apple TVs on the network, pairs Companion and AirPlay from the PIN shown on the TV, checks both credentials, and lists the apps and AirPlay speakers. `export --compact` prints the credentials as short strings you can paste into a driver.
- Q-SYS plugin (`.qplug`) with labeled pages: Remote (laid out like a Siri remote), Now Playing with artwork, Setup, Apps, Speakers and Advanced. The `IPAddress`, `CompanionPort` and `AirPlayPort` controls on the Setup page change the Apple TV's address and ports while the design runs, with no redeploy.
- Crestron 4-Series SIMPL# library (`.clz`) and SIMPL+ module (`.usp`) for SIMPL Windows.
- The SIMPL+ module serves album art to touch panels itself. With authentication on, a 4-Series processor answers a panel's request for a file with its login page, so a panel couldn't show the saved `Artwork_File$`. The new `Artwork_Port` parameter (8099 by default, 0 turns it off) starts a small read-only HTTP server for the current picture, and the new `Artwork_Local_URL$` output gives its address with a random key that changes at each program start. A panel shows `Artwork_URL$` when the app gives one and `Artwork_Local_URL$` otherwise. The new parameter moves every signal on the symbol down one row.
- A browser web XPanel served over HTTPS can show album art now. Set the new `Artwork_Cws` parameter to 1 (default 0) and the module also serves the picture through the processor's own HTTPS web server, behind its login; the new `Artwork_Cws_Path$` output holds the path, such as `/cws/atvoc/LivingRoom/artwork?v=3`. Before, the browser blocked the `http://` picture on `Artwork_Local_URL$` as mixed content. The route was checked on an RMC4 on firmware 2.8006; the XPanel showing the picture is not checked yet (H-24). TSW panels and Crestron Virtual Panel keep using `Artwork_Local_URL$`. The new parameter moves every signal on the symbol down one more row.
- Extron Global Scripter module for IPCP Pro xi processors: one `.py` file that goes in `modules/device`.
- Extron Global Configurator Pro driver package, `apple_tv_4k_v1_1.pkp`, in its own download. It's built on top of one of Extron's own driver packages.
- Documentation: an install guide for each platform, a feature reference for each driver, a pairing guide and a troubleshooting guide.
- In GCP, the driver's commands sit in five groups (General, Pairing, Remote, Now Playing and Speakers) instead of all under General.
- GCP Now Playing Info has Time, Elapsed, Length and Remaining: ready-made text such as `1:02 / 4:30` for a label. Before, a panel could only show Now Playing Time's raw seconds.
- A ship status page (`docs/ship-status.md`). It says which drivers are ready to ship (Crestron SIMPL, Q-SYS, the Extron Global Scripter module and the GCP driver) and what each has run on. It also covers the limits found on hardware, among them that two controllers can't share one pairing.

### Changed

- The README is now a start page: find what you program in its table and follow the link to your guide.
- Every driver file and the pairing tool report the release version, 1.0.0 here, read at build time from one file. That shows in the Q-SYS Build Version label, the Global Scripter module header, `atvoc-pair --version`, the SIMPL# `Diagnostics` line and the Crestron Home driver version. File names don't change: the GS module is still `atvoc_mp_AppleTV_v1_0_0_0.py`.
- Example addresses in the guides are now documentation values: 192.168.100.x for IP addresses and 00:00:5E:00:53:xx for MAC addresses.
- In the Q-SYS plugin, `PairStatus` now reads "Pairing..." while it works. It used to say "Pairing, this takes minutes", but in Designer pairing takes seconds.
- The Q-SYS install guide now says why the panel looks dark grey in Designer's dark mode.
- The Crestron guides now name the RMC4, a 4-Series processor, as the Crestron test processor, and the SIMPL module has run on it. A VC-4 room is still listed, as supported in principle but untested.
- The last-error text (`LastError` on Q-SYS, Global Scripter and GCP, `Last_Error$` on SIMPL+, `StatusLastError` on SIMPL# Pro, Info line 3 on Crestron Home) now goes blank when the connection reaches Ready, so a driver that has recovered stops showing an old error such as "credential missing". An error raised while connected still sets it.
- The GCP driver package is version 1.1 (`apple_tv_4k_v1_1.pkp`), numbered apart from this project's version. Its communication sheet follows the layout and wording of Extron's own sheets, modeled on the one for Extron's Roku driver: driver notes and timings first, then Control Commands & States and Status Available in GCP's groups, then network setup, and an appendix that says what each command does. A command's rows never split across a page break.
- The GCP install guide and reference describe the 1.1 package: the 34 rows GCP shows in its five groups, Replace Driver keeping the mappings, the Port field, and what has run on the PCS1 xi. The pairing tool's speaker hint now names GCP's `Speakers` command.
- The Extron drivers are supported on Pro xi processors (the IPCP Pro xi family, including the Q xi models) on firmware 1.8.10 or later, and every Extron guide now says so up front. On older xi firmware the Global Scripter module still runs, but it logs that the firmware isn't supported and that now playing may be slow.
- On Extron (GCP and Global Scripter), speaker scanning is on by default, so one Speaker Scan Refresh fills the speaker list. Turning Speaker Scan on or off no longer reconnects the driver. A scan still goes out only on a Refresh, and it doesn't wake a sleeping Apple TV (checked on tvOS 27.2.1).

### Fixed

These came up in testing on a real Apple TV and real controllers before this release.

- Now-playing stayed empty on tvOS 27, which only tells a client what is playing if it asks for artwork updates. The cores now ask.
- Power state read as unknown after connecting, and stayed that way until the Apple TV changed state.
- Playback position now follows the Apple TV's own clock. A driver that connected mid-playback could show a position minutes behind.
- Q-SYS pairing failed with "unreachable". The Apple TV drops a connection that sits idle for about 30 seconds, and the plugin was too slow to answer in time. Pairing now takes seconds; type the PIN as soon as it appears.
- The SIMPL+ module would not compile, because SPlusCC needs CRLF line endings. In SIMPL Windows, the parameter boxes also hid the names of the first inputs and outputs.
- On Windows, the pairing tool turned characters such as a curly apostrophe or a non-breaking space into `�`, so a speaker list pasted into a driver no longer matched. It now prints UTF-8 whatever the console's code page.
- `Active_App_Index` (SIMPL+) and `AppActiveIndex` (SIMPL#) always read 0.
- Crestron Home Now Playing `Shuffle` always read Off.
- A power on sent within about 5 s of a power off did nothing, because the Apple TV ignores it. Every driver now holds it until 6 s after its own power off, and sends it once more if the Apple TV hasn't woken 6 s later.
- Pressing Pair in the Q-SYS plugin while it was connected with Now Playing on failed at once with "protocol error", and the TV never showed a PIN. Pair now works whether the plugin is connected or not.
- On SIMPL+, the App Store showed up in the SIMPL Debugger as `App\xA0Store`. tvOS puts a no-break space in some names, and SIMPL+ passed it through as a raw 0xA0 byte. All SIMPL+ text outputs now turn Unicode spaces into plain ones. Accented letters such as `é` still go out as single bytes, so the Debugger shows `Café` as `Caf\xE9`. That's how it displays them.
- On SIMPL+, `Rob’s Apple TV` came out as `Rob?s Apple TV`, because the curly apostrophe is above U+00FF. Curly quotes, dashes, the minus sign, `…` and `•` now go out as `'`, `"`, `-`, `...` and `*`, and soft hyphens and zero-width characters are dropped. Other characters above U+00FF still show as `?`.
- In Q-SYS Designer 10.5.1, Pair failed within a second with "protocol error" and the TV never showed a PIN. One timer tick ran more pairing math than Designer allows, and the limit error ended the pairing. Each tick now stays under Designer's limit. A tick that hits the limit shrinks, and the step it cut off runs again. Pairing stops only if the limit is hit three times in a row at the smallest tick, and then the status says the instruction limit was hit.
- Q-SYS pairing could still time out after the PIN: the Apple TV closed Pair-Setup before the plugin finished the math for its next message. The plugin worked in short bursts on a timer that fires at most every 15.6 ms, so the processor sat idle most of the time. Now the bursts run back to back while there's pairing work, each well under Designer's limit, with a short pause every tenth of a second so controls and network events still get through. In a simulation of Designer's limit and speed, the plugin answers about 5 seconds after you type the PIN, and the whole Companion pairing takes about 9. Pairing in Designer 10.5.1 with this build worked on 2026-11-19.
- Album art from Qobuz never showed. Qobuz sends a 600 x 600 picture of about 104 KB, whatever size the driver asks for, and the drivers dropped anything over 100 KB, so Crestron showed `Artwork_State` 4 (too large) and no picture. The limit is now 512 KB in all three cores. On Q-SYS a 512 KB picture stays well under Designer's per-callback limit, and the plugin now skips a reply over the limit in small steps across several callbacks.
- The Q-SYS Now Playing progress bar was always full, and its tooltip read "Transport Progress : 20.0dB". `Progress` was a Q-SYS meter, and Q-SYS meters count in decibels whatever range they're given. It's now a read-only fader from 0 to 100 %. A design wired to the `Progress` pin gets 0 to 100 on it now, instead of 0 to 65535.
- In GCP, no enum command could go on a button press. `Power`, `Navigation`, `Transport` and the others, and each of their values, were listed as conditions only, so dragging `Power` `On` onto a press made an `If` test. Commands are now actions and statuses are conditions. Six names were listed twice, once as a command and once as a status: `Power`, `Volume`, `Shuffle`, `Repeat`, `Captions` and `Keyboard Text`. Each is now one entry that does both. Driver Manager also showed two models, `Apple TV` and `Apple TV 2`, at the donor's version 4.0. Now there's one, `Apple TV 4K` from `Apple`. Found and checked in GCP 3.34.1.
- On tvOS 27.2.1 with Qobuz playing, the Q-SYS `Volume` fader changed the Apple TV volume while `CanVolume` was off, and SIMPL+ read `Can_Volume` low too. The guides now call `CanVolume` (`Can_Volume` on SIMPL+, `Available/Volume` on Extron) a hint, and no driver waits for it before sending a volume change.
- An AirPlay speaker that announces no `psi`, such as an AirPort Express, couldn't join the group. The cores named it by its `pi`, which tvOS ignores. All three cores and the pairing tool now use its MAC address (`deviceid`), as tvOS does. A speaker list printed before gives such a speaker by its `pi`; run the pairing tool's speakers command again.
- After a wake, tvOS can name one app as playing while another is the one actually playing. Now Playing showed the named app, and Play and Pause went to it. The Python core (Extron) now shows and controls the app that's playing. The C# and Lua cores don't do this yet.
- On an IPCP Pro xi, now-playing could fall a track or two behind, because the driver decrypted the AirPlay data in pure Python, about 2 seconds per 64 KB. The Extron drivers now use the processor's OpenSSL (1.9 to 4.3 ms per 64 KB on a PCS1 xi) and fall back to Python when it isn't there.
- In GCP, Replace Driver paired many rows wrongly at every driver update, so buttons and feedback had to be remapped by hand. Every command with feedback was built as a copy of Extron's Connection Status command and kept its hidden Extron name, `Connection Status`, which Extron's own drivers give to Connection Status alone. Replace Driver paired those rows with Connection Status, or with the first row of the same type. Now only Connection Status has the name. The copies had also kept the IDs of the command they came from (35 commands shared 2 IDs, 192 values shared 4), and each now has its own, the same in every build. Moving to this version may need one more remap. After that, Replace Driver keeps every link: from 0.111 to 0.112 in GCP 3.34.1 it paired every row with itself.
- In the Python core (Extron), importing the same credential again dropped a working connection and reconnected. Now it leaves the connection alone, so a startup macro can send the credentials every time. After an authentication failure, the same credential still starts a new attempt.
- Qobuz can send a now-playing update with no title. The Python core (Extron) now asks the Apple TV for that track's details, once per track. After a switch from another app, Qobuz can still leave the title blank until the Apple TV goes to its screensaver; pyatv, an open-source Apple TV library, shows the same.

These turned up when the three cores were run against each other, in code review and in the release checks:

- The Python and C# cores refused a pairing bundle file that starts with a UTF-8 byte order mark, which some Windows editors add when they save.
- When no mDNS answer came, the Python core (Extron drivers) kept retrying the port it had cached, even when a different port was configured. A configured port now wins, as it already did in C# and Lua.
- Closing a connection could lose the goodbye the Apple TV expects. The Apple TV then kept its keyboard session open, and the next connection stalled. The Crestron drivers now send the goodbye when they stop or reconnect after a settings change, and the Python and C# network code sends the last frames before it closes the socket instead of resetting it.
- The Q-SYS plugin now sends that goodbye too, when it stops and when it reconnects after an address or credential change. Before, it sent none.
- If a Q-SYS Core stops a timer tick for running too many instructions, the plugin halves the work it does per tick and carries on.
- An Apple TV whose Allow Access setting turns the driver away no longer counts as a bad credential. Three of those refusals in a row used to stop the Extron and Q-SYS drivers as if the credentials were wrong, and Q-SYS reported them as an authentication failure.
- The pairing tool picked a device by itself whenever only one answered, even one that sent no Apple TV model or a Bonjour sleep proxy answering for several devices. It now asks you to pick in a terminal, and with piped input it lists the addresses so you can rerun with `--host`.
- `speakers` replaced the speakers list in a bundle file, so a speaker that was asleep during the scan dropped out. It now adds new speakers and keeps the rest. `pair --force` also keeps the old file's speakers when the file is for the same Apple TV.
- The Crestron drivers could not report that pairing is turned off on the Apple TV, because the Apple TV sends that flag as `rpFl` and the C# core only looked for `rpfl`. Names in the Apple TV's service records now match whatever their case.
- The Crestron Home driver DLLs held the path of the folder they were built in, build PC user name included. Release builds now leave out debug information and build paths.
- The Crestron Home Now Playing volume slider was greyed out while `CanVolume` was off, though the Apple TV can take a volume change then. It now works while the control connection is up.
- After the now-playing connection dropped and came back, the Q-SYS plugin showed `CanVolume` off and lost the volume level until the Apple TV next changed its media controls. It now keeps them, as the Crestron and Extron drivers already did.

## [0.1.0] - 2026-11-14

**Upgrading:** nothing to do.

### Added

- First release: the repository, its license and README, and the release tooling. There are no drivers yet.

[Unreleased]: https://github.com/rob-paprocki/apple-tv-open-control/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/rob-paprocki/apple-tv-open-control/releases/tag/v1.0.0
