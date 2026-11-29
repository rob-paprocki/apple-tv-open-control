# Pair an Apple TV with the PC pairing tool

This guide is for an AV integrator who needs to pair an Apple TV with any of this project's drivers. The PC pairing tool, `tools/pairing/atvoc_pair.py`, finds the Apple TV, pairs it with the PINs the TV shows, checks the new credentials, and prints them in the form each control platform takes. It also lists the installed apps and the AirPlay speakers on the network.

The tool runs the same Python core as the Extron drivers. It has paired a real Apple TV (AppleTV14,1 on tvOS 27.2.1). Every step in this guide that has not been run on real hardware says so and names its H-test.

The tool's short reference, `tools/pairing/README.md`, is in the same zip. Each platform's install guide covers how to load the credentials on that platform:

| Platform | Install guide | Signal reference |
|---|---|---|
| Crestron SIMPL Windows (SIMPL+) and SIMPL# Pro | [install-crestron-simpl.md](install-crestron-simpl.md) | [reference/crestron-simpl.md](reference/crestron-simpl.md) |
| Extron Global Scripter | [install-extron-gs.md](install-extron-gs.md) | [reference/extron-gs.md](reference/extron-gs.md) |
| Extron Global Configurator Professional (GCP) | [install-extron-gcp.md](install-extron-gcp.md) | [reference/extron-gcp.md](reference/extron-gcp.md) |
| Q-SYS | [install-qsys.md](install-qsys.md) | [reference/qsys.md](reference/qsys.md) |

## Before you start

### What you need

| Item | Version or detail | Why |
|---|---|---|
| A Windows, macOS or Linux PC | On the same network and subnet as the Apple TV | Discovery and the speaker list only reach devices on the PC's own subnet |
| Python | 3.11 or later. The tool uses only the standard library, so you install nothing else | An older Python stops at once with `atvoc-pair needs Python 3.11 or later (this is 3.x)` |
| The pairing-tool zip | `apple-tv-open-control-1.0.0-pairing-tool.zip` from the [1.0.0 release](https://github.com/rob-paprocki/apple-tv-open-control/releases/tag/v1.0.0), unzipped with its folders as they are | The tool loads the Python core from `core/python/`, two folders above its own |
| The Apple TV | tvOS 15 or later | The tool will not pair a device that reports a major tvOS version below 15 |
| Someone who can see the TV screen | | The Apple TV shows a four-digit PIN for each of the two pairings |
| A fixed IP address for the Apple TV | A DHCP reservation, or a static address on the Apple TV | The bundle file and every driver find the Apple TV by its address |

### Set up the Apple TV

1. On the Apple TV, open **Settings > AirPlay and HomeKit > Allow Access** and choose **Everyone on the Same Network**. The AirPlay pairing and the now-playing connection need this setting.
2. Give the Apple TV a fixed IP address. Write it down. This guide uses `192.168.100.50` in its examples.
3. Wake the Apple TV and leave it on the Home screen before you pair. What a connection does to a sleeping Apple TV has not been measured (H-1).

<!-- SCREENSHOT: Apple TV Settings > AirPlay and HomeKit, with Allow Access set to Everyone on the Same Network -->

### Network ports and firewall

The tool only opens outbound connections. It never binds UDP port 5353, so it does not disturb the PC's own Bonjour or mDNS service.

| From | To | Protocol and port | When | What it is |
|---|---|---|---|---|
| The PC, a random high UDP port | 224.0.0.251, UDP 5353 | One DNS-SD query for `_companion-link._tcp` and `_airplay._tcp`, sent twice 1 s apart | `discover`, `pair` without `--host`, and `pair --host` when the direct query gets no answer | Finds Apple TVs. Answers come back by unicast to the PC's random port within 3 s |
| The PC, a random high UDP port | The Apple TV, UDP 5353 | A direct DNS-SD query, sent twice 1 s apart | `pair --host` | Reads the Apple TV's ports and flags. The tool waits 2 s in all. With no answer, it runs the full discovery in the row above and looks for the address there |
| The PC, a random high UDP port | 224.0.0.251, UDP 5353 | One DNS-SD query for `_airplay._tcp` | `speakers` | Finds AirPlay speakers. The tool listens for 3 s |
| The PC | The Apple TV, the Companion TCP port | TCP | `pair`, `verify`, `apps` | Pairing and control. The Apple TV picks this port, and `discover` shows it as `companion=<port>` |
| The PC | The Apple TV, TCP 7000 (or the port discovery reports) | TCP | `pair`, `verify`, `apps` | AirPlay pairing and the now-playing check |
| The PC | The Apple TV, the AirPlay event and data ports the Apple TV gives | TCP | `verify`, `apps`, when the bundle holds an AirPlay credential | The now-playing connection that `verify` proves |

Firewall needs:

- The PC must accept the unicast UDP answers that come back to its random source port. If a firewall on the PC drops them, `discover` finds nothing. On Windows, if a Windows Security Alert asks about Python, allow it on private networks.
- The Apple TV and the PC must be on the same subnet for discovery and the speaker list. Across subnets, pass `--host` and `--companion-port`.
- Nothing needs to reach the PC from outside its subnet, and the tool uses no internet service.

## Get the tool ready

1. Install Python 3.11 or later from python.org. On Windows, tick **Add python.exe to PATH** in the installer.
2. Download `apple-tv-open-control-1.0.0-pairing-tool.zip` from the [1.0.0 release](https://github.com/rob-paprocki/apple-tv-open-control/releases/tag/v1.0.0) and unzip it on the PC.
3. Open a Command Prompt (Windows) or a terminal (macOS, Linux) in the unzipped folder, the one that holds `tools` and `core`.
4. Check the Python version:

   ```
   python --version
   ```

   On Windows, if `python` is older or missing, use the launcher instead: `py -3` in place of `python` in every command in this guide. It runs the newest Python 3 installed. On macOS and Linux the command may be `python3`.
5. Check that the tool runs:

   ```
   python tools/pairing/atvoc_pair.py --version
   ```

   It prints `atvoc-pair` and the version, for example `atvoc-pair 1.0.0`.

Windows accepts both `tools/pairing/atvoc_pair.py` and `tools\pairing\atvoc_pair.py`. The tool writes its bundle file in the folder you run it from, unless you give a path with `--out`.

## The six commands

| Command | What it does | Talks to the Apple TV |
|---|---|---|
| `discover` | Lists the AirPlay and Companion devices on the network and says which ones can pair | Discovery only |
| `pair` | Pairs Companion, then AirPlay, asking for the PIN the TV shows each time. Writes the bundle file, prints the compact strings, then checks both credentials | Yes |
| `verify` | Checks both credentials in a bundle file with a Pair-Verify on each protocol | Yes, and it may wake the Apple TV |
| `apps` | Lists the installed apps and the user accounts the Apple TV reports | Yes, and it may wake the Apple TV |
| `speakers` | Lists the AirPlay speakers on the network and prints the `Name=UID;` string. Given a bundle file, it saves the list into it | Discovery only |
| `export` | Prints the compact credential strings from a bundle file again | No |

Most failures print one line of the form `<error name>: <text>`, for example `timeout: Timed out`. Some print a different form:

| Output | When |
|---|---|
| `credential_invalid: Credential invalid (<reason>)` | A credential could not be read. The reason is in brackets |
| `AirPlay: FAILED: <error name>: <text>` | `verify` proved Companion but not AirPlay |
| `The Companion credential is saved in <file>; ...` | `pair` saved Companion and then AirPlay failed. The error follows on the next line |
| `export: add --compact` | `export` without `--compact` |
| A `usage:` block of several lines | A missing or wrong option. Python's option parser prints it |

To stop the tool at any point, press Ctrl+C. At a PIN prompt this prints a Python traceback, which you can ignore. A bundle file keeps whatever the tool had saved before you stopped it.

## Pair, step by step

This is the full first pairing. It takes about two minutes.

1. Wake the Apple TV and make sure someone can see the TV.
2. Optional, but useful on a new site: find the Apple TV and check that it can pair.

   ```
   python tools/pairing/atvoc_pair.py discover
   ```

   The output has one line per device, then one indented line for each reason it cannot pair. For example:

   ```
   192.168.100.50  AppleTV14,1  companion=49153 airplay=7000 osvers=27.2.1
   ```

   An Apple TV with no indented lines under it can pair. HomePods and other AirPlay devices may show too. Ignore them. A device that reports no model shows as `Apple TV` in the model column. `pair` without `--host` counts it as an Apple TV, so it can cause the "several Apple TV answered" stop. Use `--host` in that case.
3. Pair. Give the Apple TV's address, a name for the bundle, and a file name:

   ```
   python tools/pairing/atvoc_pair.py pair --host 192.168.100.50 --name "Living Room" --out living-room.json
   ```

4. The tool prints the two setup notes:

   ```
   On the Apple TV, Settings > AirPlay and HomeKit > Allow Access must be "Everyone on the Same Network".
   A major tvOS upgrade can reset AirPlay permissions and require AirPlay pairing again.
   ```

5. The TV shows a four-digit PIN, and the tool asks for it:

   ```
   PIN shown on the Apple TV for Companion:
   ```

   Type the four digits and press Enter. **Do it within about 25 seconds of the PIN appearing.** The Apple TV closes a quiet Companion connection after about 30 seconds, and the prompt does not time out on its own, so a slow PIN fails with a timeout or unreachable error. If you type anything other than four digits, the tool prints `the PIN is four digits, as shown on the TV` and asks again.

   <!-- SCREENSHOT: the Apple TV showing the Companion pairing PIN -->

6. The tool saves the Companion credential to the bundle file at once. Then the TV shows a second PIN, for AirPlay:

   ```
   PIN shown on the Apple TV for AirPlay:
   ```

   Type it the same way, promptly. The 25-second limit was measured on Companion. No limit has been measured for the AirPlay PIN.
7. The tool writes the finished bundle and prints:

   ```
   Wrote living-room.json. It holds private keys: keep it like a password.
   Companion: ATVC1.xxxxxxxxxxxxxxxx...
   AirPlay: ATVA1.xxxxxxxxxxxxxxxx...
   SIMPL#: put the bundle file in \user\atvoc\ by SFTP.
   Crestron Home: set the credentials as attributes, or copy the bundle file to /user/Data/ThirdParty/AppleTvOpenControl/.
   Extron: pre-seed the credentials with an RFile, or use the ImportCredential command.
   Q-SYS: paste the strings into the two Text controls, or pair on the Core.
   Speakers: paste the Speakers string into each platform's speaker setting (on GCP, the Speakers command). A driver's own scan adds to it and never replaces it.
   ```

   The strings are shortened here. A real string is usually about 190 characters, and never more than 255.
8. The tool then checks both credentials:

   ```
   Connecting to the Apple TV; this may wake it.
   tvOS: 27.2.1 (24K157)
   Companion: verified
   AirPlay: verified
   ```

   When both lines say `verified`, pairing is done. The tool exits with code 0.

   <!-- SCREENSHOT: a Command Prompt window after a successful pair, with the credential strings blurred -->

9. If you use AirPlay speakers (HomePods and other AirPlay 2 speakers), run the speaker list now, on a PC on the speakers' subnet, and save it into the same bundle:

   ```
   python tools/pairing/atvoc_pair.py speakers living-room.json
   ```

10. Load the credentials on your controller. See [Where the credentials go](#where-the-credentials-go).

The window now shows secrets. Close it when you are done, or clear it with `cls` (Windows) or `clear` (macOS, Linux). See [Security](#security).

## Command reference

The tool's own name in help and errors is `atvoc-pair`. Run it as `python tools/pairing/atvoc_pair.py <command> [options]`.

| Option | Effect |
|---|---|
| `--version` | Prints `atvoc-pair` and the version (for example `atvoc-pair 1.0.0`) and exits |
| `-h`, `--help` | Prints help. Also works after a command, for example `pair --help` |

### discover

```
python tools/pairing/atvoc_pair.py discover [--debug]
```

Sends the discovery query twice, 1 s apart, and listens for 3 s. It prints one line per device that answered:

```
<address>  <model>  companion=<port> airplay=<port> osvers=<tvOS version>
```

A port of `0` means the device did not report it. `osvers=-` means the device did not report a version. Under each device, the tool prints one line for each reason it cannot pair:

| Line | Meaning |
|---|---|
| `tvos_too_old: Update tvOS (15 or later required): found <version>` | The Apple TV reports a major version below 15. Update tvOS first |
| `port_unknown: Companion port is unknown: Port unknown: set the port or enable discovery` | The device did not report its Companion port |
| `port_unknown: AirPlay port is unknown: ...` | The device did not report its AirPlay port |
| `pairing_disabled: Companion pairing is turned off on this Apple TV (rpfl bit 0x04)` | The Apple TV has pairing turned off |
| `pairing_disabled: Companion: PIN pairing not supported by this Apple TV` | The device does not offer PIN pairing. Devices that are not Apple TVs may show this line or a `port_unknown` line |
| `pairing_disabled: AirPlay access is restricted. On the Apple TV, Settings > AirPlay and HomeKit > Allow Access must be "Everyone on the Same Network".` | Allow Access is set too strictly |
| `pairing_disabled: AirPlay pairing is unsupported by this Apple TV (act=2)` | The AirPlay access setting is limited to the current user. Set **Settings > AirPlay and HomeKit > Allow Access** to **Everyone on the Same Network** and run `discover` again |

If nothing answers, it prints `no_device: no Apple TV answered; try pair --host <address>` and exits with code 5. `--debug` is accepted and adds nothing to `discover`.

### pair

```
python tools/pairing/atvoc_pair.py pair [--host H] [--companion-port P] [--airplay-port P]
    [--companion-only | --airplay-only] [--out FILE] [--force] [--name NAME]
    [--client-name NAME] [--apps] [--debug]
```

| Option | Default | Effect |
|---|---|---|
| `--host <address>` | none | The Apple TV to pair, by IP address or host name. The tool sends it a direct discovery query. If that gets no answer, it runs a full discovery and looks for that address. Without `--host` the tool runs discovery and pairs the one Apple TV it finds. With none or several, it stops and asks for `--host`. Use the IP address: the bundle records it, and Crestron Home matches its file by it |
| `--companion-port <port>` | `0` (use discovery) | The Companion TCP port. Needed only when discovery cannot reach the Apple TV, for example across subnets. With `0` and no answer, `pair` stops with `port_unknown` |
| `--airplay-port <port>` | `0` (use discovery) | The AirPlay TCP port. With `0` and no answer, the tool uses 7000 |
| `--companion-only` | off | Pairs Companion only. The bundle has no AirPlay credential, so drivers give control without now playing. Cannot be used with `--airplay-only` |
| `--airplay-only` | off | Pairs AirPlay only and adds it to the existing bundle named by `--out`. The bundle must already hold a Companion credential. The tool takes the address from the bundle when you leave out `--host`, and checks that it is the same Apple TV. No `--force` is needed |
| `--out <file>` | `pairing-bundle.json` | Where the bundle file is written |
| `--force` | off | Replaces an existing bundle file. Without it, `pair` stops with `exists: <file> already exists (use --force to replace it)` before it contacts the Apple TV |
| `--name <name>` | `Apple TV` | A label for this Apple TV, saved in the bundle as `device.name` |
| `--client-name <name>` | `Apple TV Open Control` | The name this controller gives the Apple TV during pairing. Use one per site, or per controller, so you can tell pairings apart later |
| `--apps` | off | After pairing, runs `apps` on the new bundle |
| `--debug` | off | Prints the core's debug log to the error stream. In log lines, runs of 64 or more hex digits and `ATVC1.`/`ATVA1.` strings are replaced with `<redacted>`, and the PIN is never logged. Wire lines (marked `W`) are not redacted: each shows up to the first 64 bytes of a network frame as hex. The `Companion:` and `AirPlay:` lines are still printed |

What `pair` does, in order:

1. Refuses an existing `--out` file without `--force` (except with `--airplay-only`).
2. Finds the Apple TV and reads its flags. If the Apple TV cannot pair, it prints each reason from the `discover` table and exits with code 4.
3. Prints the two setup notes.
4. Pairs Companion (first PIN) and writes the bundle with the Companion credential.
5. Pairs AirPlay (second PIN) and writes the bundle again with both credentials. Each write goes to a temporary file first and then replaces the bundle, so a crash never leaves half a file.
6. Prints `Wrote <file>...`, the compact strings and the five platform hints.
7. Runs `verify` on the new bundle. The bundle stays on disk even if this fails.
8. With `--apps`, runs `apps`.

If the AirPlay step fails after Companion succeeded, the tool does this, in order:

1. It checks the Companion-only bundle, the same way `verify` does. This prints `Connecting to the Apple TV; this may wake it.`, then `tvOS: <version> (<build>)` and `Companion: verified` when the check passes.
2. It prints `The Companion credential is saved in <file>; run pair --airplay-only to add AirPlay.`
3. It prints the AirPlay error on the next line, for example `timeout: Timed out`.
4. It exits with code 3 when the Companion check passed, or code 5 when that check failed too (the check's own error line then comes before the saved line).

On this path the tool prints no `Wrote` line and no compact strings. The bundle holds a working Companion credential, so the remote already works with it. To get the `ATVC1.` string now, run:

```
python tools/pairing/atvoc_pair.py export <file> --compact
```

Fix the cause of the AirPlay error and run `pair --airplay-only --out <file>`.

With `--airplay-only`, nothing is saved until AirPlay pairs, so a failed AirPlay step prints only its error and exits with code 5. The bundle stays as it was.

### verify

```
python tools/pairing/atvoc_pair.py verify <bundle> [--debug]
```

Connects to the Apple TV with the bundle's credentials and proves each one with a Pair-Verify. The Apple TV must be awake. It prints:

```
Connecting to the Apple TV; this may wake it.
tvOS: <version> (<build>)
Companion: verified
AirPlay: verified
```

The `AirPlay:` line appears only when the bundle holds an AirPlay credential. A failed AirPlay check prints `AirPlay: FAILED: <error name>: <text>` and exits with code 5. A sleeping Apple TV gives `asleep: the Apple TV is asleep; wake it and run this again`. The tool waits up to 30 s for the connection to settle, then reports `timeout: Timed out`.

Use `verify` after a tvOS update, after moving the Apple TV, or whenever a driver reports an authentication error.

### apps

```
python tools/pairing/atvoc_pair.py apps <bundle> [--debug]
```

Connects, asks for the app list and the user list, and prints them as tab-separated lines:

```
Apps:
<bundle ID>	<app name>
Users:
<account ID>	<name>
```

For example, `com.netflix.Netflix` is Netflix. The left column is what the drivers take. Use a bundle ID with each platform's app-launch-by-ID control, and an account ID with its user-switch control. The Apple TV must be awake. If no app list arrives within 10 s, the tool prints `no_apps: the Apple TV returned no app list`.

### speakers

```
python tools/pairing/atvoc_pair.py speakers [<bundle>] [--debug]
```

Sends one AirPlay discovery query and listens for 3 s. It prints the speaker string and the platform hint:

```
Speakers: Kitchen=00:00:5E:00:53:29;Patio=00:00:5e:00:53:25;
Speakers: paste the Speakers string into each platform's speaker setting (on GCP, the Speakers command). A driver's own scan adds to it and never replaces it.
```

With a bundle file, it also writes the list into the bundle's `speakers` member, with each speaker's name, UID and address. That replaces any list already in the bundle. It does not contact the Apple TV. Its results with real HomePods and other AirPlay speakers are unverified (H-18). See [The Speakers string](#the-speakers-string) for the format. If no speaker answers, it prints `timeout: no speaker answered; the PC and the speakers must share a subnet` and exits with code 5.

### export

```
python tools/pairing/atvoc_pair.py export <bundle> --compact [--debug]
```

Prints the compact strings again from a bundle file, with the `Speakers:` line if the bundle has a speaker list, and the five platform hints. It does not contact the Apple TV. `--compact` is required: without it the tool prints `export: add --compact` and exits with code 1.

### Exit codes

| Code | Meaning |
|---|---|
| 0 | Done |
| 1 | Usage error: a bad option, a missing `--compact`, a bundle file that `verify`, `apps`, `speakers` or `pair --airplay-only` cannot open, a bundle with no Companion credential, a wrong device for `--airplay-only`, or Python older than 3.11 |
| 2 | The `--out` file exists and `--force` was not given |
| 3 | Companion paired, saved and checked, then AirPlay failed |
| 4 | The Apple TV cannot pair. The reasons are printed |
| 5 | Failed: timeout, unreachable, PIN rejected, a failed check, nothing found, or a bundle file that is not JSON or not `atvoc-bundle/1` (for every command). Also a bundle file that `export` cannot open, and a partial pairing whose Companion check failed |

## The bundle file

`pair` writes a JSON file in the format `atvoc-bundle/1`. It is about 1 KB. The tool reads it with or without a UTF-8 byte order mark, so a file saved from Notepad still works.

```json
{
  "format": "atvoc-bundle/1",
  "device": {
    "name": "Living Room",
    "model": "AppleTV14,1",
    "identifier": "00:00:5E:00:53:29",
    "host": "192.168.100.50",
    "companion_port": 49153,
    "airplay_port": 7000
  },
  "companion": "<hex, about 275 characters>",
  "airplay": "<hex, about 275 characters>",
  "speakers": [
    {"name": "Kitchen", "uid": "00:00:5E:00:53:29", "host": "192.168.100.60"}
  ],
  "created": "2026-11-17T16:02:11Z",
  "tool_version": "1.0.0"
}
```

| Member | What it holds |
|---|---|
| `format` | Always `atvoc-bundle/1`. Any other value is refused with `bad_bundle: format is not atvoc-bundle/1` |
| `device.name` | The `--name` value |
| `device.model` | The model the Apple TV reports, such as `AppleTV14,1` |
| `device.identifier` | The Apple TV's AirPlay device ID (the `deviceid` value it announces) when discovery heard the AirPlay announcement. Otherwise, for example with `--host` and no discovery answer, the pairing identifier from the credential. `--airplay-only` compares it with the announced `deviceid` to check that it is the same Apple TV. When either value is missing, it compares the addresses instead |
| `device.host` | The address paired. Crestron Home picks its file by this value |
| `device.companion_port`, `device.airplay_port` | The ports found at pairing time. The drivers run discovery again before each connect, so these are a fallback |
| `companion` | The Companion credential in pyatv's form (`ltpk:ltsk:atv_id:client_id`, each in hex). The tool always fills it. A hand-edited bundle with `null` here is refused by `verify`, `apps` and `pair --airplay-only` with exit code 1 |
| `airplay` | The AirPlay credential in the same form. `null` after `--companion-only` |
| `speakers` | Optional. Written by `speakers <bundle>`. A full `pair` writes a new bundle without it |
| `created`, `tool_version` | When and with which tool version the bundle was made |

Some drivers add a `state` member when they keep this file on the processor. It holds the last power state and the ports last found, and it is not secret. `pair --airplay-only` and `speakers <bundle>` keep every member already in the file, `state` included. A full `pair --force` writes a new bundle, so the old `state` and `speakers` members are gone afterwards. The check that `pair` runs right after pairing ignores `state`.

The two credentials are the same pyatv format that `atvremote` writes. If you already paired with pyatv's `atvremote --protocol companion pair` and `atvremote --protocol airplay pair`, the drivers that take the pyatv form accept those strings too.

## The compact strings

The compact form packs one credential into one string. The limit is 255 characters, and a typical string is about 190. That is short enough for SIMPL+ string inputs, GCP text commands and Crestron Home attributes:

| Prefix | Credential | Carries |
|---|---|---|
| `ATVC1.` | Companion | Remote keys, power, app launch, keyboard, volume. Without it a driver does not connect |
| `ATVA1.` | AirPlay | Now playing (titles, play state, position, artwork), seek, shuffle, repeat and the speaker controls |

The prefix tells each driver which protocol a string is for. When you paste a string, copy only the part that starts with `ATVC1.` or `ATVA1.`. Leave out the `Companion: ` or `AirPlay: ` label in front of it.

To print the strings again later:

```
python tools/pairing/atvoc_pair.py export living-room.json --compact
```

If a compact string would be longer than 255 characters, `export` stops with `too_long: a credential is too long for the compact form; use the bundle file instead`.

## Where the credentials go

Use one of the routes in this table. Each platform's install guide has the full steps.

| Platform | Paste the compact strings into | Or copy the bundle file to | Accepts the pyatv form | Status |
|---|---|---|---|---|
| SIMPL+ module | `Import_Credential$`, one string at a time, while the program runs | `\user\atvoc\<Instance_Name>.json` by SFTP, then restart the program | In the file only | Unverified on a processor (H-10) |
| SIMPL# Pro | `AppleTvDevice.ImportCredential(string)`, one string at a time (feature `cred.import`) | `\user\atvoc\<InstanceName>.json` | In the file only | Unverified on a processor (H-10) |
| Crestron Home Video Server, AV Framework | The attributes **Companion credential** (`CompanionCredential`) and **AirPlay credential** (`AirPlayCredential`) | `/user/Data/ThirdParty/AppleTvOpenControl/` by SFTP. Any name ending in `.json`. The driver uses the file whose `device.host` matches its address | Yes | Unverified (H-11 on Home, H-12 on AV Framework) |
| Extron Global Scripter | `Set('ImportCredential', '<string>')`, after `Connect()` | An `RFile` named `atvoc_<Name>.json` in the project. `<Name>` is the `Name` setting (or `Hostname` when `Name` is empty) with every character other than A to Z, a to z, 0 to 9, `_` and `-` turned into `_`, so `Living Room` needs `atvoc_Living_Room.json`. A `CredentialFile` setting replaces the whole name, cleaned the same way, with `.json` added | Yes, with a protocol qualifier | `ImportCredential` has run on the Global Scripter test rig. The `RFile` pre-seed is unverified (H-13) |
| Extron GCP | The `Import Credential` command, one string at a time | Not offered. The driver writes `atvoc_<address>.json` itself | Yes | Import from a panel button ran on a PCS1 xi. Whether the file survives a processor reboot is unmeasured |
| Q-SYS | The Text controls **Companion** (`CompanionCredential`) and **AirPlay** (`AirPlayCredential`) on the plugin's Setup page, under CREDENTIALS | Not offered | Yes | Pasting in Designer is tested. Whether strings written on a running Core survive a reboot is H-14 |

Links to each step list:

- SIMPL+ and SIMPL# Pro: [Load the credentials](install-crestron-simpl.md#load-the-credentials)
- Global Scripter: [Load the credentials](install-extron-gs.md#load-the-credentials)
- GCP: [Load the credentials](install-extron-gcp.md#load-the-credentials)
- Q-SYS: [Paste the credentials](install-qsys.md#paste-the-credentials)

When you copy the bundle file to a processor, rename it to the file name that platform expects.

After you load the credentials, the driver's paired signals go high (for example `Paired_Companion` and `Paired_AirPlay` on SIMPL+, `PairedCompanion` and `PairedAirPlay` on Q-SYS and Global Scripter), and the driver connects.

## The Speakers string

The `speakers` command prints the AirPlay speakers on the PC's subnet as one string:

```
Name=UID;Name=UID;
```

- `Name` is the speaker's name as it announces it. A `;` or `=` inside a name becomes a space, and runs of spaces become one.
- `UID` is the speaker's identifier: the first of the `psi`, `deviceid` and `pi` values it announces. A speaker with no name gets its UID as the name.
- Each entry ends with `;`. A speaker found twice counts once.
- Apple TVs and other AirPlay receivers answer the same query, so they can show up in the list. Delete the entries you do not want before you paste the string.

Paste the whole string, without the `Speakers: ` label, into the platform's speaker setting:

| Platform | Setting |
|---|---|
| SIMPL+ | The `Speakers` parameter (up to 255 characters) |
| SIMPL# Pro | `AppleTvConfig.Speakers` |
| Crestron Home | The `Speakers` attribute on the Video Server |
| AV Framework | None. AV Framework has no Extension driver, so it has no speaker controls |
| Global Scripter | The `Speakers` constructor setting |
| GCP | The `Speakers` command |
| Q-SYS | The `Speakers` property. Designer hides it while `Now Playing` is off |

A driver that loads a bundle file reads the file's `speakers` member when its speaker setting is empty. This covers SIMPL+, SIMPL# Pro, Crestron Home and Global Scripter. Q-SYS takes no bundle file, so on Q-SYS only the `Speakers` property counts. A driver's own speaker scan, where it has one, adds to the pasted list and never replaces it.

If the string is longer than 255 characters, the tool warns:

```
warning: the Speakers string is 310 characters, over the 255 limit; only 4 of 5 whole entries fit. Keep the rest in the bundle's speakers member.
```

255 characters hold about four entries with long UIDs. The real field limit on each platform is unverified (H-10, H-11, H-13). Every driver's speaker feature is unverified on hardware (H-18).

## Pairing on the controller instead

Every platform can also pair by itself, with the PIN typed into the controller. The PC tool is the tested path and the only way to get the Speakers string and the app list. On-controller pairing is a convenience.

| Platform | Start pairing | Type the PIN | Watch | Unverified |
|---|---|---|---|---|
| SIMPL+ | `Pair_Start` | `Pair_PIN$` | `PIN_Requested`, `Paired_Companion`, `Paired_AirPlay` | H-10, H-6 |
| SIMPL# Pro | `AppleTvDevice.StartPairing()` | `AppleTvDevice.SubmitPin(string)` | `PairState`, `PairPinRequested` through the `StateChanged` event | H-10, H-6 |
| Crestron Home, AV Framework | Starts by itself with no Companion credential | **Companion PIN** (`CompanionPIN`), **AirPlay PIN** (`AirPlayPIN`) | The driver log | H-11, H-12 |
| Global Scripter | `Pair` `Start` | `PairPIN` | `PairingStatus`, `PINRequested`, `PairedCompanion`, `PairedAirPlay` | H-6, H-13 |
| GCP | `Pair` `Start` | `PIN` | `Pairing`, `Paired` `Companion`. A GCP text command sends the text you configured, so this is hard to use | H-13 |
| Q-SYS | **Pair** (`PairStart`) | **PIN** (`PairPIN`) | `PairStatus`, `PINRequested`, `PairBusy` | H-16, H-6 |

The same 25-second PIN window applies on every controller. Each install guide has the full steps.

On Q-SYS, the plugin runs the pairing maths in bursts of several slices per timer tick, so that it can finish inside that window. This has run against a real Apple TV through a PC shim and in Designer 10.5.1, where each step after a PIN took about 6 seconds. How long it takes on a real Core is unmeasured (H-16). While it works, `PairStatus` reads `Pairing...`. The `Pairing Timeout (minutes, per protocol)` property (1 to 10, default 10) sets how long the plugin waits for a reply from the Apple TV. It does not run while the plugin waits for the PIN. When pairing finishes, `PairStatus` asks you to copy both credential strings into the same controls in Designer and save the design. A string written on a running Core may not survive a reboot or a redeploy (H-14). If pairing on the Core fails, pair with the PC tool and paste its two strings.

## Multiple Apple TVs and multiple controllers

**Several Apple TVs.** Pair each one on its own, each into its own bundle file:

```
python tools/pairing/atvoc_pair.py pair --host 192.168.100.50 --name "Lobby" --out lobby.json
python tools/pairing/atvoc_pair.py pair --host 192.168.100.51 --name "Boardroom" --out boardroom.json
```

- A credential works only with the Apple TV it was paired with.
- Without `--host`, `pair` stops when more than one Apple TV answers: `no_device: several Apple TV answered (192.168.100.50, 192.168.100.51); name one with --host`.
- Without `--out`, the second pairing stops with `exists:` and leaves the first bundle alone.
- On each controller, give each Apple TV its own driver instance with its own credentials. Several Apple TVs on one processor have not been measured (H-15).

**Several controllers for one Apple TV.** Pair each controller separately, each with its own bundle and, ideally, its own `--client-name`, for example `--client-name "Rack 1 Q-SYS"`. Do not load one bundle into two controllers that run at the same time. Whether an Apple TV accepts two sessions from one paired identity at once is unmeasured (H-8).

## Wake, sleep, reboot and network loss

| Event | What the tool does |
|---|---|
| The Apple TV is asleep when you run `pair` | Wake it with its remote first. Whether the pairing connection wakes it, and what the tool then reports, is unmeasured (H-1) |
| The Apple TV is asleep when you run `verify` or `apps` | The tool prints `Connecting to the Apple TV; this may wake it.` If the Apple TV stays asleep, it reports `asleep: the Apple TV is asleep; wake it and run this again`. Which connect step wakes an Apple TV, and its display through HDMI-CEC, is H-1 |
| The Apple TV goes to sleep during pairing | The pairing fails with a timeout or unreachable error. Wake it and run `pair` again. If Companion was already saved, use `--airplay-only` |
| The Apple TV reboots | Pairings survive a reboot. The Companion port may change after a reboot (H-4). Drivers run discovery before each connect, so they find the new port. A driver that falls back to a typed port, such as GCP across subnets, needs the new port typed in |
| The network drops during pairing | The tool reports `unreachable: Apple TV unreachable` or `timeout: Timed out` and exits with code 5, or code 3 if Companion was saved and still checks out. See [pair](#pair) for the partial case |
| The PC's firewall blocks discovery | `discover` finds nothing, and `pair` without ports cannot reach the Apple TV. See [If something fails](#if-something-fails) |

`discover` sends its network query twice, 1 s apart, and `speakers` sends one. Whether these queries wake a sleeping Apple TV or its display is part of H-1 and H-18.

On the controllers, the drivers' own wake and sleep behaviour is in each install guide. Two facts from real-hardware testing apply everywhere:

- The power state is known as soon as a driver connects. Each driver asks the Apple TV for it during the connect.
- A power-on sent right after a power-off may be ignored while the Apple TV is still going to sleep. Wait a few seconds between the two.

## Update tvOS and re-pair

A minor tvOS update usually keeps both pairings. A major upgrade can reset AirPlay permissions and need AirPlay pairing again. After any tvOS update:

1. On the Apple TV, check **Settings > AirPlay and HomeKit > Allow Access**. It must still be **Everyone on the Same Network**.
2. Wake the Apple TV and check the bundle:

   ```
   python tools/pairing/atvoc_pair.py verify living-room.json
   ```

3. If both lines say `verified`, nothing more is needed.
4. If only AirPlay fails, re-pair AirPlay alone. This keeps the Companion credential:

   ```
   python tools/pairing/atvoc_pair.py pair --airplay-only --out living-room.json
   ```

   Then load only the new `ATVA1.` string on the controller.
5. If `verify` stops with `repair_needed: Re-pair needed` or `auth_failed: Authentication failed`, the Companion pairing is gone. Re-pair both:
   1. Copy the old bundle to a safe place first. `--force` overwrites the file with a Companion-only bundle as soon as Companion pairs, so if AirPlay then fails, the old AirPlay credential is gone with it.
   2. [Remove the old pairing](#remove-old-pairings) on the Apple TV.
   3. Pair again:

      ```
      python tools/pairing/atvoc_pair.py pair --host 192.168.100.50 --name "Living Room" --out living-room.json --force
      ```

   4. A full pair writes a new bundle without the old `speakers` and `state` members. If you use AirPlay speakers, save the list into the bundle again:

      ```
      python tools/pairing/atvoc_pair.py speakers living-room.json
      ```

   5. Load both new strings on the controller.

tvOS 27 changed how an Apple TV sends now-playing data. Every driver from version 1.0.0 on handles it. If `verify` passes but a panel shows no titles after a tvOS update, the pairing is fine. Check the driver's version and its now-playing setting.

The tool reads the tvOS version from the AirPlay announcement (`osvers`). That this value appears on every tvOS build is unverified (H-22).

## Remove old pairings

Each pairing leaves an entry on the Apple TV. Remove the old one when you re-pair, replace a controller, or lose a bundle file:

1. On the Apple TV, open **Settings > Remotes and Devices**. The entry may sit one level further in, for example under a **Remote App and Devices** item.
2. Find the paired controller. The tool sends its `--client-name` (`Apple TV Open Control` by default) during pairing.
3. Select it and remove it.
4. Pair again.

These steps are unchecked on hardware. That covers the menu path, how tvOS names the entry, and whether the Companion and AirPlay pairings show as one entry or two. If you cannot find an AirPlay entry to remove, a fresh `pair --airplay-only` still writes a new AirPlay credential.

If the Apple TV then refuses a controller's credential, that driver reports an authentication failure after three tries in a row and stops trying until you load new credentials.

<!-- SCREENSHOT: Apple TV Settings > Remotes and Devices, with the Apple TV Open Control entry selected -->

## Security

The two credentials are the keys to the Apple TV. Anyone who has them can control it from anywhere on its network. Treat them as a secret, the same as a password.

- The bundle file holds long-term private keys. On macOS and Linux the tool writes it readable by your user only. On Windows the file takes its folder's permissions, so save it in your own profile, for example under `Documents`, and not in a shared folder.
- The printed strings are secrets too. `pair` and `export` print the compact strings on screen. Close or clear the window afterwards. Do not paste them into email, chat or a ticket, and blur them in screenshots.
- Redirecting output saves the secrets. The PIN prompts and notes go to the error stream, and the `Companion:`, `AirPlay:` and `Speakers:` lines go to standard output. `pair ... > out.txt` writes both strings to `out.txt`. Delete such a file.
- Keep bundles out of git. If you keep job files in a git repository, add `pairing-bundle*.json`, `credentials*.json`, `*.credentials` and `*.atvcred` to its `.gitignore`, and name bundles to match, for example `--out pairing-bundle-living-room.json`. The names in this guide's examples, such as `living-room.json`, don't match those patterns. Check `git status` before a commit.
- The debug log hides most of the keys. In `--debug` log lines, runs of 64 or more hex digits and compact strings are replaced, and the PIN is never logged. Wire lines (marked `W`) are printed as they are, with up to 64 bytes of each frame in hex. Treat a saved debug log as sensitive.
- On the controllers, each install guide's Security section says where the credentials are stored and who can read them. For example, the SIMPL+ file in `\user\atvoc\` is plain text and readable by anyone with SFTP access to the processor, and the Q-SYS credential controls are saved in the design file.
- When you are done with a bundle, delete it, or keep it in a password manager. Keeping a copy saves a re-pair if a processor is replaced.
- If a bundle leaks, [remove the pairing](#remove-old-pairings) on the Apple TV and pair again.

## Worked examples

### Example 1: a basic remote on Q-SYS (control only)

Goal: a Q-SYS touch panel with a clickpad and power, without now playing.

1. Set the Apple TV's Allow Access to **Everyone on the Same Network** and give it the address `192.168.100.50`.
2. Wake the Apple TV. On the PC, pair Companion only:

   ```
   python tools/pairing/atvoc_pair.py pair --host 192.168.100.50 --name "Bar" --out bar.json --companion-only
   ```

3. Type the PIN the TV shows within about 25 seconds. There is no second PIN.
4. The tool prints `Companion: ATVC1....` and `Companion: verified`. There is no `AirPlay:` line.
5. In Q-SYS Designer, add the **Apple TV** block, set `IP Address` to `192.168.100.50` and set `Now Playing` to off.
6. On the block's Setup page, paste the `ATVC1.` string into **Companion** (`CompanionCredential`). Leave **AirPlay** empty.
7. Save and deploy. `Status` reads `ready` and `PairedCompanion` is lit.
8. Put the Remote page keys on the UCI, plus `PowerToggle` and `PowerState`, as in the Q-SYS guide's [Example 1](install-qsys.md#example-1-a-basic-remote-on-a-touch-panel).
9. Delete `bar.json`, or move it to a password manager.

To add now playing later, run `pair --airplay-only --out bar.json`, paste the `ATVA1.` string into **AirPlay**, and set `Now Playing` back on.

### Example 2: now-playing feedback to a Crestron panel (both credentials)

Goal: a SIMPL+ program that shows the title, artist, app and position on a touch panel.

1. Set up the Apple TV as in Example 1, at `192.168.100.50`.
2. Pair both protocols:

   ```
   python tools/pairing/atvoc_pair.py pair --host 192.168.100.50 --name "Living Room" --out living-room.json
   ```

3. Type the Companion PIN, then the AirPlay PIN. Check for `Companion: verified` and `AirPlay: verified`.
4. In SIMPL Windows, add the module with `Host` set to `192.168.100.50`, `Instance_Name` set to `Living Room` and `Now_Playing` set to `1`.
5. Load the credentials one of two ways:
   - Rename `living-room.json` to `Living_Room.json`, copy it by SFTP to `\user\atvoc\` on the processor, and restart the program; or
   - send the `ATVC1.` string, then the `ATVA1.` string, to `Import_Credential$`.
6. `Paired_Companion` and `Paired_AirPlay` go high. `Connected` goes high when the module reaches the Apple TV.
7. Start something playing. `Now_Playing_Connected` goes high, and `Title$`, `Artist$`, `App_Name$`, `Position` and `Duration` fill in. Wire them to the panel's serial and analog joins.
8. Delete the bundle from the PC, or move it to a password manager.

The full signal list is in [reference/crestron-simpl.md](reference/crestron-simpl.md). The position follows the Apple TV's own clock, so it matches what the TV shows.

### Example 3: re-pair AirPlay after a major tvOS upgrade

1. After the upgrade, the panel shows no titles and the driver reports an authentication error or Allow Access.
2. Check Allow Access on the Apple TV.
3. Run `verify living-room.json`. It prints `Companion: verified` and `AirPlay: FAILED: auth_failed: Authentication failed`.
4. Run `pair --airplay-only --out living-room.json` and type the AirPlay PIN.
5. Load the new `ATVA1.` string on the controller (on SIMPL+, send it to `Import_Credential$`).

## Limits and unverified parts

| H-test | What is not yet measured | Effect on pairing |
|---|---|---|
| H-1 | Which connect step wakes a sleeping Apple TV or its display | `verify` and `apps` may wake it. Run them with the Apple TV awake |
| H-4 | Whether the Companion port stays the same across reboots and tvOS updates | The ports in the bundle may go stale. Drivers rediscover them |
| H-6 | Pairing maths speed on each controller's CPU | On-controller pairing may be slow. The PC tool avoids this |
| H-8 | The empty Pair-Verify reply under each Allow Access setting, and two sessions from one paired identity | Set Allow Access to Everyone on the Same Network. Pair each controller on its own |
| H-10 | SIMPL+ string lengths and the `\user` file on a 4-Series processor | Use the bundle file if a pasted string is cut short |
| H-11, H-12 | Crestron Home and AV Framework attribute lengths, the PIN fields and the file path | Use the compact strings, or the SIMPL route on AV Framework |
| H-13 | Extron `RFile` from Global Scripter and GCP, and GCP text lengths | Use `ImportCredential` on Global Scripter |
| H-15 | Several Apple TVs on one processor | Pairing is per Apple TV and is not affected |
| H-16 | Q-SYS pairing on a real Core | Pair with the PC tool if it fails |
| H-18 | AirPlay speakers on every platform, including the pasted list, and the tool's own `speakers` scan against real speakers | The Speakers string may be incomplete, or may not work on a platform yet |
| H-22 | The `osvers` value on each tvOS build | If it is missing, the tool skips the tvOS version check and pairs |

The claim that "Everyone in Your Home" makes the Apple TV answer with an empty reply comes from one public report. The drivers detect the empty reply and name the Allow Access setting.

## If something fails

| Symptom | Cause | Fix |
|---|---|---|
| `atvoc-pair needs Python 3.11 or later (this is 3.x)` | An older Python ran the tool | Install 3.11 or later. On Windows use `py -3` |
| `ModuleNotFoundError: No module named 'atvoc'` | The `core/python/` folder is missing or moved | Unzip the pairing-tool zip again and run the tool from the unzipped folder, with `tools/pairing/` and `core/python/` where the zip put them |
| `no_device: no Apple TV answered; try pair --host <address>` (from `discover`) or `no_device: no Apple TV answered (none found); name one with --host` (from `pair`), exit code 5 | The PC is on another subnet, a firewall drops the answers, or the Apple TV is off | Check the PC's subnet. Allow Python through the PC's firewall. Use `pair --host` |
| `no_device: several Apple TV answered (...)` | More than one Apple TV on the network | Add `--host` |
| `port_unknown: Companion port is unknown: ...` and exit code 4 | The direct query got no answer, so the Companion port is not known | Allow Python through the firewall, or run `discover` from a PC on the Apple TV's subnet and pass the port with `--companion-port` |
| `pairing_disabled: AirPlay access is restricted. ...` | Allow Access is stricter than Everyone on the Same Network | Change **Settings > AirPlay and HomeKit > Allow Access**, then pair again |
| `pairing_disabled: AirPlay pairing is unsupported by this Apple TV (act=2)` | The AirPlay access setting is limited to the current user | Change **Settings > AirPlay and HomeKit > Allow Access** to **Everyone on the Same Network**, then run `discover` again |
| `pairing_disabled: Companion pairing is turned off on this Apple TV (rpfl bit 0x04)` | The Apple TV announces that it takes no new pairings | Restart the Apple TV and run `discover` again. If the line stays, check Allow Access |
| `tvos_too_old: Update tvOS (15 or later required): found 14.x` | The Apple TV runs tvOS 14 or older | Update tvOS |
| `exists: pairing-bundle.json already exists (use --force to replace it)` | A bundle with that name is in the folder | Use another `--out` name, or add `--force` to replace it |
| No PIN appears on the TV | The tool reached another device, or the Apple TV was asleep (unmeasured, H-1) | Wake the Apple TV, check the address with `discover`, and run `pair` again |
| `timeout: Timed out` right after you typed the PIN | The PIN came too late. The Apple TV closed the connection after about 30 s | Run `pair` again and type the PIN within about 25 s |
| `pin_rejected: PIN rejected` | A wrong PIN | Run `pair` again and type the PIN shown for that step |
| `auth_failed: Authentication failed` during `pair` | The Apple TV refused the pairing. Too many tries in a row, or a busy Apple TV, also end this way, and an immediate retry does not help | Wait a few minutes, then pair again. Restart the Apple TV if it keeps failing |
| `The Companion credential is saved in <file>; run pair --airplay-only to add AirPlay.` | AirPlay pairing failed after Companion worked | Read the error on the line after it and fix that cause. Run `export <file> --compact` if you need the `ATVC1.` string now. Then run `pair --airplay-only --out <file>` |
| `bad_bundle: --airplay-only adds to a bundle that already holds a Companion credential; run pair first` | No bundle at `--out`, or it has no Companion credential | Run a full `pair` first, or point `--out` at the right file |
| `wrong_device: this Apple TV is not the one in <file>; nothing was changed` | `--host` names another Apple TV than the bundle | Drop `--host`, or use the right bundle |
| `repair_needed: Re-pair needed` from `verify` or `apps`, exit code 5 | The Apple TV refused the Companion credential three times in a row (an authentication failure or an Allow Access refusal), for example after the pairing was removed on the Apple TV, or the Apple TV was reset | Re-pair both, as in [Update tvOS and re-pair](#update-tvos-and-re-pair) step 5 |
| `asleep: the Apple TV is asleep; wake it and run this again` | `verify` or `apps` found the Apple TV asleep | Wake it with its remote and run again |
| `AirPlay: FAILED: allow_access: Set Allow Access to Everyone on the Same Network` | The Apple TV answered the AirPlay check with an empty reply | Fix Allow Access, then run `verify` again |
| `AirPlay: FAILED: auth_failed: Authentication failed` | The AirPlay pairing was reset, often by a major tvOS upgrade | Run `pair --airplay-only --out <file>` |
| `bad_bundle: not JSON (...)` or `bad_bundle: format is not atvoc-bundle/1` | The file is not a bundle, or was damaged in editing | Use the original file, or pair again |
| `too_long: a credential is too long for the compact form; use the bundle file instead` | A credential does not fit the compact form | Copy the bundle file to the controller instead |
| `timeout: no speaker answered; the PC and the speakers must share a subnet` | No AirPlay speaker answered in 3 s | Run `speakers` on a PC on the speakers' subnet, with the speakers powered on |
| `warning: the Speakers string is N characters, over the 255 limit; ...` | Too many speakers for one field | Paste only the entries that fit. Drivers that read the bundle use its full `speakers` list when their setting is empty |
| Names in the Speakers string show odd characters | The console cannot show some characters in speaker names | The tool writes UTF-8 whatever the console code page is. Use a console that shows UTF-8 |
| A driver says `credential_invalid` after you paste a string | The `Companion:` label was pasted with it, a string was cut short, or it went into the wrong field | Paste only the part from `ATVC1.` or `ATVA1.` on, each into its own field |

## FAQ

**Do I need the PC tool at all?**
Every platform can pair on the controller, though on GCP it's hard to use. The PC tool is the tested path, works the same on every platform, and is the only way to get the Speakers string and the app IDs.

**Does the tool install anything or need pyatv?**
No. It uses only Python's standard library and the project's own Python core, which comes in the same zip.

**Can I use one bundle for two controllers?**
Not at the same time. Pair each controller on its own (H-8). One bundle for a spare processor that replaces a failed one is fine.

**Can I pair without discovery, for example across VLANs?**
Yes. Pass `--host`, `--companion-port` and, if it is not 7000, `--airplay-port`. Get the ports by running `discover` once from a PC on the Apple TV's subnet. The Companion port may change after a reboot (H-4).

**Why two PINs?**
The Apple TV keeps two separate pairings, one for Companion (control) and one for AirPlay (now playing). The credentials are not interchangeable.

**How long do pairings last?**
Until someone removes the entry on the Apple TV, resets the Apple TV, or a major tvOS upgrade resets the AirPlay permissions.

**Can I see the credentials again?**
Yes, with `export <bundle> --compact`, as long as you still have the bundle file.

**Does `speakers` need the Apple TV?**
No. It only listens for AirPlay announcements on the PC's subnet.

**Will running the tool wake the Apple TV at night?**
`pair` needs it awake anyway. `verify` and `apps` connect, which may wake it and its display through HDMI-CEC (H-1). `export` sends nothing. `discover` and `speakers` open no connection, but they send network queries that reach the Apple TV, and whether those wake it is unmeasured (H-1, H-18).

**Where does the bundle go on a Mac or Linux PC?**
In the folder you ran the tool from, unless you pass `--out`. The tool makes it readable by your user only.
