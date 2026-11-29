# Extron GCP driver reference

Every row that GCP shows for the Apple TV driver package `apple_tv_4k_v1_1.pkp`, and the feature behind each one. Pairing, loading the package, credentials and setup are in the [GCP install guide](../install-extron-gcp.md).

> [!IMPORTANT]
> Supported processors: Extron Pro xi processors (the IPCP Pro xi family, including the Q xi models) on firmware 1.8.10 or later. So far it has run on an IPCP Pro PCS1 xi running firmware 1.14. The driver hasn't been tried on xi firmware before 1.8.10, and that firmware isn't supported. Processors that aren't Pro xi aren't supported: the driver logs one line and stays off.

Version 1.0 ran on an IPCP Pro PCS1 xi (firmware 1.14) with a TLP Pro 1025T panel, through GCP 3.34.1, against an Apple TV 4K on tvOS 27.2.1. Version 1.1 is the same driver with two additions: its communication sheet says which processors and firmware are supported, and on firmware before 1.8.10 it writes a warning to the processor log. The [install guide](../install-extron-gcp.md#what-it-has-run-on) lists what worked there and what hasn't run yet.

## The rows GCP shows

GCP files the rows in five groups. A row with a qualifier takes it as well as a value: `Navigation` `Up` with `Action` `Hold`, or `Speaker Select` `Only` with `Slot` `2`. The table is generated from the same row list the package is built from. The package's communication sheet shows the same rows.

<!-- BEGIN GENERATED gcp-rows -->
| Group | Row | Kind | Qualifier | Values | What it does |
|---|---|---|---|---|---|
| General | `Power` | command and status | - | command: `On`, `Off`, `Toggle`; status: `Unknown`, `Asleep`, `Awake`, `Screensaver`, `Idle` | On wakes the Apple TV, Off puts it to sleep, Toggle switches between them. Feedback reports Unknown, Asleep, Awake, Screensaver or Idle. |
| General | `Launch App` | command | - | text | Opens an app by bundle ID (for example com.netflix.Netflix) or a URL. The pairing tool's apps command lists the IDs. |
| General | `Switch User` | command | - | text | Switches to a user account by its account ID. |
| General | `Monitor` | command | - | `On`, `Off` | On (default) keeps the connection and feedback live. Off connects only to send a command and disconnects 5 minutes later. |
| General | `Connection State` | status | - | `Unconfigured`, `Idle`, `Resolving`, `Connecting`, `Verifying`, `Session`, `Ready`, `Standby`, `Backoff`, `Auth Failed`, `Unsupported` | Where the connection is. Ready means commands and feedback work. |
| General | `Link` | status | `Link`: `Companion`, `Now Playing` | `Off`, `On` | Companion: the control connection is up. Now Playing: the AirPlay now-playing connection is up. |
| General | `Available` | status | `Function`: `Play`, `Pause`, `Next`, `Previous`, `Skip`, `Seek`, `Volume`, `Shuffle`, `Repeat` | `Off`, `On` | On while the current app accepts that function. Use it to show or grey out transport buttons. |
| General | `Device Info` | status | `Field`: `Name`, `Model`, `tvOS Version`, `OS Build`, `Status Text`, `Last Error` | text | Device name, model and tvOS version, plus a plain-language status line and the last error. |
| General | `Error Code` | status | - | `None`, `Pairing Disabled`, `Allow Access`, `Auth Failed`, `Repair Needed`, `Unreachable`, `Port Unknown`, `Timeout`, `Tvos Too Old`, `Platform Too Old`, `Speaker Refused`, `Sender Refused`, `Not Available`, `Credential Invalid`, `Credential Missing`, `Pin Rejected`, `Protocol Error`, `Busy` | The current error, None when there is no error. See Device Info Last Error for the text. |
| Pairing | `Import Credential` | command | - | text | Loads one credential string from the pairing tool (export --compact). The ATVC1. or ATVA1. prefix says whether it is the Companion or the AirPlay credential. Send both. Secret: no feedback, and never written to the log. |
| Pairing | `Pair` | command | - | `Start`, `Cancel` | Starts or cancels pairing from the processor. The Apple TV then shows a PIN. |
| Pairing | `PIN` | command | - | text | The 4-digit PIN the Apple TV shows during pairing. Secret: no feedback, and never written to the log. |
| Pairing | `Pairing` | status | - | `Idle`, `Wait Companion Pin`, `Wait Airplay Pin`, `Working`, `Done`, `Failed` | Pairing progress after Pair Start. |
| Pairing | `Paired` | status | `Protocol`: `Companion`, `AirPlay` | `Off`, `On` | On when the driver holds a credential for that protocol. |
| Remote | `Navigation` | command | `Action`: `Tap`, `Hold` | `Up`, `Down`, `Left`, `Right`, `Select`, `Menu`, `Home`, `TV`, `Page Up`, `Page Down`, `Control Center`, `Screensaver`, `Siri`, `Channel Up`, `Channel Down`, `Volume Up`, `Volume Down`, `Swipe Up`, `Swipe Down`, `Swipe Left`, `Swipe Right`, `Touch Tap` | Siri Remote buttons, volume steps and touch-surface swipes. Action Hold presses and holds Up, Down, Left, Right, Select, Menu or Home (long press); every other value ignores Action. |
| Remote | `Transport` | command | - | `Play`, `Pause`, `Play/Pause`, `Stop`, `Next`, `Previous`, `Fast Forward`, `Rewind`, `Scan Stop`, `Skip Forward`, `Skip Back` | Media transport. Whether the current app accepts a value is in the Available feedback. |
| Remote | `Volume` | command and status | - | 0 to 100 | Apple TV volume, 0 to 100. Works when the Apple TV controls the volume (HDMI CEC or AirPlay speakers). |
| Remote | `Seek` | command | - | 0 to 86400 | Jump to a position in seconds. Needs the now-playing connection. |
| Remote | `Captions` | command and status | - | `Off`, `On` | Subtitles and captions off or on. |
| Remote | `Keyboard Text` | command and status | - | text | Replaces the text in the focused on-screen field; an empty string clears it. Feedback is the field's text while one has focus. Secret: no feedback, and never written to the log. |
| Remote | `Keyboard Focus` | status | - | `Off`, `On` | On while an on-screen keyboard is showing. |
| Now Playing | `Shuffle` | command and status | - | `Off`, `On` | Shuffle off or on. |
| Now Playing | `Repeat` | command and status | - | `Off`, `One`, `All` | Repeat off, one or all. |
| Now Playing | `Playback State` | status | - | `Idle`, `Playing`, `Paused`, `Stopped`, `Seeking`, `Loading` | What the player is doing. |
| Now Playing | `Now Playing Info` | status | `Field`: `Title`, `Artist`, `Album`, `Album Artist`, `Genre`, `Series`, `App`, `App ID`, `Media Type`, `Sender App`, `Artwork URL`, `Time`, `Elapsed`, `Length`, `Remaining` | text | Text about what is playing. Sender App is the app streaming to the Apple TV over AirPlay. Time, Elapsed, Length and Remaining are ready-made text (1:02 / 4:30, 1:02, 4:30, -3:28) for a label; Now Playing Time has the same values as seconds. |
| Now Playing | `Now Playing Time` | status | `Field`: `Position`, `Duration`, `Remaining`, `Season`, `Episode` | -1 to 86400 | Times in seconds (-1 when unknown), and season and episode numbers. |
| Now Playing | `AirPlay Active` | status | - | `Off`, `On` | On while another device streams to the Apple TV over AirPlay. |
| Now Playing | `Artwork State` | status | - | `None`, `Loading`, `Ready`, `Url Only`, `Too Large`, `Failed` | State of the cover art for what is playing. |
| Speakers | `Speaker Select` | command | `Slot`: `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8` | `Only`, `Add`, `Remove` | AirPlay speaker in a slot of the speaker list: Only plays to it alone, Add groups it, Remove drops it. |
| Speakers | `Speaker Volume` | command and status | `Slot`: `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8` | 0 to 100 | Volume of the AirPlay speaker in a slot, 0 to 100. |
| Speakers | `Speaker Scan` | command | - | `Refresh`, `On`, `Off` | Refresh finds the AirPlay speakers on the network and reads the speaker list again. On (default) adds the speakers a Refresh finds to the list; Off keeps only the Speakers list. A scan goes out only on a Refresh. |
| Speakers | `Speakers` | command | - | text | The speaker list, as the pairing tool's speakers command prints it. |
| Speakers | `Speaker Name` | status | `Slot`: `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8` | text | Name of the AirPlay speaker in a slot (empty when the slot is free). |
| Speakers | `Speaker Selected` | status | `Slot`: `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8` | `Off`, `On` | On while the speaker in a slot is playing. |
<!-- END GENERATED gcp-rows -->

### Actions and conditions

GCP marks each row in Button Actions with a yellow `A` when it can go on a press as an action, and a red `C` when it can be tested as a condition. Commands are `A` only and statuses are `C` only, except for the six rows that are both:

| Row | Values in GCP's order | Action | Condition |
|---|---|---|---|
| `Power` | `Unknown`, `Asleep`, `Awake`, `Screensaver`, `Idle`, `On`, `Off`, `Toggle` | `On`, `Off`, `Toggle` | `Unknown`, `Asleep`, `Awake`, `Screensaver`, `Idle` |
| `Shuffle` | `Off`, `On` | both | both |
| `Repeat` | `Off`, `One`, `All` | all three | all three |
| `Captions` | `Off`, `On` | both | both |
| `Volume` | 0 to 100 | a number | a number |
| `Keyboard Text` | text | the text to type | the text in the field |

The status values come first, in the status's own order. `Power` has no emulated reading: pressing `On` doesn't make the condition read anything until the Apple TV reports its state. In the other five, GCP may show the value just sent until the driver's next reading.

GCP polls every status. The driver answers a poll from its stored value and sends nothing to the Apple TV. Extron's own `Connection Status` row reads `Connected` while the control connection is up.

## Device settings

These come from the device's configuration in GCP. They are not commands.

| Setting | Default | Effect |
|---|---|---|
| IP Address | none | The Apple TV's address. Empty: one program-log error, "Host is not set; no connection is made", and no connection |
| Port | `49153` | The Apple TV's Companion port, used when the DNS-SD query gets no answer. `0` relies on DNS-SD alone |

Fixed in the GCP driver: the AirPlay port comes from DNS-SD (7000 when the answer names none), now playing is on, album art is off, and the start delay is a random 0 to 10 s.

## Commands that set behaviour

| Row | Default | Values | Effect |
|---|---|---|---|
| `Monitor` | `On` | `Off`, `On` | Stay connected (`On`), or connect only to carry a command (`Off`) |
| `Speaker Scan` | `On` | `Refresh`, `On`, `Off` | `Refresh` reads the speaker list again and, while the scan is on, scans the network. `On` and `Off` apply at the next Refresh, with no reconnect |
| `Speakers` | empty | `Name=UID;` text | Speakers to list ahead of the scan results. A change reconnects the driver |

The driver holds these in memory. A program restart puts all three back to their defaults.

A `Speakers` change rebuilds the driver: every status resets at once, the driver waits a new random 0 to 10 s before it connects, a running pairing is lost, and `Monitor` goes back to `On`.

## Examples

| To do this | Send | Value |
|---|---|---|
| Press Select | `Navigation` | `Select` |
| Hold Select for 1 s (context menu) | `Navigation`, `Action` `Hold` | `Select` |
| Toggle play and pause | `Transport` | `Play/Pause` |
| Skip back 10 s | `Transport` | `Skip Back` |
| Jump to 1:30 | `Seek` | `90` |
| Set the volume to 30 | `Volume` | `30` |
| Open Netflix | `Launch App` | `com.netflix.Netflix` |
| Type a search word | `Keyboard Text` | `jazz` |
| Clear the text field | `Keyboard Text` | an empty value |
| Load a credential | `Import Credential` | the `ATVC1.` or `ATVA1.` string |
| Find the AirPlay speakers | `Speaker Scan` | `Refresh` |
| Play on the speaker in slot 2 only | `Speaker Select`, `Slot` `2` | `Only` |
| Set the slot 2 speaker to 40 | `Speaker Volume`, `Slot` `2` | `40` |

| To show this | Use the status | With |
|---|---|---|
| The driver is working | `Connection State` | `Ready` |
| The Apple TV is awake | `Power` | `Awake` (also `Screensaver` and `Idle`) |
| Something is playing | `Playback State` | `Playing` |
| Next is allowed now | `Available`, `Function` `Next` | `On` |
| What is playing | `Now Playing Info`, `Field` `Title` or `Artist` | the text |
| Time for a label | `Now Playing Info`, `Field` `Time` | `1:02 / 4:30` |
| Why it fails | `Error Code` | any state other than `None` |

## Features behind the rows

Each row routes to the driver script's own commands and statuses, one per feature. The names in the first column below are those script names, which GCP doesn't show: `Navigation Hold` is the `Navigation` row with `Action` `Hold`, `Companion Credential` and `AirPlay Credential` are behind `Import Credential`, `Speaker Slot` and `Speaker Action` are the `Speaker Select` row's slot and value, and `Speaker N Name` is `Speaker Name` with `Slot` N.

The tables are generated from the feature registry the drivers are built from.

### How to read the tables

| Column | What it means |
|---|---|
| Name on that surface | The script name. A name with a slash, such as `Power/On`, is one value of an enum command. Two names mean the feature uses two commands |
| Feature id | The feature's id in the project's feature registry, the same on every platform |
| Kind | `command` (you set it), `status` (the driver sets it) or `setting` (a command you send to set behaviour) |
| Type and values | What the command or status carries. The numbers are registry values. GCP shows the labels in the rows table above |
| Support | The support code, explained above the table |
| What it does | The behaviour, from the feature registry |

`Duration`, `Position` and `Remaining` read `0` when nothing is playing and after every reset, and `-1` when a player is active but its app gives no value. When the control connection drops, the now-playing statuses clear.

## Commands and statuses

<!-- BEGIN GENERATED reference -->
Support codes: **Y** supported; **Y?** supported, but the platform mechanism is unverified (a named H-test); **C** platform ceiling: no surface exists; **U** artwork URL as text only; **U?** artwork URL as text, with an image only if a named H-test passes; **S** static list fixed at package build.

117 features and settings are on this surface.

| Name on that surface | Feature id | Kind | Type and values | Support | What it does |
|---|---|---|---|---|---|
| `Power/On` | `power.on` | command | trigger, no value | Y | Wakes the Apple TV (Companion `_hidC` Wake). Within 6 s of a power off it waits until the 6 s are up, since the Apple TV ignores an earlier wake. If the Apple TV hasn't woken 6 s after the wake, it is sent once more. |
| `Power/Off` | `power.off` | command | trigger, no value | Y | Puts the Apple TV to sleep (Companion `_hidC` Sleep). |
| `Power/Toggle` | `power.toggle` | command | trigger, no value | Y | Sends Wake when the power state is asleep or unknown, and Sleep when it is awake, screensaver or idle. |
| `Navigation/Up` | `nav.up` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Up on the remote. |
| `Navigation/Down` | `nav.down` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Down on the remote. |
| `Navigation/Left` | `nav.left` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Left on the remote. |
| `Navigation/Right` | `nav.right` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Right on the remote. |
| `Navigation/Select` | `nav.select` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Select (the centre of the touch surface or click pad). |
| `Navigation/Menu` | `nav.menu` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Menu (Back). |
| `Navigation/Home` | `nav.home` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses the TV/Home button. |
| `Navigation Hold` | `nav.hold` | command | `0` up, `1` down, `2` left, `3` right, `4` select, `5` menu, `6` home | Y | Holds one remote key for 1 second, then releases it (for context menus and the app switcher). The value names the key. |
| through `Navigation Hold` | `nav.double_tap` | command | `0` up, `1` down, `2` left, `3` right, `4` select, `5` menu, `6` home | Y | Taps one remote key twice in a row. The value names the key. |
| `Navigation/Guide` | `nav.guide` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Guide. |
| `Navigation/Page Up` | `nav.page_up` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Page Up. |
| `Navigation/Page Down` | `nav.page_down` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Page Down. |
| `Navigation/Control Center` | `nav.control_center` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Opens Control Center. It sends the same key code as Page Down. |
| `Navigation/Screensaver` | `nav.screensaver` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Starts the screensaver. |
| `Navigation/Siri` | `nav.siri` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses the Siri key. |
| `Navigation/Channel Up` | `nav.channel_up` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Channel Up. |
| `Navigation/Channel Down` | `nav.channel_down` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Channel Down. |
| `Volume Step/Up` | `volume.up` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Steps the volume up. The Apple TV passes it on to the TV or receiver through HDMI-CEC or IR. |
| `Volume Step/Down` | `volume.down` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Steps the volume down. The Apple TV passes it on to the TV or receiver through HDMI-CEC or IR. |
| `Volume` | `volume.set` | command | integer 0 to 100 | Y | Sets the Apple TV volume, 0 to 100. |
| `Transport/Play` | `transport.play` | command | trigger, no value | Y | Starts playback. It does not toggle. |
| `Transport/Pause` | `transport.pause` | command | trigger, no value | Y | Pauses playback. It does not toggle. |
| `Transport/Play/Pause` | `transport.play_pause` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Toggles between play and pause. |
| `Transport/Stop` | `transport.stop` | command | trigger, no value | Y | Stops playback. With the now-playing connection down it is sent as Pause. |
| `Transport/Next` | `transport.next` | command | trigger, no value | Y | Next track or chapter. |
| `Transport/Previous` | `transport.previous` | command | trigger, no value | Y | Previous track or chapter. |
| `Transport/Fast Forward` | `transport.fast_forward` | command | trigger, no value | Y | Starts scanning forward. End it with scan stop. |
| `Transport/Rewind` | `transport.rewind` | command | trigger, no value | Y | Starts scanning backward. End it with scan stop. |
| `Transport/Scan Stop` | `transport.scan_stop` | command | trigger, no value | Y | Ends the fast forward or rewind that is running. |
| `Transport/Skip Forward` | `transport.skip_forward` | command | trigger, no value | Y | Skips forward by the driver's skip seconds (10 unless the platform sets another value). |
| `Transport/Skip Back` | `transport.skip_back` | command | trigger, no value | Y | Skips back by the driver's skip seconds (10 unless the platform sets another value). |
| `Skip` | `transport.skip` | command | integer -3600 to 3600 | Y | Skips by a number of seconds: a positive value goes forward, a negative value goes back. |
| `Seek` | `transport.seek` | command | decimal 0 to 86400 | Y | Jumps to an absolute position in seconds. It needs the now-playing connection, and fails as not available without it. |
| `Shuffle` | `shuffle.set` | command | `0` off, `1` on | Y | Sets shuffle off or on. It needs the now-playing connection, and fails as not available without it. |
| `Repeat` | `repeat.set` | command | `0` off, `1` one, `2` all | Y | Sets repeat to off, one or all. It needs the now-playing connection, and fails as not available without it. |
| `Captions` | `captions.set` | command | on/off | Y | Asks for captions on or off. The value field of this request is not yet known, so the request goes without it and the captions state stays as it was until hardware testing confirms the field. |
| `Touch/Swipe Up` | `touch.swipe_up` | command | trigger, no value | Y | Swipes up across the touch surface (200 ms). |
| `Touch/Swipe Down` | `touch.swipe_down` | command | trigger, no value | Y | Swipes down across the touch surface (200 ms). |
| `Touch/Swipe Left` | `touch.swipe_left` | command | trigger, no value | Y | Swipes left across the touch surface (200 ms). |
| `Touch/Swipe Right` | `touch.swipe_right` | command | trigger, no value | Y | Swipes right across the touch surface (200 ms). |
| `Touch/Tap` | `touch.tap` | command | trigger, no value | Y | Taps the touch surface: a Select tap, then a touch click. |
| `Launch App`, `Launch App ID` | `app.launch` | command | text | Y | Opens an app. The value is a bundle ID (for example `com.netflix.Netflix`) or a URL; a value that starts with a URL scheme opens as a URL. |
| `Switch User` | `user.switch` | command | text | Y | Switches to another user account. The value is an account ID from the user list. |
| `Keyboard Text` | `text.set` | command | text | Y | Replaces the text in the on-screen text field that has focus. |
| through `Keyboard Text` | `text.append` | command | text | Y | Adds text to the end of the focused text field. |
| through `Keyboard Text` | `text.clear` | command | trigger, no value | Y | Clears the focused text field. |
| `Pair/Start` | `pair.start` | command | trigger, no value | Y? | Starts pairing on the controller. The Apple TV shows a PIN. With now playing on it pairs Companion and then AirPlay, and with now playing off Companion only. |
| `Pair/Cancel` | `pair.cancel` | command | trigger, no value | Y? | Stops a pairing that is running. |
| `PIN` | `pair.pin` | command | text | Y? | Enters the PIN the Apple TV shows. Type it within about 25 seconds: the Apple TV closes a quiet connection after about 30 seconds. |
| `Companion Credential`, `AirPlay Credential` | `cred.import` | command | text | Y | Loads a credential string printed by the PC pairing tool (`export --compact`). Treat the string as a secret, the same as a password. |
| `Monitor` | `monitor.set` | command | on/off | Y | On: stay connected and keep feedback live. Off: connect only to carry a command, and disconnect 5 minutes after the Apple TV reports it is asleep. With Monitor on, a processor reboot or a reconnect may wake the Apple TV and its display. |
| `Speaker Action/Refresh` | `out.refresh` | command | trigger, no value | Y? | Reads the Apple TV's speaker group again. On this surface: re-reads the Apple TV group; also scans when the speaker scan setting is on. |
| `Speaker Action/Only` | `out.only` | command | text | Y? | Plays the Apple TV audio on this one AirPlay speaker only. The value is a speaker name from the speaker list. |
| `Speaker Action/Add` | `out.add` | command | text | Y? | Adds an AirPlay speaker to the Apple TV's audio group. The value is a speaker name from the speaker list. |
| `Speaker Action/Remove` | `out.remove` | command | text | Y? | Removes an AirPlay speaker from the Apple TV's audio group. The value is a speaker name from the speaker list. |
| `Speaker Volume`, `Speaker Slot` | `out.volume_set` | command | device: text; value: integer 0 to 100 | Y? | Sets the volume of one AirPlay speaker, 0 to 100. |
| `Connection State` | `conn.state` | status | `0` unconfigured, `1` idle, `2` resolving, `3` connecting, `4` verifying, `5` session, `6` ready, `7` standby, `8` backoff, `9` auth_failed, `10` unsupported | Y | The state of the driver's connection to the Apple TV. |
| `Connection` | `conn.companion` | status | on/off | Y | True while the Companion (control) connection is up. |
| `Now Playing` | `conn.tunnel` | status | on/off | Y | True while the AirPlay now-playing connection is up. |
| `Power` | `power.state` | status | `0` unknown, `1` asleep, `2` awake, `3` screensaver, `4` idle | Y | The Apple TV's power state. It is read at connect and then follows the Apple TV's status events. |
| `Available/Play` | `can.play` | status | on/off | Y | True when the current app accepts Play. |
| `Available/Pause` | `can.pause` | status | on/off | Y | True when the current app accepts Pause. |
| `Available/Next` | `can.next` | status | on/off | Y | True when the current app accepts Next. |
| `Available/Previous` | `can.previous` | status | on/off | Y | True when the current app accepts Previous. |
| `Available/Skip` | `can.skip` | status | on/off | Y | True when the current app accepts a skip. |
| `Available/Seek` | `can.seek` | status | on/off | Y | True when the current app accepts a seek. |
| `Available/Volume` | `can.volume` | status | on/off | Y | True when the Apple TV last said it can control the volume. It is only a hint: a volume command is sent either way, and it can work while this is false. |
| `Available/Shuffle` | `can.shuffle` | status | on/off | Y | True when the current app accepts a shuffle change. |
| `Available/Repeat` | `can.repeat` | status | on/off | Y | True when the current app accepts a repeat change. |
| `Volume` | `volume.level` | status | integer 0 to 100 | Y | The Apple TV volume, 0 to 100. |
| `Keyboard Focus` | `text.focus` | status | on/off | Y | True while an on-screen text field has focus (a keyboard is showing). |
| `Keyboard Text` | `text.current` | status | text | Y | The text in the focused text field. |
| `App List` | `app.list` | status | list | S | The apps installed on the Apple TV, each as a bundle ID and a name. |
| `User List` | `user.list` | status | list | S | The user accounts on the Apple TV, each as an account ID and a name. |
| `Playback State` | `state.play` | status | `0` idle, `1` playing, `2` paused, `3` stopped, `4` seeking, `5` loading | Y | What the player is doing. |
| `Captions` | `state.captions` | status | on/off | Y | True while captions are on. |
| `App` | `np.app_name` | status | text | Y | The name of the app that is playing. |
| `App ID` | `np.app_id` | status | text | Y | The bundle ID of the app that is playing. |
| `Title` | `np.title` | status | text | Y | The title of what is playing. |
| `Artist` | `np.artist` | status | text | Y | The artist. |
| `Album` | `np.album` | status | text | Y | The album. |
| `Album Artist` | `np.album_artist` | status | text | Y | The album artist. |
| `Genre` | `np.genre` | status | text | Y | The genre. |
| `Series` | `np.series` | status | text | Y | The series name of a TV episode. |
| `Season` | `np.season` | status | integer 0 to 9999 | Y | The season number. |
| `Episode` | `np.episode` | status | integer 0 to 9999 | Y | The episode number. |
| `Media Type` | `np.media_type` | status | text | Y | The media type the Apple TV reports. |
| `Duration` | `np.duration` | status | decimal -1 to 86400 | Y | The length of what is playing, in seconds. -1 means unknown. |
| `Position` | `np.position` | status | decimal -1 to 86400 | Y | The play position in seconds, counted on the Apple TV's own clock. -1 means unknown. |
| `Remaining` | `np.remaining` | status | decimal -1 to 86400 | Y | The time left in seconds. -1 means unknown. |
| `Shuffle` | `np.shuffle` | status | `0` off, `1` on | Y | The shuffle mode of the current player. |
| `Repeat` | `np.repeat` | status | `0` off, `1` one, `2` all | Y | The repeat mode of the current player. |
| `AirPlay Active` | `np.airplay_active` | status | on/off | Y? | True while a phone or computer is casting to the Apple TV with AirPlay. |
| `Sender App` | `np.sender_app` | status | text | Y? | The name of the app casting to the Apple TV. Empty when nothing is casting. |
| `Artwork URL` | `np.artwork_url` | status | text | U? | A URL for the artwork of what is playing, when the app gives one. |
| `Artwork State` | `np.artwork_state` | status | `0` none, `1` loading, `2` ready, `3` url_only, `4` too_large, `5` failed | Y? | Where the artwork stands. |
| through `Speaker N Name` | `out.count` | status | integer 0 to 255 | Y? | How many speakers are in the speaker list. |
| `Speaker N Name` | `out.name` | status | list; 8 slots | Y? | The speaker list: the pasted speakers first, then the Apple TV's group, then any scan results. On this surface: pasted entries first, scan results behind; selection only from the Apple TV group report (DC-38). |
| `Speaker N Selected` | `out.selected` | status | list; 8 slots | Y? | For each speaker in the list, whether the Apple TV's group report says it is playing. |
| `Speaker N Volume` | `out.volume` | status | list; 8 slots | Y? | For each speaker in the list, its volume, 0 to 100. |
| through `Last Error` | `out.status` | status | `0` none, `1` working, `2` changed, `3` no_change, `4` add_remove_failed, `5` not_groupable, `6` no_multi_device, `7` device_not_found, `8` scan_failed | Y? | The result of the last speaker change. |
| `Device Name` | `dev.name` | status | text | Y | The Apple TV's name. |
| `Model` | `dev.model` | status | text | Y | The Apple TV's model identifier. |
| `OS Build` | `dev.os_build` | status | text | Y | The tvOS build number. |
| `tvOS Version` | `dev.tvos_version` | status | text | Y | The tvOS version. |
| `Status Text` | `status.text` | status | text | Y | A short status line for a panel. |
| `Error Code` | `status.error_code` | status | `0` none, `1` pairing_disabled, `2` allow_access, `3` auth_failed, `4` repair_needed, `5` unreachable, `6` port_unknown, `7` timeout, `8` tvos_too_old, `9` platform_too_old, `10` speaker_refused, `11` sender_refused, `12` not_available, `13` credential_invalid, `14` credential_missing, `15` pin_rejected, `16` protocol_error, `17` busy | Y | The last error, as a number. |
| `Last Error` | `status.last_error` | status | text | Y | The text of the most recent error. It goes blank once the connection reaches Ready. |
| `Pairing` | `pair.state` | status | `0` idle, `1` wait_companion_pin, `2` wait_airplay_pin, `3` working, `4` done, `5` failed | Y? | Where pairing on the controller stands. |
| `PIN Requested` | `pair.pin_requested` | status | on/off | Y? | True while the driver waits for the PIN shown on the TV. |
| `Paired Companion` | `pair.paired_companion` | status | on/off | Y | True when a Companion credential is stored. |
| `Paired AirPlay` | `pair.paired_airplay` | status | on/off | Y | True when an AirPlay credential is stored. |
| `Speaker Scan` | `speaker_scan` | setting | on/off, default on | Y? (H-13+H-18) | On: a speaker refresh also sends one AirPlay speaker query on the network and adds what answers within 3 seconds to the speaker list. A scan goes out only on a refresh. |
| `Speakers` | `speakers` | setting | text, default empty | Y? | The speaker list to offer, pasted from the PC pairing tool's `speakers` command: `Name=UID` entries separated by `;` (a speaker's host address can stand in for the UID). A pasted entry gives only a name and an ID, and the Apple TV's own group report decides which speakers are selected. |

### Not on this surface

| Name on that surface | Feature id | Kind | Type and values | Support | What it does |
|---|---|---|---|---|---|
| - | `app.refresh` | command | trigger, no value | C | Asks the Apple TV for its list of installed apps again. Not available here: no surface. |
| - | `user.refresh` | command | trigger, no value | C | Asks the Apple TV for its list of user accounts again. Not available here: no surface. |
| - | `conn.tunnel_state` | status | `0` off, `1` parked, `2` opening, `3` up, `4` backoff | C | The state of the AirPlay now-playing connection. Not available here: no surface. |
| - | `app.active_index` | status | integer 0 to 255 | C | The position of the playing app in the app list, counted from 1. It is 0 when no app is known, when the app is not in the list and when the position is above 255. Not available here: no surface. |
| - | `np.progress` | status | integer 0 to 65535 | C | The play position as a share of the duration, 0 to 65535 (65535 is the end). Not available here: no surface. |
| - | `np.artwork_file` | status | text | C | The path of the artwork image file the driver saved. Not available here: no surface. |
| - | `np.artwork_local_url` | status | text | C | A URL on the processor, with an access key, that a panel loads to show the artwork image. Not available here: no surface. |
| - | `np.artwork_cws_path` | status | text | C | A path on the processor's own HTTPS web server, behind its login, that a browser XPanel loads to show the artwork image. Not available here: no surface. |
| - | `np.artwork_bytes` | status | image bytes | C | The artwork image itself. Not available here: no surface. |
| - | `np.artwork_image_url` | status | text | C | A URL the panel can load to show the artwork image. Not available here: no surface. |
<!-- END GENERATED reference -->

## Notes on the table

Where the GCP driver differs from the generated rows, the driver's code wins:

- `Navigation` sends a tap, or a 1-second hold with `Action` `Hold`. The press, release and double-tap actions in the "Type and values" column can't be sent from GCP. `Action` applies to Up, Down, Left, Right, Select, Menu and Home only.
- `Keyboard Text` always replaces the text. `text.append` is listed "through `Keyboard Text`", but the driver never appends. An empty value clears the field (`text.clear`).
- `App List` and `User List` are marked static (`S`). On GCP, `Launch App` takes a bundle ID or URL as text, and `Switch User` takes an account ID. Get both from `atvoc_pair.py apps`.
- `out.count` has no status of its own. Count the `Speaker Name` slots that aren't empty.
- `out.status` has no status of its own. Each speaker result except `None`, `Working` and `Changed` is written to `Device Info` `Last Error` as `Speaker:` and the result, such as `Speaker: Device Not Found`. That includes `Speaker: No Change`, which is not a failure, and `Speaker: Scan Failed`.
- After three refused pair-verifies, `Connection State` reads `Auth Failed` and `Error Code` reads `Repair Needed`. Only a credential import starts the driver again.
- An action on an empty speaker slot logs an error and sends nothing.
- `Pair` `Start` and `PIN` exist, but a GCP text command sends the text you configured, and the PIN must arrive within about 25 s. Pair with the PC tool.
- `PIN` and `Import Credential` are secrets. They have no feedback, and the driver removes them from every log line.
- `Seek`, `Shuffle`, `Repeat` and the speaker commands fail as `Not Available` while `Link` `Now Playing` is `Off`. The now-playing statuses clear when the Apple TV goes to sleep.
- `Power` is read at connect, then follows the Apple TV's events. tvOS 26.5 may not answer at connect, so it may read `Unknown` until the next event.
- `Position` counts on the Apple TV's own clock.
- `Power` `On` sent within 6 s of `Power` `Off` waits until the 6 s are up, and is sent once more if the Apple TV hasn't woken 6 s later.
- `Artwork URL` is text only. GCP shows no picture (H-20).
- `Speaker Name`, `Speaker Selected` and `Speaker Volume` fill from a `Speaker Scan` `Refresh`. The scan and the names ran on the PCS1 xi; grouping and per-speaker volume are still H-18.
