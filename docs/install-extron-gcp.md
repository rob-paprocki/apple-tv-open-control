# Install on Extron Global Configurator Professional (GCP)

This guide is for an AV integrator who controls an Apple TV from an Extron Pro xi processor programmed in Global Configurator Professional (GCP). It covers pairing, loading the driver package into GCP, getting the credentials into it, and what each command and status does.

> [!IMPORTANT]
> Supported processors: Extron Pro xi processors (the IPCP Pro xi family, including the Q xi models) on firmware 1.8.10 or later. So far it has run on an IPCP Pro PCS1 xi running firmware 1.14. The driver hasn't been tried on xi firmware before 1.8.10, and that firmware isn't supported. Processors that aren't Pro xi aren't supported: the driver logs one line and stays off.

The driver is a GCP device driver package, `apple_tv_4k_v1_1.pkp`. GCP lists it as the model `Apple TV 4K` from `Apple`, device type Media Player, version 1.1. One device in a GCP project drives one Apple TV. It covers the remote keys, power, transport, volume, now-playing text, launching an app by ID, the on-screen keyboard, AirPlay speakers and pairing status. The package carries an Extron-style communication sheet (a PDF) that lists every command and status in GCP's groups.

Every row GCP shows is listed in the [GCP driver reference](reference/extron-gcp.md).

## What it has run on

Version 1.0 ran in November 2026 on this setup:

| Part | Version |
|---|---|
| Apple TV | Apple TV 4K (3rd generation, AppleTV14,1) on tvOS 27.2.1 |
| Processor | IPCP Pro PCS1 xi, firmware 1.14.0000-b010 |
| Touch panel | TLP Pro 1025T, firmware 3.14.0000-b003 |
| GCP | 3.34.1 |

Version 1.1 is the same driver with two additions: its communication sheet says which processors and firmware are supported, and on firmware before 1.8.10 it writes a warning to the processor log.

What worked there: the remote keys, power, transport, volume, now-playing text and time on panel labels, the connection and error statuses, credential import from a panel button, and the speaker scan filling the speaker slots. Replace Driver from 0.111 to 0.112 kept every button and feedback mapping.

Pairing on the processor and speaker grouping haven't run yet, and GCP can't show album art. [Limits and unverified parts](#limits-and-unverified-parts) lists everything still open.

If you can program the processor in Global Scripter instead, the [Global Scripter module](install-extron-gs.md) runs the same core and adds `Refresh Apps`, `Refresh Users` and album art on Dynamic Images (H-20).

## Before you start

### What you need

| Item | Version or detail | Why |
|---|---|---|
| Apple TV | Apple TV HD or Apple TV 4K on tvOS 15 or later. Tested on an Apple TV 4K (3rd generation) with tvOS 27.2.1 | tvOS below 15 is refused with "Update tvOS (15 or later required)" |
| Processor | An Extron Pro xi processor (the IPCP Pro xi family, including the Q xi models) on firmware 1.8.10 or later. Tested on an IPCP Pro PCS1 xi on firmware 1.14 | Runs the driver. On anything that does not report `Pro xi`, the driver logs one line and stays off |
| Global Configurator Professional | 3.34.1. Older versions are untested | To add the driver to a project |
| The `.pkp` file | `apple_tv_4k_v1_1.pkp`, in `apple-tv-open-control-1.0.0-extron-gcp.zip` on the [1.0.0 release](https://github.com/rob-paprocki/apple-tv-open-control/releases/tag/v1.0.0) | The driver |
| A Windows PC with Python 3.11 or later | Only for the PC pairing tool, `tools/pairing/atvoc_pair.py` | To pair, list app IDs and print a speaker list |
| A fixed IP address for the Apple TV | A DHCP reservation or a static address | You type the address into GCP. The driver doesn't browse for Apple TVs |

### Set up the Apple TV

1. Give the Apple TV a fixed IP address. A DHCP reservation on the router or switch is the usual way. Write it down.
2. On the Apple TV, open **Settings > AirPlay and HomeKit > Allow Access** and choose **Everyone on the Same Network**. With a stricter setting the now-playing connection gets an empty reply and the driver reports the `Allow Access` error.
3. Update tvOS if it is below 15 (**Settings > System > Software Updates**).
4. Leave the Apple TV awake on the Home screen while you pair. A PIN appears on the TV during pairing, so someone must be able to read it.

### Network and firewall

The processor starts every connection. The Apple TV never connects to the processor.

| From | To | Protocol and port | When | What it is |
|---|---|---|---|---|
| Processor, an ephemeral UDP port | Apple TV, UDP 5353 | Unicast DNS-SD query. The answer comes back to the same port | Before every connect, two tries 1 s apart | Finds the Companion and AirPlay ports and reads the tvOS version. The driver doesn't bind port 5353 |
| Processor | Apple TV, the Companion TCP port | TCP | All the time while connected | Control: keys, power, apps, keyboard, volume. The port comes from the DNS-SD answer. With no answer the driver uses the device's Port field, then the last port it found |
| Processor | Apple TV, the AirPlay TCP port, usually 7000 | TCP (AirPlay control) | While the Apple TV is awake and an AirPlay credential is stored | The now-playing connection |
| Processor | Apple TV, the AirPlay event and data ports | TCP | Same as above | The Apple TV assigns these ports at run time. Allow any TCP port from the processor to the Apple TV, or keep both on one VLAN with no filtering |
| Processor, an ephemeral UDP port | 224.0.0.251, UDP 5353 | One DNS-SD query | Only when `Speaker Scan` `Refresh` is sent and the scan is on (the default) | The AirPlay speaker scan |
| A PC with the pairing tool | Apple TV, the same ports as above | TCP and UDP | Only while you pair, list apps or list speakers | The PC tool |

The driver downloads no artwork and needs no internet access. Each device holds up to four TCP sockets to its Apple TV (Companion, AirPlay control, event and data) and one short-lived UDP socket.

Keep the processor and the Apple TV on one subnet if you can. An Apple TV answers the DNS-SD query only from its own subnet. Across subnets the driver falls back to the Port field, and tvOS can change its Companion port after a restart.

## Pair

The driver needs two credentials:

- **Companion**, the control credential. Without it the driver does not connect. Its compact string starts with `ATVC1.`.
- **AirPlay**, the now-playing credential. Without it the remote still works, but now playing and speakers stay empty. Its compact string starts with `ATVA1.`.

Each string is a secret. Anyone who has it can control the Apple TV. Read [Security](#security) before you store it anywhere.

Pair with the PC tool. The driver's `Pair` and `PIN` commands, for pairing on the processor, are hard to use from GCP (see [Pairing on the processor](#pairing-on-the-processor)).

### Pair with the PC tool

1. Put the tool on a PC on the same network as the Apple TV. Python 3.11 or later must be installed. Download `apple-tv-open-control-1.0.0-pairing-tool.zip` from the [1.0.0 release](https://github.com/rob-paprocki/apple-tv-open-control/releases/tag/v1.0.0) and unzip it. It unzips to two folders side by side:

   ```
   <folder>\tools\pairing\atvoc_pair.py
   <folder>\core\python\atvoc\...
   ```

   The tool finds the core at `core\python`, two levels up from its own file. With any other layout it stops with an import error.
2. Open a Command Prompt in the unzipped folder (`<folder>` above). Every command below runs from there.
3. Optional: find the Apple TV and check that it can pair.

   ```
   python tools\pairing\atvoc_pair.py discover
   ```

   Each line shows the address, the model, `companion=<port> airplay=<port>` and `osvers=<tvOS version>`. The `companion=` port is the one to type into GCP's Port field if the processor is on another subnet. Any reason the Apple TV cannot pair is printed under its line.
4. Pair, using the Apple TV's address:

   ```
   python tools\pairing\atvoc_pair.py pair --host 192.168.100.50
   ```

   If `pairing-bundle.json` is already in the folder, the tool stops with `exists: pairing-bundle.json already exists (use --force to replace it)`. Add `--force` to replace it, or `--out <file>` to write a new file.

5. A four-digit PIN appears on the TV. Type it at the `PIN shown on the Apple TV for ...` prompt and press Enter.
6. A second PIN appears for AirPlay. Type it the same way.
7. The tool writes `pairing-bundle.json` and prints lines like these (shortened here):

   ```
   Companion: ATVC1.xxxxxxxxxxxxxxxx...
   AirPlay: ATVA1.xxxxxxxxxxxxxxxx...
   ```

   Hint lines for each platform follow the strings. On GCP, the Extron line's `ImportCredential` is the `Import Credential` command (see [Load the credentials](#load-the-credentials)). After the hints, the tool checks each new credential with a Pair-Verify before it finishes.
8. To print the strings again later:

   ```
   python tools\pairing\atvoc_pair.py export pairing-bundle.json --compact
   ```

The tool's output holds private keys. Treat the window, `pairing-bundle.json` and any copy of the strings as you would a password. Do not paste them into email, chat or a ticket.

Useful options for `pair`:

| Option | Effect |
|---|---|
| `--host <ip>` | The Apple TV to pair. Without it the tool discovers one, and stops if it finds none or more than one |
| `--companion-only` | Pairs Companion only |
| `--airplay-only` | Pairs AirPlay only, and adds it to an existing bundle that already holds a Companion credential. It needs no `--force` |
| `--out <file>` | Writes the bundle to another file. The default is `pairing-bundle.json` |
| `--force` | Overwrites an existing bundle file. A full re-pair in the same folder needs it |
| `--name <name>` | The device name written into the bundle. The default is `Apple TV` |
| `--client-name <name>` | The name the Apple TV shows for this controller. The default is `Apple TV Open Control` |
| `--companion-port <port>`, `--airplay-port <port>` | Use this port in place of the one discovery finds |
| `--apps` | Lists the apps and users after pairing, the same as the `apps` command below |

To check a bundle later, for example after a tvOS update, run `verify`. It runs a Pair-Verify for each credential in the bundle:

```
python tools\pairing\atvoc_pair.py verify pairing-bundle.json
```

Pair each controller on its own. Two controllers using the same pairing knock each other off the Apple TV, and neither reaches `Ready`.

### Get the app IDs and user IDs

`Launch App` opens an app by its bundle ID, and `Switch User` switches to an account by its ID. Get both lists from the Apple TV:

```
python tools\pairing\atvoc_pair.py apps pairing-bundle.json
```

The tool prints `Apps:` with one `bundle ID<TAB>name` line per app, then `Users:` with one `account ID<TAB>name` line per user. Copy the IDs you need. For example `com.netflix.Netflix` opens Netflix. A `Launch App` value that starts with a URL scheme opens as a URL.

### Get a speaker list (optional)

`Speaker Scan` `Refresh` finds the AirPlay speakers on the processor's network by itself, so most rooms don't need this. To name speakers the scan can't reach, run this on a PC on the speakers' subnet:

```
python tools\pairing\atvoc_pair.py speakers pairing-bundle.json
```

It prints `Speakers: Name=UID;Name=UID;`. Send that whole string, without the `Speakers: ` label, with the `Speakers` command (see [AirPlay speakers](#airplay-speakers)).

### Pairing on the processor

The driver has `Pair` (`Start`, `Cancel`) and `PIN` commands. `Pair` `Start` makes the Apple TV show a PIN, and the `Pairing` status reads `Wait Companion Pin`. The PIN must then reach the driver within about 25 seconds, because the Apple TV closes a quiet Companion connection about 30 seconds after it shows a PIN. A second PIN follows for AirPlay.

In GCP, the text a `PIN` command sends is the value you enter when you configure the command. The PIN changes on every pairing, so there's no time to reconfigure and upload. Whether GCP can pass text typed on a panel to a driver command at run time hasn't been tried. Use the PC tool.

## Install

### Get the package

The package is `apple_tv_4k_v1_1.pkp`, the GCP driver 1.1. It's in `apple-tv-open-control-1.0.0-extron-gcp.zip` on the [1.0.0 release](https://github.com/rob-paprocki/apple-tv-open-control/releases/tag/v1.0.0).

### Load the package into GCP

1. Close GCP.
2. Copy `apple_tv_4k_v1_1.pkp` into GCP's driver library folder. In GCP 3.34.1 it is `C:\Users\Public\Documents\extron\driver3`. If yours isn't at that path, run this in a Command Prompt to find it:

   ```
   dir /s /b /ad C:\driver3
   ```

   Older GCP versions may keep `DataFile.dat` and `DriverLookup.dat` in that folder. If yours does, back both files up first.
3. Start GCP and open Driver Manager. The model `Apple TV 4K` from `Apple` is listed at version 1.1.
4. To undo, close GCP and delete the file from the folder. If you backed up `.dat` files, put them back.

### Add the Apple TV to the project

1. In your GCP project, add a device that uses the `Apple TV 4K` driver on the processor's LAN port, the way you add any Ethernet device driver.
2. Set its IP address to the Apple TV's address.
3. Leave the Port at `49153` unless you know the Apple TV uses another one (see [Device settings](#device-settings)).
4. Add one device for each Apple TV.

### Update to a newer package

Use Replace Driver. Each build gives every command, parameter and state the same ID it had before, so GCP keeps every button and feedback mapping. That was checked going from 0.111 to 0.112 in GCP 3.34.1.

1. Close GCP. Keep a copy of the old package somewhere outside the driver folder.
2. Copy the new package into the driver folder.
3. Start GCP. In the project, use Replace Driver on the Apple TV device and pick the new version.
4. Check the mappings. No row should show a `!`.
5. Build and upload.

Give each new package a higher version: GCP may not offer one with the same or a lower version as an update. Builds before 0.111 paired many rows wrongly on Replace Driver, because the copied commands carried a hidden Extron name. Coming from one of those, map the buttons and feedback again once. Later updates keep them.

## Configure

### How GCP shows the driver

GCP files the rows in five groups: General, Pairing, Remote, Now Playing and Speakers. Some rows take a qualifier as well as a value:

| Row | Qualifier | Example |
|---|---|---|
| `Navigation` | `Action`: `Tap` or `Hold` | `Navigation` `Up` with `Action` `Hold` holds Up for 1 second |
| `Speaker Select`, `Speaker Volume`, `Speaker Name`, `Speaker Selected` | `Slot`: 1 to 8 | `Speaker Select` `Only` on `Slot` 2 plays to the second speaker alone |
| `Link` | `Link`: `Companion` or `Now Playing` | `Link` `Now Playing` is `On` while the now-playing connection is up |
| `Available` | `Function`: `Play`, `Pause`, `Next`, `Previous`, `Skip`, `Seek`, `Volume`, `Shuffle`, `Repeat` | `Available` `Next` is `On` while the app accepts Next |
| `Device Info` | `Field`: `Name`, `Model`, `tvOS Version`, `OS Build`, `Status Text`, `Last Error` | `Device Info` `Last Error` is the last error as text |
| `Now Playing Info` | `Field`: `Title`, `Artist`, `Album`, `Album Artist`, `Genre`, `Series`, `App`, `App ID`, `Media Type`, `Sender App`, `Artwork URL`, `Time`, `Elapsed`, `Length`, `Remaining` | `Now Playing Info` `Time` reads `1:02 / 4:30` |
| `Now Playing Time` | `Field`: `Position`, `Duration`, `Remaining`, `Season`, `Episode` | The same times in seconds, `-1` when unknown |

In Button Actions, GCP marks a row with a yellow `A` when it can go on a press and a red `C` when it can be tested as a condition. Commands are actions and statuses are conditions. `Power`, `Volume`, `Captions`, `Keyboard Text`, `Shuffle` and `Repeat` are both: use the same row for the press and for the feedback. In `Power`, `On`, `Off` and `Toggle` are actions, and `Unknown`, `Asleep`, `Awake`, `Screensaver` and `Idle` are conditions.

GCP polls each status. A poll never reaches the Apple TV: the driver answers it from the value it already holds, and the Apple TV sends changes as they happen.

The package keeps Extron's own `Connection Status` row. It reads `Connected` while the control connection is up.

### Device settings

| Setting | Default | What it does |
|---|---|---|
| IP Address | none | The Apple TV's IPv4 address. Without it the driver logs "Host is not set; no connection is made" and opens no connection |
| Port | `49153` | The Apple TV's Companion port, used only when the DNS-SD query gets no answer, for example across subnets. tvOS picks the port itself, usually 49153 (sometimes 49152 or 49154), and can change it after a restart. The pairing tool's `discover` prints it. Enter `0` to rely on DNS-SD alone |

These values are fixed in the GCP driver:

| Fixed value | Setting |
|---|---|
| AirPlay port | Found by DNS-SD. 7000 when the answer names none |
| Now playing | On. With an AirPlay credential stored, the driver opens the now-playing connection whenever the Apple TV is awake |
| Album art | Off. GCP gets the `Artwork URL` text only |
| Start delay | A random 0 to 10 s after the program starts |

### Commands that act as settings

The driver keeps these values in memory. A program restart puts them back to their defaults.

| Command | Default | Values | What it does |
|---|---|---|---|
| `Monitor` | `On` | `Off`, `On` | `On`: stay connected and keep feedback live. `Off`: connect only to carry a command, and disconnect 5 minutes after the Apple TV reports it is asleep. With Monitor on, a processor reboot or a reconnect may wake the Apple TV and its display (H-1). To keep it off, send `Monitor` `Off` each time the program starts |
| `Speaker Scan` | `On` | `Refresh`, `On`, `Off` | `Refresh` reads the speaker list again and, while the scan is on, sends one AirPlay speaker query on the network. `On` adds the speakers a Refresh finds to the list. `Off` keeps only the `Speakers` list. Turning the scan on or off doesn't reconnect, and a scan goes out only on a Refresh |
| `Speakers` | empty | A `Name=UID;Name=UID;` string | Speakers to list ahead of the scan results. See [AirPlay speakers](#airplay-speakers) |

A change to `Speakers` makes the driver close its connections and start again: every status goes back to its default, the driver waits a new random 0 to 10 s before it connects, a pairing on the processor that was running is lost, and the reconnect may wake the Apple TV (H-1). Sending the same value again does nothing.

### Load the credentials

`Import Credential` takes one credential string. The `ATVC1.` or `ATVA1.` prefix tells the driver which one it is, so the same row loads both.

1. Make a button or macro that sends `Import Credential` with the text after `Companion: ` in the tool's output. It starts with `ATVC1.`. Do not include the label `Companion:`.
2. Make another that sends `Import Credential` with the text after `AirPlay: `. It starts with `ATVA1.`.
3. Upload the project and send both once.
4. `Paired` `Companion` and `Paired` `AirPlay` turn On, and the driver connects.

The driver also accepts pyatv's long hex form. A damaged string sets `Error Code` to `Credential Invalid`. A compact string is under 200 characters.

The driver writes the credentials to a file in the processor's file space, named from the IP address (`atvoc_192_168_100_50.json` for `192.168.100.50`), and reads them from there at the next start. Whether that file survives a processor reboot under GCP hasn't been measured. A macro that sends both strings at every program start is the dependable setup: importing a credential the driver already holds leaves a working connection alone. That macro keeps the strings in the project file, so read [Security](#security).

### AirPlay speakers

1. Send `Speaker Scan` `Refresh`. The driver reads the Apple TV's speaker group and scans the network.
2. `Speaker Name` slots 1 to 8 fill: the `Speakers` entries first, then the speakers the scan found. `Speaker Selected` is `On` for each speaker the Apple TV reports as playing, and `Speaker Volume` shows its volume, 0 to 100.
3. To change speakers, send `Speaker Select` with the slot and `Only` (play on this speaker alone), `Add` (add it to the group) or `Remove` (take it out). `Speaker Volume` with a slot sets that speaker's volume.

A scan doesn't wake a sleeping Apple TV. The driver knows a speaker by its psi, or by its MAC address (deviceid) when it announces no psi, the way tvOS does. A speaker list printed by an older pairing tool may give an AirPort Express by another ID; run the `speakers` command again.

The scan filled the speaker slots on the PCS1 xi. Grouping and per-speaker volume haven't been measured (H-18).

Every speaker command needs the now-playing connection. While `Link` `Now Playing` is `Off` it fails, and `Error Code` reads `Not Available`. An action on a slot with no speaker logs "Speaker slot N is empty".

The result of each speaker request shows in `Device Info` `Last Error` as `Speaker:` plus the result. The results `None`, `Working` and `Changed` are not written. The others are:

| `Last Error` reads | Meaning |
|---|---|
| `Speaker: No Change` | The request changed nothing. This is not a failure |
| `Speaker: Add Remove Failed` | The Apple TV refused the change with its error code 28 |
| `Speaker: Not Groupable` | The Apple TV refused the change with its error code 33 |
| `Speaker: No Multi Device` | The Apple TV refused the change with its error code 34 |
| `Speaker: Device Not Found` | The Apple TV refused the change with its error code 39 |
| `Speaker: Scan Failed` | The speaker scan failed |

### The remote keys

| What you want | Row | Value |
|---|---|---|
| Up, Down, Left, Right, Select, Menu (Back), Home (TV) | `Navigation` | `Up`, `Down`, `Left`, `Right`, `Select`, `Menu`, `Home` |
| Hold one of those keys for 1 second (context menus, the app switcher) | `Navigation`, `Action` `Hold` | The key |
| TV, Page Up, Page Down, Control Center, Screensaver, Siri, Channel Up, Channel Down | `Navigation` | The key's name |
| Volume up or down one step | `Navigation` | `Volume Up`, `Volume Down` |
| Swipe or tap the touch surface | `Navigation` | `Swipe Up`, `Swipe Down`, `Swipe Left`, `Swipe Right`, `Touch Tap` |
| Set the volume | `Volume` | 0 to 100 |
| Wake, sleep, toggle | `Power` | `On`, `Off`, `Toggle` |
| Play, Pause, Play/Pause, Stop, Next, Previous | `Transport` | The name |
| Scan | `Transport` | `Fast Forward` or `Rewind`, then `Scan Stop` |
| Skip 10 s | `Transport` | `Skip Forward`, `Skip Back` |
| Jump to a position | `Seek` | 0 to 86400 seconds |
| Shuffle, repeat | `Shuffle`, `Repeat` | `Off`/`On`; `Off`/`One`/`All` |
| Captions | `Captions` | `Off`, `On` |
| Open an app | `Launch App` | A bundle ID such as `com.netflix.Netflix`, or a URL |
| Switch user | `Switch User` | An account ID from the tool's `apps` output |
| Type into the focused text field | `Keyboard Text` | The text. It replaces what is there. An empty value clears the field |

Each `Navigation` command sends one tap unless `Action` is `Hold`. `Action` applies to Up, Down, Left, Right, Select, Menu and Home; every other value ignores it. GCP has no press and release, so holding a panel button doesn't hold the key.

`Seek`, `Shuffle` and `Repeat` need the now-playing connection. Without it they fail as `Not Available`. `Volume` goes to the Apple TV, which passes it to the TV or receiver over HDMI-CEC or to AirPlay speakers. `Available` `Volume` is only a hint: the driver sends a volume change either way.

### Wake, sleep, reboot and network loss

| Event | What the driver does |
|---|---|
| The program starts (upload, processor boot) | Waits a random 0 to 10 s, then connects (with Monitor on). This connect may wake the Apple TV and the display (H-1) |
| The Apple TV goes to sleep | Closes the now-playing connection at once and clears the now-playing statuses, so no old title shows. `Power` reads `Asleep` while Companion stays up. If the Apple TV then closes Companion, the driver enters standby and sends nothing more |
| The control connection drops, for any reason | The now-playing statuses clear. `Connection State`, `Power`, `Error Code`, `Pairing`, `Paired` and `Device Info` keep their last values. After a sleep, the driver sits in standby until a command or a wake. After a network drop it retries (`Resolving`, `Connecting`, `Backoff`) and fills everything again at `Ready`. The credentials are still stored: don't send them again |
| `Power` `On` right after `Power` `Off` | The driver holds the wake until 6 s after its own `Power` `Off`, because the Apple TV ignores an earlier one, and sends it once more if the Apple TV hasn't woken 6 s later. A sleep from the Siri Remote or another controller doesn't start the wait |
| The Apple TV is woken with its own remote while the driver is in standby | The driver doesn't notice, because it sends nothing to a sleeping Apple TV. Any command reconnects |
| The Apple TV wakes while connected | `Power` follows the Apple TV's events, and the now-playing connection opens again |
| After a wake, tvOS names one app as playing while another is playing | `Now Playing Info` shows the app that is playing, and `Transport` controls it |
| The Apple TV reboots, or the network drops | One retry at once, then retries after 1 s, doubling up to 60 s, with 20 % jitter |
| Three authentication failures in a row | `Connection State` reads `Auth Failed` and `Error Code` reads `Repair Needed`, and the driver stops trying. A refusal because **Allow Access** is too strict doesn't count toward the three. Only a credential sent with `Import Credential` starts the driver again. `Monitor` and other commands do not |
| The processor reboots | Same as the program starting. The credentials come back from the processor's file, which hasn't been measured under GCP yet. `Monitor`, `Speakers` and `Speaker Scan` go back to their defaults |

At connect the driver asks the Apple TV for its power state, so `Power` fills at once on tvOS 27. tvOS 26.5 may not answer that request, and then `Power` stays `Unknown` until the Apple TV sends its next power event. The play position is counted on the Apple TV's own clock, so a wrong processor clock doesn't move it. The Apple TV reports its volume only when it changes, so `Volume` reads 0 after a connect until the first change.

### Multiple Apple TVs

1. Add one GCP device per Apple TV, each with its own IP address.
2. Give each device a name that says where it is, such as `ATV Lobby`.
3. Pair each Apple TV on its own with the PC tool. Use `--out lobby.json`, `--out boardroom.json` and so on so the bundles don't overwrite each other. A credential works only with the Apple TV it was paired with.
4. Send each pair of strings to its own device.

Each device runs on its own and waits its own random 0 to 10 s at start, which spreads out the handshakes. Each credential file is named from its device's IP address, so two devices must not use the same address. Several Apple TVs on one processor haven't been measured (H-15).

## Check it works

Bind the statuses below to buttons or labels on a test page, upload the project, then:

1. Wait. The driver waits a random 0 to 10 s, then connects. On the PCS1 xi the handshake took about 1.3 s. `Connection State` reads `Ready` and `Link` `Companion` is `On`.
2. `Paired` `Companion` is `On`. `Paired` `AirPlay` is `On` if you sent the AirPlay string.
3. `Link` `Now Playing` is `On` while the Apple TV is awake and an AirPlay credential is stored.
4. `Power` reads `Awake`.
5. Send `Navigation` `Home`. The Apple TV shows its Home screen.
6. Play something in the TV app or Music. `Playback State` reads `Playing`, and `Now Playing Info` `Title` and `Time` fill.
7. Send `Transport` `Pause`. `Playback State` changes to `Paused`.

If `Connection State` cycles through `Resolving`, `Connecting` and `Backoff`, or `Error Code` is not `None`, go to [If something fails](#if-something-fails).

## Limits and unverified parts

Not measured yet:

| H-test | What it decides | What to expect until then |
|---|---|---|
| H-1 | Which connect step wakes a sleeping Apple TV and, through HDMI-CEC, the display | With Monitor on, a processor reboot, a reconnect or a `Speakers` change may wake the room |
| H-13 (the rest) | Pairing on the processor from GCP, and whether the credential file survives a processor reboot | Pair with the PC tool, and send the credentials from a startup macro |
| H-15 | Several Apple TVs on one processor | Each device runs on its own. Load is unmeasured |
| H-17 | Controlling content that a phone casts to the Apple TV with AirPlay | Transport commands may not reach the phone's app |
| H-18 | AirPlay speaker grouping and per-speaker volume | The scan and the speaker names work. `Only`, `Add`, `Remove` and `Speaker Volume` are untested |
| H-20 | Whether a GCP driver can show a picture | GCP shows the `Artwork URL` text only |

H-2 (the Companion connection while asleep) and H-4 (whether the Companion port stays put across reboots) are also open.

Limits that are certain, from the code:

- There is no `Refresh Apps`, `Refresh Users`, artwork image or now-playing tunnel state on GCP. Get app and user IDs with the pairing tool.
- GCP sends one tap per command. There is no press, release or double-tap.
- Supported: Pro xi processors on firmware 1.8.10 or later. Other Apple TV models use the same protocols but haven't been tested.

The table below comes from the feature registry the drivers are built from. `Y?` means the feature is built and tested against fakes, but its GCP mechanism hasn't run on a processor. `S` means the list is fixed when the package is built.

<!-- BEGIN GENERATED limits -->
| Surface | Feature | Name | Support | Reason | H-n |
|---|---|---|---|---|---|
| gcp | app.refresh | - | C | no surface |  |
| gcp | user.refresh | - | C | no surface |  |
| gcp | pair.start | Pair/Start | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| gcp | pair.cancel | Pair/Cancel | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| gcp | pair.pin | PIN | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| gcp | out.refresh | Speaker Action/Refresh | Y? | re-reads the Apple TV group; also scans when the speaker scan setting is on | H-18 |
| gcp | out.only | Speaker Action/Only | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| gcp | out.add | Speaker Action/Add | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| gcp | out.remove | Speaker Action/Remove | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| gcp | out.volume_set | Speaker Volume\|Speaker Slot | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| gcp | conn.tunnel_state | - | C | no surface |  |
| gcp | app.list | App List | S | static list fixed at package build |  |
| gcp | user.list | User List | S | static list fixed at package build |  |
| gcp | app.active_index | - | C | no surface |  |
| gcp | np.progress | - | C | no surface |  |
| gcp | np.airplay_active | AirPlay Active | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| gcp | np.sender_app | Sender App | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| gcp | np.artwork_url | Artwork URL | U? | artwork URL as text, with an image only if a named H-test passes |  |
| gcp | np.artwork_file | - | C | no surface |  |
| gcp | np.artwork_local_url | - | C | no surface |  |
| gcp | np.artwork_cws_path | - | C | no surface |  |
| gcp | np.artwork_bytes | - | C | no surface |  |
| gcp | np.artwork_image_url | - | C | no surface |  |
| gcp | np.artwork_state | Artwork State | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| gcp | out.count | - | Y? | via Speaker N Name | H-18 |
| gcp | out.name | Speaker N Name | Y? | pasted entries first, scan results behind; selection only from the Apple TV group report (DC-38) | H-18 |
| gcp | out.selected | Speaker N Selected | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| gcp | out.volume | Speaker N Volume | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| gcp | out.status | - | Y? | via Last Error | H-18 |
| gcp | pair.state | Pairing | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| gcp | pair.pin_requested | PIN Requested | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| gcp | speaker_scan | Speaker Scan | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-13+H-18 |
| gcp | speakers | Speakers | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| gcp | transport.play | Transport/Play | Y | AirPlay cast control unverified (A-8) | H-17 |
| gcp | transport.pause | Transport/Pause | Y | AirPlay cast control unverified (A-8) | H-17 |
| gcp | transport.play_pause | Transport/Play/Pause | Y | AirPlay cast control unverified (A-8) | H-17 |
| gcp | transport.stop | Transport/Stop | Y | AirPlay cast control unverified (A-8) | H-17 |
| gcp | transport.next | Transport/Next | Y | AirPlay cast control unverified (A-8) | H-17 |
| gcp | transport.previous | Transport/Previous | Y | AirPlay cast control unverified (A-8) | H-17 |
| gcp | transport.skip_forward | Transport/Skip Forward | Y | AirPlay cast control unverified (A-8) | H-17 |
| gcp | transport.skip_back | Transport/Skip Back | Y | AirPlay cast control unverified (A-8) | H-17 |
| gcp | transport.skip | Skip | Y | AirPlay cast control unverified (A-8) | H-17 |
| gcp | transport.seek | Seek | Y | AirPlay cast control unverified (A-8) | H-17 |
<!-- END GENERATED limits -->

## If something fails

Look at `Connection State`, `Error Code` and `Device Info` (`Status Text` and `Last Error`) first. The driver also writes errors and warnings to the processor's program log, with every secret removed.

| Symptom | Cause | Fix |
|---|---|---|
| Nothing connects, and the program log shows "Host is not set; no connection is made" | The device has no IP address | Set the Apple TV's address on the device and upload again |
| The program log shows "this module needs a Pro xi processor" | The processor does not report `Pro xi` | Use a Pro xi processor |
| `Connection State` reads `Unconfigured`, `Error Code` reads `Credential Missing` | No Companion credential is stored | Send `Import Credential` with the `ATVC1.` string |
| `Error Code` reads `Credential Invalid` | A damaged string, or the label `Companion:` sent with it | Send only the part that starts with `ATVC1.` or `ATVA1.` |
| `Error Code` reads `Port Unknown` | The DNS-SD query got no answer, the Port field is `0`, and no port was saved from an earlier connect | Put the processor on the Apple TV's subnet, or set the Port field to the `companion=` port from the pairing tool's `discover` |
| `Connection State` cycles between `Connecting` and `Backoff`; `Error Code` may read `Unreachable` or `Timeout` | No route to the Apple TV, a wrong address, a firewall, a wrong Port across subnets, or the Apple TV is off at the wall | Ping the Apple TV from the processor's network, check the [ports](#network-and-firewall), and run `discover` to check the Companion port |
| `Connection State` cycles through `Backoff` with no error code, and another controller uses the same pairing | Two controllers on one pairing knock each other off | Pair each controller on its own |
| `Link` `Companion` is `On`, `Link` `Now Playing` stays `Off`, `Error Code` reads `Allow Access` | **Allow Access** on the Apple TV is stricter than Everyone on the Same Network | Change it under **Settings > AirPlay and HomeKit > Allow Access**, then send `Monitor` `Off` and `Monitor` `On` |
| `Link` `Now Playing` stays `Off` with no error | No AirPlay credential, or the Apple TV is asleep | Send the `ATVA1.` string, or wake the Apple TV |
| `Connection State` reads `Auth Failed`, `Error Code` reads `Repair Needed` | Three refused pair-verifies in a row. The pairing was removed on the Apple TV, or the credential belongs to another Apple TV | Pair again with the PC tool, `pair --host <ip> --force`, and send the new strings. `Monitor` doesn't clear `Auth Failed` |
| `Connection State` reads `Unsupported`, `Error Code` reads `Tvos Too Old` | tvOS below 15 | Update tvOS, then send `Monitor` `Off` and `Monitor` `On` |
| Credentials gone after a processor reboot | The credential file didn't come back | Send both strings from a macro at every program start |
| `Pairing` reads `Wait Companion Pin` and nothing happens | `Pair` `Start` was sent and no PIN arrived | Send `Pair` `Cancel` and pair with the PC tool |
| `Error Code` reads `Busy` | A pairing is running | Send `Pair` `Cancel` |
| The display is on, but the driver shows the Apple TV asleep | The Apple TV was woken with its own remote while the driver was in standby | Send any command, or `Monitor` `Off` then `On` |
| `Power` `On` takes about 6 s right after `Power` `Off` | The driver holds the wake until 6 s after its `Power` `Off`, because the Apple TV ignores an earlier one | Nothing to do. If the Apple TV still doesn't wake, see [Power on ignored right after power off](troubleshooting.md#power-on-ignored-right-after-power-off) |
| The Apple TV and the display turn on after a processor reboot | Monitor is on, and the start-up connect woke them (H-1) | Send `Monitor` `Off` at every start if the room can't accept it |
| `Power` stays `Unknown` after connect | tvOS 26.5 may not answer the power-state request | It fills at the next power event. Update tvOS if you need it at connect |
| `Seek`, `Shuffle`, `Repeat` or a speaker command sets `Error Code` to `Not Available` | The now-playing connection is down | Check `Link` `Now Playing` and `Paired` `AirPlay` |
| A Qobuz track shows no title or artist | Qobuz sometimes leaves them blank after a switch from another app, until the Apple TV goes to its screensaver. pyatv, an open-source Apple TV library, shows the same | Nothing to fix in the driver |
| Holding a panel button doesn't hold the key | GCP sends one tap per command | Use `Navigation` with `Action` `Hold` |
| `Last Error` reads `Speaker: Device Not Found` or `Speaker: Not Groupable` | The Apple TV refused the speaker change (H-18) | Check the speaker is on and on the same network, then `Speaker Scan` `Refresh` |
| Replace Driver shows rows with a `!` or pairs them wrongly | The project was built with a package from before 0.111 | Map the rows again once. Later updates keep them |
| GCP reports error 80085 | A resource digest in the package does not match. The file was edited or damaged | Download the package again |

### Update tvOS and re-pair

A minor tvOS update usually keeps both credentials. A major upgrade can reset AirPlay permissions and need AirPlay pairing again.

After any tvOS update:

1. Check **Settings > AirPlay and HomeKit > Allow Access** on the Apple TV. It must still be **Everyone on the Same Network**.
2. Check that `Connection State` returns to `Ready` and that `Link` `Now Playing` turns `On`.
3. If `Error Code` reads `Allow Access`, fix Allow Access and send `Monitor` `Off` then `On`.
4. If `Connection State` reads `Auth Failed`, or `Link` `Now Playing` stays `Off` with an AirPlay error, pair again. A full re-pair in the folder that holds the old bundle needs `--force`:

   ```
   python tools\pairing\atvoc_pair.py pair --host 192.168.100.50 --force
   ```

5. If the processor is on another subnet, check the Companion port again with `discover` (H-4).

To re-pair AirPlay only, run the PC tool with `--airplay-only` and send only the new AirPlay string:

```
python tools\pairing\atvoc_pair.py pair --host 192.168.100.50 --airplay-only
```

## Reference

The [GCP driver reference](reference/extron-gcp.md) lists every row with its values.

The rows people use most:

| Row | Kind | Use it for |
|---|---|---|
| `Navigation` (`Up`, `Down`, `Left`, `Right`, `Select`, `Menu`, `Home`) | Command | A basic remote |
| `Transport` (`Play/Pause`, `Previous`, `Next`) | Command | Transport |
| `Power` (`On`, `Off`, `Toggle`) | Command and status | Power, and awake or asleep |
| `Volume`, `Navigation` `Volume Up` and `Volume Down` | Command | Volume |
| `Launch App` | Command | Opening an app |
| `Connection State`, `Error Code` | Status | Whether the driver works |
| `Now Playing Info` (`Title`, `Artist`, `Album`, `App`, `Time`) | Status | What is playing |
| `Playback State`, `Now Playing Time` | Status | Where playback is |
| `Available` (`Play`, `Next` and the rest) | Status | Whether the app accepts a command now |

## Worked examples

### Example 1: a basic remote on a touch panel

Goal: a panel page with a direction pad, Back, Home, Play/Pause and power, with power feedback.

1. Load `apple_tv_4k_v1_1.pkp` and add an `Apple TV 4K` device. Set its IP address to `192.168.100.50`.
2. Pair with the PC tool and make a startup macro that sends both strings with `Import Credential`. Upload.
3. Make these buttons on the panel page:

   | Button | Row | Value |
   |---|---|---|
   | Up | `Navigation` | `Up` |
   | Down | `Navigation` | `Down` |
   | Left | `Navigation` | `Left` |
   | Right | `Navigation` | `Right` |
   | OK | `Navigation` | `Select` |
   | Back | `Navigation` | `Menu` |
   | TV | `Navigation` | `Home` |
   | Play/Pause | `Transport` | `Play/Pause` |
   | Power | `Power` | `Toggle` |
   | Context menu | `Navigation`, `Action` `Hold` | `Select` |

4. Give the Power button feedback from the `Power` status: lit for `Awake`, `Screensaver` and `Idle`, dark for `Asleep` and `Unknown`.
5. Upload and test each button. Each press sends one tap.

### Example 2: now-playing feedback to a panel

Goal: a panel shows the title, artist and time, and hides the transport when nothing is playing.

1. Check that `Paired` `AirPlay` and `Link` `Now Playing` are `On`.
2. Put labels on the page for `Now Playing Info` `Title`, `Artist`, `App` and `Time`.
3. Add Previous, Play/Pause and Next buttons (`Transport` `Previous`, `Play/Pause`, `Next`).
4. Show the transport buttons only while `Playback State` is `Playing` or `Paused`.
5. Show Next only while `Available` `Next` is `On`, and Previous only while `Available` `Previous` is `On`.
6. Upload. Play music on the Apple TV. The labels fill and the buttons appear.

When the Apple TV goes to sleep the now-playing statuses clear, so the panel never shows an old title as playing.

### Example 3: two Apple TVs on one processor

1. Add two `Apple TV 4K` devices, `ATV Lobby` at `192.168.100.50` and `ATV Boardroom` at `192.168.100.51`.
2. Pair each with the PC tool, with `--out lobby.json` and `--out boardroom.json`.
3. Make one credential macro per device, each with its own strings.
4. Upload. Each device connects 0 to 10 s after the start, at its own random time. The credential files are `atvoc_192_168_100_50.json` and `atvoc_192_168_100_51.json`.

## Security

The two credential strings are the keys to the Apple TV. Anyone who has them can control it from anywhere on the network.

- A macro or button that sends `Import Credential` stores the string in the GCP project file in plain text. Store and send project files as you would a file with passwords in it. Remove the credential macro, or blank its value, before you share a project outside the job.
- `PIN` and `Import Credential` have no feedback, and the driver removes secrets from every log line.
- The processor's credential file, `atvoc_<address>.json`, holds the private keys. Anyone with file access to the processor can read it.
- The PC tool's output is a secret. It prints the compact strings, and `pairing-bundle.json` holds the private keys. Delete the bundle, or keep it in a password manager, once the strings are loaded.
- To remove a lost credential, open **Settings > Remotes and Devices** on the Apple TV, remove the paired controller there, then pair again.

## FAQ

**Which package do I load?**
`apple_tv_4k_v1_1.pkp`, from the 1.0.0 release. Only 1.1 is supported.

**Can I pair from GCP without a PC?**
Not in practice. The PIN must arrive within about 25 s, and a GCP text command sends the text you configured. Use the PC tool.

**Can the driver find the Apple TV by itself?**
No. Type its address into the device. The driver then finds the ports with one direct query to that address.

**Can the processor be on another subnet from the Apple TV?**
Yes, if the Port field holds the Apple TV's Companion port. The DNS-SD query gets no answer across subnets, so the driver uses the Port field. tvOS can change that port after a restart (H-4), so one subnet is the safer layout.

**Does the driver keep the Apple TV awake?**
With Monitor on it holds the connection open, and it sends nothing to an Apple TV it knows is asleep. Connecting after a processor reboot may wake it (H-1).

**Why does the volume do nothing?**
`Volume` and `Navigation` `Volume Up` and `Volume Down` go to the Apple TV, which passes them to the TV or receiver over HDMI-CEC or IR. Check the Apple TV's own volume control setting. `Available` `Volume` is only a hint: the driver sends a volume change either way, and a change can work while it is Off.

**Can GCP show album art?**
No. It gets the artwork URL as text in `Now Playing Info` `Artwork URL`. The Global Scripter module is built to show art through Dynamic Images, which is unverified (H-20).

**Can I control what a phone casts to the Apple TV?**
`AirPlay Active` and `Now Playing Info` `Sender App` show the cast. Whether transport commands reach the phone's app is unverified (H-17).
