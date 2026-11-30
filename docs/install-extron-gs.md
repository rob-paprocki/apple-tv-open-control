# Install on Extron ControlScript

This guide takes an Extron programmer from a new Apple TV to a ControlScript project that controls it and shows what is playing on a TouchLink Pro panel. One Python module, `atvoc_mp_AppleTV_v1_0_0_0.py`, drives one Apple TV per instance. It covers the remote keys, power, transport, now playing with album art, apps and users, the on-screen keyboard, AirPlay speakers and pairing on the processor.

> [!IMPORTANT]
> Supported processors: Extron Pro xi processors (the IPCP Pro xi family, including the Q xi models) on ControlScript firmware 1.8.10 or later, which runs Python 3.11.8. So far it has run on an IPCP Pro PCS1 xi running firmware 1.14. On xi firmware 1.0.5 to 1.7.10 (Python 3.5.2) the module still runs, but that firmware isn't supported or tested, and now playing may be slow: when the processor's OpenSSL can't be used, the module decrypts in Python, which took about 2 seconds per 64 KB on a PCS1 xi. Processors that aren't Pro xi, such as the IPCP Pro and IPL Pro models without xi, aren't supported: the module logs one line and stays off.

The module follows the usual Extron device-module pattern: you create an `EthernetClass`, call `Set`, `Update` and `SubscribeStatus`, and read statuses. Every command and status, with its qualifiers and values, is in the [ControlScript module reference](reference/extron-gs.md).

How far it has been tested:

- The module has run against a fake `extronlib`, both in a simulated network and over real loopback sockets to a fake Apple TV.
- The same Python core has run against a real Apple TV (AppleTV14,1, tvOS 27.2.1) from a PC. Pairing, the remote and now playing worked there.
- An IPCP Pro PCS1 xi (firmware 1.14, Python 3.11.8) has run the module with a TLP Pro 1025T panel against a real Apple TV. The remote, power, transport, volume and now playing worked; pairing on the processor and album art haven't run there yet. [Ship status](ship-status.md) has the details. Everything else that depends on a real processor is unverified, and its H-test number is listed in [Limits and unverified parts](#limits-and-unverified-parts).
- The Extron facts in this guide, such as which firmware runs which Python, the firmware and GUI Designer versions for Dynamic Images, the `RFile` pre-seed and the PCS1 xi's factory gateway, come from Extron's documentation and release notes. They have not been checked on a processor.

## Before you start

### What you need

| Item | Version or detail | Why |
|---|---|---|
| Apple TV | Apple TV HD or Apple TV 4K on tvOS 15 or later. The core was tested on AppleTV14,1 with tvOS 27.2.1 | tvOS below 15 is refused with "Update tvOS" |
| Control processor | An Extron Pro xi processor (the IPCP Pro xi family, including the Q xi models) on ControlScript firmware 1.8.10 or later. So far it has run on an IPCP Pro PCS1 xi running firmware 1.14. Firmware 1.0.5 to 1.7.10 still runs the module, unsupported, and now playing may be slow there. Read the firmware in Toolbelt | The module checks that `extronlib.Platform()` returns `Pro xi`. On anything else it logs `atvoc extron-gs: this module needs a Pro xi processor, found <platform>` at start-up, `Connect()` returns `'Disabled'`, and every `Set` logs `[<Name>] disabled` and sends nothing |
| Firmware for album art on a panel | ControlScript xi 1.12 or later | Dynamic Images (`Image` and `ImageSource` in `extronlib.ui`) exist from 1.12 |
| ControlScript Deployment Utility (CSDU) | Any version that deploys to Pro xi processors. No version has been tested with this module | To certify and deploy the project |
| GUI Designer | 1.28.0 or later for a Dynamic Image object | Only for album art on a panel |
| A Windows PC with Python | Python 3.11 or later for the PC pairing tool, `tools/pairing/atvoc_pair.py` | The tested way to pair, the only way to get a `Speakers` string, and the way to find the Companion port that pairing on the processor needs |
| A fixed IP address for the Apple TV | A DHCP reservation or a static address | The module does no Bonjour browsing. You give it the address |
| The module file | `atvoc_mp_AppleTV_v1_0_0_0.py` from `apple-tv-open-control-1.0.0-extron-gs.zip` on the [1.0.0 release](https://github.com/rob-paprocki/apple-tv-open-control/releases/tag/v1.0.0) | The module |

### Set up the Apple TV

1. Give the Apple TV a fixed IP address. A DHCP reservation on the router is the usual way. Write the address down.
2. On the Apple TV, open **Settings > AirPlay and HomeKit > Allow Access** and choose **Everyone on the Same Network**. With a stricter setting the now-playing connection gets an empty reply, and `ErrorCode` reads `Allow Access`.
3. If tvOS is below 15, update it (**Settings > System > Software Updates**).
4. Wake the Apple TV and leave it on the Home screen while you pair. A PIN appears on the TV screen during pairing, so someone has to be able to see the TV.

### Network ports and firewall

The processor starts every connection to the Apple TV. The Apple TV never connects to the processor. Panels do connect to the processor, for album art.

| From | To | Protocol and port | When | What it is |
|---|---|---|---|---|
| Processor, an OS-assigned UDP port | Apple TV, UDP 5353 | Unicast DNS-SD query; the answer comes back to the same port | Before every connect, two tries 1 s apart, also when `IPPort` is set | Finds the Companion and AirPlay ports and reads the tvOS version. The module never binds port 5353 and joins no multicast group |
| Processor | Apple TV, the Companion TCP port | TCP | While connected | Control: keys, power, apps, keyboard, volume. The port is the one discovery found just now. Without an answer, it is the port saved from an earlier discovery, and without that, the `IPPort` setting |
| Processor | Apple TV, the AirPlay TCP port (7000 by default) | TCP (AirPlay control) | With `NowPlaying=True` and an AirPlay credential stored | The now-playing connection. The port is the one saved from the last discovery answer, or the `AirPlayPort` setting when discovery has never answered |
| Processor | Apple TV, the AirPlay event and data ports | TCP | Same as above | The Apple TV picks these ports at run time and sends them in its reply to the module's RTSP SETUP. Allow any TCP port from the processor to the Apple TV, or keep both on one VLAN with no filtering between them |
| Processor, an OS-assigned UDP port | 224.0.0.251, UDP 5353 | One DNS-SD query | Only when your code sends `OutputDevice` `Refresh` and `SpeakerScan` is on (the default) | The optional AirPlay speaker scan |
| Panel | Processor, TCP 8190 (the `ArtworkPort` setting) | HTTP GET | With `Artwork=True`, when the playing app sends the artwork image itself | The module's artwork listener, on the interface named by `ArtworkInterface` |
| Panel | The internet, HTTP or HTTPS | Whatever the app's artwork URL names | When `ArtworkState` reads `Url Only` | The panel loads artwork straight from the app's server. Who fetches it, and whether HTTPS works, is unverified (H-20) |
| A PC with the pairing tool | Apple TV, the same ports as the processor | TCP and UDP | Only while you pair or list speakers | The PC tool |

Each instance holds up to four TCP connections to its Apple TV (Companion, AirPlay control, event and data). It also opens one UDP interface for discovery, and a second one to 224.0.0.251 when a scan runs. The module reuses each UDP interface for later queries and never closes it. It stays open after `Disconnect()` too.

Do not set `ArtworkPort` to 5353, 4502, 4503, 4522 or 22022. The processor's own services use them, and the module refuses them.

**How the module picks the ports.** Discovery runs before every connect. `IPPort` and `AirPlayPort` are fallbacks, used only when discovery has no answer:

| Port | First choice | Second choice | Last choice |
|---|---|---|---|
| Companion | The port discovery found for this connect | The port saved from an earlier discovery answer | `IPPort` |
| AirPlay | The port saved from the last discovery answer | - | `AirPlayPort` |

The module saves discovered ports in the `state` member of its credential file (`atvoc_<Name>.json`). So once discovery has answered, a later connect still works when discovery fails, even with `IPPort` at `0`. A port saved this way also wins over an `IPPort` you type in later.

**The processor and the Apple TV on different subnets.** An Apple TV ignores a DNS-SD query from another subnet, so discovery fails. Then:

1. On a PC on the Apple TV's subnet, run `python tools\pairing\atvoc_pair.py discover` and note the `companion=` port it prints.
2. Put that number in `IPPort`. Keep `AirPlayPort` at 7000 unless the tool printed another value.
3. Set a gateway on the processor. The PCS1 xi ships with gateway 0.0.0.0, so it cannot reach another subnet until you set one.

With discovery failing, the module waits for its two tries, uses the port from the table above, and goes ahead with the tvOS version unknown. Nobody has yet measured whether the Companion port stays the same across Apple TV reboots and tvOS updates (H-4), so check it again after each tvOS update. A Q xi processor's AV LAN is a separate subnet too, and that case has not been run on hardware.

## Pair

The module needs two credentials, one for each protocol the Apple TV speaks:

- **Companion** is the control credential. Without it the module does not connect. Its compact string starts with `ATVC1.`.
- **AirPlay** is the now-playing credential. Without it the remote still works, but now playing, artwork and speakers stay empty. Its compact string starts with `ATVA1.`.

Each credential is a secret. Anyone who has it can control the Apple TV. Read [Security](#security) before you store one anywhere.

There are two ways to pair:

| | Path A: the PC pairing tool | Path B: pairing on the processor |
|---|---|---|
| Where it runs | A PC on the Apple TV's network | The module, running on the processor |
| What you get | A bundle file, `pairing-bundle.json`, and two compact strings | The credentials, written straight into the processor's `RFile` store |
| How the module gets them | `ImportCredential`, or an `RFile` pre-seed | Nothing more to do once pairing ends |
| What it needs first | Python on the PC | `IPPort` set to the Companion port, on a new install (see [Path B](#path-b-pair-on-the-processor)) |
| When you can run it | Any time. The processor can stay connected | Only while the module is not connected to the Apple TV |
| Tested | Against a real Apple TV | Against fakes only. Not run on a processor (H-6, H-13) |
| PIN window | Type each PIN within about 25 s of it showing. The prompt waits, but the Apple TV closes the quiet connection after about 30 s | Type each PIN within about 25 s of it showing |

Use Path A for the first install. It is the tested path, and it also gives you the `Speakers` string.

### Path A: pair with the PC pairing tool

The full tool guide is [Pair an Apple TV](pairing.md). The short version:

1. On a PC on the same network as the Apple TV, install Python 3.11 or later, then download `apple-tv-open-control-1.0.0-pairing-tool.zip` from the [1.0.0 release](https://github.com/rob-paprocki/apple-tv-open-control/releases/tag/v1.0.0) and unzip it.
2. Open a Command Prompt in the unzipped folder.
3. Optional: find the Apple TV and check that it can pair.

   ```
   python tools\pairing\atvoc_pair.py discover
   ```

   Each line shows the address, the model, `companion=<port> airplay=<port>` and `osvers=<tvOS version>`.

4. Pair, using the Apple TV's address:

   ```
   python tools\pairing\atvoc_pair.py pair --host 192.168.100.50
   ```

   For more than one Apple TV, give each its own bundle file with `--out`, and a label with `--name`:

   ```
   python tools\pairing\atvoc_pair.py pair --host 192.168.100.50 --name "Lounge" --out atvoc_Lounge.json
   ```

   Without `--out`, a second `pair` stops with `exists: pairing-bundle.json already exists (use --force to replace it)`. `--force` overwrites the first Apple TV's keys, so use `--out`. Naming the file `atvoc_<Name>.json` saves a rename if you pre-seed the `RFile`.

5. A four-digit PIN appears on the TV, and the tool asks `PIN shown on the Apple TV for Companion:`. Type the PIN and press Enter within about 25 seconds. The prompt does not time out, but the Apple TV closes a quiet connection after about 30 seconds, and a late PIN fails with a timeout or unreachable error.
6. A second PIN appears, for AirPlay, with the prompt `PIN shown on the Apple TV for AirPlay:`. Type it the same way.
7. The tool writes `pairing-bundle.json` and prints the two compact strings:

   ```
   Companion: ATVC1.xxxxxxxxxxxxxxxx...
   AirPlay: ATVA1.xxxxxxxxxxxxxxxx...
   Extron: pre-seed the credentials with an RFile, or use the ImportCredential command.
   ```

8. To print the strings again later:

   ```
   python tools\pairing\atvoc_pair.py export pairing-bundle.json --compact
   ```

9. If you use AirPlay speakers, run this on a PC on the speakers' subnet. It prints `Speakers: Name=UID;Name=UID;` and saves the list into the bundle file:

   ```
   python tools\pairing\atvoc_pair.py speakers pairing-bundle.json
   ```

The tool's output holds private keys. Treat the window, `pairing-bundle.json` and every copy of the strings as you would a password. Do not paste them into email, chat or a ticket.

You load the result into the module in [Load the credentials](#load-the-credentials).

### Path B: pair on the processor

The module can pair by itself. Pairing runs on the processor in small slices, so it does not block the rest of the program. How long the cryptography takes on a Pro xi CPU has not been measured (H-6). If the PIN keeps timing out, use Path A.

Two limits apply before you start:

- **Pairing needs the Companion port.** With no credential stored, the module stays `Unconfigured` and sends no discovery query, so it does not know the port. With the default `IPPort=0` on a new install, `Pair` `Start` fails with `ErrorCode` `Port Unknown` and no PIN appears. Run `python tools\pairing\atvoc_pair.py discover` on a PC first, and set `IPPort` to the `companion=` port it prints. A unit that has connected before also has the port saved from that discovery.
- **Pairing works only while the module is not connected.** `Pair` `Start` is accepted when `ConnectionState` reads `Unconfigured`, `Idle`, `Standby`, `Backoff` or `Auth Failed`. In `Resolving`, `Connecting`, `Verifying`, `Session` or `Ready` it is refused, `ErrorCode` does not change, and the Program Log shows `[Lounge] pair.start rejected: not_available`. On ControlScript `Pair` takes no `Protocol`, so you cannot pair AirPlay alone. To pair again a unit that is connected, or to add AirPlay later, use Path A (`pair --airplay-only --out <file>` adds AirPlay to an existing bundle; see [Pair an Apple TV](pairing.md)) and send the new string with `ImportCredential`.

Steps:

1. Create the instance with `IPPort` set, and call `Connect()` (see [Install](#install)). With no credential, `ConnectionState` reads `Unconfigured` and `ErrorCode` reads `Credential Missing`.

   ```python
   lounge = atv.EthernetClass('192.168.100.50', IPPort=49153, Name='Lounge')
   ```

   Use the port that `discover` printed. 49153 is only an example.

2. Send:

   ```python
   lounge.Set('Pair', 'Start')
   ```

3. The Apple TV shows a PIN. `PINRequested` turns `On` and `PairingStatus` reads `Wait Companion Pin`.
4. Send the PIN as text within about 25 seconds. The Apple TV closes a quiet connection after about 30 seconds.

   ```python
   lounge.Set('PairPIN', '1234')
   ```

5. With `NowPlaying=True` (the default) a second PIN appears for AirPlay, and `PairingStatus` reads `Wait Airplay Pin`. Send it the same way. With `NowPlaying=False` the module pairs Companion only.
6. `PairingStatus` reads `Done`, and `PairedCompanion` and `PairedAirPlay` read `On`. The credentials are now in the processor's `RFile` store, and the module connects.

`Set('Pair', 'Cancel')` stops a pairing that is running. A wrong PIN gives `ErrorCode` `Pin Rejected`. While a pairing runs, a second `Pair` `Start` or a remote, transport or app command is refused with `[Lounge] pair.start rejected: busy` (or `<feature id> rejected: busy`) in the Program Log. `ErrorCode` does not change for this.

In a real project you feed the PIN from a panel keypad. [Example 5](#example-5-pairing-from-the-panel) shows the code.

If the start-up probe found a missing Python piece (see [Python 3.5 and 3.11 firmware](#python-35-and-311-firmware)), `Pair` `Start` and `PairPIN` are refused with `Pair unavailable: ...` in the Program Log. Use Path A then.

## Install

### Get the module file

The ControlScript zip, `apple-tv-open-control-1.0.0-extron-gs.zip` on the [1.0.0 release](https://github.com/rob-paprocki/apple-tv-open-control/releases/tag/v1.0.0), holds `atvoc_mp_AppleTV_v1_0_0_0.py`: one file of about 10,000 lines that joins the Python core and the Extron layer. Unzip it and use the file as it is.

### Add the module to the project

A ControlScript project is a folder that CSDU deploys: a `project.json` descriptor, your code in `src/` with `main.py` as the entry file, and the `layout`, `rfile`, `ir` and `sound` folders the descriptor names.

1. Use your project folder, or make a new one for your Pro xi processor.
2. Copy `atvoc_mp_AppleTV_v1_0_0_0.py` into the project's `src/modules/device` folder. Create the folder if the project has none. The folder path has to match the import line, `modules.device`.

<!-- SCREENSHOT: the project folder with atvoc_mp_AppleTV_v1_0_0_0.py under src/modules/device -->

3. Keep the file name exactly as it is. The version is part of the name, and your import line names it.

### Name the processor `Processor`

The module reads the processor's IP address and firmware through the device alias `Processor`:

- the IP address goes into the artwork URL that panels load;
- the firmware version goes into the start-up line in the Program Log.

In `project.json`, give the control processor the alias `Processor`: set `"alias": "Processor"` on its entry under `devices`, and `"primary_device_alias": "Processor"` under `system`. If you use another alias, set `ArtworkHost` to the processor's address yourself. Without either, artwork URLs stay empty and the Program Log shows `artwork URL unavailable: no processor address (set ArtworkHost)`.

<!-- SCREENSHOT: project.json with the processor's alias set to Processor -->

### Write `main.py`

The smallest working main script creates one Apple TV and prints four statuses:

```python
import modules.device.atvoc_mp_AppleTV_v1_0_0_0 as atv

APPLE_TV_IP = '192.168.100.50'

lounge = atv.EthernetClass(APPLE_TV_IP, Name='Lounge')


def _show(command, value, qualifier):
    print(command, value)


_STATUSES = ('ConnectionStatus', 'PlaybackState', 'Title', 'ArtworkImageURL')

for _status in _STATUSES:
    lounge.SubscribeStatus(_status, None, _show)


def Initialize():
    lounge.Connect()
    for status in _STATUSES:
        lounge.Update(status)  # show the current value once, then only changes


Initialize()
```

Four rules apply to every project:

1. Create each instance once, at module level.
2. Subscribe before you call `Connect()`, so you see every change.
3. Call `Connect()` before any `Set`. A `Set` sent before `Connect()` is dropped, and the Program Log shows `<command> ignored: not connected`. That includes `ImportCredential` and `Pair`.
4. Write `main.py` in Python 3.5 syntax if the processor might run firmware 1.7.10 or older. That means no f-strings. Use `'%s' % value` or `str.format`.

[Worked examples](#worked-examples) has a complete `main.py` with panel buttons and now-playing feedback.

### Certify and deploy

1. Open the project folder in CSDU, certify it, and deploy it to the processor. CSDU deploys only a certified project. A certified user certifies it once, which adds `certification.dat` to the folder, and after that anyone can deploy it.

<!-- SCREENSHOT: CSDU certifying and deploying the project -->

2. Open the processor's Program Log in Toolbelt. At start-up the module writes one info line like this:

   ```
   atvoc extron-gs: Python 3.11.8, extronlib 1.x, firmware 1.x
   ```

   It shows which Python the firmware runs. Any error line that starts with `atvoc extron-gs:` means the module disabled itself or found a missing piece. See [If something fails](#if-something-fails).

## Configure

### Constructor settings

```python
atv.EthernetClass(Hostname, IPPort=0, AirPlayPort=7000, Model='Apple TV',
                  NowPlaying=True, Name=None, CredentialFile=None, Monitor=True,
                  Speakers=None, SpeakerScan=True, Artwork=True, ArtworkHost=None,
                  ArtworkPort=0, ArtworkInterface='LAN')
```

| Setting | Default | What it does |
|---|---|---|
| `Hostname` | required | The Apple TV's IP address. |
| `IPPort` | `0` | The Companion TCP port to use when discovery has no answer and no port is saved from an earlier discovery. Discovery still runs before each connect when it is set. Set it when the processor and the Apple TV are on different subnets, and before pairing on the processor on a new install. `0` means no fallback. See [How the module picks the ports](#network-ports-and-firewall). |
| `AirPlayPort` | `7000` | The AirPlay TCP port for the now-playing connection, used when no AirPlay port is saved from a discovery answer. |
| `Model` | `'Apple TV'` | Kept on the instance for Extron convention. It changes nothing. |
| `NowPlaying` | `True` | `True`: open the AirPlay now-playing connection when an AirPlay credential exists, and pair both protocols. `False`: Companion only. Now playing, artwork, speakers, `Seek`, `Shuffle` and `Repeat` are then unavailable, and pairing asks for one PIN. |
| `Name` | the `Hostname` | Names the instance in log lines, its credential file and its artwork URL path. Give each Apple TV its own name. Characters other than letters, digits, `_` and `-` become `_`, so `'Living Room'` gives `Living_Room`. |
| `CredentialFile` | `atvoc_<Name>.json` | The `RFile` name for the stored credentials. A `.json` ending is added if you leave it off, and the name gets the same character clean-up as `Name`. |
| `Monitor` | `True` | `True`: stay connected and keep feedback live. A processor reboot or a reconnect may wake the Apple TV. `False`: connect only to carry a command, and disconnect 5 minutes after the Apple TV reports it is asleep. See [Monitor and waking the Apple TV](#monitor-and-waking-the-apple-tv). |
| `Speakers` | `None` | AirPlay speakers to offer: the PC tool's string `'Name=UID;Name=UID;'`, or a list of `(name, uid_or_host)` pairs. With `None`, the `speakers` list inside the credential file is used, if there is one. |
| `SpeakerScan` | `True` | `OutputDevice` `Refresh` also sends one speaker query to the network and adds what answers within 3 s. A scan goes out only on a Refresh and doesn't wake a sleeping Apple TV. `False` keeps only the `Speakers` list. |
| `Artwork` | `True` | `True`: serve album art to panels through `ArtworkImageURL`. `False`: no listener is opened and no artwork URL is made from image bytes. |
| `ArtworkHost` | `None` | The address panels use to reach the processor. `None` reads it from the `Processor` alias. Set it when the panel reaches the processor at another address, such as on the AV LAN. |
| `ArtworkPort` | `0` | The artwork listener's TCP port. `0` means 8190. Allowed: 1024 to 65535, except 5353, 4502, 4503, 4522 and 22022. Any other value raises `ValueError` when the instance is created, which stops `main.py`. |
| `ArtworkInterface` | `'LAN'` | The processor interface the artwork listener listens on. Use `'Any'` for panels on the AV LAN. |

All instances that use the same `ArtworkInterface` and `ArtworkPort` share one listener. The listener opens only when the first image arrives, so a unit with `Artwork=False` opens no port.

### Methods, handlers and attributes

| Name | What it does |
|---|---|
| `Connect()` | Starts the instance. Returns `'Connecting'`, `'ConnectedAlready'` if it is already started, or `'Disabled'` on a processor that is not Pro xi. To know when the link is up, watch `ConnectionStatus`. Any timeout argument is ignored. Each instance first waits a random 0 to 10 s, so several Apple TVs do not all connect at once. |
| `Disconnect()` | Stops the instance, closes every connection and resets every status to its default. Call `Connect()` to start again. |
| `Set(command, value, qualifier=None)` | Sends a command. See the [reference](reference/extron-gs.md#how-to-call-set). |
| `Update(command, qualifier=None)` | Sends the stored value of a status to its subscribers again. Nothing goes to the Apple TV. |
| `SubscribeStatus(command, qualifier, callback)` | Calls `callback(command, value, qualifier)` each time the status changes. |
| `ReadStatus(command, qualifier=None)` | Returns the stored value. Every status without a qualifier holds its default from the moment the instance is created, so it never returns `None`. A status with a qualifier (the lists, `Available`, `OutputDeviceVolume`) returns `None` for a qualifier that was never written. |
| `BindArtwork(UIHost, ImageID)` | Points a Dynamic Image object on a panel at the artwork. Returns `False` when the module cannot create the `Image` object: on firmware without `extronlib.ui.Image`, with a wrong object ID, or with a `UIDevice` that is not a panel. |
| `Connected`, `Disconnected` | Set either to a function `handler(instance, state)`. It runs when `ConnectionStatus` changes to `'Connected'` or `'Disconnected'`. |
| `Debug` | Log detail, read at `Connect()`. `False` or `0`: errors only. `1`: information. `True` or `2`: debug. `3`: adds a wire log of every frame. Set it on the instance before `Connect()`. |
| `Commands` | The Extron-style table of command names and their qualifier names. |

### Load the credentials

Pick one of these after Path A. Path B needs neither. `ImportCredential` also works while the module is connected.

**`ImportCredential`.** Send each compact string once, after `Connect()`. The `ATVC1.` or `ATVA1.` prefix tells the module which protocol it is, so no qualifier is needed. This snippet imports only when the module reports that it has no credential:

```python
COMPANION = 'ATVC1.<paste the Companion string here>'
AIRPLAY = 'ATVA1.<paste the AirPlay string here>'


def _need_credentials(command, value, qualifier):
    if value == 'Credential Missing':
        lounge.Set('ImportCredential', COMPANION)
        lounge.Set('ImportCredential', AIRPLAY)


lounge.SubscribeStatus('ErrorCode', None, _need_credentials)
```

The module writes the credentials into its `RFile` (`atvoc_Lounge.json` here) and connects. `PairedCompanion` and `PairedAirPlay` turn `On`. Then take the strings out of `main.py` and upload the project again, so the project file no longer carries them. Check that `PairedCompanion` still reads `On` after that upload. Whether a project upload keeps the `RFile` store has not been checked on a processor (H-13). If it reads `Off`, put the strings back for one more upload. See [Security](#security).

A credential in the longer pyatv form (`ltpk:ltsk:atv_id:client_id`, from `atvremote`) also works, but then the qualifier is required: `{'Protocol': 'Companion'}` or `{'Protocol': 'AirPlay'}`.

A refused import does not change `ErrorCode`, so watch the Program Log:

| Program Log line | Cause |
|---|---|
| `[Lounge] bad Protocol for ImportCredential` | `Protocol` is a word other than `Companion` or `AirPlay` |
| `[Lounge] bad value for ImportCredential` | The value is not a Python `str` |
| `[Lounge] cred.import rejected: credential_invalid` | The string does not parse, a pyatv-form string came without `Protocol`, or `Protocol` does not match the `ATVC1.` or `ATVA1.` prefix |

`ErrorCode` `Credential Invalid` means something else: the stored credential file in the `RFile` store is damaged.

**`RFile` pre-seed.** The module stores its credentials in an `RFile` called `atvoc_<Name>.json`, and the file holds exactly the JSON that the PC tool writes to `pairing-bundle.json`. Extron's `RFile` documentation says a ControlScript project can upload `RFile` files as initial values. So you can rename `pairing-bundle.json` to `atvoc_Lounge.json` (for `Name='Lounge'`) and put it in the project's `rfile` folder, which CSDU deploys with the code. With more than one Apple TV, pre-seed one bundle per Apple TV, each named for its instance (`atvoc_Lounge.json`, `atvoc_Bar.json`). If you ran the tool's `speakers` command on the bundle, the speaker list comes along and you can leave `Speakers=None`. This route has not been run on a processor (H-13).

<!-- SCREENSHOT: the project's rfile folder with atvoc_Lounge.json -->

### Monitor and waking the Apple TV

With `Monitor=True` (the default) the module stays connected so feedback is always live. The cost: after a processor reboot, a program restart or a lost connection, the module connects again, and that connection can wake a sleeping Apple TV. Through HDMI-CEC the Apple TV can then turn on the display and the receiver. Which step of the connect does the waking has not been measured (H-1).

If a wake at 3 a.m. after a power cut is not acceptable, use `Monitor=False`:

- The module connects only when your code sends a command.
- It disconnects 5 minutes after the Apple TV reports that it is asleep.
- Feedback is live only while it is connected.

You can change it while the program runs: `lounge.Set('Monitor', 'Off')` or `lounge.Set('Monitor', 'On')`. Here the value is the text `'On'` or `'Off'`, while the constructor takes `True` or `False`. Turning Monitor on makes the module connect.

A `Monitor` change sent with `Set` is not saved. After a program restart, or a `Disconnect()` and `Connect()`, the constructor's `Monitor` value applies again. If you turn Monitor off from a panel to stop night-time wakes, put `Monitor=False` in the constructor as well, or send `Set('Monitor', 'Off')` again after each `Connect()`.

### Speakers

To move the Apple TV's audio to AirPlay speakers, give the module a list of speakers. You have two options:

- Paste the PC tool's string: `Speakers='Kitchen=00:00:5E:00:53:29;Patio=00:00:5e:00:53:25;'`. A speaker's host address can stand in for the UID.
- `SpeakerScan` is on by default, so `OutputDevice` `Refresh` finds the speakers on the processor's network. The scan has run on the PCS1 xi inside the GCP driver, which runs this module's code, against tvOS 27.2.1 (H-18). This module hasn't run it by itself yet, and grouping and per-speaker volume haven't been measured.

Then:

| To | Send |
|---|---|
| Read the Apple TV's speaker group again | `Set('OutputDevice', 'Refresh')` |
| Play on one speaker only | `Set('OutputDevice', 'Only', {'Device': 'Kitchen'})` |
| Add a speaker to the group | `Set('OutputDevice', 'Add', {'Device': 'Kitchen'})` |
| Remove a speaker | `Set('OutputDevice', 'Remove', {'Device': 'Kitchen'})` |
| Set one speaker's volume | `Set('OutputVolume', 40, {'Device': 'Kitchen'})` |

`OutputDeviceList` (`{'Index': n}`) holds the speaker names, `OutputDeviceSelected` (`{'Index': n}`) says `On` for each speaker the Apple TV reports as playing, `OutputDeviceVolume` (`{'Device': name}`) holds each volume, and `OutputDeviceStatus` gives the result of the last change, such as `Changed` or `Device Not Found`. The list holds the pasted speakers first, then the Apple TV's own group report, then scan results. Only the Apple TV's group report decides which speakers read as selected. All of the speaker features are unverified on hardware (H-18).

### Album art and Dynamic Images

`ArtworkImageURL` holds a URL a panel can load. `ArtworkState` says what it points at:

| `ArtworkState` | `ArtworkImageURL` holds |
|---|---|
| `None`, `Loading`, `Failed` | Empty |
| `Ready` | A URL on the processor's own listener: `http://<ArtworkHost>:<ArtworkPort>/art/<Name>/a<n>.jpg` (or `.png`, `.gif`). Each new picture gets a new URL |
| `Url Only` | The app's own artwork URL, which points at the app's server on the internet |
| `Too Large` | A URL on the listener for a 1x1 placeholder GIF. Images over 512 KB are not passed on |

To show the art on a TLP Pro panel (needs ControlScript xi 1.12):

1. In GUI Designer, add a Dynamic Image object to the page and note its ID.

<!-- SCREENSHOT: GUI Designer Dynamic Image object with its ID field -->

2. In `main.py`, after you create the panel and the instance:

   ```python
   from extronlib.device import UIDevice

   tlp = UIDevice('TLP')
   lounge.BindArtwork(tlp, 50)   # 50 is the Dynamic Image object's ID
   ```

The module then calls `SetImageSource` on that object with each new URL, and clears it when there is no artwork. `BindArtwork` returns `False` and logs `BindArtwork: no Image object on this firmware` whenever it cannot create the `Image` object: on firmware older than 1.12, with a wrong object ID, or with a `UIDevice` that is not a panel. You can also skip `BindArtwork`, subscribe to `ArtworkImageURL` and set the image source yourself.

A panel on the AV LAN cannot reach a listener on the `'LAN'` interface. For such a panel, set `ArtworkInterface='Any'` and `ArtworkHost` to the processor address the panel sees. The whole artwork path to a panel is unverified (H-20), and so is how big the images are that apps send (H-19).

### Python 3.5 and 3.11 firmware

ControlScript on Pro xi processors runs Python 3.5.2 up to firmware 1.7.10, and Python 3.11.8 from firmware 1.8.10. The module is one file written in Python 3.5 syntax, so the same file loads on both. You do not pick a version.

| Firmware | Python | What works |
|---|---|---|
| 1.0.5 to 1.7.10 | 3.5.2 | Runs, but not supported or tested, and now playing may be slow. Everything except Dynamic Images. Only the syntax checks cover it: the test suites have not run on a real Python 3.5 interpreter |
| 1.8.10 to below 1.12 | 3.11.8 | Everything except Dynamic Images. `ArtworkImageURL` still holds the URL |
| 1.12 and later | 3.11.8 | Everything, including `BindArtwork` |

At import the module runs a self-test of the Python pieces it needs (`hashlib`, `hmac`, `struct`, random numbers and a few more). A failure is logged as an `atvoc extron-gs:` error line, and pairing on the processor is refused. The module also does all its work on the main event loop in short slices (`USE_THREADS = False`), because thread support on the xi is not yet checked (H-13).

Your own `main.py` must follow the same rule. On 3.5.2, f-strings and other newer syntax stop the program from loading.

### Multiple Apple TVs

Create one instance per Apple TV, each with its own `Name`:

```python
lounge = atv.EthernetClass('192.168.100.50', Name='Lounge')
bar = atv.EthernetClass('192.168.100.51', Name='Bar')
```

| What | Shared or per instance |
|---|---|
| Credential file | Per instance: `atvoc_Lounge.json`, `atvoc_Bar.json`. Two names that clean up to the same text share a file, so keep names distinct |
| Connections | Per instance: up to four TCP, plus one UDP interface for discovery and one more while a speaker scan runs |
| Pairing and connect handshakes | Shared: at most two run at a time across the whole program; the rest wait their turn |
| Start-up | Each instance waits its own random 0 to 10 s before the first connect |
| Artwork listener | Shared: one listener per interface and port, with a separate URL path per `Name` (`/art/Lounge/...`, `/art/Bar/...`) |
| Statuses and subscriptions | Per instance |

Pair each Apple TV on its own, with its own PIN. With the PC tool, give each one its own bundle file: `pair --host 192.168.100.51 --name "Bar" --out atvoc_Bar.json`. Without `--out`, the second `pair` stops with `exists:`, and `--force` would overwrite the first Apple TV's keys. Four Apple TVs on one processor have not been measured for CPU and memory (H-15).

## Check it works

Run these checks in order after the first upload. Watch the statuses in the Program Log (the demo script prints them) or on a panel.

| Step | Do | Expect |
|---|---|---|
| 1 | Upload the project | The `atvoc extron-gs: Python ...` info line in the Program Log, and no `atvoc extron-gs:` error lines |
| 2 | Wait up to 10 s after start-up | `ConnectionState` goes `Resolving`, `Connecting`, `Verifying`, `Session`, then `Ready` |
| 3 | Check the link | `ConnectionStatus` reads `Connected`, and `Power` reads `Awake`. The state is read at connect; tvOS 27 answers that request, while tvOS 26.5 may not, and then `Power` reads `Unknown` until the Apple TV's first status event |
| 4 | `Set('Navigation', 'Down')` | The focus on the TV moves down |
| 5 | Play something with a title, such as a music track | `PlaybackState` reads `Playing`, `Title` and `AppName` fill in, and `NowPlayingStatus` reads `Connected` |
| 6 | Watch `Position` | It counts up once a second while playing |
| 7 | With art on a panel | `ArtworkState` reads `Ready` or `Url Only`, and the Dynamic Image shows the cover |
| 8 | `Set('Power', 'Off')` | The Apple TV goes to sleep and `Power` reads `Asleep` |

If a step fails, go to [If something fails](#if-something-fails).

### Wake, sleep, reboot and network loss

| Event | What the module does | What you see |
|---|---|---|
| `Set('Power', 'On')` | Connects if it needs to, then sends Wake | `Power` reads `Awake`. Within 6 s of a `Power` `Off`, the module waits until the 6 s are up before it sends Wake |
| The Apple TV goes to sleep | Closes the now-playing connection itself and stops sending | `Power` reads `Asleep`. Now-playing statuses clear to empty and `Idle`, so a panel never shows a stale title |
| The Apple TV closes the control connection while asleep | Stays disconnected and sends nothing, so it does not wake the Apple TV | `ConnectionState` reads `Standby`. If someone wakes the Apple TV with its own remote, the module still shows `Standby` until your code sends a command or turns Monitor off and on. Whether tvOS keeps or closes that connection during sleep is H-2 |
| The Apple TV wakes while connected | Reopens the now-playing connection | `Power` reads `Awake` and now playing fills in again |
| Processor reboot or program restart | Waits a random 0 to 10 s, then connects (with `Monitor=True`) | This connect may wake the Apple TV and the display (H-1) |
| Network loss while the Apple TV was awake | Retries once at once, then backs off from 1 s, doubling to 60 s, with some random spread | `ConnectionState` reads `Backoff`, `ConnectionStatus` reads `Disconnected`, then `Connected` when the network returns |
| A command while the link has silently died | Waits 5 s for a reply, then reconnects. The command is sent again only if it never left the processor, so a press is never doubled | A short delay on that one command |
| Three authentication failures in a row | Stops trying | `ConnectionState` reads `Auth Failed`, `ErrorCode` reads `Repair Needed`. Pair again |

Power state is read at connect, then follows the Apple TV's own status events. `Position` is counted on the Apple TV's own clock, so a wrong processor clock does not skew it.

### When you Update tvOS

tvOS 15 or later is required. On an older Apple TV, `ConnectionState` reads `Unsupported`, `ErrorCode` reads `Tvos Too Old`, and `StatusText` reads `Update tvOS (found <version>, 15 or later required)`. Update tvOS on the Apple TV, then send any command, turn Monitor off and on, or restart the program.

The module already sends the setting that tvOS 27 needs before it sends now-playing updates, so tvOS 27 needs nothing from you.

After any tvOS update:

1. Check that the remote still works. If `ErrorCode` reads `Auth Failed` or `Repair Needed`, pair again with Path A or Path B, and load the new credentials the same way as the first time. The new strings replace the old ones in the `RFile`. Path B works here because `Auth Failed` is one of the states that accept `Pair` `Start`.
2. A major tvOS upgrade can reset the AirPlay permissions. Check **Settings > AirPlay and HomeKit > Allow Access** again. If now playing still stays empty, pair AirPlay again with the PC tool: `pair --airplay-only --out <bundle file>`, then send the new `ATVA1.` string with `ImportCredential`. Path B cannot do this, because the unit is connected and `Pair` cannot pair AirPlay alone.
3. If you set `IPPort` by hand, run the PC tool's `discover` again and check that the Companion port did not change (H-4). Discovery on the same subnet finds a changed port by itself. Across subnets, a port saved from an earlier discovery wins over `IPPort`.

## Limits and unverified parts

Nothing in this module has run on an Extron processor yet. These checks are still open, by number:

- **H-1**: which step of the connect wakes a sleeping Apple TV or its display. If one does, a module switch (`_GS_SKIP_START_WHEN_ASLEEP`) will skip the start-up connect when the Apple TV was last seen asleep. It ships off.
- **H-2**: whether tvOS keeps the control connection open during sleep. This decides how often you see `Standby`.
- **H-4**: whether the Companion port stays the same across reboots and tvOS updates. It matters only when you set `IPPort`.
- **H-6**: how long pairing on the processor takes on a Pro xi CPU.
- **H-13**: the first processor run. It reads the firmware and Python version, runs the import self-test, holds five connections for an hour, checks the `RFile` round trip and pre-seed, and checks whether `threading` works (then `USE_THREADS` could be turned on).
- **H-15**: CPU and memory with four Apple TVs on one processor.
- **H-17**: transport control of content a phone casts to the Apple TV with AirPlay. The rows with reason "AirPlay cast control unverified (A-8)" below depend on it.
- **H-18**: AirPlay speakers: selection, grouping and per-speaker volume. The scan passed on tvOS 27.2.1, so `SpeakerScan` defaults to on.
- **H-19**: the size and source of artwork that apps send.
- **H-20**: Dynamic Images on ControlScript xi 1.12: who fetches the URL, the processor-hosted listener as an image source, HTTPS from Apple's servers, and size limits.
- **Python 3.5.2**: the module passes the 3.5 syntax checks, but the test suites have not run on a real 3.5 interpreter (Q27).

In the table, **Y** means the feature works on this surface, **Y?** means it is there but the platform side is unverified, and **C** means ControlScript has no way to show it.

<!-- BEGIN GENERATED limits -->
| Surface | Feature | Name | Support | Reason | H-n |
|---|---|---|---|---|---|
| gs | out.refresh | OutputDevice/Refresh | Y? | re-reads the Apple TV group; also scans when the speaker scan setting is on | H-18 |
| gs | out.only | OutputDevice/Only | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| gs | out.add | OutputDevice/Add | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| gs | out.remove | OutputDevice/Remove | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| gs | out.volume_set | OutputVolume | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| gs | conn.tunnel_state | - | C | no surface |  |
| gs | app.active_index | - | C | no surface |  |
| gs | np.progress | - | C | no surface |  |
| gs | np.airplay_active | AirPlayActive | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| gs | np.sender_app | SenderApp | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| gs | np.artwork_url | ArtworkURL | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| gs | np.artwork_file | - | C | no surface |  |
| gs | np.artwork_local_url | - | C | no surface |  |
| gs | np.artwork_cws_path | - | C | no surface |  |
| gs | np.artwork_bytes | - | Y? | via ArtworkImageURL |  |
| gs | np.artwork_image_url | ArtworkImageURL | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| gs | np.artwork_state | ArtworkState | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| gs | out.count | - | Y? | via OutputDeviceList | H-18 |
| gs | out.name | OutputDeviceList | Y? | pasted entries first, scan results behind; selection only from the Apple TV group report (DC-38) | H-18 |
| gs | out.selected | OutputDeviceSelected | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| gs | out.volume | OutputDeviceVolume | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| gs | out.status | OutputDeviceStatus | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| gs | speaker_scan | SpeakerScan | Y? | supported, but the platform mechanism is unverified (a named H-test) | H-18 |
| gs | speakers | Speakers | Y? | supported, but the platform mechanism is unverified (a named H-test) |  |
| gs | transport.play | Transport/Play | Y | AirPlay cast control unverified (A-8) | H-17 |
| gs | transport.pause | Transport/Pause | Y | AirPlay cast control unverified (A-8) | H-17 |
| gs | transport.play_pause | Transport/Play/Pause | Y | AirPlay cast control unverified (A-8) | H-17 |
| gs | transport.stop | Transport/Stop | Y | AirPlay cast control unverified (A-8) | H-17 |
| gs | transport.next | Transport/Next | Y | AirPlay cast control unverified (A-8) | H-17 |
| gs | transport.previous | Transport/Previous | Y | AirPlay cast control unverified (A-8) | H-17 |
| gs | transport.skip_forward | Transport/Skip Forward | Y | AirPlay cast control unverified (A-8) | H-17 |
| gs | transport.skip_back | Transport/Skip Back | Y | AirPlay cast control unverified (A-8) | H-17 |
| gs | transport.skip | Skip | Y | AirPlay cast control unverified (A-8) | H-17 |
| gs | transport.seek | Seek | Y | AirPlay cast control unverified (A-8) | H-17 |
<!-- END GENERATED limits -->

## If something fails

The module writes three kinds of line to the Program Log:

| Line starts with | Comes from | Example |
|---|---|---|
| `atvoc extron-gs:` | The module itself at start-up, before any instance exists | `atvoc extron-gs: Python 3.11.8, extronlib 1.x, firmware 1.x` |
| `[<Name>]` and a message | An instance's own checks, such as a bad value or a refused command | `[Lounge] bad value for Volume` |
| `[<Name>]`, a level letter and a message | The core inside an instance. The letter is `E` error, `I` info, `D` debug or `W` warning | `[Lounge] E ...` |

One info line has no prefix: `udp source port <n>`, logged once when the first discovery query goes out. Credentials never appear in the log or in any status. For more detail, set `lounge.Debug = 2` before `Connect()`, upload, and read the log again. `Debug = 3` also logs every frame, which is a lot of output.

### Loading and start-up

| Symptom | Cause | Fix |
|---|---|---|
| `ImportError` or `No module named modules.device...` | The file is not in `modules/device`, or its name differs from the import line | Put `atvoc_mp_AppleTV_v1_0_0_0.py` in `modules/device` and match the import line to the file name |
| `SyntaxError` in `main.py` on an older processor | `main.py` uses syntax newer than Python 3.5, such as an f-string | Rewrite that line in 3.5 syntax, or update the firmware to 1.8.10 or later |
| `atvoc extron-gs: this module needs a Pro xi processor, found ...`, `Connect()` returns `'Disabled'`, and every `Set` logs `[<Name>] disabled` | The processor is not in the Pro xi family | Use a Pro xi processor |
| `atvoc extron-gs: runtime probe failed ...` or another `atvoc extron-gs:` error naming a missing piece | The firmware lacks something the module needs | Note the line and the firmware version, and pair with the PC tool. Pairing on the processor is refused in this state |
| `ValueError: artwork port ... is not allowed` when the program starts | `ArtworkPort` is outside 1024 to 65535 or is a reserved port | Use `0` (8190) or another free port |

### Connecting and pairing

| Symptom | Cause | Fix |
|---|---|---|
| `<command> ignored: not connected` | A `Set` ran before `Connect()` | Call `Connect()` first, as in the demo |
| `ConnectionState` stays `Unconfigured`, `ErrorCode` `Credential Missing` | No Companion credential stored | Pair, or send `ImportCredential` after `Connect()` |
| `cred.import rejected: credential_invalid` | A string that does not parse, a pyatv-form string without `Protocol`, or a `Protocol` that does not match the prefix. `ErrorCode` does not change | Copy the string again with `export --compact`, whole |
| `bad Protocol for ImportCredential` | `Protocol` is not `Companion` or `AirPlay` | Fix the qualifier, or leave it out for an `ATVC1.` or `ATVA1.` string |
| `ErrorCode` `Credential Invalid` | The stored credential file in the `RFile` store is damaged | Load the credentials again with `ImportCredential`, or pair again |
| `ErrorCode` `Port Unknown` | Discovery got no answer, no port is saved from an earlier discovery, and `IPPort` is `0`. Common when the processor and the Apple TV are on different subnets, and on a new install when you pair on the processor | Set `IPPort` from the PC tool's `discover` output |
| `pair.start rejected: not_available` | `Pair` `Start` was sent while the module is connected (`Resolving` to `Ready`) | Pair with the PC tool and use `ImportCredential` |
| `ErrorCode` `Unreachable` or `Timeout`, `ConnectionState` `Backoff` | No route to the Apple TV, a firewall, or the Apple TV is off the network | Ping the Apple TV from the processor's network, check the gateway and the [ports table](#network-ports-and-firewall) |
| `ErrorCode` `Pairing Disabled` | The Apple TV's discovery record says it does not accept pairing | Run the PC tool's `discover`. It prints the reason under the Apple TV's line |
| `ErrorCode` `Pin Rejected` | Wrong PIN, or it came after the PIN on screen changed | Start again with `Pair` `Start` and type the PIN shown now |
| The PIN times out on the processor | The PIN came in more than about 25 s after it showed, or the processor's math was too slow (H-6) | Type the PIN at once. If it keeps failing, pair with the PC tool |
| `pair.start rejected: busy` or `<feature id> rejected: busy` | A pairing is already running. `ErrorCode` does not change | Wait for it, or send `Pair` `Cancel` |
| `ErrorCode` `Allow Access`, `NowPlayingStatus` `Disconnected` | The Apple TV's Allow Access setting is too strict | Set **Allow Access** to **Everyone on the Same Network**, then send `Set('Monitor', 'Off')` and `Set('Monitor', 'On')`, or restart the program. The module does not retry on its own, so it does not hammer the Apple TV |
| `ErrorCode` `Repair Needed`, `ConnectionState` `Auth Failed` | Three authentication failures. Often after the Apple TV was reset or the pairing was removed on it | Pair again |
| `ErrorCode` `Tvos Too Old`, `StatusText` starts with `Update tvOS` | tvOS below 15 | Update tvOS |
| The Apple TV wakes by itself at night | `Monitor=True` reconnects after a reboot or a network drop (H-1) | Use `Monitor=False` |

### Control and feedback

| Symptom | Cause | Fix |
|---|---|---|
| `Invalid Command for Set` or `Invalid Command for Update` | A misspelt command name | Use the names in the [reference](reference/extron-gs.md). They are case-sensitive |
| `bad value for <command>` | A value that is not one of the allowed words, or a number out of range | Check the value list. Words are not case-sensitive, and `_`, `-` and `/` count as spaces |
| A `SubscribeStatus` callback never fires, and nothing is logged | A misspelt status name. `SubscribeStatus` stores the callback without checking the name | Use the names in the [reference](reference/extron-gs.md). `Update` with the same name logs `Invalid Command for Update` if it is wrong |
| `OutputDevice Add needs a Device` | The `Device` qualifier is missing | Add `{'Device': 'Kitchen'}` |
| `bad value or Device for OutputVolume` | The `Device` qualifier is missing, or the volume is not a whole number from 0 to 100 | `Set('OutputVolume', 40, {'Device': 'Kitchen'})` |
| `bad Action for Navigation` | The `Action` qualifier is not `Tap`, `Press`, `Release`, `Hold` or `Double Tap` | Fix the word, or leave the qualifier out for a tap |
| `Navigation cannot hold Guide` or `Navigation cannot double tap Guide` | `Hold` and `Double Tap` work only on Up, Down, Left, Right, Select, Menu and Home | Use `Press` and `Release` for other keys |
| `bad Mode for KeyboardText` | The `Mode` qualifier is not `Set` or `Append` | Fix the word, or leave the qualifier out to replace the text |
| `transport.seek rejected: not_available` (also `shuffle.set`, `repeat.set`) | These need the now-playing connection, which is down or turned off | Check `NowPlayingStatus`, the AirPlay credential and `NowPlaying=True` |
| A subscription to `AppListName` (or another list) never fires | List statuses are kept per index, and a subscription with `None` matches nothing | Subscribe once per index: `SubscribeStatus('AppListName', {'Index': 0}, cb)` and so on |
| `Available` never fires | It is kept per command | Subscribe with `{'Command': 'Play'}` and so on |
| Title stays empty while something plays | No AirPlay credential, Allow Access too strict, or the app sends no metadata | Check `PairedAirPlay` and `NowPlayingStatus`. Some apps send nothing |
| `Power` `On` takes about 6 s right after `Power` `Off` | The module holds the wake until 6 s after its `Power` `Off`, because the Apple TV ignores an earlier one | Nothing to do. If the Apple TV still doesn't wake, see [Power on ignored right after power off](troubleshooting.md#power-on-ignored-right-after-power-off) |
| `Captions` changes nothing | The value field of this request is not yet known, so the request goes without it | Known limit until hardware testing confirms the field |
| The panel shows `Standby` while the Apple TV is on | It was woken with its own remote while the module was in `Standby` | Send any command, or turn Monitor off and on |

### Artwork

| Symptom | Cause | Fix |
|---|---|---|
| `artwork URL unavailable: no processor address (set ArtworkHost)` | No `Processor` alias and no `ArtworkHost` | Name the processor `Processor`, or set `ArtworkHost` |
| `artwork listener could not start on port 8190` | Another program on the processor holds the port | Pick another `ArtworkPort` |
| `BindArtwork: no Image object on this firmware` | The module could not create the `Image` object. Firmware older than ControlScript xi 1.12, a wrong Dynamic Image object ID, or a `UIDevice` that is not a panel | Check the object ID in GUI Designer and the `UIDevice` alias. Then check the firmware, or show the URL another way |
| `ArtworkImageURL` fills in but the panel shows nothing | The panel cannot reach the processor's interface, or the `Url Only` server is out of reach (H-20) | For AV LAN panels set `ArtworkInterface='Any'` and `ArtworkHost`. Open the URL in a browser on the panel's network to test it |
| `ArtworkState` reads `Too Large` | The app sent an image over 512 KB | Nothing to fix. The panel gets a placeholder |

## Reference

The [ControlScript module reference](reference/extron-gs.md) lists all commands and statuses with their qualifiers and values, and how to call each kind.

The ones most projects use:

| Command | Example |
|---|---|
| `Navigation` | `Set('Navigation', 'Select')`, `Set('Navigation', 'Up', {'Action': 'Press'})` |
| `Transport` | `Set('Transport', 'Play/Pause')`, `Set('Transport', 'Skip Forward')` |
| `Power` | `Set('Power', 'On')`, `Set('Power', 'Off')`, `Set('Power', 'Toggle')` |
| `VolumeStep` | `Set('VolumeStep', 'Up')` |
| `LaunchApp` | `Set('LaunchApp', 'com.netflix.Netflix')` |
| `KeyboardText` | `Set('KeyboardText', 'star wars')` |
| `Pair`, `PairPIN` | `Set('Pair', 'Start')`, `Set('PairPIN', '1234')` |
| `ImportCredential` | `Set('ImportCredential', 'ATVC1....')` |

| Status | Values |
|---|---|
| `ConnectionStatus` | `Connected`, `Disconnected` |
| `Power` | `Unknown`, `Asleep`, `Awake`, `Screensaver`, `Idle` |
| `PlaybackState` | `Idle`, `Playing`, `Paused`, `Stopped`, `Seeking`, `Loading` |
| `Title`, `Artist`, `Album`, `AppName` | Text |
| `Position`, `Duration`, `Remaining` | Seconds as a decimal; `-1.0` means unknown |
| `ArtworkImageURL` | A URL, or empty |
| `StatusText` | A short line for a panel, such as `ready` or an error text |
| `ErrorCode` | `None`, or an error label such as `Credential Missing` |

## Worked examples

All examples assume a TLP Pro panel with the alias `TLP` and the button and label IDs shown in the tables. Change the IDs to match your GUI Designer file.

<!-- SCREENSHOT: GUI Designer page with the remote buttons, now-playing labels and the Dynamic Image object used in the examples -->

### Example 1: a basic remote on a TouchLink Pro panel

| Panel object | ID | Does |
|---|---|---|
| Buttons Up, Down, Left, Right, Select | 1 to 5 | `Navigation`, held keys repeat on the Apple TV |
| Buttons Menu, Home | 6, 7 | `Navigation` taps |
| Button Play/Pause | 8 | `Transport` `Play/Pause`, lit while playing |
| Buttons Volume Up, Volume Down | 9, 10 | `VolumeStep` |
| Button Power | 11 | `Power` `Toggle`, lit while awake |
| Label status | 20 | `StatusText` |

```python
from extronlib import event
from extronlib.device import UIDevice
from extronlib.ui import Button, Label

import modules.device.atvoc_mp_AppleTV_v1_0_0_0 as atv

tlp = UIDevice('TLP')
lounge = atv.EthernetClass('192.168.100.50', Name='Lounge')

# Arrow keys and Select: press and release, so holding a button holds the key.
HELD_KEYS = {1: 'Up', 2: 'Down', 3: 'Left', 4: 'Right', 5: 'Select'}
held_buttons = [Button(tlp, button_id) for button_id in HELD_KEYS]


@event(held_buttons, ['Pressed', 'Released'])
def held_key(button, state):
    action = 'Press' if state == 'Pressed' else 'Release'
    lounge.Set('Navigation', HELD_KEYS[button.ID], {'Action': action})


TAP_KEYS = {6: 'Menu', 7: 'Home'}
tap_buttons = [Button(tlp, button_id) for button_id in TAP_KEYS]


@event(tap_buttons, 'Pressed')
def tap_key(button, state):
    lounge.Set('Navigation', TAP_KEYS[button.ID])


play_pause = Button(tlp, 8)


@event(play_pause, 'Pressed')
def play_pause_pressed(button, state):
    lounge.Set('Transport', 'Play/Pause')


VOLUME = {9: 'Up', 10: 'Down'}
volume_buttons = [Button(tlp, button_id) for button_id in VOLUME]


@event(volume_buttons, 'Pressed')
def volume_pressed(button, state):
    lounge.Set('VolumeStep', VOLUME[button.ID])


power = Button(tlp, 11)


@event(power, 'Pressed')
def power_pressed(button, state):
    lounge.Set('Power', 'Toggle')


status_label = Label(tlp, 20)


def show_status(command, value, qualifier):
    status_label.SetText(value)


def show_playing(command, value, qualifier):
    play_pause.SetState(1 if value == 'Playing' else 0)


def show_power(command, value, qualifier):
    power.SetState(1 if value in ('Awake', 'Screensaver', 'Idle') else 0)


lounge.SubscribeStatus('StatusText', None, show_status)
lounge.SubscribeStatus('PlaybackState', None, show_playing)
lounge.SubscribeStatus('Power', None, show_power)


def Initialize():
    lounge.Connect()
    for status in ('StatusText', 'PlaybackState', 'Power'):
        lounge.Update(status)


Initialize()
```

Notes:

- `Press` and `Release` let a held arrow scroll and a held Select open context menus, as on the Siri Remote. For simple taps, leave the qualifier out: `lounge.Set('Navigation', 'Up')`.
- `Set('Navigation', 'Select', {'Action': 'Hold'})` holds the key for 1 second and releases it for you.
- `VolumeStep` goes to the TV or receiver through HDMI-CEC or IR, as the Apple TV is set up to do.

### Example 2: now-playing feedback to a panel

This adds to Example 1. Put the code above `def Initialize():` and add the statuses to the `Update` loop.

| Panel object | ID | Shows |
|---|---|---|
| Label title | 21 | `Title` |
| Label artist | 22 | `Artist` |
| Label album | 23 | `Album` |
| Label app | 24 | `AppName` |
| Label time | 25 | `Position` / `Duration` |
| Dynamic Image | 50 | The cover art (ControlScript xi 1.12) |

```python
TEXT_LABELS = {'Title': 21, 'Artist': 22, 'Album': 23, 'AppName': 24}
labels = dict((name, Label(tlp, label_id)) for name, label_id in TEXT_LABELS.items())
time_label = Label(tlp, 25)


def show_text(command, value, qualifier):
    labels[command].SetText(value or '')


for name in TEXT_LABELS:
    lounge.SubscribeStatus(name, None, show_text)


def clock(seconds):
    if seconds is None or seconds < 0:
        return '--:--'
    seconds = int(seconds)
    if seconds >= 3600:
        return '%d:%02d:%02d' % (seconds // 3600, seconds // 60 % 60, seconds % 60)
    return '%d:%02d' % (seconds // 60, seconds % 60)


def show_time(command, value, qualifier):
    position = lounge.ReadStatus('Position')
    duration = lounge.ReadStatus('Duration')
    if not duration or duration <= 0:
        time_label.SetText(clock(position))
    else:
        time_label.SetText('%s / %s' % (clock(position), clock(duration)))


lounge.SubscribeStatus('Position', None, show_time)
lounge.SubscribeStatus('Duration', None, show_time)

lounge.BindArtwork(tlp, 50)
```

In `Initialize()`, update the new statuses once after `Connect()`:

```python
    for status in ('Title', 'Artist', 'Album', 'AppName', 'Position', 'Duration'):
        lounge.Update(status)
```

What to expect:

- `Position` changes once a second while playing, so `show_time` runs once a second. It is counted from the Apple TV's own clock.
- `-1.0` in `Position` or `Duration` means unknown. A live stream or an AirPlay cast often has no duration.
- When the Apple TV sleeps, the text statuses clear to empty and `PlaybackState` goes to `Idle`.
- Now playing needs the AirPlay credential and `NowPlaying=True`. With only Companion paired, these statuses stay empty.

### Example 3: two Apple TVs

One panel controls two Apple TVs. A source button picks which one the remote buttons drive.

```python
import modules.device.atvoc_mp_AppleTV_v1_0_0_0 as atv

apple_tvs = {
    'Lounge': atv.EthernetClass('192.168.100.50', Name='Lounge'),
    'Bar': atv.EthernetClass('192.168.100.51', Name='Bar'),
}
selected = ['Lounge']


def current():
    return apple_tvs[selected[0]]


# In the button handlers of Example 1, use current().Set(...) in place of lounge.Set(...).
# labels is the dictionary of panel labels from Example 2.


def show_title(name):
    def callback(command, value, qualifier):
        if name == selected[0]:
            labels['Title'].SetText(value or '')
    return callback


for name, device in apple_tvs.items():
    device.SubscribeStatus('Title', None, show_title(name))


def Initialize():
    for device in apple_tvs.values():
        device.Connect()


Initialize()
```

Each Apple TV keeps its own credential file (`atvoc_Lounge.json`, `atvoc_Bar.json`), and each gets its own `ImportCredential` strings or its own pairing. When the panel switches source, call `Update` on the new one so its labels refresh at once. `BindArtwork` binds one image object to one instance, so for one shared image, subscribe to `ArtworkImageURL` on both and set the image only from the selected one.

### Example 4: an app list

`AppListName` and `AppListID` are lists. Each entry is a separate status with an `Index` qualifier counted from 0, so you subscribe once per row.

```python
ROWS = 8
app_ids = [''] * ROWS
app_buttons = [Button(tlp, 100 + row) for row in range(ROWS)]


def show_app_name(command, value, qualifier):
    row = int(qualifier['Index'])
    app_buttons[row].SetText(value)


def keep_app_id(command, value, qualifier):
    app_ids[int(qualifier['Index'])] = value


for row in range(ROWS):
    lounge.SubscribeStatus('AppListName', {'Index': row}, show_app_name)
    lounge.SubscribeStatus('AppListID', {'Index': row}, keep_app_id)


@event(app_buttons, 'Pressed')
def launch(button, state):
    app_id = app_ids[button.ID - 100]
    if app_id:
        lounge.Set('LaunchApp', app_id)
```

Use `int(qualifier['Index'])`: a live change passes the index as a number, and an `Update` passes it as text. The list fills in after connect. `Set('RefreshApps', None)` asks the Apple TV for it again.

### Example 5: pairing from the panel

This pairs the Apple TV from a TLP Pro page (Path B). It uses a Pair button, a keypad of ten digit buttons, a Clear button and two labels. Add it to Example 1 above `def Initialize():`.

The two limits in [Path B](#path-b-pair-on-the-processor) apply. Create the instance with `IPPort` set, as in Path B step 1. On a connected unit the Pair button is refused with `pair.start rejected: not_available`, so this page serves a first install and a re-pair after `Auth Failed`.

| Panel object | ID | Does |
|---|---|---|
| Button Pair | 30 | `Pair` `Start` |
| Buttons 0 to 9 | 40 to 49 | Digits of the PIN |
| Button Clear | 31 | Clears the digits typed so far |
| Label pairing | 32 | `PairingStatus`, or the PIN typed so far |
| Label error | 33 | `LastError` |

```python
pair_button = Button(tlp, 30)
clear_button = Button(tlp, 31)
digit_buttons = [Button(tlp, 40 + digit) for digit in range(10)]
pair_label = Label(tlp, 32)
error_label = Label(tlp, 33)
pin = []


@event(pair_button, 'Pressed')
def pair_pressed(button, state):
    del pin[:]
    lounge.Set('Pair', 'Start')


@event(clear_button, 'Pressed')
def clear_pressed(button, state):
    del pin[:]
    pair_label.SetText('PIN: ')


@event(digit_buttons, 'Pressed')
def digit_pressed(button, state):
    if lounge.ReadStatus('PINRequested') != 'On':
        return
    pin.append(str(button.ID - 40))
    pair_label.SetText('PIN: ' + ''.join(pin))
    if len(pin) == 4:
        lounge.Set('PairPIN', ''.join(pin))
        del pin[:]


def show_pairing(command, value, qualifier):
    pair_label.SetText(value)


def show_pin_requested(command, value, qualifier):
    if value == 'On':
        del pin[:]
        pair_label.SetText('PIN: ')


def show_error(command, value, qualifier):
    error_label.SetText(value)


lounge.SubscribeStatus('PairingStatus', None, show_pairing)
lounge.SubscribeStatus('PINRequested', None, show_pin_requested)
lounge.SubscribeStatus('LastError', None, show_error)
```

What happens:

1. Press Pair. The Apple TV shows a PIN, `PINRequested` turns `On`, and the label shows `PIN: `.
2. Type the four digits within about 25 s. The fourth digit sends `PairPIN`.
3. With `NowPlaying=True` a second PIN appears for AirPlay, `PINRequested` turns `On` again, and you type that one the same way.
4. The label reads `Done`. The credentials are stored in the `RFile` and the module connects.

A wrong PIN shows `PIN rejected` on the error label. Press Pair to start again. On a panel, show the keypad on a popup page while `PINRequested` reads `On` if you prefer.

## Security

The Companion and AirPlay credentials are private keys. Anyone who has one can control the Apple TV from anywhere on its network, with no PIN.

| Where a credential can be | Who can read it | What to do |
|---|---|---|
| The processor's `RFile` store (`atvoc_<Name>.json`) | Only the running program. `RFile` files are not reachable over SFTP | The intended place. Nothing to do |
| `main.py`, if you used `ImportCredential` with literal strings | Anyone with the project file or its backups | After the first import, remove the strings and upload again (then check `PairedCompanion`, as in [Load the credentials](#load-the-credentials)) |
| A pre-seeded `RFile` in the project | Anyone with the project file | Keep the project in a private place, or use `ImportCredential` once and remove it |
| `pairing-bundle.json` and the PC tool's window | Anyone with the PC | Store the file like a password. Delete copies you do not need |
| The Program Log and statuses | Anyone who reads the log | Nothing to do: the module never writes a credential to the log or to a status |

The module never uses the SFTP-readable `File` store for secrets.

Resetting the Apple TV to factory settings removes every pairing, so the old strings stop working. The module then reports `Repair Needed` until you pair again.

## FAQ

**Do I need the PC tool at all?**
Yes, in most projects. The module can pair on the processor, but on a new install it needs `IPPort`, and the PC tool's `discover` is how you find that port. The tool is also the tested path, the only way to get a `Speakers` string from the network, and the only way to pair again, or to add AirPlay, while the module is connected.

**Does the module keep the Apple TV awake?**
It sends nothing while it believes the Apple TV is asleep. While the Apple TV is awake, the now-playing connection sends a keep-alive request every 2 s, and whether that delays the Apple TV's own sleep timer has not been measured. With `Monitor=True` the module also connects after a processor reboot or a network drop, and that connect may wake it (H-1).

**Why does `Connect()` return `'Connecting'` and not `'Connected'`?**
The connection runs in the background after a random 0 to 10 s delay. Watch `ConnectionStatus` or use the `Connected` handler.

**Why does my `Set` do nothing?**
Look in the Program Log. `ignored: not connected` means `Connect()` has not run yet. `bad value` means the value is not in the list. `rejected: <reason>` means the Apple TV side refused, with the reason.

**Can I use numbers for enum values, as on other platforms?**
No. On ControlScript, enum values go in and come out as words, such as `'Playing'` or `'Wait Companion Pin'`. The numbers in the reference tables belong to other platforms.

**Can one processor run several Apple TVs?**
Yes. One `EthernetClass` per Apple TV, each with its own `Name`. See [Multiple Apple TVs](#multiple-apple-tvs).

**Does it work on a Q xi processor with the panel on the AV LAN?**
Q xi processors are supported on firmware 1.8.10 or later. Control should work if the processor can route to the Apple TV and `IPPort` is set when discovery fails. For artwork, set `ArtworkInterface='Any'` and `ArtworkHost`. None of it has run on a Q xi yet.

**Does it work with a GCP project?**
Not this module. GCP has its own driver; see [Install on Extron GCP](install-extron-gcp.md).

**Do I have to re-pair after a tvOS update?**
Usually not. A major upgrade can reset the AirPlay permissions. See [When you Update tvOS](#when-you-update-tvos).

**Can I turn threads on?**
`USE_THREADS` in the module stays `False` until H-13 shows that threads work on the xi. Do not change it on a live system.
