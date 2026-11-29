# Troubleshooting

This page covers every error code the drivers report, what each platform shows for it, and how to fix it. After the error table come the common problems that have no error code. Each platform guide has its own "If something fails" section with more rows for that platform only:

| Platform | Install guide | Signal and command reference |
|---|---|---|
| Crestron SIMPL Windows (SIMPL+) and SIMPL# Pro | [install-crestron-simpl.md](install-crestron-simpl.md#if-something-fails) | [reference/crestron-simpl.md](reference/crestron-simpl.md) |
| Extron Global Scripter | [install-extron-gs.md](install-extron-gs.md#if-something-fails) | [reference/extron-gs.md](reference/extron-gs.md) |
| Extron Global Configurator Professional (GCP) | [install-extron-gcp.md](install-extron-gcp.md#if-something-fails) | [reference/extron-gcp.md](reference/extron-gcp.md) |
| Q-SYS | [install-qsys.md](install-qsys.md#if-something-fails) | [reference/qsys.md](reference/qsys.md) |
| PC pairing tool (`atvoc_pair.py`) | [pairing.md](pairing.md#if-something-fails) | [pairing.md](pairing.md#command-reference) |

Before you change anything, check the Apple TV itself:

1. It is on, on the network, and runs tvOS 15 or later (**Settings > System > Software Updates**).
2. **Settings > AirPlay and HomeKit > Allow Access** reads **Everyone on the Same Network**.
3. The controller can reach it. Ping the Apple TV's address from the controller's network, and check the firewall rules in your platform's install guide.

## Where each platform shows the error

Every driver keeps three things about errors: a code (the number and name in the table below), the text of the last error, and a status line that shows the connection state when there is no error.

| Platform | Error code | Last error text | Status line | A refused command |
|---|---|---|---|---|
| SIMPL+ | `Error_Code` (analog, the number). `Error` is high while it is not 0 | `Last_Error$` | `Status$`, and `Connection_State` as a number | Console line `<feature id> rejected: <Name>` at `Debug_Level` 1 or higher, for example `transport.seek rejected: NotAvailable` |
| SIMPL# Pro | `StatusErrorCode` | `StatusLastError` | `StatusText` | The return value of `Execute` |
| Crestron Home Video Server, AV Framework | No status field. The driver log gets `status: <Name> <text>`, for example `status: AllowAccess Set Allow Access to Everyone on the Same Network`, and `status: None` when it clears | The same log line | `IsConnected` only | Log line `rad <member> <error>` or `attribute <name> <reason>` |
| Crestron Home Now Playing Extension | The error name in brackets at the end of Info line 2, for example `[allow_access]` | Info line 3 | The Connection row (`Status`) | Log line `now playing: <feature> not accepted: <error>` |
| Extron Global Scripter | `ErrorCode`, as words: `Allow Access`, `Tvos Too Old` | `LastError` | `StatusText`, `ConnectionState` | Program Log warning `[<Name>] <feature id> rejected: <name>`. `ErrorCode` does not change |
| Extron GCP | `Error Code`, the same words as Global Scripter | `Device Info` `Last Error` | `Device Info` `Status Text`, `Connection State` | Program log warning, as on Global Scripter |
| Q-SYS | `ErrorCode` on the Setup page, as the lowercase name: `allow_access` | `LastError` | `StatusText`, `Status` | `StatusText` shows the error text, for example "Pairing already in progress" |
| PC pairing tool | The line `<name>: <text>`, for example `pin_rejected: PIN rejected`, and the exit code | The same line | None | The same line |

The text in the table below is the standard text. Some drivers add detail to it. For example, SIMPL+ shows `Update tvOS (15 or later required): this Apple TV reports <version>` and a refused credential import shows `Credential invalid (wrong_protocol)`. Q-SYS can show a shorter form in `LastError`, such as "credential missing". Match on the code or the name.

To turn on more logging: set `Debug_Level` to 1 or 2 on SIMPL+, `Debug = 2` before `Connect()` on Global Scripter, and the `Debug` property to `Basic` on Q-SYS. No driver writes a credential or a PIN to its log.

## Error table

| Error | Text | Meaning | What to do |
|---|---|---|---|
| [`none` (0)](#none-0) | OK | No error. The status line shows the connection state | Nothing to do. |
| [`pairing_disabled` (1)](#pairing_disabled-1) | Apple TV has pairing disabled | The Apple TV's discovery record says it takes no new pairings | Set Allow Access to Everyone on the Same Network, restart the Apple TV, and run the PC tool's `discover`, which prints the reason. |
| [`allow_access` (2)](#allow_access-2) | Set Allow Access to Everyone on the Same Network | The Apple TV answered the credential check with an empty reply because Allow Access is too strict | On the Apple TV set **Settings > AirPlay and HomeKit > Allow Access** to **Everyone on the Same Network**, then turn Monitor off and on. |
| [`auth_failed` (3)](#auth_failed-3) | Authentication failed | The Apple TV refused the stored credential or a pairing step | Check that the credential belongs to this Apple TV. After three failures in a row the driver stops and shows `repair_needed`: pair again. |
| [`repair_needed` (4)](#repair_needed-4) | Re-pair needed | Three refused credential checks in a row. The driver has stopped trying | Pair again with the PC tool, `pair --host <ip> --force`, and load the new strings. Fix Allow Access first if that was the cause. |
| [`unreachable` (5)](#unreachable-5) | Apple TV unreachable | No connection, or the Apple TV closed it | Check the address, ping it, check the firewall ports. During pairing, type the PIN within about 25 s. |
| [`port_unknown` (6)](#port_unknown-6) | Port unknown: set the port or enable discovery | Discovery got no answer and no Companion port is set or saved | Run the PC tool's `discover` and type the `companion=` port into the driver's Companion port setting, or put the controller on the Apple TV's subnet. |
| [`timeout` (7)](#timeout-7) | Timed out | A request or a pairing step got no reply in time | Check the network. During pairing, type the PIN within about 25 s of it showing. |
| [`tvos_too_old` (8)](#tvos_too_old-8) | Update tvOS (15 or later required) | The Apple TV reports a tvOS older than 15 | Update the Apple TV to tvOS 15 or later, then send any command or turn Monitor off and on. |
| [`platform_too_old` (9)](#platform_too_old-9) | Platform firmware too old | Reserved. No driver sets this code in this release | Nothing to do for this code. For a firmware problem read the start-up lines in your platform's log. |
| [`speaker_refused` (10)](#speaker_refused-10) | Speaker change refused | The Apple TV refused a speaker change, or the speaker is not in the list | Read the speaker result status, check the speaker is on and on the same network, and refresh the speaker list. |
| [`sender_refused` (11)](#sender_refused-11) | Refused by the AirPlay sender | During a phone AirPlay cast, the phone refused the command | Control playback from the phone. Phone-cast control is unverified (H-17). |
| [`not_available` (12)](#not_available-12) | Command not available now | The command needs a connection that is down, or the Apple TV refused it | Check the now-playing connection and the AirPlay credential. Press again once the driver is ready. |
| [`credential_invalid` (13)](#credential_invalid-13) | Credential invalid | A credential string or file that does not parse | Paste only the part that starts with `ATVC1.` or `ATVA1.`, whole, into its own field. |
| [`credential_missing` (14)](#credential_missing-14) | No credential: pair or import one | No Companion credential is stored, or the address is empty | Set the Apple TV's address, then pair or load the `ATVC1.` string. |
| [`pin_rejected` (15)](#pin_rejected-15) | PIN rejected | The Apple TV refused the PIN | Start pairing again and type the four digits shown now. |
| [`protocol_error` (16)](#protocol_error-16) | Unexpected reply from Apple TV | The Apple TV sent something the driver did not expect | Note the tvOS build, turn on debug logging, reproduce it and report the log lines. |
| [`busy` (17)](#busy-17) | Pairing already in progress | A pairing is running, so the driver refused the command | Finish the pairing or cancel it, then send the command again. |

## What each platform shows

The code as each platform names it. Crestron Home means the Now Playing Extension's Info line 2. The Video Server log and SIMPL# Pro use the name in the SIMPL# column of [reference/crestron-simpl.md](reference/crestron-simpl.md#error-codes), such as `AllowAccess`.

| Error | SIMPL+ `Error_Code` | Crestron Home | Global Scripter `ErrorCode`, GCP `Error Code` | Q-SYS `ErrorCode` | PC tool |
|---|---|---|---|---|---|
| `none` | 0 | no bracket | `None` | `none` | none |
| `pairing_disabled` | 1 | `[pairing_disabled]` | `Pairing Disabled` | `pairing_disabled` | `pairing_disabled: ...`, exit code 4 |
| `allow_access` | 2 | `[allow_access]` | `Allow Access` | `allow_access` | `AirPlay: FAILED: allow_access: ...` from `verify` |
| `auth_failed` | 3 | `[auth_failed]` | `Auth Failed` | `auth_failed` | `auth_failed: Authentication failed` |
| `repair_needed` | 4 | `[repair_needed]` | `Repair Needed` | `repair_needed` | `repair_needed: Re-pair needed`, exit code 5 |
| `unreachable` | 5 | `[unreachable]` | `Unreachable` | `unreachable` | exit code 5 |
| `port_unknown` | 6 | `[port_unknown]` | `Port Unknown` | `port_unknown` | `port_unknown: ...`, exit code 4 |
| `timeout` | 7 | `[timeout]` | `Timeout` | `timeout` | `timeout: Timed out`, exit code 5 |
| `tvos_too_old` | 8 | `[tvos_too_old]` | `Tvos Too Old` | `tvos_too_old` | `tvos_too_old: ...`, exit code 4 |
| `platform_too_old` | 9 | not used | not used | not used | not used |
| `speaker_refused` | 10 | `[speaker_refused]` | `Speaker Refused` | `speaker_refused` | not used |
| `sender_refused` | 11 | `[sender_refused]` | `Sender Refused` | `sender_refused` | not used |
| `not_available` | 12 | `[not_available]` | `Not Available` | `not_available` | not used |
| `credential_invalid` | 13 | `[credential_invalid]` | `Credential Invalid` | `credential_invalid` | not used |
| `credential_missing` | 14 | `[credential_missing]` | `Credential Missing` | `credential_missing` | not used |
| `pin_rejected` | 15 | `[pin_rejected]` | `Pin Rejected` | `pin_rejected` | `pin_rejected: PIN rejected`, exit code 5 |
| `protocol_error` | 16 | `[protocol_error]` | `Protocol Error` | `protocol_error` | exit code 5 |
| `busy` | 17 | never stored | never stored | never stored | not used |

## Each error in detail

The steps below name each platform's own signal or setting. "Turn Monitor off and on" means:

| Platform | Monitor off, then on |
|---|---|
| SIMPL+ | Drive the `Monitor` input low, then high. With `Monitor` unwired, load the program again |
| SIMPL# Pro | Set `AppleTvDevice.Monitor` to false, then true |
| Crestron Home, AV Framework | Set the `Monitor` attribute off, then on |
| Global Scripter | `Set('Monitor', 'Off')`, then `Set('Monitor', 'On')` |
| GCP | Send `Monitor` `Off`, then `Monitor` `On` |
| Q-SYS | Switch **Monitor** on the Setup page off, then on |

### `none` (0)

No error. The status line shows the connection state in its place, for example `ready`. On SIMPL+ `Error` is low. On Crestron Home Info line 2 has no bracket.

### `pairing_disabled` (1)

**When it appears.** You started pairing (on the controller or with the PC tool) and the Apple TV's discovery record says it does not accept a new pairing. The driver checks this before it sends anything, so no PIN appears on the TV.

**What you see.** The PC tool prints one of three lines, and the exit code is 4:

| PC tool line | Cause |
|---|---|
| `pairing_disabled: AirPlay access is restricted. ...` | Allow Access is stricter than Everyone on the Same Network |
| `pairing_disabled: AirPlay pairing is unsupported by this Apple TV (act=2)` | AirPlay access is limited to the current user |
| `pairing_disabled: Companion pairing is turned off on this Apple TV (rpfl bit 0x04)` | The Apple TV announces that it takes no new pairings |

On Q-SYS, after **Pair**, `StatusText` shows "Apple TV has pairing disabled" and `PairStatus` does not change, or `PairStatus` reads "Pairing failed" and `StatusText` reads "Pairing failed: pairing disabled. Use the PC pairing tool."

**Fix.**

1. On the Apple TV open **Settings > AirPlay and HomeKit > Allow Access** and choose **Everyone on the Same Network**.
2. Restart the Apple TV (**Settings > System > Restart**).
3. On the PC run `python tools\pairing\atvoc_pair.py discover`. It prints the reason under the Apple TV's line. When the reason is gone, pair again.

### `allow_access` (2)

**When it appears.** The Apple TV answered the credential check (pair-verify) with an empty reply. tvOS does this when **Allow Access** is stricter than **Everyone on the Same Network**. It can happen on the control connection or on the AirPlay now-playing connection. The usual picture is a working remote and no now-playing data:

| Platform | What you see |
|---|---|
| SIMPL+ | `Error_Code` 2, `Connected` high, `Now_Playing_Connected` low |
| Crestron Home | "Control connection is up" shows, "Now Playing connection is up" does not, Info line 2 ends `[allow_access]` |
| Global Scripter | `ErrorCode` `Allow Access`, `NowPlayingStatus` `Disconnected` |
| GCP | `Connection` `On`, `Now Playing` `Off`, `Error Code` `Allow Access` |
| Q-SYS | `Connected` lit, `NowPlayingConnected` off, `ErrorCode` `allow_access` |
| PC tool | `AirPlay: FAILED: allow_access: Set Allow Access to Everyone on the Same Network` from `verify` |

On the now-playing connection the drivers do not retry by themselves, so they do not keep knocking on the Apple TV. On the control connection the driver backs off and retries, and each refused check counts toward the three failures in a row that stop it with `repair_needed`.

**Fix.**

1. On the Apple TV open **Settings > AirPlay and HomeKit > Allow Access** and choose **Everyone on the Same Network**.
2. Turn Monitor off and on (table above), or restart the program.
3. If the connection state already reads `auth_failed` (SIMPL+ `Connection_State` 9), Monitor does not restart it. Restart the program (on Crestron Home, restart the driver). On GCP, sending both credential strings again also restarts it.

### `auth_failed` (3)

**When it appears.** The Apple TV refused the stored credential, or refused a step of a pairing. Common causes: the pairing was removed on the Apple TV (**Settings > Remotes and Devices**), the Apple TV was reset, the credential belongs to another Apple TV, or a major tvOS upgrade reset the AirPlay pairing. During `pair`, too many tries in a row or a busy Apple TV also end this way.

**What you see.** The code shows after one or two failures. At the third failure in a row the driver stops trying, the connection state reads `auth_failed` and the code changes to `repair_needed` (next row). On the AirPlay connection alone, the remote keeps working and now-playing stays empty. The PC tool's `verify` prints `AirPlay: FAILED: auth_failed: Authentication failed` for that case.

**Fix.**

1. Check that the address in the driver is the Apple TV you paired.
2. If only AirPlay fails, re-pair AirPlay with the PC tool and load only the new `ATVA1.` string:

   ```
   python tools\pairing\atvoc_pair.py pair --host 192.168.100.50 --airplay-only
   ```

3. If `pair` itself ends with `auth_failed`, wait a few minutes, then pair again. Restart the Apple TV if it keeps failing.

### `repair_needed` (4)

**When it appears.** Three credential checks in a row were refused, by `auth_failed` or `allow_access`. The driver stops trying so it does not keep a sleeping Apple TV busy. A refused command in this state also returns `repair_needed`.

**What you see.** SIMPL+ `Connection_State` 9 and `Error_Code` 4. Global Scripter `ConnectionState` `Auth Failed` and `ErrorCode` `Repair Needed`. GCP `Connection State` `Auth Failed` and `Error Code` `Repair Needed`. Q-SYS `Status` `auth_failed` and `ErrorCode` `repair_needed`. Crestron Home: the Connection row shows `auth_failed`. The PC tool's `verify` or `apps` prints `repair_needed: Re-pair needed` with exit code 5.

**Fix.**

1. If Allow Access was the cause, fix it first (see `allow_access`). Then restart the program (on Crestron Home, restart the driver). On GCP, sending both credential strings again also works. Monitor does not restart a driver in this state.
2. Otherwise pair both protocols again from the folder that holds the old bundle:

   ```
   python tools\pairing\atvoc_pair.py pair --host 192.168.100.50 --force
   ```

3. Load the new `ATVC1.` and `ATVA1.` strings into the driver, as your platform guide's "Load the credentials" or "Paste the credentials" section shows.

### `unreachable` (5)

**When it appears.** The driver could not open a connection, or the Apple TV closed it. During pairing it also appears when the PIN came too late: the Apple TV closes a quiet Companion connection about 30 s after it shows the PIN.

**What you see.** The connection state cycles through `connecting` and `backoff` (SIMPL+ `Connection_State` 3 and 8). After a drop the driver retries at once, then after 1 s, doubling up to 60 s, with 20 % jitter. On Q-SYS, a late PIN shows as `PairStatus` "Pairing failed" with "unreachable" in `StatusText`.

**Fix.**

1. Check the address in the driver against the Apple TV (**Settings > Network**).
2. Ping the Apple TV from the controller's network.
3. Check the firewall: the Companion port, the AirPlay port (7000 unless discovery says otherwise) and UDP 5353 for discovery. Your platform guide lists the ports.
4. If it happened during pairing, start again and type the PIN within about 25 s of it showing.

### `port_unknown` (6)

**When it appears.** Discovery got no answer, the Companion port setting is 0, and the driver has no port saved from an earlier answer. The drivers send the discovery query straight to the Apple TV's address on UDP 5353, and no answer came back. This is common when the controller is on another subnet from the Apple TV. Whether tvOS answers a query from another subnet is unmeasured (H-4).

**Fix.**

1. On a PC on the Apple TV's subnet run `python tools\pairing\atvoc_pair.py discover` and note the `companion=` port.
2. Type it into the driver's Companion port setting: SIMPL+ `Companion_Port`, SIMPL# Pro `CompanionPort`, Crestron Home `CompanionPort`, Global Scripter `IPPort`, Q-SYS `Companion Port`. On GCP set the device's Port field. On Q-SYS the `CompanionPort` control on the Setup page changes it while the design runs.
3. The Companion port can change when the Apple TV reboots or updates (unmeasured, H-4). Check it again after a tvOS update.

### `timeout` (7)

**When it appears.** A request, the credential check, the AirPlay start-up or a pairing step got no reply in time. During pairing the usual cause is a PIN typed too late. The PC tool prints `timeout: Timed out` right after you type it.

**Fix.**

1. During pairing, start again and type the PIN within about 25 s.
2. Otherwise treat it as `unreachable`: check the network path and the firewall.
3. If it repeats on a working network, turn on debug logging and report the lines with the tvOS build.

### `tvos_too_old` (8)

**When it appears.** The Apple TV's discovery answer reports a tvOS older than 15. The driver stops (connection state `unsupported`, SIMPL+ `Connection_State` 10) and refuses pairing.

**What you see.** The status text starts with "Update tvOS". The PC tool prints `tvos_too_old: Update tvOS (15 or later required): found 14.x`.

**Fix.**

1. On the Apple TV open **Settings > System > Software Updates** and update to tvOS 15 or later.
2. Send any command, or turn Monitor off and on. The driver checks the version again.

### `platform_too_old` (9)

**When it appears.** The code is in the error table for future use. No driver in this release sets it. A controller that cannot run a driver says so in its own words at start-up. For example, Global Scripter logs `atvoc extron-gs: this module needs a Pro xi processor, found ...` or `atvoc extron-gs: runtime probe failed ...`.

**Fix.** Nothing to do for this code. For a start-up failure, read your platform guide's loading section and the controller's log.

### `speaker_refused` (10)

**When it appears.** You asked for a speaker change (only, add, remove or volume) and the Apple TV refused it, or the speaker you named is not in the list. The whole speaker feature is unverified on hardware (H-18).

**What you see.** The speaker result status gives the reason: SIMPL+ `Out_Status` (7 device_not_found, 5 not_groupable, 4 add_remove_failed, 6 no_multi_device), Global Scripter `OutputDeviceStatus`, Q-SYS and Crestron Home `OutputStatus`, and on GCP `Last Error` reads `Speaker: Device Not Found` or `Speaker: Not Groupable`.

**Fix.**

1. Check that the speaker is powered and on the same network as the Apple TV.
2. Refresh the speaker list: SIMPL+ pulse `Out_Refresh`, Global Scripter `Set('OutputDevice', 'Refresh')`, GCP `Speaker Scan` `Refresh`, Q-SYS `OutputRefresh`, Crestron Home **Refresh speakers**.
3. Pick the speaker again from the refreshed list and retry.

### `sender_refused` (11)

**When it appears.** Something is cast to the Apple TV from a phone with AirPlay, the driver passed a transport command on to the phone, and the phone refused it.

**Fix.** Control playback on the phone. Which commands a phone accepts is unmeasured (H-17).

### `not_available` (12)

**When it appears.** Two ways:

- As a refused command: seek, shuffle, repeat, speaker and some other commands need the AirPlay now-playing connection, and it is down or turned off. A speaker change while another is still running is also refused. On Global Scripter, `Pair` `Start` while the module is connected returns `not_available` too.
- As the stored code: the Apple TV answered a command with an error.

**Fix.**

1. Check the now-playing connection: SIMPL+ `Now_Playing_Connected`, Global Scripter `NowPlayingStatus`, GCP `Now Playing`, Q-SYS `NowPlayingConnected`, Crestron Home "Now Playing connection is up".
2. If it is down, check that an AirPlay credential is loaded (SIMPL+ `Paired_AirPlay`, Global Scripter `PairedAirPlay`, GCP `Paired AirPlay`) and that the Now Playing setting is on.
3. Send the command again once the driver is ready. Some apps do not accept seek, shuffle or repeat at all.

### `credential_invalid` (13)

**When it appears.** A credential string or the stored credential file does not parse. Usual causes: the string was cut short, the `Companion:` or `AirPlay:` label was pasted with it, or the string went into the wrong field.

**What you see.** A string pasted while a driver runs can be refused without changing the stored code. SIMPL+ logs `Import_Credential$ refused: not an ATVC1. or ATVA1. credential string`, Global Scripter logs `cred.import rejected: credential_invalid`, and Q-SYS shows "Credential invalid" in `StatusText`.

**Fix.**

1. Run `python tools\pairing\atvoc_pair.py export pairing-bundle.json --compact` again.
2. Copy only the part that starts with `ATVC1.` into the Companion credential field, and only the part that starts with `ATVA1.` into the AirPlay field. Copy each string whole.
3. If the stored file is damaged, load the strings again or pair again.

### `credential_missing` (14)

**When it appears.** No Companion credential is stored, or the Apple TV's address is empty. The connection state reads `unconfigured` (SIMPL+ `Connection_State` 0).

**Fix.**

1. Set the Apple TV's address in the driver.
2. Pair, either with the [PC tool](pairing.md) or on the controller, or load the `ATVC1.` string you already have.
3. If you loaded a bundle file, check its name and folder against your platform guide.

On GCP, a drop of the control connection blanks every status, so `Connection State` can read `Unconfigured` with `Error Code` `None`. That is not a missing credential. Send any command to reconnect.

### `pin_rejected` (15)

**When it appears.** The Apple TV refused the PIN. Usually it was mistyped, or it was the PIN from an earlier attempt.

**Fix.**

1. Start pairing again: SIMPL+ pulse `Pair_Start`, Global Scripter or GCP `Pair` `Start`, Q-SYS **Pair** (`PairStart`), Crestron Home type any four digits into **Companion PIN**, PC tool run `pair` again.
2. Type the four digits the TV shows now, within about 25 s.
3. On Crestron Home, type each PIN into the field for the protocol the TV names (**Companion PIN** or **AirPlay PIN**).

### `protocol_error` (16)

**When it appears.** The Apple TV sent a reply the driver did not expect, for example a bad AirPlay status, a missing port in the AirPlay setup reply, or a malformed frame. A new tvOS build can cause it.

**Fix.**

1. Note the tvOS build (**Settings > General > About**).
2. Turn on debug logging, reproduce the problem, and keep the log lines. Global Scripter `Debug = 3` and Q-SYS `Debug` `Wire` add a frame log.
3. Restart the program. If the error comes back, report the lines and the tvOS build.

### `busy` (17)

**When it appears.** A pairing is running, and you sent another `pair.start` or any other command. The driver refuses the command and keeps the stored code as it was, so no platform shows 17 in its error code. You see it only as a refused command: SIMPL+ console `rejected: Busy`, Global Scripter and GCP log `rejected: busy`, Q-SYS `StatusText` "Pairing already in progress".

**Fix.** Wait for the pairing to end, or cancel it (SIMPL+ `Pair_Cancel`, Global Scripter and GCP `Pair` `Cancel`, Q-SYS `PairCancel`). Then send the command again.

## Problems with no error code

| Symptom | Go to |
|---|---|
| The SIMPL+ module is not in SIMPL Windows User Modules | [The module is missing from User Modules](#the-module-is-missing-from-user-modules) |
| The Q-SYS plugin is not in Designer | [The plugin is missing from Q-SYS Designer](#the-plugin-is-missing-from-q-sys-designer) |
| Q-SYS pairing on the Core fails with "unreachable" | [Q-SYS pairing fails with unreachable](#q-sys-pairing-fails-with-unreachable) |
| The remote works, but titles and play state stay empty | [No now-playing information](#no-now-playing-information) |
| `power.on` does nothing right after `power.off` | [Power on ignored right after power off](#power-on-ignored-right-after-power-off) |
| A speaker shows the wrong name or odd characters | [Wrong or garbled speaker name](#wrong-or-garbled-speaker-name) |
| The Apple TV and the TV turn on when the controller reboots | [The Apple TV wakes the TV on reboot](#the-apple-tv-wakes-the-tv-on-reboot) |

### The module is missing from User Modules

SIMPL Windows lists a SIMPL+ module only after it has been compiled for series 4 in the SIMPL+ user folder. Work through these in order:

1. **Line endings.** The `.usp` must have CRLF line endings on every line. A file with LF endings fails with `Error 1700, Line 1`. Check and convert it with the PowerShell lines in [install-crestron-simpl.md, step 2](install-crestron-simpl.md#simpl-module).
2. **Folder.** Put both `Apple TV Open Control v1.0.usp` and `AppleTvOpenControl.clz` in `C:\Users\Public\Documents\Crestron\SIMPL\Usrsplus`. With the `.clz` anywhere else the compile fails with `Cannot find SIMPL# Library 'AppleTvOpenControl.clz' in the include path`.
3. **Compile for series 4.** From that folder:

   ```powershell
   cd C:\Users\Public\Documents\Crestron\SIMPL\Usrsplus
   & "C:\Program Files (x86)\Crestron\Simpl\SPlusCC.exe" \rebuild "Apple TV Open Control v1.0.usp" \target series4
   ```

   A clean compile ends with `Total Error(s): 0`. If SPlusCC crashes with a `NullReferenceException` in `GetBCLPath()`, install the .NET Compact Framework 3.5 ([how](install-crestron-simpl.md#install-the-net-compact-framework-35)).
4. **Restart SIMPL Windows.** Look under User Modules, category **Apple TV Open Control**, for **Apple TV Open Control v1.0**.

**Signal names hidden by parameter boxes.** SIMPL Windows draws each parameter box on the same row as an input and an output and covers their names. The 1.0.0 module opens its inputs and outputs with one `_SKIP_` row per parameter: rows 1 to 13 hold the 13 parameters (`Host` to `Artwork_Cws`) beside `_SKIP_` inputs and outputs that you leave unconnected, and the real signals start on row 14, every name readable. An older build of the module, without those rows, hides the first 11 input names (`Power_On` to `Guide`) and the first 11 output names (`Connection_State` to `Can_Previous`). Those signals still work: wire them by position, or hover over a pin to read its name. [How the symbol is laid out](install-crestron-simpl.md#how-the-symbol-is-laid-out) has the full layout.

### The plugin is missing from Q-SYS Designer

1. Close Q-SYS Designer.
2. Copy `AppleTvOpenControl.qplug` into `Documents\QSC\Q-Sys Designer\Plugins`. Create the `Plugins` folder if it is not there. If your Documents folder is redirected (to OneDrive, for example), use the path under **Documents > Properties > Location**.
3. Start Designer. The plugin is **Apple TV Open Control** in the Schematic Library. Dragged onto the schematic, the block is named **Apple TV**.

The plugin has six pages: Remote (laid out like a Siri Remote), Now Playing, Setup, Apps, Speakers and Advanced. [install-qsys.md](install-qsys.md#install) has the full steps.

### Q-SYS pairing fails with unreachable

After **Pair** (`PairStart`), `PairStatus` reads "Pairing failed" and `StatusText` says "unreachable".

The Apple TV closes a quiet Companion connection about 30 s after it shows the PIN. The plugin also needs a few seconds of that window for the pairing math, which it runs in short bursts on each timer tick (`Slice Budget` sets the size of one step). A PIN typed after about 25 s is too late.

1. Press **Pair** again.
2. Type the four digits into `PairPIN` as soon as they appear. When the plugin asks for the AirPlay PIN, do the same.
3. If it still fails, pair with the [PC tool](pairing.md) and paste its two strings into `CompanionCredential` and `AirPlayCredential` on the Setup page. On-Core pairing time is unmeasured (H-16), so the PC tool is the safer choice.

If it fails before any PIN appears, it is a network problem: see [`unreachable`](#unreachable-5).

### No now-playing information

The remote works, but title, artist and play state stay empty. The remote uses the Companion connection. Now-playing uses a second connection, the AirPlay tunnel, which needs its own credential. Check in this order:

1. **The Now Playing setting is on.** SIMPL+ `Now_Playing` 1, SIMPL# Pro `NowPlaying` true, Crestron Home `NowPlaying` on, Global Scripter `NowPlaying=True`, Q-SYS `Now Playing` on.
2. **An AirPlay credential is loaded.** The `ATVA1.` string, or a bundle with both credentials. SIMPL+ `Paired_AirPlay`, Global Scripter and Q-SYS `PairedAirPlay`, and GCP `Paired AirPlay` show it.
3. **Allow Access** is **Everyone on the Same Network**. Otherwise the code is `allow_access`.
4. **The Apple TV is awake.** The driver closes the now-playing connection when the Apple TV sleeps and opens it again on wake.
5. **The driver is current.** tvOS 27 sends the playing state only when the controller asks for artwork updates. Every 1.0.0 driver asks for them. If you use an older build, take the current release.
6. **The app sends data.** Some apps and some phone casts send no title. Try the TV app or Apple Music to compare.

The now-playing connection signal tells steps 1 to 4 apart from steps 5 and 6: SIMPL+ `Now_Playing_Connected`, Global Scripter `NowPlayingStatus`, GCP `Now Playing`, Q-SYS `NowPlayingConnected`, Crestron Home "Now Playing connection is up". Down means one of steps 1 to 4. Up with empty titles means step 5 or 6.

When the position reads 0, the Apple TV did not report a time, which is common for content cast from a phone. The position counts on the Apple TV's own clock, so a wrong controller clock does not change it.

### Power on ignored right after power off

The Apple TV ignores a wake that comes within about 5 s of a sleep. The drivers allow for it: a `power.on` (SIMPL+ `Power_On`, Crestron Home `PowerOn`, Global Scripter and GCP `Power` `On`, Q-SYS `PowerOn`) sent within 6 s of the driver's own `power.off` waits until the 6 s are up. If the Apple TV hasn't woken 6 s after the wake, the driver sends it once more.

If it still stays asleep:

1. Check that the sleep came from this driver. A sleep from the Siri Remote, the Home app or another controller doesn't start the wait, so wait a few seconds yourself.
2. Wait until the power state reads asleep (SIMPL+ `Is_Asleep` high, Q-SYS `PowerState` `asleep`, Global Scripter and GCP `Power` `Asleep`), then send `power.on` again.

The driver reads the power state when it connects, so the power state is current from the start on tvOS 27. tvOS 26.5 may not answer that request, and then the power state stays unknown until the Apple TV's next power event.

### Wrong or garbled speaker name

The speaker list is built in this order: the pasted `Speakers` string first, then the speakers the Apple TV reports, then the scan. Each speaker is listed once, by its UID, and the first name found for it wins. So a name in the pasted string always replaces the name the Apple TV reports.

1. **Rename it in the string.** In `Kitchen=<uid>;`, everything before the last `=` is the name, so you can type any name you like. Keep the UID as it is.
2. **Characters above U+00FF** show as `?` on SIMPL+, because a SIMPL serial signal cannot carry them. Use plain letters in the pasted name. A Unicode space such as U+00A0 comes out as a plain space. Curly quotes, dashes, `…` and `•` come out as `'`, `"`, `-`, `...` and `*`, so `Rob’s HomePod` reads `Rob's HomePod`. Zero-width characters are dropped.
3. **Odd characters in the PC tool's output.** The tool writes UTF-8 whatever the console code page is. Use a console that shows UTF-8, or open the bundle file in a text editor.
4. **`;` or `=` in a speaker's own name** become spaces in the PC tool's string, because they separate the entries.
5. **An entry is missing.** The PC tool warns when the string is over 255 characters. Paste only the entries that fit. On Q-SYS an entry with no `=` or no value is skipped, and `StatusText` shows "Speakers property: entry skipped".

The [Speakers string section](pairing.md#the-speakers-string) of the pairing guide has the format and the setting name on each platform.

### The Apple TV wakes the TV on reboot

With Monitor on (the default), the driver connects as soon as the program starts, after a random wait of 0 to 10 s, and again after a network drop. That connect may wake a sleeping Apple TV and, through HDMI-CEC, the TV and the receiver. Which connect step wakes it is unmeasured (H-1).

If the room cannot accept a wake at 3 a.m. after a power cut, turn Monitor off:

| Platform | Setting |
|---|---|
| SIMPL+ | Set the `Monitor_Default` parameter to `0`. You can also wire the `Monitor` input to a room-on signal |
| SIMPL# Pro | `AppleTvConfig.Monitor = false` |
| Crestron Home, AV Framework | Set the `Monitor` attribute off |
| Global Scripter | `Monitor=False` in the constructor. A `Set('Monitor', 'Off')` is not saved across a restart |
| GCP | Send `Monitor` `Off` at every program start |
| Q-SYS | Switch **Monitor** on the Setup page off. It is saved with the design |

With Monitor off, the driver connects only to carry a command and disconnects 5 minutes after the Apple TV reports that it is asleep. Feedback is live only while it is connected.
