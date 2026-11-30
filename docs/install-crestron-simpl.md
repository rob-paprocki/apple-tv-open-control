# Install on Crestron SIMPL Windows and SIMPL# Pro

This guide takes you from a new Apple TV to a working program on a Crestron 4-Series processor. One library file serves two ways of programming:

| Route | Files you use | Who it is for |
|---|---|---|
| SIMPL+ module in SIMPL Windows | `Apple TV Open Control v1.0.usp` and `AppleTvOpenControl.clz` | SIMPL Windows programmers |
| SIMPL# Pro class `AppleTvDevice` | `AppleTvOpenControl.clz` (the `AppleTvOpenControl.dll` inside it) | C# programmers writing a SIMPL# Pro program |

One module, or one `AppleTvDevice` object, drives one Apple TV. Every signal, with its type and values, is in the [SIMPL reference](reference/crestron-simpl.md). That page also documents the SIMPL# Pro API.

Where this stands: the module compiles with the SIMPL+ compiler (SPlusCC) and the library passes its test suite on a PC. It has also run on an RMC4 (firmware 2.8006) against a real Apple TV: power, navigation, now playing and album art worked from a browser XPanel. It has also run with a physical TSW-1070 panel. [Ship status](ship-status.md) has the details. The formal H-10 checks, such as the power cycle and the cable pull, haven't run yet. Each untested part carries its H-number here and in [Limits and unverified parts](#limits-and-unverified-parts).

## What it looks like

An RMC4 runs the module here, driven by a demo panel in Crestron Virtual Panel, with the Apple TV's HDMI output beside it. Pair drops the connection and the TV shows a PIN to type on the panel's keypad. The recording cancels there, and the module returns to Ready on its stored pairing.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/simpl-demo-dark.gif">
  <img alt="Pair on the panel's Setup page puts a PIN on the TV, and Cancel returns the module to Ready" src="images/simpl-demo-light.gif">
</picture>

The Now Playing page shows the title, artist, album, app and cover art from the module's outputs, and the Remote page lights the buttons from the module's feedback.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/simpl-now-playing-dark.png">
  <img alt="The Now Playing page with cover art, track details and the Available Now lights" src="images/simpl-now-playing-light.png" width="400">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/simpl-remote-dark.png">
  <img alt="The Remote page with power, the direction pad, transport and more keys" src="images/simpl-remote-light.png" width="400">
</picture>

## Before you start

### What you need

| Item | Version | Notes |
|---|---|---|
| Crestron processor | 4-Series (CP4, CP4N, CP4-R, RMC4) | The module compiles for series 4 only. 3-Series is not supported. A VC-4 room is supported in principle but untested; see the VC-4 row in [Limits and unverified parts](#limits-and-unverified-parts). The design was researched against 4-Series firmware 2.8003.00049, which runs Mono 6.12.0.107. Other firmware is untested. |
| SIMPL Windows and the SIMPL+ compiler | A release that compiles SIMPL+ for series 4 with a SIMPL# library (`#USER_SIMPLSHARP_LIBRARY`) | The compiler is `C:\Program Files (x86)\Crestron\Simpl\SPlusCC.exe` in a default install. |
| .NET Compact Framework 3.5 | On the PC that compiles the module | Without it, SPlusCC crashes on every module, this one included. See [Install the .NET Compact Framework 3.5](#install-the-net-compact-framework-35). |
| Apple TV | tvOS 15 or later | Below tvOS 15 the module stops with error 8. `Last_Error$` reads `Update tvOS (15 or later required): this Apple TV reports <version>`. The module reads the version from the discovery answer, so it can only catch an old tvOS when discovery works (see [Network ports and firewall](#network-ports-and-firewall)). |
| A Windows PC for pairing | Python 3.11 or later | Runs the PC pairing tool `tools/pairing/atvoc_pair.py`. It needs nothing outside the Python standard library. |
| The two files | `AppleTvOpenControl.clz` and `Apple TV Open Control v1.0.usp` | From `apple-tv-open-control-1.0.0-crestron-simpl.zip` on the [1.0.0 release](https://github.com/rob-paprocki/apple-tv-open-control/releases/tag/v1.0.0). |

### Network ports and firewall

The processor opens every connection to the Apple TV. The Apple TV never connects to the processor. The one port the module listens on is the artwork server's (`Artwork_Port`, 8099 by default), which panels use to load the album art. With `Artwork_Cws` 1, a browser XPanel loads the album art from the processor's own HTTPS web server instead, on the port it already serves.

| From | To | Protocol and port | What it carries | When |
|---|---|---|---|---|
| Processor | Apple TV | UDP 5353, sent from a random high source port | A direct DNS-SD query that finds the Companion port, the AirPlay port, the tvOS version, the device name and the model | Before each connect, whatever the port parameters say: up to two tries, 1 second apart |
| Processor | Apple TV | TCP, the Companion port | Control: keys, power, apps, keyboard, power state | Held open while Monitor is on |
| Processor | Apple TV | TCP 7000 (`AirPlay_Port`) | The AirPlay control channel for now playing | While the Apple TV is awake, `Now_Playing` is 1 and an AirPlay credential is loaded |
| Processor | Apple TV | TCP, two more ports the Apple TV assigns at setup | Now-playing events and data | Same as the line above |
| Processor | Each speaker given by address, UDP 5353 | One DNS-SD query per `Name=host` entry in `Speakers` or in the credential file's speaker list, sent from a random high source port | Finding that speaker's ID | On `Out_Refresh`, and when an `Out_*` command names a speaker whose address has not been queried yet. `Speaker_Scan` does not change this. |
| Processor | 224.0.0.251, UDP 5353 | One speaker query, sent from a random high source port | Finding AirPlay speakers | Only when `Speaker_Scan` is 1 and `Out_Refresh` is pulsed |
| Processor | The artwork host | HTTP or HTTPS | An artwork download, 10-second timeout | Only when `Artwork` is 1 and the app gives an artwork URL |
| Panel | Processor | TCP 8099 (`Artwork_Port`), HTTP | The album art at `Artwork_Local_URL$` | When `Artwork` is 1 and `Artwork_Port` is not 0. The 4-Series firewall lets it in with no setup |
| Browser XPanel | Processor | TCP 443, HTTPS, the processor's web server | The album art at `Artwork_Cws_Path$`, behind the processor's web login | When `Artwork` and `Artwork_Cws` are 1 |

The Apple TV chooses its Companion port. The PC tool's `discover` command prints it as `companion=<port>`.

What this means for the network:

- A firewall between the processor and the Apple TV must let the processor open any TCP port on the Apple TV, and must pass UDP 5353 to the Apple TV and its replies back. The Companion, event and data ports are not fixed numbers.
- Keep the processor and the Apple TV on the same subnet. The Apple TV ignores a discovery query from another subnet. If they must be on different subnets, set `Companion_Port` to the port the PC tool reports. Whether that port stays the same across Apple TV reboots and tvOS updates is unverified (H-4).
- How the module picks a port: a port from a discovery answer always wins. With no answer after the two tries (about 2 seconds), it uses `Companion_Port` (or `AirPlay_Port`) when that is not 0, and after that the port saved in the credential file from an earlier answer. Error 6 appears only when all three are missing.
- Across subnets, some values never arrive, because they come only from the discovery answer. `Tvos_Version$` stays empty, and the module cannot catch a tvOS older than 15 before it connects. `Device_Name$` and `Model$` fill in later from the now-playing connection, if that connection comes up.
- Each Apple TV uses up to four TCP sockets (Companion plus three AirPlay) and up to two short-lived UDP sockets (one for discovery, one for the speaker queries).

### Set up the Apple TV

1. On the Apple TV, open Settings > AirPlay and HomeKit > Allow Access and choose **Everyone on the Same Network**. With "Everyone in Your Home" the now-playing connection fails with error 2 (`Set Allow Access to Everyone on the Same Network`).
2. Give the Apple TV a fixed address: a DHCP reservation or a static IP. The module connects to the `Host` you set and does not follow an address change.
3. Decide whether the Apple TV may control the display and the receiver. It passes `Volume_Up`, `Volume_Down` and power on through HDMI-CEC or IR, so waking the Apple TV can turn them on too.

<!-- SCREENSHOT: Apple TV Settings > AirPlay and HomeKit with Allow Access set to Everyone on the Same Network -->

## Pair

Pairing creates two credentials. The Companion credential carries control. The AirPlay credential carries now playing (titles, play state, position, artwork) and the speaker controls. Without a Companion credential the module connects to nothing and reports error 14 (`No credential: pair or import one`). Without an AirPlay credential, control works and the now-playing outputs stay empty.

You can pair from a PC (path A, recommended) or on the processor itself (path B). Path B is unverified on Crestron hardware (H-10, with the timing in H-6). The full pairing guide is [docs/pairing.md](pairing.md).

### Path A: pair with the PC pairing tool

Run these on a PC on the same network as the Apple TV, from the unzipped pairing-tool zip (the tool needs its `tools/pairing/` and `core/python/` folders side by side).

1. Find the Apple TV:

   ```
   python tools/pairing/atvoc_pair.py discover
   ```

   Each line reads `<address>  <model>  companion=<port> airplay=<port> osvers=<tvOS version>`. Indented lines under a device explain anything that stops pairing. Write down the address and the Companion port.

2. Pair both protocols and save a bundle file. Replace the address and the file name with your own:

   ```
   python tools/pairing/atvoc_pair.py pair --host 192.168.100.50 --out living-room.json
   ```

   The TV shows a PIN. Type it at the prompt within about 25 seconds, because the Apple TV closes a quiet Companion connection after about 30 seconds. A second PIN follows for AirPlay. The tool checks each credential with a Pair-Verify before it finishes. When it is done it prints the `Companion: ATVC1....` and `AirPlay: ATVA1....` lines on screen, so the secret strings are visible from this step on.

   Two cases to know:

   | What happens | What the tool says | Exit code | What to do |
   |---|---|---|---|
   | The file already exists, for example on a second try after a missed PIN | `exists: living-room.json already exists (use --force to replace it)` | 2 | Add `--force` to replace the file, or pick a new name. |
   | Companion paired, then the AirPlay round failed | `The Companion credential is saved in living-room.json; run pair --airplay-only to add AirPlay.` | 3 | Run `python tools/pairing/atvoc_pair.py pair --airplay-only --out living-room.json`. It adds AirPlay to the same file. |

3. If you will use AirPlay speakers, add them to the bundle and print the speaker string:

   ```
   python tools/pairing/atvoc_pair.py speakers living-room.json
   ```

4. Print the compact credential strings:

   ```
   python tools/pairing/atvoc_pair.py export living-room.json --compact
   ```

   The output has a `Companion: ATVC1....` line, an `AirPlay: ATVA1....` line and, if you ran step 3, a `Speakers: ...` line. These are the same strings `pair` printed in step 2. A credential string is about 190 characters for a typical Apple TV, and the tool refuses to print one over 255.

The bundle file and the two strings are private keys, so treat everything `pair` and `export` print as secret ([Security](#security) says how).

Then put the credentials on the processor in one of two ways. Both are described in [Configure](#configure):

- paste the two strings into `Import_Credential$` once the program runs, or
- copy the bundle file to `\user\atvoc\<name>.json` on the processor.

### Path B: pair on the processor

Path B needs the module installed and running with `Host` set. Build a panel page with a button for `Pair_Start`, a button for `Pair_Cancel`, a text entry that sends to `Pair_PIN$`, and feedback for `PIN_Requested`, `Pairing_Busy`, `Paired_Companion`, `Paired_AirPlay` and `Last_Error$`.

1. Pulse `Pair_Start`. Any live connection to this Apple TV drops while pairing runs: `Connection_State` reads `0` (unconfigured) and `Connected` is low until pairing ends.
2. `PIN_Requested` goes high and the TV shows a PIN.
3. Send the PIN to `Pair_PIN$` within about 25 seconds. `PIN_Requested` goes low and `Pairing_Busy` goes high while the processor works. If the Apple TV sends no reply for 5 seconds after the PIN, pairing fails with error 7 (`Timed out`).
4. With `Now_Playing` at 1, a second round follows for AirPlay: `PIN_Requested` goes high again and the TV shows a new PIN. Send it to `Pair_PIN$` the same way. With `Now_Playing` at 0, only Companion is paired.
5. When pairing ends, `Paired_Companion` (and `Paired_AirPlay`) go high and the module connects. The credentials are saved to `\user\atvoc\<name>.json` as each round finishes.

Pulse `Pair_Cancel` to stop. A wrong PIN gives error 15 (`PIN rejected`); pulse `Pair_Start` and try again.

Some refusals change no output at all. `Error_Code`, `Error` and `Last_Error$` stay as they were, and the only sign is a console line at `Debug_Level` 1 or higher:

| You do this | Console line |
|---|---|
| `Pair_Start` while pairing runs, including while the module waits for a PIN | `pair.start rejected: Busy` |
| `Pair_Start` with `Host` empty | `pair.start rejected: NotAvailable` |
| `Pair_Start` after discovery reported a tvOS older than 15 | `pair.start rejected: TvosTooOld` |
| `Pair_Start` after discovery reported that pairing is disabled | `pair.start rejected: PairingDisabled` |
| Any other command after the PIN was sent, while `Pairing_Busy` is high | `<feature id> rejected: Busy` | `Pair_Start` always pairs Companion first, so to re-pair AirPlay alone use path A with `--airplay-only` (see [When you Update tvOS](#when-you-update-tvos)).

<!-- SCREENSHOT: a panel pairing page with Pair_Start, the PIN entry and the PIN_Requested and Paired_* feedback -->

## Install

### SIMPL+ module

1. **Get the two files.** Download `apple-tv-open-control-1.0.0-crestron-simpl.zip` from the [1.0.0 release](https://github.com/rob-paprocki/apple-tv-open-control/releases/tag/v1.0.0) and unzip it. It holds `AppleTvOpenControl.clz` and `Apple TV Open Control v1.0.usp`.

2. **Check that the `.usp` has CRLF line endings.** The `.usp` must have Windows line endings (CRLF) on every line. The compiler rejects a file with bare LF endings with `Error 1700, Line 1`, and a file with mixed endings fails too. The `.usp` in the 1.0.0 zip has CRLF endings, but an editor, a file share or git can change them. In PowerShell, from the folder that holds the file, check it:

   ```powershell
   $p = (Resolve-Path ".\Apple TV Open Control v1.0.usp").Path
   [regex]::IsMatch([IO.File]::ReadAllText($p), "(?<!`r)`n")
   ```

   `False` means every line ends in CRLF. If it prints `True`, at least one line has a bare LF. Convert the file:

   ```powershell
   $t = [IO.File]::ReadAllText($p) -replace "`r?`n", "`r`n"
   [IO.File]::WriteAllText($p, $t)
   ```

3. **Copy both files into the SIMPL+ user folder**, `C:\Users\Public\Documents\Crestron\SIMPL\Usrsplus`. That folder is the `UserSPlus` entry in `C:\Program Files (x86)\Crestron\Simpl\smpwin.ini`. The compiler looks for the `.clz` only there. With the `.clz` anywhere else, compiling fails with `Cannot find SIMPL# Library 'AppleTvOpenControl.clz' in the include path`.

4. **Compile the `.usp` for series 4.** This is the command that has been tested. Run it in PowerShell:

   ```powershell
   cd C:\Users\Public\Documents\Crestron\SIMPL\Usrsplus
   & "C:\Program Files (x86)\Crestron\Simpl\SPlusCC.exe" \rebuild "Apple TV Open Control v1.0.usp" \target series4
   ```

   You can also open `Apple TV Open Control v1.0.usp` from the `Usrsplus` folder in the SIMPL+ editor, set its compile target to 4-Series only, and compile there.

   A clean compile reports `Compiling for 4-Series Output: 'Apple TV Open Control v1.0.usp'...` and `Total Error(s): 0`. If SPlusCC stops with a `NullReferenceException` in `CSharpCompiler.CSCompilerManager.GetBCLPath()` (exit code `-1073741819` in PowerShell), the .NET Compact Framework 3.5 is missing. See the next section. The compiler writes `Apple TV Open Control v1.0.ush` and a `SPlsWork` folder beside the `.usp`. Leave them there, because SIMPL Windows uses them.

   <!-- SCREENSHOT: SIMPL+ editor compile target settings with only 4-Series ticked, and the compile output showing 0 errors -->

5. **Find the module in SIMPL Windows.** Open or restart SIMPL Windows so it reloads its module list. In the User Modules list, open the category **Apple TV Open Control**. The module is **Apple TV Open Control v1.0**. It appears only after step 4 has compiled it for series 4.

   <!-- SCREENSHOT: SIMPL Windows symbol library with User Modules > Apple TV Open Control > Apple TV Open Control v1.0 -->

6. **Add it to the program.** With a 4-Series processor in the configuration, for example the RMC4 planned for testing, drag the module into the logic. A VC-4 target should work the same way but is untested. Use one module per Apple TV.

7. **Set the parameters, wire the signals, compile and load** the program as usual. [Configure](#configure) lists every parameter, and [Worked examples](#worked-examples) shows the wiring for a remote and a now-playing page.

### Install the .NET Compact Framework 3.5

SPlusCC needs the .NET Compact Framework 3.5 to compile any module that runs on series 4. Without it, it crashes after the front end with a `NullReferenceException` in `CSharpCompiler.CSCompilerManager.GetBCLPath()` (exit code `-1073741819` in PowerShell, 139 in Git Bash). This was found on the build PC. Installing .NET Framework 3.5 or the .NET Framework 4.7.2 Developer Pack did not fix it.

1. Check whether it is installed. In PowerShell:

   ```powershell
   Test-Path 'HKLM:\SOFTWARE\WOW6432Node\Microsoft\.NETCompactFramework\v3.5.0.0'
   ```

   `True` means it is installed. Skip to the next section.
2. If it prints `False`, download and run `NETCFSetupv35.msi`. This is the file Crestron points users to:

   ```
   https://stolhcdn.blob.core.windows.net/olhblob/OLHContent/ProgramFiles/NETCFSetupv35.msi
   ```

   Do not rely on `DotNetCompactFrameWork_Install.exe` in `C:\Program Files (x86)\Crestron\Simpl`. Its download link is dead.
3. Run the check in step 1 again. It must print `True`. Then compile again.

### How the symbol is laid out

The module has 13 parameters, in this order: `Host`, `Instance_Name`, `Companion_Port`, `AirPlay_Port`, `Now_Playing`, `Skip_Seconds`, `Debug_Level`, `Monitor_Default`, `Artwork`, `Speakers`, `Speaker_Scan`, `Artwork_Port`, `Artwork_Cws`. SIMPL Windows draws parameter row 1 beside input row 1 and output row 1, and so on down. A parameter box covers the names of the input and output on its row.

The module opens its inputs and its outputs with one `_SKIP_` row per parameter, 13 of each. The layout is:

| Rows | Parameters column | Inputs column | Outputs column |
|---|---|---|---|
| 1 to 13 | `Host` to `Artwork_Cws`, one per row | `_SKIP_` (leave unconnected) | `_SKIP_` (leave unconnected) |
| 14 onward | none | `Power_On`, `Power_Off`, `Power_Toggle`, `Nav_Up` and the rest, in the order of the reference | `Connection_State`, `Connected`, `Now_Playing_Connected`, `Power_State` and the rest, in the `.usp` declaration order described below |

The inputs follow the order of the reference. The outputs do not. The symbol shows them in the order the `.usp` declares them. The outputs follow two rules:

- Every single (non-array) output comes first, in feature order. Each enum output is followed at once by its digital outputs, so `Is_Asleep`, `Is_Awake` and `Is_Screensaver` sit right after `Power_State`, and `Is_Idle` to `Is_Loading` right after `Play_State`. `App_Count` and `User_Count` sit just after `Keyboard_Text$`.
- The five array outputs come last, in this order: `App_List_Name$[1]` to `[48]`, `App_List_ID$[1]` to `[48]`, `User_List_Name$[1]` to `[12]`, `Out_Name$[1]` to `[16]` and `Out_Is_Selected[1]` to `[16]`.

Every parameter name and every signal name is then readable. A module built before the `_SKIP_` rows were added hides the names of the first 11 inputs (`Power_On` to `Guide`) and the first 11 outputs (`Connection_State` to `Can_Previous`) behind its parameter boxes. Those signals still work. Wire them by their position, or check a name by hovering over the pin.

<!-- SCREENSHOT: the module symbol in SIMPL Windows showing the 11 parameter rows beside the _SKIP_ rows and the first real signals on row 12 -->

SIMPL Windows shows integer parameter values with a `d` suffix (`7000d`) and string values in double quotes (`"192.168.100.50"`).

### SIMPL# Pro class

Use this route when you write the program in C#. It is unverified on a processor (H-10).

1. Take `AppleTvOpenControl.dll` out of `AppleTvOpenControl.clz` from the SIMPL zip. The `.clz` is a zip file, and the DLL is its main entry.
2. In your SIMPL# Pro project for 4-Series, add a reference to `AppleTvOpenControl.dll`.
3. Only the namespace `AppleTvOpenControl.SimplSharp` is public. Its types are `AppleTvDevice`, `AppleTvConfig`, `StateChangedEventArgs`, `ArtworkChangedEventArgs` and `OutputDeviceInfo`. It also holds the SIMPL+ adapter `AppleTvSimplPlus` and its three delegates `DigitalOutDelegate`, `AnalogOutDelegate` and `StringOutDelegate`, which a C# program does not need. The protocol code and BouncyCastle are merged in and internal, so they cannot clash with another copy of BouncyCastle in your program.
4. Create one `AppleTvDevice` per Apple TV in `InitializeSystem()` and call `Start()`. The [reference](reference/crestron-simpl.md#simpl-pro-api) has the full API and examples.

## Configure

### Parameters

The module reads its parameters once, when the program starts. To change one, edit it in SIMPL Windows, compile and load the program again.

| Parameter | Default | Values | Effect |
|---|---|---|---|
| `Host` | empty | IP address or host name, up to 64 characters | The Apple TV to control. Empty means the module stays unconfigured and pairing is refused. |
| `Instance_Name` | empty | Up to 32 characters, no path characters | The prefix of every log line and the name of the credential file. Use a short, unique name per module, such as `Living Room`. Empty becomes `AppleTv`. |
| `Companion_Port` | `0` | 0 to 65535 | The fallback Companion port. The module sends a discovery query before every connect, and a port from its answer always wins. This value is used only when no answer arrives, and 0 means no fallback (the module then tries the port saved from an earlier answer). Set the port that `discover` printed when the processor and the Apple TV are on different subnets. |
| `AirPlay_Port` | `7000` | 0 to 65535 | The fallback AirPlay control port, used the same way: a port from the discovery answer wins, and this value applies only when no answer arrives. |
| `Now_Playing` | `1` | 0 or 1 | 1 opens the AirPlay now-playing connection while the Apple TV is awake. 0 means Companion only: no titles, play state or artwork, `Seek_To`, shuffle, repeat and the speaker controls are refused as not available, `Stop` is sent as Pause, and `Pair_Start` pairs Companion only. |
| `Skip_Seconds` | `10` | Seconds | How far `Skip_Forward` and `Skip_Back` move when they go over Companion, which happens when the now-playing connection is down or `Now_Playing` is 0. While the now-playing connection is up, the skips go over AirPlay and move by the playing app's own skip interval, or 15 seconds when the app gives none. This value is then not used. See [Skips](reference/crestron-simpl.md#skips). |
| `Debug_Level` | `0` | 0 to 3 | Console logging: 0 errors only, 1 adds information lines, 2 adds debug lines, 3 adds wire lines (the first 64 bytes of each packet in hex, encrypted after setup). Errors (level 0) also go to the processor error log. Use 1 while commissioning. |
| `Monitor_Default` | `1` | 0 or 1 | Whether Monitor is on from program start, until the `Monitor` input first changes. See [Monitor](#monitor-and-waking-the-apple-tv). |
| `Artwork` | `1` | 0 or 1 | 1 downloads the artwork and saves it to a file whose path appears on `Artwork_File$`. The file is always named `.jpg`, but it holds the image bytes as received, which can be JPEG, PNG or GIF. 0 keeps only the URL on `Artwork_URL$`. |
| `Speakers` | empty | Up to 255 characters | The AirPlay speaker list as `Name=UID` or `Name=host` entries separated by `;`, pasted from the PC tool's `speakers` output. 255 characters hold about four entries with UUIDs. Empty means the module uses the speaker list in the credential file. Unverified (H-18). |
| `Speaker_Scan` | `0` | 0 or 1 | 1 lets `Out_Refresh` also send one speaker query on the network and add what answers within 3 seconds behind the pasted list. Off until H-18 shows the scan works on Crestron. |
| `Artwork_Port` | `8099` | 0 to 65535 | The port of the artwork server that panels load the album art from, through `Artwork_Local_URL$`. 0 turns the server off. Give each module its own port; a port that is taken leaves `Artwork_Local_URL$` empty and logs `artwork server: port <n> not available`. See [Artwork for panels](reference/crestron-simpl.md#artwork-for-panels). |
| `Artwork_Cws` | `0` | 0 or 1 | 1 also serves the album art through the processor's own HTTPS web server, behind its login, at the path on `Artwork_Cws_Path$`, for a web XPanel a browser loads over HTTPS. A TSW panel and Crestron Virtual Panel keep using `Artwork_Local_URL$`. Needs `Artwork` 1. See [A browser XPanel over HTTPS](reference/crestron-simpl.md#a-browser-xpanel-over-https). |

<!-- SCREENSHOT: the module's parameter fields in SIMPL Windows filled in for one Apple TV -->

### Load the credentials

Choose one of these. Both write the same file, `\user\atvoc\<name>.json`.

**Through `Import_Credential$`.** Send each compact string, as printed by `export --compact`, to `Import_Credential$` while the program runs. Send one string at a time, the `ATVC1.` string and the `ATVA1.` string. The prefix tells the module which protocol the string is for.

1. Put a temporary text entry on a panel page that sends to `Import_Credential$`, or a temporary string source in the program.
2. Send the `ATVC1.` string. The module saves it and `Paired_Companion` goes high. With Monitor on, the module connects at once. With Monitor off, it goes to idle (`Connection_State` `1`) and connects on the next command.
3. Send the `ATVA1.` string. `Paired_AirPlay` goes high and the now-playing connection opens while the Apple TV is awake.
4. Remove the temporary entry or string from the program, so the secret is not kept in the program file.

The module trims spaces from the string. A string that does not start with `ATVC1.` or `ATVA1.` is ignored, with the log line `Import_Credential$ refused: not an ATVC1. or ATVA1. credential string` at `Debug_Level` 1 or higher. A string with the right prefix and bad contents sets error 13 (`Credential invalid`). The longer pyatv credential form (about 275 characters) does not fit this input. Use the credential file for that form.

**Through the credential file.** Copy the PC tool's bundle file to the processor's `\user\atvoc\` folder by SFTP, renamed to the module's file name, then restart the program. The module reads the file when the program starts.

The file name comes from `Instance_Name`. Every character outside `A-Z`, `a-z`, `0-9`, `_` and `-` becomes `_`, the name is cut to 32 characters, and an empty name becomes `AppleTv`.

| `Instance_Name` | Credential file |
|---|---|
| `Living Room` | `\user\atvoc\Living_Room.json` |
| `Den/TV 2` | `\user\atvoc\Den_TV_2.json` |
| `Lobby-1` | `\user\atvoc\Lobby-1.json` |
| (empty) | `\user\atvoc\AppleTv.json` |

The module writes this file atomically: it writes `<name>.json.tmp`, then renames it. If a power cut leaves only the `.tmp` file, the module uses it at the next start. The file also holds a small `state` member, which is not secret. It has three values: `last_seen_asleep` (true or false), `companion_port` and `airplay_port` (the ports from the last discovery answer, 0 when none). Pairing or a credential import rewrites the file without the `state` member, and the module adds it back the next time one of those values changes. On a VC-4, where the `\user` folder of a room lands is unverified (H-10).

### Monitor and waking the Apple TV

Monitor decides whether the module stays connected.

| Monitor | What the module does |
|---|---|
| On (the default) | Connects at program start after a random delay of 0 to 10 seconds, stays connected and keeps feedback live. |
| Off | Connects only to carry a command, and disconnects 5 minutes after the Apple TV reports it is asleep. |

With Monitor on, a processor reboot, a program load or a reconnect after a network loss may wake the Apple TV and, through HDMI-CEC, the display and the receiver. Which connect step wakes it is still to be measured (H-1). If a wake at an odd hour is not acceptable in the room, turn Monitor off:

1. Set `Monitor_Default` to `0`.
2. Optionally wire the `Monitor` input to a room-on signal. High turns Monitor on, low turns it off.

`Monitor_Default` applies from program start until the `Monitor` input first changes. After that the input's level rules. An unwired SIMPL+ input reads low and never changes, so with `Monitor` unwired, `Monitor_Default` decides. That an input which starts low fires no change at program start is part of H-10.

### Speakers

To use AirPlay speakers (HomePods and others), paste the `Speakers` string from the PC tool's `speakers` command into the `Speakers` parameter, for example `Kitchen=<uid>;Patio=<uid>`. The entries appear first on `Out_Name$[1]` to `Out_Name$[16]`. Set `Out_Index` to a row number, then pulse `Out_Only`, `Out_Add` or `Out_Remove`, or set `Out_Volume_Set`. The whole speaker feature is unverified (H-18).

### SIMPL# Pro settings

`AppleTvConfig` carries the same settings as the parameters, with these defaults:

| Property | Type | Default | Same as parameter |
|---|---|---|---|
| `Host` | string | null | `Host` |
| `InstanceName` | string | null; the constructor's `name` argument replaces it | `Instance_Name` |
| `CompanionPort` | int | 0 | `Companion_Port` |
| `AirPlayPort` | int | 7000 | `AirPlay_Port` |
| `NowPlaying` | bool | true | `Now_Playing` |
| `SkipSeconds` | int | 10 | `Skip_Seconds` |
| `DebugLevel` | int | 0 | `Debug_Level` |
| `Monitor` | bool | true | `Monitor_Default` |
| `Artwork` | bool | true | `Artwork` |
| `Speakers` | string | null | `Speakers` |
| `SpeakerScan` | bool | false | `Speaker_Scan` |

The constructor copies the config, so a later change to your `AppleTvConfig` object has no effect. Set `AppleTvDevice.Monitor` to change Monitor while the program runs.

### Several Apple TVs on one processor

1. Add one module (or one `AppleTvDevice`) per Apple TV.
2. Give each a different `Instance_Name`. File names are compared without regard to case, after the character rule above, so `Living Room`, `living room` and `Living_Room` are the same name. A second module with a name already in use does not start, and the error log shows `Start failed: InvalidOperationException instance_name_in_use`.
3. Pair each Apple TV and load its credentials into its own module. Each module has its own file in `\user\atvoc\`.

Each instance waits a random 0 to 10 seconds before its first connect, and at most two connection handshakes run at a time across the whole program. Four Apple TVs on one processor have not been measured (H-15).

## Check it works

Set `Debug_Level` to `1` for these checks and watch the processor console (for example the Text Console in Crestron Toolbox). Log lines start with the instance name in brackets, then a letter for the level: `E` error, `I` information, `D` debug, `W` wire.

1. Load the program. Within about 10 seconds the console shows `[Living_Room] I self-check ok`. A `self-check failed:` line means the library's crypto check failed on this processor. Report it with the text. Both lines are information lines, so they appear only with `Debug_Level` at 1 or higher, and never in the processor error log.
2. `Connection_State` moves through `2` (resolving), `3` (connecting), `4` (verifying) and `5` (session) to `6` (ready). `Connected` goes high and `Status$` reads `ready`.
3. `Device_Name$`, `Model$` and `Tvos_Version$` fill in from the discovery answer. `OS_Build$` fills in once the now-playing connection is up, so it stays empty with `Now_Playing` at 0 or without an AirPlay credential. `Power_State` reads `2` (awake) and `Is_Awake` is high when the Apple TV is on. The power state is read as the connection opens, so it is right from the start.
4. Press `Nav_Up`, `Nav_Down` and `Select`. The focus on the TV moves.
5. Start something playing. `Now_Playing_Connected` is high, `Title$` and `App_Name$` fill in, `Play_State` reads `1` and `Is_Playing` is high. `Position` counts up once a second and `Progress` rises toward 65535.
6. Pulse `Power_Off`. `Is_Asleep` goes high and the now-playing outputs clear. Then pulse `Power_On`. Within 6 s of `Power_Off` the module waits until the 6 s are up before it sends the wake, so `Is_Awake` can take a few seconds.
7. `Error` stays low and `Error_Code` reads `0`.

The connection states:

| `Connection_State` | Name | Meaning |
|---|---|---|
| 0 | unconfigured | No `Host` or no Companion credential |
| 1 | idle | Monitor is off and no command is waiting |
| 2 | resolving | Sending the discovery query |
| 3 | connecting | Opening the Companion connection |
| 4 | verifying | Proving the credential (Pair-Verify) |
| 5 | session | Starting the session |
| 6 | ready | Connected; commands go straight out |
| 7 | standby | The Apple TV closed the connection while asleep; the module waits for a command or a Monitor rising edge |
| 8 | backoff | The connection dropped while the Apple TV was awake; the module retries |
| 9 | auth_failed | Three authentication failures in a row: re-pair |
| 10 | unsupported | The discovery answer reported a tvOS older than 15. A command or a `Monitor` rising edge starts discovery again. |

### Wake, sleep, reboot and network loss

| Event | What the module does | What you see |
|---|---|---|
| Program start or processor reboot, Monitor on | Waits 0 to 10 seconds, then connects. This may wake the Apple TV and its display (H-1). | `Connection_State` reaches `6`. `Power_State` is filled in at connect. |
| Program start, Monitor off | Opens nothing until a command arrives. | `Connection_State` `1` |
| The Apple TV goes to sleep | Closes the now-playing connection and keeps it closed. Clears the now-playing outputs, so a panel never shows a stale title. | `Is_Asleep` high, `Now_Playing_Connected` low. If tvOS keeps the Companion socket open while asleep, `Connected` stays high. If tvOS closes it, `Connection_State` becomes `7` (standby). Which one tvOS does is H-2. |
| In standby | Sends nothing to the sleeping Apple TV. Reconnects only on a command or a Monitor rising edge. | An Apple TV woken with its own remote still shows standby until one of those happens. |
| `Power_On` | Connects if needed, which can wake the Apple TV, then sends Wake. | `Is_Awake` high, then now playing returns. |
| Any other command while disconnected | Queues the command, connects, and sends it. A command means the user accepts the wake. | The command runs after the connect. |
| The Apple TV wakes while connected | Reopens the now-playing connection. | `Now_Playing_Connected` high |
| Network loss or Apple TV reboot while awake | One immediate retry, then retries after 1 second, doubling to 60 seconds, with 20 % jitter. A command whose bytes never left is sent once after the reconnect. A command that was sent and timed out is not sent again, so a press is never doubled. | `Connection_State` `8`, `Connected` low, then back to `6`. How long a pulled cable takes to show is unmeasured (H-10). |
| Now-playing connection lost while awake | Retries that connection alone with the same timing. Control keeps working. | `Now_Playing_Connected` low, then high |
| Three authentication failures in a row | Stops retrying. | `Connection_State` `9`, error 4 (`Re-pair needed`). Commands are refused until you pair again or import new credentials. |
| Program stop | Releases any held key and closes every connection. | |

### When you Update tvOS

A major tvOS upgrade can reset AirPlay permissions and require AirPlay pairing again.

1. After the update, check Settings > AirPlay and HomeKit > Allow Access again. It must be **Everyone on the Same Network**.
2. If `Now_Playing_Connected` stays low while the Apple TV is awake, and `Error_Code` shows 3 (`Authentication failed`) or 2 (Allow Access), re-pair AirPlay alone from the PC:

   ```
   python tools/pairing/atvoc_pair.py pair --airplay-only --out living-room.json
   python tools/pairing/atvoc_pair.py export living-room.json --compact
   ```

   Point `--out` at the bundle file you made when you first paired. `--airplay-only` adds the AirPlay credential to that file and reads the address from it, so `--host` is not needed. With a new file name it stops with `bad_bundle: --airplay-only adds to a bundle that already holds a Companion credential; run pair first` (exit code 1).

   Send the new `ATVA1.` string to `Import_Credential$`. The module restarts its now-playing connection with it.
3. If control fails too and `Connection_State` reads `9`, pair both protocols again (path A or path B in [Pair](#pair)).
4. If you set `Companion_Port` by hand, run `discover` again and update it if the port changed (H-4).

This library already sets the request that tvOS 27 needs before it sends now-playing updates, so tvOS 27 needs no setting on your side.

## Limits and unverified parts

These named hardware tests decide what is still open.

| H-n | What is open on this platform |
|---|---|
| H-1 | Which connect step wakes a sleeping Apple TV and its display. If connecting wakes it, a rule that skips the start-up connect for an Apple TV last seen asleep gets turned on. |
| H-2 | Whether tvOS keeps the Companion socket open during sleep, which decides how often you see standby. |
| H-4 | Whether the Companion port stays the same across Apple TV reboots and tvOS updates (matters when you set `Companion_Port` by hand). |
| H-6 | How long on-processor pairing takes on a 4-Series processor (path B). It is planned on the RMC4. |
| H-10 | The 4-Series runtime: the `.clz` loads under Mono, the crypto self-check, TCP keepalive and UDP, the thread SIMPL+ callbacks run on, the longest string a serial signal and `STRING_INPUT` carry, that a low input fires no change at start, the cable pull, and the `\user` credential file across a power cycle. All of it is planned on the RMC4, the cable pull and the power cycle included. |
| H-15 | Four Apple TVs on one processor. |
| H-17 | Control of content a phone casts to the Apple TV with AirPlay, and the `AirPlay_Active` and `Sender_App$` outputs. |
| H-18 | AirPlay speakers: the `Speakers` list, `Speaker_Scan` and every `Out_*` signal. |

Other limits:

| Area | Limit |
|---|---|
| Artwork on a panel | Load `Artwork_URL$` when it is set, else `Artwork_Local_URL$`, the module's own artwork server with an access key (see [Artwork for panels](reference/crestron-simpl.md#artwork-for-panels)). Both are blank when there is no picture. `Artwork_File$` gives the processor path of the saved image, `\user\atvoc\<name>-artwork.jpg`, for a program that reads the file itself; a panel can't open it, because the processor's web server asks for a login. The name always ends in `.jpg`, but the file holds the bytes as received, which can be PNG or GIF. `Artwork_URL$` is blank when the URL is longer than 255 characters. Images over 512 KB (524,288 bytes) are not saved (`Artwork_State` 4). A browser web XPanel served over HTTPS blocks the `http://` server URL, so it shows only `Artwork_URL$` pictures. |
| Captions | `Captions_On` and `Captions_Off` go out without a value field, because the field is not yet known. `Captions_Are_On` keeps its value until hardware testing confirms the field. |
| Active app | `Active_App_Index` is the playing app's row in the app list, counted from 1, so `App_List_Name$[Active_App_Index]` names it. It reads 0 until `Refresh_Apps` has filled the list, and 0 for an app that isn't in the list. An app past row 48 gets its real row number, which has no `App_List_Name$` slot. |
| Text | Unicode spaces such as U+00A0 arrive as plain spaces. Curly quotes and primes arrive as `'` or `"`, dashes and the minus sign as `-`, the ellipsis `…` as `...` and the bullet `•` as `*`, so `Rob’s Apple TV` reads `Rob's Apple TV`. Soft hyphens and zero-width characters are dropped. Any other character above U+00FF arrives as `?`. Every text output is cut at 255 characters, counted after those changes. Accented letters up to U+00FF, such as `é`, arrive as one byte each (0xE9), which the SIMPL Debugger shows as `\xE9`. Whether a panel draws those bytes correctly is not verified. |
| Lists | The app list has 48 slots, the user list 12 and the speaker list 16. |
| VC-4 | Supported in principle, but untested. A VC-4 room can't test the cable pull or the power cycle, so those are planned on the RMC4. If the room ignores the module, the only sign is an entry in the room's error log, so read the log after the first load. |
| `.clz` contents | The released `.clz` has two entries, `AppleTvOpenControl.dll` and `ProgramInfo.config`. The `.clz` that the Crestron SDK build targets make also holds `SimplSharpData.dat`, `SimplSharpData.dat.der` and `SimplSharpDataEx.dat`. SPlusCC compiles without them. Whether SIMPL Windows or a processor needs them is not tested (H-10). |

The table below is generated from the feature registry the drivers are built from. It lists every feature of the two surfaces that is not plainly supported: **Y?** works in the library but is unverified on this platform, **C** has no surface here, and a **Y** row is an AirPlay cast control that waits on H-17. The H-n cell is empty on the `np.airplay_active` and `np.sender_app` rows, which wait on H-17, and on the `speakers` rows, which wait on H-18.

<!-- BEGIN GENERATED limits -->
| Surface | Feature | Name | Support | Reason | H-n |
|---|---|---|---|---|---|
| sharp | out.refresh | OutRefresh | Y? | re-reads the Apple TV group; also scans when the speaker scan setting is on | H-18 |
| sharp | out.only | OutOnly | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| sharp | out.add | OutAdd | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| sharp | out.remove | OutRemove | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| sharp | out.volume_set | OutVolumeSet | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| sharp | np.airplay_active | NpAirplayActive | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| sharp | np.sender_app | NpSenderApp | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| sharp | np.artwork_local_url | - | C | no surface |  |
| sharp | np.artwork_cws_path | - | C | no surface |  |
| sharp | np.artwork_image_url | - | C | no surface |  |
| sharp | out.count | OutCount | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| sharp | out.name | OutName | Y? | pasted entries first, scan results behind; selection only from the Apple TV group report (DC-38) | H-18 |
| sharp | out.selected | OutSelected | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| sharp | out.volume | OutVolume | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| sharp | out.status | OutStatus | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| sharp | speaker_scan | SpeakerScan | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| sharp | speakers | Speakers | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| sharp | transport.play | TransportPlay | Y | AirPlay cast control unverified (A-8) | H-17 |
| sharp | transport.pause | TransportPause | Y | AirPlay cast control unverified (A-8) | H-17 |
| sharp | transport.play_pause | TransportPlayPause | Y | AirPlay cast control unverified (A-8) | H-17 |
| sharp | transport.stop | TransportStop | Y | AirPlay cast control unverified (A-8) | H-17 |
| sharp | transport.next | TransportNext | Y | AirPlay cast control unverified (A-8) | H-17 |
| sharp | transport.previous | TransportPrevious | Y | AirPlay cast control unverified (A-8) | H-17 |
| sharp | transport.skip_forward | TransportSkipForward | Y | AirPlay cast control unverified (A-8) | H-17 |
| sharp | transport.skip_back | TransportSkipBack | Y | AirPlay cast control unverified (A-8) | H-17 |
| sharp | transport.skip | TransportSkip | Y | AirPlay cast control unverified (A-8) | H-17 |
| sharp | transport.seek | TransportSeek | Y | AirPlay cast control unverified (A-8) | H-17 |
| splus | transport.skip | - | C | no surface |  |
| splus | out.refresh | Out_Refresh | Y? | re-reads the Apple TV group; also scans when the speaker scan setting is on | H-18 |
| splus | out.only | Out_Only | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| splus | out.add | Out_Add | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| splus | out.remove | Out_Remove | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| splus | out.volume_set | Out_Volume_Set\|Out_Index | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| splus | conn.tunnel_state | - | C | no surface |  |
| splus | np.airplay_active | AirPlay_Active | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| splus | np.sender_app | Sender_App$ | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| splus | np.artwork_local_url | Artwork_Local_URL$ | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| splus | np.artwork_cws_path | Artwork_Cws_Path$ | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| splus | np.artwork_bytes | - | C | no surface |  |
| splus | np.artwork_image_url | - | C | no surface |  |
| splus | out.count | Out_Count | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| splus | out.name | Out_Name$ | Y? | pasted entries first, scan results behind; selection only from the Apple TV group report (DC-38) | H-18 |
| splus | out.selected | Out_Is_Selected | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| splus | out.volume | Out_Volume | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| splus | out.status | Out_Status | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| splus | speaker_scan | Speaker_Scan | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| splus | speakers | Speakers | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| splus | transport.play | Play | Y | AirPlay cast control unverified (A-8) | H-17 |
| splus | transport.pause | Pause | Y | AirPlay cast control unverified (A-8) | H-17 |
| splus | transport.play_pause | Play_Pause | Y | AirPlay cast control unverified (A-8) | H-17 |
| splus | transport.stop | Stop | Y | AirPlay cast control unverified (A-8) | H-17 |
| splus | transport.next | Next | Y | AirPlay cast control unverified (A-8) | H-17 |
| splus | transport.previous | Previous | Y | AirPlay cast control unverified (A-8) | H-17 |
| splus | transport.skip_forward | Skip_Forward | Y | AirPlay cast control unverified (A-8) | H-17 |
| splus | transport.skip_back | Skip_Back | Y | AirPlay cast control unverified (A-8) | H-17 |
| splus | transport.seek | Seek_To | Y | AirPlay cast control unverified (A-8) | H-17 |
<!-- END GENERATED limits -->

## If something fails

Set `Debug_Level` to 1 or 2 and read the console first. A refused command is logged as `<feature id> rejected: <reason>`, for example `transport.seek rejected: NotAvailable`. The error numbers below are the values of `Error_Code`. `Last_Error$` keeps the text of the most recent error until the connection reaches Ready, then goes blank.

### Compiling and loading

| Symptom | Cause | Fix |
|---|---|---|
| The compiler stops at `Error 1700, Line 1` | The `.usp` has LF or mixed line endings | Convert it to CRLF with the PowerShell lines in [Install](#install) step 2 and compile again. |
| SPlusCC crashes with `NullReferenceException` in `CSharpCompiler.CSCompilerManager.GetBCLPath()`, exit code `-1073741819` | The .NET Compact Framework 3.5 is missing on the PC | Install it as in [Install the .NET Compact Framework 3.5](#install-the-net-compact-framework-35). |
| `Cannot find SIMPL# Library 'AppleTvOpenControl.clz' in the include path` | The `.clz` is not in the SIMPL+ user folder | Copy `AppleTvOpenControl.clz` into `C:\Users\Public\Documents\Crestron\SIMPL\Usrsplus`, beside the `.usp`. |
| The module is missing from User Modules | It was not compiled for series 4, or it is not in `Usrsplus` | Compile it for series 4 from `Usrsplus` and reopen SIMPL Windows. |
| Parameter boxes cover the first 11 input and output names | A module built before the `_SKIP_` rows | The signals still work. Wire by position, or use a module built with the `_SKIP_` rows. |
| The program loads, but the module does nothing and logs nothing | The processor ignored the library | Read the processor's error log (on a VC-4, the room's) for a module-ignored entry and report it (H-10). |
| `Start failed: InvalidOperationException instance_name_in_use` in the error log | Two modules share an `Instance_Name` after the file-name rule | Give each module a different name. |
| A `self-check failed:` line at program start | The crypto self-check failed on this processor | Report the full line. Do not use the module on that processor until it is resolved. The line is an information line: set `Debug_Level` to 1 or higher to see it. At 0 a failed self-check prints nothing, and it never goes to the processor error log. |

### Connecting and pairing

| Symptom | Cause | Fix |
|---|---|---|
| `Connection_State` stays `0`, error 14 `No credential: pair or import one` | No Companion credential, `Host` is empty, or the credential file has the wrong name | Set `Host`. Import the `ATVC1.` string, or check the file name against the table in [Load the credentials](#load-the-credentials) and restart the program. |
| Error 13 `Credential invalid` | The string was cut short or mistyped, or the file is damaged | Copy the whole string again from `export --compact`. If the file is damaged, pair again. |
| `Import_Credential$ refused: not an ATVC1. or ATVA1. credential string` | The string has no compact prefix (for example the pyatv form) | Send the compact string from `export --compact`, or copy the bundle file to `\user\atvoc\`. |
| Error 2 `Set Allow Access to Everyone on the Same Network` | The Apple TV's Allow Access setting is wrong | Set Settings > AirPlay and HomeKit > Allow Access to Everyone on the Same Network, then toggle `Monitor` or load the program again. |
| Error 1 `Apple TV has pairing disabled` | The Apple TV reports that it does not accept pairing | Check the Apple TV's settings and restrictions, then run `discover` on the PC: it explains the state in words. |
| Error 15 `PIN rejected` | Wrong PIN, or the PIN came too late | Pulse `Pair_Start` again and send the PIN within about 25 seconds. |
| `pair.start rejected: Busy` or `<feature id> rejected: Busy` in the console, and no error output changes | `Pair_Start` while pairing runs, or a command after the PIN was sent | Wait for pairing to end, or pulse `Pair_Cancel`. `Error_Code` never reads 17 on this module. |
| Error 8, `Last_Error$` reads `Update tvOS (15 or later required): this Apple TV reports <version>` | The discovery answer reported a tvOS older than 15 | Update tvOS on the Apple TV, then send any command or pulse `Monitor` low then high. |
| Error 6 `Port unknown: set the port or enable discovery` | The discovery query got no answer, `Companion_Port` is 0 and no port was saved from an earlier answer; usual when the processor is on another subnet | Set `Companion_Port` to the port `discover` prints, or put both on the same subnet. |
| Error 5 `Apple TV unreachable`, `Connection_State` cycles through `8` | Network path, wrong `Host`, or the Apple TV is off the network | Ping the Apple TV from the processor, check `Host`, check the firewall rules in [Network ports and firewall](#network-ports-and-firewall). |
| `Connection_State` `9`, error 4 `Re-pair needed` | Three authentication failures in a row, often after a tvOS update or a reset of the Apple TV | Pair again (see [When you Update tvOS](#when-you-update-tvos)). |
| `Connection_State` `7` while the TV is on | The Apple TV was woken with its own remote while the module was in standby | Send any command or pulse `Monitor` low then high. The module does not probe a sleeping Apple TV. |
| The Apple TV and the display turn on when the processor reboots | Monitor is on, and the start-up connect wakes the Apple TV | Set `Monitor_Default` to 0 (see [Monitor](#monitor-and-waking-the-apple-tv)). |

### Control and feedback

| Symptom | Cause | Fix |
|---|---|---|
| `Power_On` takes about 6 s right after `Power_Off` | The module holds the wake until 6 s after its `Power_Off`, because the Apple TV ignores an earlier one | Nothing to do. If the Apple TV still doesn't wake, see [Power on ignored right after power off](troubleshooting.md#power-on-ignored-right-after-power-off). |
| `Volume_Up` and `Volume_Down` do nothing | The Apple TV sends volume to the TV or receiver over HDMI-CEC or IR, and that is not set up | Set up the Apple TV's volume control for the TV or receiver, or control the receiver directly. |
| A held arrow stops after 10 seconds | The 10-second guard released the key | Expected. Release and press again for a long hold. |
| A button press before program start did nothing | Inputs that arrive before the module starts are dropped (only `Monitor` is kept) | Press again once `Connection_State` is `6`. |
| `Seek_To`, `Set_Shuffle`, `Set_Repeat` do nothing; `rejected: NotAvailable` in the log | The now-playing connection is down, or `Now_Playing` is 0 | Check `Now_Playing_Connected`. Load an AirPlay credential and set `Now_Playing` to 1. |
| Titles and play state stay empty | `Now_Playing` is 0, no AirPlay credential, the Apple TV is asleep, or the app sends nothing | Check `Paired_AirPlay` and `Now_Playing_Connected`. |
| `Position`, `Duration` or `Remaining` read 0 while something plays | The Apple TV did not report the time (common for content cast from a phone). Unknown time reads 0 on SIMPL+. | Nothing to fix. Hide the time display when `Duration` is 0. |
| Titles show `?` in place of letters | Characters above U+00FF are replaced, unless they are curly quotes, dashes, `…` or `•`, which get plain stand-ins | A SIMPL serial signal cannot carry them. Letters from other scripts and emoji always show as `?`. |
| The SIMPL Debugger shows `\xE9` or a similar escape in a name | The name has an accented letter up to U+00FF, sent as its one byte | Nothing to fix; the Debugger writes bytes above 0x7F that way. |
| `Artwork_File$` stays empty | `Artwork` is 0, the app sent only a URL that the processor cannot reach, the image is over 512 KB, or the download failed | Read `Artwork_State`: 3 URL only, 4 too large, 5 failed. Allow the processor HTTP and HTTPS access to the artwork host. |
| `Artwork_Local_URL$` stays empty | `Artwork` or `Artwork_Port` is 0, there is no picture yet, the port is taken by another module or program (the log says `artwork server: port <n> not available`), or the processor's LAN address could not be read | Give each module its own `Artwork_Port`, then restart the program. Check `Artwork_File$` and `Artwork_State` for the picture itself. |
| The panel shows no art but `Artwork_Local_URL$` is set | The panel can't reach the processor on `Artwork_Port`, or it is a browser XPanel over HTTPS, which blocks the `http://` picture (set `Artwork_Cws` to 1 and have the XPanel load `Artwork_Cws_Path$`) | From a PC on the panel's network, open the URL in a browser tab of its own; it should show the picture. A key from before a program restart gets 404. |
| `Artwork_Cws_Path$` stays empty | `Artwork` or `Artwork_Cws` is 0, there is no picture yet, or the route could not be set up (the error log has a `cws:` line, such as `Register /atvoc failed` when another program holds the path) | Read the `cws:` line; the reference lists what each one means. |
| A browser XPanel over HTTPS shows no art with `Artwork_Cws_Path$` set | The browser is not logged in to the processor's web server, or the page is not served by the same processor | Open `https://<processor>/cws/atvoc/<Instance_Name>/ping` in the same browser: `atvoc cws ok` means the route works, the login page means sign in first. |
| `Launch_App_Index` or `Switch_User_Index` does nothing | The index is outside the list, logged as `Launch_App_Index <n> is outside app.list` | Pulse `Refresh_Apps` or `Refresh_Users` and use an index from 1 to `App_Count` or `User_Count`. |
| The same list row pressed twice launches the app only once | The analog inputs act on a change of value, so the same value sent again does nothing (from the SIMPL+ `change` handlers; not checked on hardware) | Set the input to 0, then to the row again. A 0 is only logged as outside the list and sends nothing. |
| `Out_Only`, `Out_Add`, `Out_Remove` or `Out_Volume_Set` do nothing; `ignored: Out_Index <n> is outside out.name` in the log | `Out_Index` is 0 or larger than the list | Set `Out_Index` to a row from 1 to `Out_Count` first. |

## Reference

The [SIMPL reference](reference/crestron-simpl.md) lists every parameter, signal and SIMPL# Pro feature id with its type, values and support code. These are the signals most programs use:

| Signal | Type | Use |
|---|---|---|
| `Power_On`, `Power_Off` | digital input, pulse | Wake and sleep |
| `Nav_Up`, `Nav_Down`, `Nav_Left`, `Nav_Right`, `Select`, `Menu`, `Home` | digital input, level | The remote's arrows and buttons; high presses, low releases |
| `Play_Pause` | digital input, level | Play or pause, like the remote's button |
| `Skip_Forward`, `Skip_Back` | digital input, pulse | Skip by the app's own interval (15 seconds when it gives none) while the now-playing connection is up, else by `Skip_Seconds` |
| `Launch_App$` | serial input | Open an app by bundle ID, for example `com.netflix.Netflix` |
| `Import_Credential$` | serial input | Load a compact credential string |
| `Monitor` | digital input, level | Stay connected (high) or connect on demand (low) |
| `Connected`, `Now_Playing_Connected` | digital output | Connection feedback |
| `Is_Awake`, `Is_Asleep` | digital output | Power feedback |
| `Is_Playing`, `Is_Paused` | digital output | Play state feedback |
| `Title$`, `Artist$`, `App_Name$` | serial output | Now-playing text |
| `Progress` | analog output | Position as 0 to 65535, ready for a gauge |
| `Error`, `Last_Error$` | digital and serial output | Error flag and text |

Input kinds, as the module treats them:

| Kind | Signals | Behaviour |
|---|---|---|
| Level digital | `Nav_*`, `Select`, `Menu`, `Home`, `Guide`, `Page_Up`, `Page_Down`, `Control_Center`, `Screensaver`, `Siri`, `Channel_Up`, `Channel_Down`, `Volume_Up`, `Volume_Down`, `Play_Pause` | Rising edge presses the key, falling edge releases it, so a held button is a held key. A 10-second guard releases a key that stays high. |
| Level digital | `Fast_Forward`, `Rewind` | Rising edge starts the scan, falling edge stops it, with the same 10-second guard. |
| Level digital | `Monitor` | The level sets Monitor. |
| Pulse digital | every other digital input | Acts on the rising edge only. |
| Analog | `Set_Volume`, `Out_Volume_Set` | 0 to 65535, turned into 0 to 100 %. |
| Analog | `Seek_To` | Seconds, 0 to 65535. |
| Analog | `Set_Shuffle` (0 off, 1 on), `Set_Repeat` (0 off, 1 one, 2 all) | Other values are ignored. |
| Analog | `Launch_App_Index`, `Switch_User_Index`, `Out_Index` | Row numbers from 1. `Out_Index` only selects a row; the `Out_*` pulses then act on it. |
| Analog (all eight) | `Set_Volume`, `Out_Volume_Set`, `Seek_To`, `Set_Shuffle`, `Set_Repeat`, `Launch_App_Index`, `Switch_User_Index`, `Out_Index` | Each acts only when its value changes, so the same value sent twice does nothing the second time. For `Launch_App_Index` and `Switch_User_Index`, send 0 first: a 0 is only logged as outside the list. For a fixed `Seek_To` button, such as "back to the start", the second press needs a different value first. This follows from the SIMPL+ `change` handlers and is not checked on hardware. |
| Serial | `Launch_App$`, `Pair_PIN$` | Trimmed; an empty value is ignored. |
| Serial | `Keyboard_Set$`, `Keyboard_Append$` | Sent as typed; an empty `Keyboard_Append$` is ignored. |

## Worked examples

### Example 1: a basic remote page

A touch panel page with arrows, Select, Menu, Home, Play/Pause, power and two skip buttons.

1. Drop one `Apple TV Open Control v1.0` module. Set `Host` to `"192.168.100.50"` and `Instance_Name` to `"Living Room"`. Leave the rest at their defaults.
2. Wire each button's press signal straight to the module input. A panel press signal is high while the finger is down, which is what the level inputs expect.

   | Panel button | Signal name (example) | Module input |
   |---|---|---|
   | Up | `atv_up` | `Nav_Up` |
   | Down | `atv_down` | `Nav_Down` |
   | Left | `atv_left` | `Nav_Left` |
   | Right | `atv_right` | `Nav_Right` |
   | OK | `atv_select` | `Select` |
   | Back | `atv_menu` | `Menu` |
   | TV | `atv_home` | `Home` |
   | Play/Pause | `atv_play_pause` | `Play_Pause` |
   | Skip back | `atv_skip_back` | `Skip_Back` |
   | Skip ahead | `atv_skip_fwd` | `Skip_Forward` |
   | On | `atv_on` | `Power_On` |
   | Off | `atv_off` | `Power_Off` |

3. Wire `Is_Awake` to the On button's feedback and `Is_Asleep` to the Off button's feedback.
4. Wire `Connected` to a status lamp and `Status$` to a text field, so the room shows when the Apple TV is unreachable.
5. Compile, load the program and import the two credential strings through `Import_Credential$` (or copy the bundle file to `\user\atvoc\Living_Room.json` first).

A held button gives a long press on the Apple TV, because the key stays down for as long as the button is held, up to 10 seconds.

<!-- SCREENSHOT: SIMPL Windows logic for Example 1 with the panel press signals wired to the module inputs -->

### Example 2: now-playing feedback on a panel

Add these to the program from Example 1.

| Module output | Panel join | Shows |
|---|---|---|
| `Title$` | serial | The title |
| `Artist$` | serial | The artist (music) |
| `Series$`, `Season_Episode$` | serial | A TV episode's series and `S01E02` |
| `App_Name$` | serial | The app that plays |
| `Progress` | analog, on a gauge | The position, 0 to 65535 |
| `Position`, `Duration` | analog | Seconds, for a time display |
| `Is_Playing` | digital | Lights the Pause icon state |
| `Can_Pause`, `Can_Next`, `Can_Seek` | digital, on the buttons' enable | Enable only what the app accepts |
| `Now_Playing_Connected` | digital, on the page's visibility | Hide the page when there is no now-playing data |
| `Artwork_URL$` | serial | The artwork URL, for a panel that loads images by URL |

1. Wire the outputs above to the panel joins.
2. Use `Can_*` on the button enable joins, so a button only works when the current app accepts it.
3. Hide the time display when `Duration` reads 0, which is what SIMPL+ shows when the time is unknown.
4. Start a show on the Apple TV. The page fills within a second or two of the play state changing. When the Apple TV sleeps the outputs clear, so the page never shows the last title as current.

Whether a panel can show `Artwork_File$` is not verified. `Artwork_URL$` works only for apps that give a URL the panel can reach.

<!-- SCREENSHOT: a panel now-playing page showing title, app, progress gauge and play state -->

### Example 3: an app list

1. Pulse `Refresh_Apps` once the module is connected (for example from `Connected` going high).
2. Wire `App_Count` to a list's item count and `App_List_Name$[1]` to `App_List_Name$[48]` to the list's item text.
3. Send the selected item number to `Launch_App_Index`. Row 1 is `App_List_Name$[1]`. The input acts only on a change, so to launch the same row twice in a row, send 0 to `Launch_App_Index` after each launch (for example on the button release).
4. For a fixed button, send the bundle ID to `Launch_App$` instead. The PC tool prints the bundle IDs with `python tools/pairing/atvoc_pair.py apps living-room.json`.

### Example 4: two Apple TVs

1. Drop two modules. Set `Host` to each Apple TV's address and `Instance_Name` to `"Living Room"` and `"Bedroom"`.
2. Pair each Apple TV and import its strings into its own module's `Import_Credential$`, or copy the two bundle files to `\user\atvoc\Living_Room.json` and `\user\atvoc\Bedroom.json`.
3. Each module keeps its own connection, log prefix and file. Nothing is shared except the limit of two handshakes at a time.

## Security

The bundle file, the `ATVC1.` string and the `ATVA1.` string each let anyone who holds them control that Apple TV. Handle them like passwords.

- Keep them out of email, chat, tickets and source control. If you need to keep a copy, put it in a password manager.
- The processor stores them in plain text in `\user\atvoc\<name>.json`. Anyone with `\user` file access on the processor (SFTP, FTP or a file transfer tool) can read that file, so give file access to as few accounts as you can.
- A string typed into a SIMPL Windows symbol is saved in the program file. Import the credentials once, then take the string out of the program.
- No output signal carries key material, and the log filter keeps key material off the console and the error log. At `Debug_Level` 3 the wire lines show only encrypted bytes after setup.
- `pair` prints the strings on screen when it finishes, and `export --compact` prints them again. Clear the terminal after either one, do not paste the terminal output anywhere, and delete or protect the bundle file on the PC.
- Pair each processor separately. Two processors using one credential at the same time has not been tested.

## FAQ

**Does it work on a 3-Series processor?**
No. The module compiles for series 4 only.

**Do I need the now-playing connection?**
No. Set `Now_Playing` to 0 for control only. You then pair Companion only, and the titles, play state, artwork, seek, shuffle, repeat and speaker controls go away.

**Will the module wake the Apple TV or the TV at night?**
With Monitor on, a processor reboot or a reconnect may wake it, and HDMI-CEC can then turn on the display (H-1). Set `Monitor_Default` to 0 to stop that. The module then connects only when someone sends a command.

**Why does the module show standby when the Apple TV is on?**
Someone woke it with its own remote while the module was in standby. The module does not poll a sleeping Apple TV. Any command or a `Monitor` rising edge reconnects it.

**How fast must I type the pairing PIN?**
Within about 25 seconds. The Apple TV closes a quiet connection after about 30 seconds.

**Do I need to pair again after loading a new program?**
No. The credentials stay in `\user\atvoc\<name>.json` as long as `Instance_Name` stays the same. Surviving a power cycle is part of H-10, planned on the RMC4.

**Can I hold a key?**
Yes. Keep the level input high. The key is released when the input goes low, or after 10 seconds.

**What do `Set_Volume` and `Volume` control?**
The Apple TV's own volume, scaled 0 to 65535 for 0 to 100 %. `Volume_Up` and `Volume_Down` are passed on to the TV or receiver over HDMI-CEC or IR. `Can_Volume` is what the Apple TV last said about volume control, and it is only a hint. `Set_Volume` is sent either way, and on tvOS 27.2.1 it changed the volume while `Can_Volume` was low, so don't use it to lock out a volume control.

**Where do I find the bundle IDs for `Launch_App$`?**
Run `python tools/pairing/atvoc_pair.py apps <bundle file>` on the PC, or read `App_List_ID$` after `Refresh_Apps`.

**Can I use the module and `AppleTvDevice` for the same Apple TV?**
Only one instance may use a given name, and each instance holds its own connection. Use one of them per Apple TV.

