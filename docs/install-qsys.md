# Install on Q-SYS

This guide takes a Q-SYS programmer from an empty design to a working Apple TV remote with now-playing feedback. One plugin instance drives one Apple TV. It carries the remote keys, power, now playing with album art, apps and users, the on-screen keyboard, AirPlay speakers and pairing on the Core.

The plugin file is `AppleTvOpenControl.qplug`. Every control is listed in the [Q-SYS plugin reference](reference/qsys.md).

No Q-SYS Core has run this plugin yet. What has run:

- the Lua core's own tests;
- a stock-Lua copy of the Q-SYS API running the built `.qplug`;
- the same build against a real Apple TV (AppleTV14,1, tvOS 27.2.1), through a socket shim on a PC that behaves like a Core's `TcpSocket`, `UdpSocket`, `Timer` and `Crypto`. On-Core pairing, Pair-Verify, the now-playing connection and the remote all worked there;
- Q-SYS Designer 10.5.1 in emulation (F6) on a PC, against the same Apple TV: pairing, Pair-Verify, the remote, and now playing with album art.

Anything that depends on a real Core is marked unverified with its H-test number. The list is in [Limits and unverified parts](#limits-and-unverified-parts).

## What it looks like

Here the plugin's control window runs in Q-SYS Designer 10.5.1 emulation (F6) on a PC, recorded next to the Apple TV's HDMI output. Pair drops the connection and the TV shows a PIN to type into `PairPIN`; this take cancels there instead, and the plugin returns to OK on its stored pairing.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/qsys-demo-dark.gif">
  <img alt="Pair on the Setup page puts a PIN on the TV, and Cancel returns the plugin to OK" src="images/qsys-demo-light.gif">
</picture>

The recording blacks out the IP address and both credential fields, and blurs the TV once a Spotify ad replaces the PIN screen.

The Now Playing page shows the title, artist, album, app and album art from the plugin's controls. The Remote page has the remote keys, power and transport.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/qsys-now-playing-dark.png">
  <img alt="The Now Playing page with album art, track details and the Available Now lights" src="images/qsys-now-playing-light.png" width="400">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/qsys-remote-dark.png">
  <img alt="The Remote page with the direction pad, power, transport, channel and page keys" src="images/qsys-remote-light.png" width="400">
</picture>

## Before you start

### What you need

| Item | Version or detail | Why |
|---|---|---|
| Apple TV | Apple TV HD or Apple TV 4K on tvOS 15 or later. Tested on AppleTV14,1 with tvOS 27.2.1 | tvOS below 15 is refused with "Update tvOS" |
| Q-SYS Designer | The layout was checked in Designer 10.5. Other versions are untested | To add the plugin to a design |
| Q-SYS Core | Any Core that runs Lua plugins. None has been tested (H-6, H-14, H-16) | Runs the plugin |
| A Windows PC with Python 3.11 or later | Only for the PC pairing tool, `tools/pairing/atvoc_pair.py`. It uses the standard library only | The most reliable way to pair, and the only way to get the `Speakers` string |
| A fixed IP address for the Apple TV | A DHCP reservation or a static address | The plugin does no Bonjour browsing. You type the address into the `IP Address` property |
| The plugin file | `AppleTvOpenControl.qplug`, in `apple-tv-open-control-1.0.0-qsys.zip` on the [1.0.0 release](https://github.com/rob-paprocki/apple-tv-open-control/releases/tag/v1.0.0) | The plugin |

### Set up the Apple TV

1. Give the Apple TV a fixed IP address (a DHCP reservation on your router or switch is the usual way). Write it down.
2. On the Apple TV, open **Settings > AirPlay and HomeKit > Allow Access** and choose **Everyone on the Same Network**. With a stricter setting the now-playing connection gets an empty reply and the plugin shows the `allow_access` error.
3. Update tvOS if it is below 15 (**Settings > System > Software Updates**).
4. Leave the Apple TV awake and showing the Home screen while you pair. A PIN appears on the TV screen during pairing, so someone must be able to see it.

### Network and firewall

The Core starts every connection. The Apple TV never connects to the Core.

| From | To | Protocol and port | When | What it is |
|---|---|---|---|---|
| Core, an ephemeral UDP port | Apple TV, UDP 5353 | Unicast DNS-SD query; the answer comes back to the same ephemeral port | Before every connect, two tries 1 s apart | Finds the Companion and AirPlay ports and reads the tvOS version. The plugin does not bind port 5353 and joins no multicast group |
| Core | Apple TV, the Companion TCP port | TCP | Always, while connected | Control: keys, power, apps, keyboard, volume. The port comes from discovery. The `Companion Port` property is used only when discovery gets no answer |
| Core | Apple TV, the AirPlay port (usually TCP 7000) | TCP (AirPlay control) | With `Now Playing` on and an AirPlay credential stored | The now-playing connection. The port comes from discovery. The `AirPlay Port` property is used only when discovery gets no answer |
| Core | Apple TV, the AirPlay event and data ports | TCP | Same as above | The Apple TV assigns these ports at run time in its reply to the plugin's RTSP SETUP. Allow any TCP port from the Core to the Apple TV, or put both on the same VLAN with no filtering between them |
| Core, an ephemeral UDP port | 224.0.0.251, UDP 5353 | One DNS-SD query | Only with `Speaker Scan` on, and only when someone presses `OutputRefresh` | The optional AirPlay speaker scan |
| Core, an ephemeral UDP port | A speaker's IP address, UDP 5353 | One unicast DNS-SD query | For each `Speakers` entry given as an IP address (`Kitchen=192.168.100.60;`): on `OutputRefresh`, and on the first speaker command that names the entry. Only while `NowPlayingConnected` is lit, and once per entry until the design restarts. `Speaker Scan` does not affect it | Finds the speaker's ID from its address |
| Core | The internet, HTTP or HTTPS | `HttpClient.Download`, 10 s timeout | With `Artwork` on, when the playing app gives an artwork URL | Downloads album art |
| A PC with the pairing tool | Apple TV, the same ports as the Core | TCP and UDP | Only while you pair or list speakers | The PC tool |

Each plugin instance holds up to four TCP sockets to its Apple TV (Companion, AirPlay control, event, data) and up to two UDP sockets: one for discovery and one for speaker queries. Each UDP socket opens the first time it is used and stays open while the design runs.

**The Core and the Apple TV on different subnets.** An Apple TV ignores a DNS-SD query from another subnet, so discovery fails. Then:

1. Run `python tools/pairing/atvoc_pair.py discover` on a PC on the Apple TV's subnet and note the `companion=` and `airplay=` ports it prints.
2. Type the `companion=` number into the `Companion Port` property. Keep `AirPlay Port` at 7000 unless the tool printed another `airplay=` value.
3. With discovery failing, the tvOS version stays unknown and the plugin goes ahead. `DeviceName`, `Model` and `TvosVersion` stay empty, because they come from the discovery answer.

When discovery does answer, the plugin uses the ports from the answer, and the two port properties have no effect.

Whether the Companion port stays the same across Apple TV reboots and tvOS updates is unmeasured (H-4). Check the port again after a tvOS update.

## Pair

The plugin needs two credentials from pairing:

- **Companion**, the control credential. Without it the plugin does not connect. The compact string starts with `ATVC1.`.
- **AirPlay**, the now-playing credential. Without it the remote still works, but now playing and artwork stay empty and the speaker commands are refused. The compact string starts with `ATVA1.`.

Each string is a secret. Anyone who has it can control the Apple TV. Read [Security](#security) before you store it anywhere.

You can pair in two ways. The PC tool is the tested path, and it is the only way to get the `Speakers` string.

| | Path A: the PC pairing tool | Path B: pairing on the Core |
|---|---|---|
| Where it runs | A PC on the Apple TV's network | The plugin, in the running design |
| What you do with the result | Paste two strings into two controls in Designer | Copy two strings from the running design back into the design file |
| Tested | Against a real Apple TV | Against a real Apple TV through a PC shim only. Unverified on a Core (H-16, H-6) |
| PIN window | Type each PIN within about 25 s of it appearing. The tool's prompt waits as long as you take. The Apple TV closes a quiet connection after about 30 s | Type each PIN within about 25 s of it appearing |

### Path A: pair with the PC tool

1. Download `apple-tv-open-control-1.0.0-pairing-tool.zip` from the [1.0.0 release](https://github.com/rob-paprocki/apple-tv-open-control/releases/tag/v1.0.0) to a PC on the same network as the Apple TV, and unzip it. Python 3.11 or later must be installed. Keep `tools\pairing` and `core\python` where the zip puts them: the tool loads the core from `core\python`, two folders above its own.
2. Open a Command Prompt in the unzipped folder.
3. Optional: find the Apple TV and check that it can pair.

   ```
   python tools\pairing\atvoc_pair.py discover
   ```

   Each line shows the address, the model, `companion=<port> airplay=<port>` and `osvers=<tvOS version>`. Any reason the Apple TV cannot pair is printed under its line.
4. Pair. Use the Apple TV's address:

   ```
   python tools\pairing\atvoc_pair.py pair --host 192.168.100.50
   ```

5. A four-digit PIN appears on the TV. Type it at the `PIN shown on the Apple TV for Companion:` prompt and press Enter, within about 25 s.
6. A second PIN appears for AirPlay. Type it at the `PIN shown on the Apple TV for AirPlay:` prompt the same way.
7. The tool writes `pairing-bundle.json` and prints the strings and one hint line per platform. Then it connects again with the new credentials to check them (a Pair-Verify). The output looks like this, with the strings shortened:

   ```
   Companion: ATVC1.xxxxxxxxxxxxxxxx...
   AirPlay: ATVA1.xxxxxxxxxxxxxxxx...
   SIMPL#: put the bundle file in \user\atvoc\ by SFTP.
   Crestron Home: set the credentials as attributes, or copy the bundle file to /user/Data/ThirdParty/AppleTvOpenControl/.
   Extron: pre-seed the credentials with an RFile, or use the ImportCredential command.
   Q-SYS: paste the strings into the two Text controls, or pair on the Core.
   Speakers: paste the Speakers string into each platform's speaker setting (on GCP, the Speakers command). A driver's own scan adds to it and never replaces it.
   tvOS: 27.2.1 (...)
   Companion: verified
   AirPlay: verified
   ```

   Only the `Q-SYS:` hint applies here. If a `verified` line is missing, or the tool prints `AirPlay: FAILED`, pair again.

8. Keep the window open, or run this later to print the strings again:

   ```
   python tools\pairing\atvoc_pair.py export pairing-bundle.json --compact
   ```

9. If you use AirPlay speakers, run this too, on a PC on the speakers' subnet:

   ```
   python tools\pairing\atvoc_pair.py speakers pairing-bundle.json
   ```

   It prints `Speakers: Name=UID;Name=UID;`. You paste that whole string into the `Speakers` property later. If the string is over 255 characters, the tool prints a warning that says how many whole entries fit in 255. Nobody has measured the longest string Designer accepts in `Speakers` yet, so keep to the entries the warning says fit.

The tool's output holds private keys. Treat the window, the `pairing-bundle.json` file and any copy of the strings as you would a password. Do not paste them into email, chat or a ticket.

Useful options for `pair`:

| Option | Effect |
|---|---|
| `--host <ip>` | The Apple TV to pair. Without it the tool discovers one |
| `--companion-port <port>` | The Companion port to use. It overrides what discovery finds. Use it when the PC is on another subnet and discovery fails |
| `--airplay-port <port>` | The AirPlay port to use. It overrides what discovery finds. With neither this option nor a discovery answer, the tool uses 7000 |
| `--companion-only` | Pairs Companion only |
| `--airplay-only` | Pairs AirPlay only, and adds it to the bundle at `--out`. That bundle must already hold a Companion credential from an earlier `pair` run |
| `--out <file>` | Writes the bundle to another file. The default is `pairing-bundle.json` |
| `--force` | Overwrites an existing bundle file |
| `--name <name>` | The device name stored in the bundle. The default is `Apple TV` |
| `--client-name <name>` | The name the Apple TV shows for this controller. The default is `Apple TV Open Control` |
| `--apps` | After pairing, also lists the launchable apps |

Then go to [Install](#install) and paste the strings as described in [Paste the credentials](#paste-the-credentials).

### Path B: pair on the Core

Do [Install](#install) and [Configure](#configure) first: the plugin must be in the design, with `IP Address` set, and the design must be running on the Core. Then:

1. Make sure the Apple TV is awake and someone can see its screen.
2. Open the plugin's **Setup** page. Check that `Status` (the bar across the top) is not showing a fault. Without credentials it shows `unconfigured`, which is expected.
3. Press **Pair** (`PairStart`). The **Busy** light (`PairBusy`) turns on, and **Status** under PAIRING (`PairStatus`) reads "Pairing..." while the plugin finds the Apple TV, connects and does its first pairing step.
4. A PIN appears on the TV. `PairStatus` changes to "Enter the Companion PIN shown on the TV", **Busy** goes off and the **PIN requested** light (`PINRequested`) turns on.
5. Type the four digits from the TV into **PIN** (`PairPIN`) and press Enter. **Do it within about 25 seconds of the PIN appearing.** The Apple TV closes a quiet connection after about 30 seconds, and the plugin needs a few seconds after the PIN for the pairing math.
6. **Busy** turns on again and `PairStatus` reads "Pairing..." while the plugin does the math. In Designer 10.5.1 this step took about 6 s.
7. With `Now Playing` on, a second PIN appears for AirPlay, and `PairStatus` reads "Enter the AirPlay PIN shown on the TV". Type it into **PIN** the same way, again within about 25 seconds.
8. When `PairStatus` reads "Paired. Copy both credential strings into the controls in Designer and save the design.", the plugin has written both strings into **Companion** (`CompanionCredential`) and **AirPlay** (`AirPlayCredential`) under CREDENTIALS. It then connects with them.
9. Now copy the strings into the design file, as described in [Keep credentials from on-Core pairing](#keep-credentials-from-on-core-pairing). If you skip this, a Core reboot or the next deploy may lose them (H-14).

<!-- SCREENSHOT: the Setup page during on-Core pairing, with PIN requested lit and PairStatus asking for the Companion PIN -->

Rules for the PIN field:

- It takes exactly four digits. Anything else shows "PIN must be 4 digits" in `StatusText` and is not sent.
- It clears itself after any four-digit entry.
- After you press **Pair**, a PIN typed before the plugin asks for it is held and sent when it does.
- A PIN typed before you press **Pair** is refused. `StatusText` shows "Command not available now", and the field still clears.

The plugin sets no time limit of its own on typing the PIN. The only limit is the Apple TV, which closes the connection after about 30 s of silence.

While pairing runs, other commands are refused as `busy`. Press **Cancel** (`PairCancel`) to stop a pairing. With `Now Playing` off, **Pair** pairs Companion only.

If pairing fails, `PairStatus` reads "Pairing failed. Use the PC pairing tool (tools/pairing/atvoc_pair.py)." and `StatusText` names the reason, for example "Pairing failed: unreachable. Use the PC pairing tool." Use Path A.

## Install

1. Close Q-SYS Designer.
2. Copy `AppleTvOpenControl.qplug`, from `apple-tv-open-control-1.0.0-qsys.zip`, into the `QSC\Q-Sys Designer\Plugins` folder inside your Windows **Documents** folder. Create the `Plugins` folder if it does not exist. From a Command Prompt:

   ```
   mkdir "%USERPROFILE%\Documents\QSC\Q-Sys Designer\Plugins"
   copy AppleTvOpenControl.qplug "%USERPROFILE%\Documents\QSC\Q-Sys Designer\Plugins\"
   ```

   If the folder already exists, `mkdir` prints an error, and you can ignore it. If your Documents folder is redirected (to OneDrive, for example), `%USERPROFILE%\Documents` is the wrong place. In File Explorer, right-click **Documents**, choose **Properties > Location**, and use the path shown there.
3. Start Q-SYS Designer. The plugin appears in the **Schematic Library** as **Apple TV Open Control**. Plugins are usually listed under **Plugins**. This guide has not confirmed the exact branch in Designer.
4. Open your design and drag **Apple TV Open Control** onto the schematic. The block is named **Apple TV** until you set an address, then **Apple TV 192.168.100.50** (with your address).
5. Add one block for each Apple TV.

<!-- SCREENSHOT: the Schematic Library with Plugins expanded and Apple TV Open Control selected -->
<!-- SCREENSHOT: the Apple TV block on the schematic, next to its Properties pane -->

To update the plugin later, close Designer, replace the file in the same folder and start Designer again.

## Configure

### Properties

Select the block and set its properties in the **Properties** pane. A property change takes effect when the design is next deployed to the Core or started in emulation. The address and both ports can also change while the design runs, through the `IPAddress`, `CompanionPort` and `AirPlayPort` controls. See [Change the address while the design runs](#change-the-address-while-the-design-runs).

| Property | Default | Values | What it does |
|---|---|---|---|
| `IP Address` | empty | An IPv4 address | The Apple TV's address. It fills the `IPAddress` control when that control is empty, and it names the schematic block. With both empty, `StatusText` shows "Set the IP Address property or the IPAddress control" and the plugin connects to nothing |
| `Companion Port` | `0` | 0 to 65535 | The Companion port to use when discovery gets no answer. `0` means none. Set it by hand when the Core is on another subnet. When discovery answers, the plugin uses the port from the answer and ignores this property. It fills the `CompanionPort` control when that control is empty |
| `AirPlay Port` | `7000` | 0 to 65535 | The AirPlay control port to use when discovery gets no answer. When discovery answers, the plugin uses the port from the answer. It fills the `AirPlayPort` control when that control is empty |
| `Now Playing` | on | on, off | On: open the AirPlay now-playing connection when the Apple TV is awake and an AirPlay credential is stored. Off: Companion only. Now playing, artwork, speakers, seek, shuffle and repeat then stay empty or unavailable, and **Pair** pairs Companion only. Off also hides `Artwork`, `Speakers` and `Speaker Scan` |
| `Client Name` | `Apple TV Open Control` | Text | The name this controller gives itself to the Apple TV |
| `Slice Budget` | `40` | 8 to 70 | The size of one step of crypto work. Each tick runs up to three steps, at most 120 units (about 100,000 VM instructions), or 20 ms, whichever ends first, so a lower value means less work a tick. Leave it at 40. Whether a Core needs another value is unmeasured (H-6) |
| `Speakers` | empty | `Name=UID;Name=UID;` | AirPlay speakers to offer on the Speakers page, pasted from the PC tool's `speakers` command. A speaker's IP address can stand in for the UID (`Kitchen=192.168.100.60;`). The plugin then asks that address for the UID on UDP 5353. An entry with no `=` or an empty value is skipped, and `StatusText` shows "Speakers property: entry skipped". The PC tool warns above 255 characters. The longest string Designer accepts is not measured yet |
| `Speaker Scan` | off | on, off | On: `OutputRefresh` also sends one AirPlay speaker query to 224.0.0.251:5353 and adds what answers within 3 s to the list. Unverified on a Core (H-18) |
| `Artwork` | on | on, off | Shows album art on the `Artwork` button |
| `Pairing Timeout (minutes, per protocol)` | `10` | 1 to 10 | During on-Core pairing, how long the plugin waits for a reply from the Apple TV, counted from the last message it sent. It does not run while the plugin waits for you to type the PIN. The Apple TV sets the PIN window: it closes a quiet connection after about 30 s, so type each PIN within about 25 s |
| `Debug` | `None` | `None`, `Basic`, `Verbose`, `Wire` | How much the plugin prints to the Core's debug output. `Wire` adds a frame log. Use `None` in service |

<!-- SCREENSHOT: the Properties pane of the Apple TV block with every property visible -->

### Change the address while the design runs

Q-SYS reads properties only at design time. To move the plugin to another address while the design runs, use the three Text controls at the top of the Setup page's CONNECTION section. Type into them, or write them from a UCI, QRC, a Named Control or a pin.

| Control | Accepts | Empty means |
|---|---|---|
| `IPAddress` | An IPv4 address such as 192.0.2.10, or a host name | Use the `IP Address` property |
| `CompanionPort` | A whole number from 0 to 65535. 0 finds the port by discovery | Use the `Companion Port` property |
| `AirPlayPort` | A whole number from 0 to 65535 | Use the `AirPlay Port` property |

- **At start**, each empty control gets its property's value. After that, a value in the control wins over the property. Clear the control to go back to the property.
- **A change applies 500 ms after the last edit**, so typing an address doesn't reconnect on every key. The plugin then closes the old connection, its timers and any pairing run, forgets what discovery found at the old address, and connects to the new one. Late replies from the old address are ignored.
- **A bad value changes nothing.** `StatusText` names the problem, for example "IPAddress: enter an IPv4 address or a host name", and the current connection stays up.
- **The credentials stay.** The same Apple TV at a new address reconnects without pairing again. If the new address belongs to a different Apple TV, its Pair-Verify fails and `StatusText` shows "Credentials don't match this Apple TV: press Pair". `ErrorCode` shows `auth_failed`, then `repair_needed` after three tries. Press **Pair** to pair with the new one.
- **The block keeps its name.** Q-SYS names a block at design time from the `IP Address` property, so after a run-time change the block still shows the old address.
- **A value typed at run time may not survive.** Whether a Core keeps a run-time control value across a reboot or a redeploy is unknown (H-14). For a lasting move, set the property in the design and deploy, then check that `IPAddress` shows the address you expect.
- **Use an IP address if you can.** A host name works for the TCP connections. Whether a Core resolves a name for the discovery query is unmeasured.

### Paste the credentials

For Path A, or to load strings you already have:

1. Open the block (double-click it) and go to the **Setup** page.
2. Under CREDENTIALS, click **Companion** (`CompanionCredential`) and paste the string that follows `Companion: ` in the tool's output. It starts with `ATVC1.`. Do not include the word `Companion:`.
3. Click **AirPlay** (`AirPlayCredential`) and paste the string that follows `AirPlay: `. It starts with `ATVA1.`.
4. Save the design, then deploy it (**File > Save to Core & Run**), or press F6 for emulation.

The plugin also accepts pyatv's long hex form in either field. It refuses a string in the wrong field, a damaged string and a string over 2048 characters. What you see depends on when the plugin reads it:

| When | What shows |
|---|---|
| Pasted while the design runs, 2048 characters or fewer | `StatusText` shows "Credential invalid". `LastError` and `ErrorCode` do not change. The stored credential stays as it was |
| Pasted while the design runs, over 2048 characters | `LastError` shows "Credential invalid", and `StatusText` shows the control's name before it (`CompanionCredential: Credential invalid`) |
| In the design when it starts, a bad AirPlay string | `LastError` shows "Credential invalid". The plugin runs on the Companion credential alone |
| In the design when it starts, a bad Companion string | The plugin has no Companion credential. `Status` shows `unconfigured`, `ErrorCode` shows `credential_missing`, and `StatusText` and `LastError` read "credential missing" |

When the plugin accepts a new Companion string while the design runs:

- From `ready` or `auth_failed`, the plugin reconnects with it at once. From `ready`, if the Apple TV is known to be asleep, it goes to `standby` instead.
- From `unconfigured` with Monitor on, the plugin connects at once, or goes to `standby` if the Apple TV is known to be asleep. With Monitor off it goes to `idle` and connects on the next command.
- From `idle`, `standby` or `backoff`, the plugin stores it and uses it at the next connect.

The plugin stores a new AirPlay string at once. If the plugin is `ready` and the now-playing connection is down, the connection opens with the new string. A now-playing connection that is already up keeps the old credential until it next reconnects.

The two credential controls have no pins, so no wire can carry them out of the block.

<!-- SCREENSHOT: the CREDENTIALS section of the Setup page with both strings pasted (blur the strings) -->

### Keep credentials from on-Core pairing

On-Core pairing writes the two strings into the controls while the design runs. Whether a Core keeps a value that a plugin wrote at run time across a reboot or a redeploy is unknown (H-14). Put the strings into the design file so they cannot be lost:

1. While the design is still running, open the block's **Setup** page.
2. Click **Companion**, select the whole string and copy it. Paste it somewhere private for a moment, such as a new Notepad window you will close without saving.
3. Do the same for **AirPlay**.
4. Stop the running design and go back to design mode.
5. Paste each string into the same control in the design, as in [Paste the credentials](#paste-the-credentials).
6. Save the design and deploy it.
7. Close the Notepad window without saving.

### Monitor

**Monitor** on the Setup page (`Monitor`) is a toggle, on by default, and its setting is saved with the design.

| Monitor | What the plugin does |
|---|---|
| On (default) | Connects about 0 to 10 s after the design starts, and stays connected. Feedback is live all the time, and a key press never waits for a handshake |
| Off | Connects only to carry a command. It disconnects 5 minutes after the Apple TV reports that it is asleep |

With Monitor on, a Core reboot, a redeploy or a reconnect after a network loss is traffic to an Apple TV that may be asleep. That traffic may wake the Apple TV and, through HDMI-CEC, the display and the receiver. Which connect step wakes it is unmeasured (H-1). If a 3 a.m. wake after a Core reboot is not acceptable for the room, turn Monitor off.

Monitor has a pin, so a control script or a schedule can switch it.

### Put controls on a UCI

1. Open your UCI.
2. Open the plugin block and go to the page with the control.
3. Hold Ctrl and drag the control onto the UCI. The copy is linked to the plugin.
4. Repeat for each control. The pages are laid out so you can copy whole groups, such as the Remote page's clickpad.

To wire a control to other components, select the block, open **Control Pins** in the Properties pane and tick the pins you want. Every control except `Artwork`, `CompanionCredential` and `AirPlayCredential` can have a pin.

<!-- SCREENSHOT: a UCI with the Remote page clickpad and the Now Playing artwork copied onto it -->

### The pages

Every page has `Status` as a bar across the top. It is green (Q-SYS status OK) when the plugin is ready, and its text is the connection state. Under it is one light grey panel with labeled sections. Designer's dark mode inverts the shades of the panel and its text, so the panel looks dark grey there. The half-filled circle at the top right of the Designer window switches to light mode. `Previous`, `PlayPause` and `Next` are on both Remote and Now Playing.

#### Remote

Drawn like the Siri Remote. The keys under the clickpad match the remote's buttons.

| Label on the page | Control | Type | What it does |
|---|---|---|---|
| Power (top right) | `PowerToggle` | Trigger | Wakes the Apple TV when it is asleep or the state is unknown, and puts it to sleep when it is awake, in the screensaver or idle |
| Up, Down, Left, Right | `Up`, `Down`, `Left`, `Right` | Momentary | The clickpad edges |
| OK | `Select` | Momentary | The clickpad centre |
| Back | `Menu` | Momentary | Back |
| TV | `Home` | Momentary | The TV/Home button |
| Play/Pause | `PlayPause` | Trigger | Toggles play and pause |
| Vol +, Vol - | `VolumeUp`, `VolumeDown` | Momentary | Steps the volume. The Apple TV passes it on to the TV or receiver through HDMI-CEC or IR |
| Siri | `Siri` | Momentary | The Siri key |
| POWER: On, Off | `PowerOn`, `PowerOff` | Trigger | Wake and sleep |
| POWER: State | `PowerState` | Text | `unknown`, `asleep`, `awake`, `screensaver` or `idle` |
| TRANSPORT: Prev, Play, Pause, Next, Stop | `Previous`, `Play`, `Pause`, `Next`, `Stop` | Trigger | Play and Pause do not toggle |
| TRANSPORT: Rew, FF, Scan Stop | `Rewind`, `FastForward`, `ScanStop` | Trigger | Start scanning back or forward. End the scan with Scan Stop |
| TRANSPORT: Skip Back, Skip Fwd | `SkipBack`, `SkipForward` | Trigger | Skip 10 s back or forward |
| CHANNEL AND PAGE | `ChannelUp`, `ChannelDown`, `PageUp`, `PageDown` | Momentary | Channel and page keys |
| MORE KEYS: Guide, Ctrl Center, Saver | `Guide`, `ControlCenter`, `Screensaver` | Momentary | Guide, Control Center, screensaver |

A Momentary key sends key down when pressed and key up when released, so holding the button holds the key on the Apple TV. Hold **OK** for a context menu.

<!-- SCREENSHOT: the Remote page -->

#### Now Playing

| Label on the page | Control | Type | What it does |
|---|---|---|---|
| (the picture) | `Artwork` | Button, no pin | The album art. "No artwork" when there is none |
| (the bar under it) | `Progress` | Read-only fader, 0 to 100 % | How far into the track playback is. The output pin carries the same percentage |
| Shuffle | `Shuffle` | Toggle | Shuffle off or on. Needs the now-playing connection |
| Prev, Play/Pause, Next | `Previous`, `PlayPause`, `Next` | Trigger | Transport |
| CC | `Captions` | Toggle | Asks for captions on or off. The captions state does not change until hardware testing confirms the request's value field |
| Title, Artist, Album, App | `Title`, `Artist`, `Album`, `AppName` | Text | What is playing |
| TRACK: Album Artist, Genre, Media Type, Series, Season, Episode | `AlbumArtist`, `Genre`, `MediaType`, `Series`, `Season`, `Episode` | Text | More track fields |
| TRACK: State | `PlayState` | Text | `idle`, `playing`, `paused`, `stopped`, `seeking` or `loading` |
| TRACK: Duration, Remaining | `Duration`, `Remaining` | Text | `m:ss`, or `h:mm:ss` past an hour |
| Volume | `Volume` | Fader, 0 to 100 | Shows and sets the Apple TV volume |
| Repeat | `Repeat` | Combo box: Off, One, All | Shows and sets repeat. Needs the now-playing connection |
| AVAILABLE NOW | `CanPlay`, `CanPause`, `CanNext`, `CanPrevious`, `CanSkip`, `CanSeek`, `CanVolume`, `CanShuffle`, `CanRepeat` | LED | Lit when the current app accepts that command. `CanVolume` is only what the Apple TV reports: the plugin sends a `Volume` change whether it is lit or not |
| AirPlay active | `AirPlayActive` | LED (blue) | Lit while a phone or computer casts to the Apple TV |

<!-- SCREENSHOT: the Now Playing page with a track playing and artwork shown -->

#### Setup

| Label on the page | Control | Type | What it does |
|---|---|---|---|
| CONNECTION: IP Address | `IPAddress` | Text | The Apple TV address in use. Type a new one to reconnect there. See [Change the address while the design runs](#change-the-address-while-the-design-runs) |
| CONNECTION: Companion Port, AirPlay Port | `CompanionPort`, `AirPlayPort` | Text | The two ports in use, changed the same way. 0 in `CompanionPort` finds the port by discovery |
| CONNECTION: Detail | `StatusText` | Text | A short status line: the error when there is one, otherwise the connection state |
| CONNECTION: Last Error | `LastError` | Text | The text of the most recent error. It goes blank once the connection reaches `ready` |
| CONNECTION: Error Code | `ErrorCode` | Text | The current error as a name, such as `none` or `allow_access` |
| Connected | `Connected` | LED | The Companion (control) connection is up |
| Now Playing | `NowPlayingConnected` | LED | The AirPlay now-playing connection is up |
| PAIRING: Pair, Cancel | `PairStart`, `PairCancel` | Trigger | Start or stop on-Core pairing |
| Busy | `PairBusy` | LED (amber) | Lit while pairing works: from the **Pair** press, through finding and connecting to the Apple TV, and during the pairing math. Off while the plugin waits for a PIN |
| PIN | `PairPIN` | Text | Type the four-digit PIN here |
| PIN requested | `PINRequested` | LED (amber) | Lit while the plugin waits for a PIN |
| Paired: Companion, AirPlay | `PairedCompanion`, `PairedAirPlay` | LED | Lit when that credential is stored |
| PAIRING: Status | `PairStatus` | Text | Where pairing stands, in words |
| CREDENTIALS: Companion, AirPlay | `CompanionCredential`, `AirPlayCredential` | Text, no pin | The two secret strings |
| DEVICE INFO: Name, Model, tvOS, OS Build | `DeviceName`, `Model`, `TvosVersion`, `OSBuild` | Text | What the Apple TV reports. Name, Model and tvOS come from the discovery answer and stay empty when discovery fails. OS Build comes over the now-playing connection |
| MONITOR | `Monitor` | Toggle | See [Monitor](#monitor) |
| PLUGIN INFO: Build Version | (text) | | The plugin version |

The `Status` bar's value follows the connection state:

| Connection state (`Status` text) | `Status` value | Q-SYS status shown |
|---|---|---|
| `ready` | 0 | OK |
| `standby` | 1 | Compromised |
| `auth_failed`, `unsupported` | 2 | Fault |
| `unconfigured`, `idle` | 3 | Not Present |
| `backoff` | 4 | Missing |
| `resolving`, `connecting`, `verifying`, `session` | 5 | Initializing |

<!-- SCREENSHOT: the Setup page with the plugin connected -->

#### Apps

| Label on the page | Control | Type | What it does |
|---|---|---|---|
| APPS: Installed | `AppList` | Combo box | The installed apps, by name |
| Launch | `LaunchApp` | Trigger | Opens the app chosen in `AppList` |
| Refresh | `RefreshApps` | Trigger | Reads the app list again |
| Launch ID | `LaunchID` | Text | Type a bundle ID (`com.netflix.Netflix`) or a URL and press Enter to open it |
| USERS: User | `UserList` | Combo box | The user accounts |
| Switch | `SwitchUser` | Trigger | Switches to the user chosen in `UserList` |
| Refresh | `RefreshUsers` | Trigger | Reads the user list again |
| Keyboard on screen | `KeyboardActive` | LED | Lit while a text field on the TV has focus |
| Text | `KeyboardText` | Text | Shows the focused field's text. Typing here and pressing Enter replaces it |
| Clear | `KeyboardClear` | Trigger | Clears the focused field |

#### Speakers

These need the now-playing connection. All of them are unverified on hardware (H-18).

| Label on the page | Control | Type | What it does |
|---|---|---|---|
| Device | `OutputList` | Combo box | The speaker list: the `Speakers` property entries first, then the Apple TV's group, then scan results |
| Only, Add, Remove | `OutputOnly`, `OutputAdd`, `OutputRemove` | Trigger | Plays on the chosen speaker only, adds it to the group or removes it |
| Refresh | `OutputRefresh` | Trigger | Reads the Apple TV's group again, and scans when `Speaker Scan` is on |
| Volume | `OutputVolume` | Fader, 0 to 100 | The chosen speaker's volume |
| Selected | `OutputSelected` | Text | The speakers the Apple TV reports as playing, separated by commas |
| Status | `OutputStatus` | Text | The result of the last change: `none`, `working`, `changed`, `no_change`, `add_remove_failed`, `not_groupable`, `no_multi_device`, `device_not_found` or `scan_failed` |

#### Advanced

| Label on the page | Control | Type | What it does |
|---|---|---|---|
| TOUCH SURFACE | `SwipeUp`, `SwipeDown`, `SwipeLeft`, `SwipeRight` | Trigger | A 200 ms swipe across the touch surface |
| Tap | `Tap` | Trigger | Taps the touch surface |
| Seek to (s) | `Position` | Knob, seconds | Shows the play position. Setting it jumps there. Needs the now-playing connection |
| Skip by (s) | `Skip` | Knob, seconds, -3600 to 3600 | Set a value to skip by that many seconds. It returns to 0 after sending |
| App ID | `AppID` | Text | The playing app's bundle ID |
| Sender App | `SenderApp` | Text | The app casting to the Apple TV |
| Artwork State | `ArtworkState` | Text | `none`, `loading`, `ready`, `url_only`, `too_large` or `failed` |
| Artwork URL | `ArtworkURL` | Text | The artwork URL, when the app gives one |

### Album art

With `Artwork` and `Now Playing` on, the plugin puts the picture on the `Artwork` button's Legend:

- When the app gives an artwork URL, the Core downloads it with a 10 s timeout. The Core needs a route to the internet for this.
- Otherwise the plugin asks the Apple TV for the picture (about 250 px) over the now-playing connection.
- JPEG, PNG and SVG are shown. Anything else shows a picture glyph instead. A picture over 512 KB is dropped and `ArtworkState` shows `too_large`.
- The picture clears when playback stops or goes idle, when the app changes, when the now-playing connection drops and when the plugin leaves `ready`.

How a Core's UCI and a touch panel draw a picture on a button Legend is unverified (H-21).

### Wake, sleep, reboot and network loss

| Event | What the plugin does |
|---|---|
| The design starts (deploy, Core boot, F6) | Waits a random 0 to 10 s, then connects (with Monitor on). This connect may wake the Apple TV and the display (H-1) |
| The Apple TV goes to sleep | Closes the now-playing connection at once and clears the now-playing fields, so no stale title shows. If the Apple TV also closes Companion, the plugin enters `standby` with `PowerState` `asleep` and sends nothing more |
| `PowerOn` right after `PowerOff` | The driver holds the wake until 6 s after its own `PowerOff`, because the Apple TV ignores an earlier one, and sends it once more if the Apple TV hasn't woken 6 s later. A sleep from the Siri Remote or another controller doesn't start the wait |
| The Apple TV is woken with its own remote while the plugin is in `standby` | The plugin does not notice, because it sends nothing to a sleeping Apple TV. It stays in `standby` until the next command or until Monitor is switched off and on. Any key press reconnects |
| The Apple TV wakes while connected | `PowerState` follows the Apple TV's events, and the now-playing connection opens again |
| The Apple TV reboots, or the network drops while it was awake | One retry at once, then retries after 1 s, doubling up to 60 s, with 20 % jitter |
| Three authentication failures in a row | `auth_failed`, and the plugin stops trying. Pair again or paste new credentials |
| The Core reboots | Same as the design starting. Credentials pasted in Designer are in the design file. Credentials written by on-Core pairing and never copied back may be lost (H-14) |

At connect the plugin asks for the power state, so `PowerState` is filled at once on tvOS 27. tvOS 26.5 may not answer that request, and then `PowerState` stays `unknown` until the Apple TV sends its next power event.

Whether tvOS keeps the Companion connection open while asleep is unmeasured (H-2).

### Multiple Apple TVs

1. Add one block per Apple TV. Each has its own properties, its own credentials and its own pages.
2. Give each block a component name that says where it is, such as `ATV Lobby`. A UCI or a script then reads clearly.
3. Pair each Apple TV on its own, with its own PC tool run or its own **Pair** press. A credential works only with the Apple TV it was paired with.
4. Instances share nothing. Each waits its own random 0 to 10 s at start, which spreads the load of many handshakes.

Each instance uses up to four TCP sockets and two UDP sockets. Several instances on one Core are unmeasured (H-14 and H-15).

## Check it works

1. Deploy the design (or press F6 for emulation).
2. Wait for the `Status` bar to turn green (Q-SYS status OK). Its text and `StatusText` read `ready`. Through the PC shim this took about 10 to 20 s, start delay included. A Core may take longer (H-6). With **Monitor** off, `Status` stays at `idle` after the start, and the plugin connects only when a command arrives. Press **TV** (`Home`) once, then wait for `ready`.
3. On the Setup page: **Connected** is lit; **Now Playing** is lit when the Apple TV is awake and an AirPlay credential is stored; **Paired: Companion** and **Paired: AirPlay** are lit.
4. DEVICE INFO shows the Apple TV's name, model and tvOS version. On a cross-subnet install, where discovery fails, these three stay empty even when the plugin is `ready`.
5. `PowerState` on the Remote page shows `awake`.
6. Press **TV** (`Home`). The Apple TV shows its Home screen.
7. Play something in the TV app or Music. On Now Playing, `Title` fills, `PlayState` shows `playing`, the `Progress` bar moves and the artwork appears.
8. Press **Pause**. `PlayState` changes to `paused`.

### Dry run in Designer emulation (F6)

You can run the plugin in Designer's emulation on a PC before you touch a Core. With the PC on the Apple TV's subnet, set `IP Address` to the Apple TV's address, paste the two strings into **Companion** and **AirPlay**, and press F6. The plugin then talks to the real Apple TV from the PC. That is how it was tested in Designer 10.5.1, where pairing, Pair-Verify, the remote, and now playing with album art all worked. Emulation can't measure a Core's CPU budget, the timer floor or the `Crypto` output form, so H-6, H-14 (the Core half), H-16 and H-21 stay open even when it passes.

## Limits and unverified parts

No Core has run this plugin. These items stay unverified until they are measured on a Core or on the Apple TV:

| H-test | What it decides | What to expect until then |
|---|---|---|
| H-1 | Which connect step wakes a sleeping Apple TV and, through HDMI-CEC, the display | With Monitor on, a Core reboot or a reconnect may wake the room |
| H-6 | Whether a Core's Lua limits allow the plugin's crypto work per timer tick, and the timer floor | The `Slice Budget` default may change. A Core may log "Max execution limits exceeded" |
| H-14 | Whether a value the plugin writes at run time survives a Core reboot and a redeploy. Also UDP send and receive, four sockets per instance and runtime combo-box choices | Copy on-Core pairing results into the design. `AppList` and the other combo boxes may not fill |
| H-16 | On-Core pairing on a real Core: time, ticks and whether the Apple TV tolerates the wait | Use the PC tool if on-Core pairing fails |
| H-17 | Controlling content that a phone casts to the Apple TV with AirPlay | Transport keys may not reach the phone's app |
| H-18 | AirPlay speakers: listing, grouping, per-speaker volume and the speaker scan | The Speakers page may not work. Keep `Speaker Scan` off |
| H-21 | How a UCI, a touch panel and the web viewer draw album art on a button Legend | The picture may not show, or may not refresh |

H-2 (the Companion connection while asleep), H-4 (port stability across reboots), H-15 (several Apple TVs on one Core) and H-19 (artwork sizes per app) are also open.

On tvOS 27 the now-playing connection needs the plugin to ask for artwork updates, or the Apple TV sends no now-playing state. All cores, this plugin included, ask for them.

The table below comes from the feature registry the drivers are built from. `Y?` means the feature is built and tested against fakes, with its Q-SYS mechanism unverified. An empty H-n cell means the registry names no H-test for that row. The rows for on-Core pairing (`PairStart`, `PairCancel`, `PairPIN`) are like that. H-16 and H-6 in the table above cover them.

<!-- BEGIN GENERATED limits -->
| Surface | Feature | Name | Support | Reason | H-n |
|---|---|---|---|---|---|
| qs | pair.start | PairStart | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| qs | pair.cancel | PairCancel | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| qs | pair.pin | PairPIN | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| qs | out.refresh | OutputRefresh | Y? | re-reads the Apple TV group; also scans when the speaker scan setting is on | H-18 |
| qs | out.only | OutputOnly | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| qs | out.add | OutputAdd | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| qs | out.remove | OutputRemove | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| qs | out.volume_set | OutputVolume | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| qs | conn.tunnel_state | - | C | no surface |  |
| qs | app.active_index | - | C | no surface |  |
| qs | np.airplay_active | AirPlayActive | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| qs | np.sender_app | SenderApp | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| qs | np.artwork_url | ArtworkURL | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| qs | np.artwork_file | - | C | no surface |  |
| qs | np.artwork_local_url | - | C | no surface |  |
| qs | np.artwork_cws_path | - | C | no surface |  |
| qs | np.artwork_bytes | Artwork | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| qs | np.artwork_image_url | - | C | no surface |  |
| qs | np.artwork_state | ArtworkState | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| qs | out.count | - | Y? | via OutputList | H-18 |
| qs | out.name | OutputList | Y? | pasted entries first, scan results behind; selection only from the Apple TV group report (DC-38) | H-18 |
| qs | out.selected | OutputSelected | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| qs | out.volume | OutputVolume | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| qs | out.status | OutputStatus | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| qs | pair.state | PairStatus\|PairBusy | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| qs | pair.pin_requested | PINRequested | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| qs | speaker_scan | Speaker Scan | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| qs | speakers | Speakers | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| qs | transport.play | Play | Y | AirPlay cast control unverified (A-8) | H-17 |
| qs | transport.pause | Pause | Y | AirPlay cast control unverified (A-8) | H-17 |
| qs | transport.play_pause | PlayPause | Y | AirPlay cast control unverified (A-8) | H-17 |
| qs | transport.stop | Stop | Y | AirPlay cast control unverified (A-8) | H-17 |
| qs | transport.next | Next | Y | AirPlay cast control unverified (A-8) | H-17 |
| qs | transport.previous | Previous | Y | AirPlay cast control unverified (A-8) | H-17 |
| qs | transport.skip_forward | SkipForward | Y | AirPlay cast control unverified (A-8) | H-17 |
| qs | transport.skip_back | SkipBack | Y | AirPlay cast control unverified (A-8) | H-17 |
| qs | transport.skip | Skip | Y | AirPlay cast control unverified (A-8) | H-17 |
| qs | transport.seek | Position | Y | AirPlay cast control unverified (A-8) | H-17 |
<!-- END GENERATED limits -->

## If something fails

Look at `StatusText`, `LastError` and `ErrorCode` on the Setup page first. Most rows below start from what they show.

| Symptom | Cause | Fix |
|---|---|---|
| `StatusText` shows "Set the IP Address property or the IPAddress control" | `IP Address` and the `IPAddress` control are both empty | Type the address into `IPAddress`, or set the property and deploy again |
| `StatusText` starts with "IPAddress:", "CompanionPort:" or "AirPlayPort:" | A value written to that control isn't a valid address or port. The plugin kept the connection it had | Write a valid value, or clear the control to use its property |
| `StatusText` shows "Credentials don't match this Apple TV: press Pair" | The address now points at a different Apple TV from the one the credentials belong to | Put the old address back, or press **Pair** to pair with this Apple TV |
| `Status` shows `unconfigured`, `ErrorCode` shows `credential_missing` | No Companion credential | Pair (Path A or B), or paste the Companion string |
| `StatusText` or `LastError` shows "Credential invalid", or `ErrorCode` shows `credential_missing` although a Companion string is pasted | A damaged string, a string in the wrong field, or the label `Companion:` pasted with it. See [Paste the credentials](#paste-the-credentials) | Paste only the part that starts with `ATVC1.` into Companion and `ATVA1.` into AirPlay |
| `StatusText` shows "port unknown", or **Pair** fails with `port_unknown` | Discovery got no answer, usually because the Core is on another subnet, and `Companion Port` is 0 | Find the port with the PC tool's `discover` and type it into `Companion Port` |
| `Status` cycles between `connecting` and `backoff`, and `ErrorCode` may show `unreachable` or `timeout` | No route to the Apple TV, the wrong address, a firewall, or the Apple TV is off at the wall | Ping the Apple TV from the Core's network, check the address and the [ports](#network-and-firewall) |
| `Connected` is lit, `NowPlayingConnected` stays off, `ErrorCode` shows `allow_access` | **Allow Access** on the Apple TV is stricter than Everyone on the Same Network | Change it under **Settings > AirPlay and HomeKit > Allow Access**, then switch **Monitor** off and on. The plugin does not retry by itself |
| `NowPlayingConnected` stays off with no error | No AirPlay credential, `Now Playing` is off, or the Apple TV is asleep | Paste the AirPlay string, turn `Now Playing` on, or wake the Apple TV |
| `Status` shows `auth_failed`, `ErrorCode` shows `auth_failed` | Three authentication failures in a row. The pairing was removed on the Apple TV, or the credential belongs to another Apple TV | Pair again and paste the new strings |
| `Status` shows `unsupported`, `StatusText` starts with "Update tvOS" | tvOS below 15 | Update tvOS, then switch Monitor off and on |
| After **Pair**, `StatusText` shows "Apple TV has pairing disabled" and `PairStatus` does not change. Or `PairStatus` reads "Pairing failed" and `StatusText` reads "Pairing failed: pairing disabled. Use the PC pairing tool." | The Apple TV reports that PIN pairing is turned off. You see the first form when the plugin already has the discovery answer, and the second when it has to run discovery first | Check Allow Access, then run the PC tool's `discover`, which prints the reason under the Apple TV's line |
| `PairStatus` reads "Pairing failed", `StatusText` says "unreachable" | The PIN went in too late and the Apple TV closed the connection after about 30 s | Press **Pair** again and type the PIN within about 25 s, or use the PC tool |
| `StatusText` shows "PIN must be 4 digits" | The PIN field got something other than four digits | Type only the four digits |
| `PairStatus` reads "Pairing failed" with `pin_rejected` | A wrong PIN | Press **Pair** again and type the new PIN |
| A key press shows "Pairing already in progress" | Pairing is running | Finish it or press **Cancel** |
| Credentials gone after a Core reboot | They came from on-Core pairing and were never copied into the design (H-14) | Pair again, then follow [Keep credentials from on-Core pairing](#keep-credentials-from-on-core-pairing) |
| `PowerState` shows `asleep` and `Status` `standby`, but the TV is on | The Apple TV was woken with its own remote while the plugin was in standby | Press any key, or switch Monitor off and on |
| `PowerOn` takes about 6 s right after `PowerOff` | The driver holds the wake until 6 s after its `PowerOff`, because the Apple TV ignores an earlier one | Nothing to do. If the Apple TV still doesn't wake, see [Power on ignored right after power off](troubleshooting.md#power-on-ignored-right-after-power-off) |
| The Apple TV and the display turn on after a Core reboot | Monitor is on, and the start-up connect woke them (H-1) | Turn Monitor off if the room cannot accept it |
| `PowerState` stays `unknown` after connect | tvOS 26.5 may not answer the power-state request | It fills on the next power event. Update tvOS if you need it at connect |
| Seek, Shuffle or Repeat shows "Command not available now" | The now-playing connection is down | Check `NowPlayingConnected` |
| `AppList` or `UserList` stays empty | The list has not arrived, or the Core does not accept runtime combo-box choices (H-14) | Press **Refresh** on the Apps page. If it stays empty, use `LaunchID` |
| Artwork never shows | `Artwork` is off, the Core has no internet route for the URL, or the UCI does not draw the Legend picture (H-21) | Look at `ArtworkState` and `ArtworkURL` on the Advanced page |
| `ArtworkState` shows `too_large` | The picture was over 512 KB | Nothing to do: the plugin drops it on purpose |
| `StatusText` shows "Speakers property: entry skipped" | An entry in `Speakers` has no `=` or no value | Paste the string from the PC tool again, unedited |
| `OutputStatus` shows `device_not_found` or `not_groupable` | The Apple TV refused the speaker change (H-18) | Check the speaker is on and on the same network. Refresh the list |
| The Core log shows "Max execution limits exceeded" | The crypto work per tick is too much for this Core (H-6) | Report it with the Core model and firmware. Use the PC tool for pairing |
| Lines starting `[ATVOC]` in the debug output | A plugin callback failed. The line is redacted of secrets | Set `Debug` to `Basic`, reproduce, and report the lines |

### Update tvOS and re-pair

A minor tvOS update usually keeps both credentials. A major upgrade can reset AirPlay permissions and need AirPlay pairing again.

After any tvOS update:

1. Check **Settings > AirPlay and HomeKit > Allow Access** on the Apple TV. It must still be **Everyone on the Same Network**.
2. Check that `Status` returns to `ready` and that `NowPlayingConnected` lights.
3. If `ErrorCode` shows `allow_access`, fix Allow Access and switch **Monitor** off and on.
4. If `ErrorCode` shows `auth_failed`, or `NowPlayingConnected` stays off with an AirPlay error, pair again.
5. If the Core is on another subnet, check the Companion port again with the PC tool's `discover` (H-4).

To re-pair AirPlay only, run the PC tool with `--airplay-only` and paste just the new AirPlay string. This needs the bundle file from your first `pair` run at the `--out` path (by default `pairing-bundle.json` in the current folder), and the bundle must hold the Companion credential. Without it the tool stops with "bad_bundle: --airplay-only adds to a bundle that already holds a Companion credential; run pair first". If you deleted the bundle, run a full `pair` and paste both new strings.

```
python tools\pairing\atvoc_pair.py pair --host 192.168.100.50 --airplay-only
```

**Pair** on the Core always pairs both protocols when `Now Playing` is on.

## Reference

The [Q-SYS plugin reference](reference/qsys.md) lists every control with its type, values and support level.

The controls people use most:

| Control | Direction | Use it for |
|---|---|---|
| `Up`, `Down`, `Left`, `Right`, `Select`, `Menu`, `Home` | Command | A basic remote |
| `PlayPause`, `Previous`, `Next` | Command | Transport |
| `PowerOn`, `PowerOff`, `PowerToggle` | Command | Power |
| `Volume` | Both | The Apple TV volume, 0 to 100 |
| `LaunchApp` with `AppList`, or `LaunchID` | Command | Opening an app |
| `Status`, `StatusText` | Feedback | Whether the plugin is working |
| `PowerState` | Feedback | Awake or asleep |
| `Title`, `Artist`, `Album`, `AppName` | Feedback | What is playing |
| `PlayState`, `Progress`, `Duration`, `Remaining` | Feedback | Where playback is |
| `Artwork` | Feedback | Album art on a button |

## Worked examples

### Example 1: a basic remote on a touch panel

Goal: a UCI page with a clickpad, Back, TV, Play/Pause and power.

1. Install the plugin and add one block. Set `IP Address` to `192.168.100.50`.
2. Pair with the PC tool and paste both strings into the Setup page.
3. Save and deploy. Check that the `Status` bar is green and reads `ready`.
4. On the Remote page, Ctrl-drag onto the UCI: `Up`, `Down`, `Left`, `Right`, the **OK** key (`Select`), **Back** (`Menu`), **TV** (`Home`), `PlayPause` and **Power** (`PowerToggle`).
5. Ctrl-drag `PowerState` too, so the panel shows awake or asleep.
6. Deploy and test each key on the panel. Hold **OK**: the Apple TV opens a context menu, because the key stays down while the button is held.

To let a script or another component press the keys, tick their pins under **Control Pins** instead.

### Example 2: now-playing feedback to a panel

Goal: a panel shows the title, artist, a progress bar and album art, and hides the transport when nothing is playing.

1. Make sure `Now Playing` and `Artwork` are on and the AirPlay credential is pasted. `NowPlayingConnected` must be lit.
2. On the Now Playing page, Ctrl-drag onto the UCI: `Artwork`, `Progress`, `Title`, `Artist`, `Previous`, `PlayPause`, `Next`.
3. Ctrl-drag `Duration` and `Remaining` from the TRACK section. They are text in `m:ss` form, ready to show.
4. To hide the transport when nothing plays, tick the `PlayState` pin and use its text: `playing`, `paused`, `idle`, `stopped`, `seeking` or `loading`. Show the transport for `playing` and `paused`.
5. To grey out a key the app does not accept, use the matching LED pin: `CanNext` for Next, `CanPrevious` for Previous, `CanPause` for Pause.
6. Deploy. Play music on the Apple TV. The panel shows the track and the artwork.

When the Apple TV goes to sleep the fields clear, so the panel never shows an old title as playing.

<!-- SCREENSHOT: a UCI page with artwork, title, artist, progress bar and transport -->

### Example 3: two Apple TVs on one Core

1. Add two blocks. Name them `ATV Lobby` and `ATV Boardroom`.
2. Set each block's `IP Address`.
3. Pair each Apple TV with the PC tool. Use `--out lobby.json` and `--out boardroom.json` so the bundles do not overwrite each other.
4. Paste each pair of strings into its own block.
5. Deploy. Each block connects within 0 to 10 s of the start, at its own random time.

## Security

The two credential strings are the keys to the Apple TV. Anyone who has them can control it from anywhere on the network.

- **Script Access and QRC can read them.** `CompanionCredential` and `AirPlayCredential` hold the strings in plain text. A script with access to the component, or a QRC client on the Core's network (QRC listens on TCP 1710), can read both when the component's Script Access setting allows it. Set the block's **Script Access** property to the narrowest choice your design needs. If no script and no outside control system talks to this block, give it no script access.
- **The design file is not encrypted.** The strings are saved in the `.qsys` file. Store and send design files as you would a file with passwords in it. Clear the two controls before you share a design with someone outside the project.
- **The plugin keeps the strings in one place.** It writes them only to the two controls. The controls have no pins, and the plugin's log lines are redacted of secrets.
- **The PC tool's output is a secret.** It prints the compact strings, and `pairing-bundle.json` holds the private keys. Once the strings are in the design, keep the bundle in a password manager if you may need to re-pair AirPlay only, because `--airplay-only` needs it. Otherwise delete it.
- **Remove a lost credential.** On the Apple TV, the paired controller is listed under **Settings > Remotes and Devices**. Remove it there, then pair again.

<!-- SCREENSHOT: the block's Properties pane with the Script Access property shown -->

## FAQ

**Do I need the PC tool at all?**
For control alone you can skip it, because **Pair** on the Core pairs both protocols. You need the tool for the `Speakers` string, and it is the tested pairing path.

**Why must I type the PIN so fast on the Core?**
The Apple TV closes a connection that has been quiet for about 30 s, and the plugin needs a few seconds after the PIN to compute its answer. About 25 s is what is left for you.

**Can the plugin find the Apple TV by itself?**
No. Type its address into `IP Address`. The plugin finds the ports with one direct query to that address.

**Does the plugin keep the Apple TV awake?**
With Monitor on it holds the connection open, and it sends nothing to an Apple TV it knows is asleep. Connecting after a Core reboot may wake it (H-1).

**Why does the volume do nothing?**
`Volume`, `VolumeUp` and `VolumeDown` go to the Apple TV, which passes them to the TV or receiver over HDMI-CEC or IR. Check the Apple TV's own volume control setting. `CanVolume` is only a hint: the plugin sends a volume change whether it is lit or not, and a change can work while it is off.

**Why does `PowerState` say `asleep` when the TV is on?**
Someone woke the Apple TV with its own remote while the plugin was in standby. Press any key.

**Can I control what a phone casts to the Apple TV?**
`AirPlayActive` and `SenderApp` show the cast. Whether transport commands reach the phone's app is unverified (H-17).

**Where do the pages show on a touch panel?**
The pages are the plugin's own view in Designer, and a touch panel shows only a UCI. Copy the controls you want onto a UCI.

**Does the plugin work over a VPN or across subnets?**
Discovery does not cross subnets. Set `Companion Port` by hand, as in [Network and firewall](#network-and-firewall). The Core still needs TCP access to every port the Apple TV uses.
