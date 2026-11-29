# Q-SYS plugin reference

Every control of the Apple TV plugin (`AppleTvOpenControl.qplug`), with the feature it carries. The install, pairing and setup steps are in the [Q-SYS install guide](../install-qsys.md).

The tables in [Controls](#controls) are generated from the feature registry the drivers are built from. The sections around them are written by hand.

## How to read the tables

| Column | What it means |
|---|---|
| Name on that surface | The control name in the plugin. Use it in a script or look for it on the plugin's pages. Two names mean the feature uses two controls. "through X" means the feature has no control of its own on Q-SYS. See [Features with no control of their own](#features-with-no-control-of-their-own) for what that means for each one |
| Feature id | The feature's id in the project's feature registry, the same on every platform |
| Kind | `command` (you set it), `status` (the plugin sets it) or `setting` (a design-time property) |
| Type and values | What the control carries. The next table shows how Q-SYS shows each kind |
| Support | The support code, explained above the table |
| What it does | The behaviour, from the feature registry |

### How each kind of control behaves in Q-SYS

| Type in the table | Q-SYS control | How to use it |
|---|---|---|
| trigger, no value | Button, Trigger | Press it. From a script, call `:Trigger()` |
| key, with an optional action | Button, Momentary | Press sends key down, release sends key up. Hold the button to hold the key. `PlayPause` is the exception: it is a Trigger and sends one tap |
| on/off command | Button, Toggle | Set `.Boolean`. `Monitor`, `Shuffle` and `Captions` show their state too |
| integer or decimal command | Knob | Set `.Value`. `Volume` and `OutputVolume` are 0 to 100 percent. `Position` and `Skip` are in seconds. `Skip` returns to 0 after it sends |
| text command | Text | Set `.String`. `LaunchID`, `PairPIN`, `KeyboardText` and the two credential controls act when the text changes. `LaunchApp`, `SwitchUser`, `OutputOnly`, `OutputAdd` and `OutputRemove` are the exceptions: each is a Button, Trigger. Press it, or call `:Trigger()`, and it uses the choice in `AppList`, `UserList` or `OutputList`. Setting `.String` on them does nothing |
| list | Text, shown as a combo box | `AppList`, `UserList` and `OutputList` get their choices at run time. Pick one, then press `LaunchApp`, `SwitchUser` or an `Output...` button |
| on/off status | Indicator, LED | Read `.Boolean` |
| enum status | Indicator, Text | Read `.String`. It holds the lower-case member name (`awake`, `playing`, `allow_access`). The numbers in the table are the registry values. The controls listed under the table work differently |
| text status | Indicator, Text | Read `.String` |
| integer or decimal status | Indicator, Text, or the knob of the matching command | `Duration` and `Remaining` are text in `m:ss` or `h:mm:ss`. `Position` and `Volume` are knobs that both show and set. `Progress` is a read-only knob in percent |

These controls show differently from the generated table:

- `Status` is a Q-SYS Status indicator. Its `.String` is the connection state name (`ready`, `standby` and so on). Its `.Value` is the Q-SYS status: 0 OK for `ready`, 1 Compromised for `standby`, 2 Fault for `auth_failed` and `unsupported`, 3 Not Present for `unconfigured` and `idle`, 4 Missing for `backoff`, and 5 Initializing while it connects.
- `ErrorCode` shows the error's name, such as `none`, `allow_access` or `credential_invalid`. The text of the last error is in `LastError`.
- `PairStatus` holds a sentence, one for each pairing state: "Idle", "Enter the Companion PIN shown on the TV", "Enter the AirPlay PIN shown on the TV", "Pairing...", "Paired. Copy both credential strings into the controls in Designer and save the design." and "Pairing failed. Use the PC pairing tool (tools/pairing/atvoc_pair.py)."
- `PairBusy` is an LED. It is lit while the pairing state is `working`.
- `Repeat` is a combo box that holds `Off`, `One` or `All`, with a capital letter. Set `.String` to one of those three to change repeat.
- `Shuffle` is a Toggle. Read and set `.Boolean`: true is on.
- `Duration` and `Remaining` are text in `m:ss`, or `h:mm:ss` past an hour. They are empty when the value is unknown (-1).
- `Position` is a knob in seconds. It shows 0 when the position is unknown.
- `Progress` is a knob from 0 to 100 percent, shown as a read-only fader, rounded to a whole percent. Read `.Value`. Q-SYS doesn't carry the core's 0 to 65535 value: the plugin converts it, and shows 0 when the duration is unknown.

Three controls have no pin and are not meant for wiring: `Artwork`, `CompanionCredential` and `AirPlayCredential`.

## Examples

These script lines use the control names above. They haven't been run on a Core or against the project's stock-Lua fake of the Q-SYS API. Name the plugin block `ATV Lobby` and set its Script Access so a Control Script can reach it.

```lua
local atv = Component.New("ATV Lobby")

-- press and release Select (a Momentary key)
atv["Select"].Boolean = true
Timer.CallAfter(function() atv["Select"].Boolean = false end, 0.1)

-- toggle play and pause (a Trigger)
atv["PlayPause"]:Trigger()

-- set the Apple TV volume to 30
atv["Volume"].Value = 30

-- open an app by bundle ID
atv["LaunchID"].String = "com.netflix.Netflix"

-- follow what is playing
atv["Title"].EventHandler = function(ctl)
  print("Now playing: " .. ctl.String)
end
```

## Properties

The design-time properties. The [install guide](../install-qsys.md#properties) gives the full effect of each. `IP Address`, `Companion Port` and `AirPlay Port` also seed the [address controls](#address-controls), which can change them while the design runs.

| Property | Default | Range |
|---|---|---|
| `IP Address` | empty | IPv4 address |
| `Companion Port` | `0` (discover) | 0 to 65535 |
| `AirPlay Port` | `7000` | 0 to 65535 |
| `Now Playing` | on | on, off |
| `Client Name` | `Apple TV Open Control` | text |
| `Slice Budget` | `40` | 8 to 70 |
| `Speakers` | empty | `Name=UID;` list |
| `Speaker Scan` | off | on, off |
| `Artwork` | on | on, off |
| `Pairing Timeout (minutes, per protocol)` | `10` | 1 to 10 |
| `Debug` | `None` | `None`, `Basic`, `Verbose`, `Wire` |

`Now Playing` off hides `Artwork`, `Speakers` and `Speaker Scan`.

## Controls

<!-- BEGIN GENERATED reference -->
Support codes: **Y** supported; **Y?** supported, but the platform mechanism is unverified (a named H-test); **C** platform ceiling: no surface exists; **U** artwork URL as text only; **U?** artwork URL as text, with an image only if a named H-test passes; **S** static list fixed at package build.

121 features and settings are on this surface.

| Name on that surface | Feature id | Kind | Type and values | Support | What it does |
|---|---|---|---|---|---|
| `PowerOn` | `power.on` | command | trigger, no value | Y | Wakes the Apple TV (Companion `_hidC` Wake). Within 6 s of a power off it waits until the 6 s are up, since the Apple TV ignores an earlier wake. If the Apple TV hasn't woken 6 s after the wake, it is sent once more. |
| `PowerOff` | `power.off` | command | trigger, no value | Y | Puts the Apple TV to sleep (Companion `_hidC` Sleep). |
| `PowerToggle` | `power.toggle` | command | trigger, no value | Y | Sends Wake when the power state is asleep or unknown, and Sleep when it is awake, screensaver or idle. |
| `Up` | `nav.up` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Up on the remote. |
| `Down` | `nav.down` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Down on the remote. |
| `Left` | `nav.left` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Left on the remote. |
| `Right` | `nav.right` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Right on the remote. |
| `Select` | `nav.select` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Select (the centre of the touch surface or click pad). |
| `Menu` | `nav.menu` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Menu (Back). |
| `Home` | `nav.home` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses the TV/Home button. |
| through `Up` | `nav.hold` | command | `0` up, `1` down, `2` left, `3` right, `4` select, `5` menu, `6` home | Y | Holds one remote key for 1 second, then releases it (for context menus and the app switcher). The value names the key. |
| through `Up` | `nav.double_tap` | command | `0` up, `1` down, `2` left, `3` right, `4` select, `5` menu, `6` home | Y | Taps one remote key twice in a row. The value names the key. |
| `Guide` | `nav.guide` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Guide. |
| `PageUp` | `nav.page_up` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Page Up. |
| `PageDown` | `nav.page_down` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Page Down. |
| `ControlCenter` | `nav.control_center` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Opens Control Center. It sends the same key code as Page Down. |
| `Screensaver` | `nav.screensaver` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Starts the screensaver. |
| `Siri` | `nav.siri` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses the Siri key. |
| `ChannelUp` | `nav.channel_up` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Channel Up. |
| `ChannelDown` | `nav.channel_down` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Channel Down. |
| `VolumeUp` | `volume.up` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Steps the volume up. The Apple TV passes it on to the TV or receiver through HDMI-CEC or IR. |
| `VolumeDown` | `volume.down` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Steps the volume down. The Apple TV passes it on to the TV or receiver through HDMI-CEC or IR. |
| `Volume` | `volume.set` | command | integer 0 to 100 | Y | Sets the Apple TV volume, 0 to 100. |
| `Play` | `transport.play` | command | trigger, no value | Y | Starts playback. It does not toggle. |
| `Pause` | `transport.pause` | command | trigger, no value | Y | Pauses playback. It does not toggle. |
| `PlayPause` | `transport.play_pause` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Toggles between play and pause. |
| `Stop` | `transport.stop` | command | trigger, no value | Y | Stops playback. With the now-playing connection down it is sent as Pause. |
| `Next` | `transport.next` | command | trigger, no value | Y | Next track or chapter. |
| `Previous` | `transport.previous` | command | trigger, no value | Y | Previous track or chapter. |
| `FastForward` | `transport.fast_forward` | command | trigger, no value | Y | Starts scanning forward. End it with scan stop. |
| `Rewind` | `transport.rewind` | command | trigger, no value | Y | Starts scanning backward. End it with scan stop. |
| `ScanStop` | `transport.scan_stop` | command | trigger, no value | Y | Ends the fast forward or rewind that is running. |
| `SkipForward` | `transport.skip_forward` | command | trigger, no value | Y | Skips forward by the driver's skip seconds (10 unless the platform sets another value). |
| `SkipBack` | `transport.skip_back` | command | trigger, no value | Y | Skips back by the driver's skip seconds (10 unless the platform sets another value). |
| `Skip` | `transport.skip` | command | integer -3600 to 3600 | Y | Skips by a number of seconds: a positive value goes forward, a negative value goes back. |
| `Position` | `transport.seek` | command | decimal 0 to 86400 | Y | Jumps to an absolute position in seconds. It needs the now-playing connection, and fails as not available without it. |
| `Shuffle` | `shuffle.set` | command | `0` off, `1` on | Y | Sets shuffle off or on. It needs the now-playing connection, and fails as not available without it. |
| `Repeat` | `repeat.set` | command | `0` off, `1` one, `2` all | Y | Sets repeat to off, one or all. It needs the now-playing connection, and fails as not available without it. |
| `Captions` | `captions.set` | command | on/off | Y | Asks for captions on or off. The value field of this request is not yet known, so the request goes without it and the captions state stays as it was until hardware testing confirms the field. |
| `SwipeUp` | `touch.swipe_up` | command | trigger, no value | Y | Swipes up across the touch surface (200 ms). |
| `SwipeDown` | `touch.swipe_down` | command | trigger, no value | Y | Swipes down across the touch surface (200 ms). |
| `SwipeLeft` | `touch.swipe_left` | command | trigger, no value | Y | Swipes left across the touch surface (200 ms). |
| `SwipeRight` | `touch.swipe_right` | command | trigger, no value | Y | Swipes right across the touch surface (200 ms). |
| `Tap` | `touch.tap` | command | trigger, no value | Y | Taps the touch surface: a Select tap, then a touch click. |
| `LaunchApp`, `LaunchID` | `app.launch` | command | text | Y | Opens an app. The value is a bundle ID (for example `com.netflix.Netflix`) or a URL; a value that starts with a URL scheme opens as a URL. |
| `RefreshApps` | `app.refresh` | command | trigger, no value | Y | Asks the Apple TV for its list of installed apps again. |
| `SwitchUser` | `user.switch` | command | text | Y | Switches to another user account. The value is an account ID from the user list. |
| `RefreshUsers` | `user.refresh` | command | trigger, no value | Y | Asks the Apple TV for its list of user accounts again. |
| `KeyboardText` | `text.set` | command | text | Y | Replaces the text in the on-screen text field that has focus. |
| through `KeyboardText` | `text.append` | command | text | Y | Adds text to the end of the focused text field. |
| `KeyboardClear` | `text.clear` | command | trigger, no value | Y | Clears the focused text field. |
| `PairStart` | `pair.start` | command | trigger, no value | Y? | Starts pairing on the controller. The Apple TV shows a PIN. With now playing on it pairs Companion and then AirPlay, and with now playing off Companion only. |
| `PairCancel` | `pair.cancel` | command | trigger, no value | Y? | Stops a pairing that is running. |
| `PairPIN` | `pair.pin` | command | text | Y? | Enters the PIN the Apple TV shows. Type it within about 25 seconds: the Apple TV closes a quiet connection after about 30 seconds. |
| `CompanionCredential`, `AirPlayCredential` | `cred.import` | command | text | Y | Loads a credential string printed by the PC pairing tool (`export --compact`). Treat the string as a secret, the same as a password. |
| `Monitor` | `monitor.set` | command | on/off | Y | On: stay connected and keep feedback live. Off: connect only to carry a command, and disconnect 5 minutes after the Apple TV reports it is asleep. With Monitor on, a processor reboot or a reconnect may wake the Apple TV and its display. |
| `OutputRefresh` | `out.refresh` | command | trigger, no value | Y? | Reads the Apple TV's speaker group again. On this surface: re-reads the Apple TV group; also scans when the speaker scan setting is on. |
| `OutputOnly` | `out.only` | command | text | Y? | Plays the Apple TV audio on this one AirPlay speaker only. The value is a speaker name from the speaker list. |
| `OutputAdd` | `out.add` | command | text | Y? | Adds an AirPlay speaker to the Apple TV's audio group. The value is a speaker name from the speaker list. |
| `OutputRemove` | `out.remove` | command | text | Y? | Removes an AirPlay speaker from the Apple TV's audio group. The value is a speaker name from the speaker list. |
| `OutputVolume` | `out.volume_set` | command | device: text; value: integer 0 to 100 | Y? | Sets the volume of one AirPlay speaker, 0 to 100. |
| `Status` | `conn.state` | status | `0` unconfigured, `1` idle, `2` resolving, `3` connecting, `4` verifying, `5` session, `6` ready, `7` standby, `8` backoff, `9` auth_failed, `10` unsupported | Y | The state of the driver's connection to the Apple TV. |
| `Connected` | `conn.companion` | status | on/off | Y | True while the Companion (control) connection is up. |
| `NowPlayingConnected` | `conn.tunnel` | status | on/off | Y | True while the AirPlay now-playing connection is up. |
| `PowerState` | `power.state` | status | `0` unknown, `1` asleep, `2` awake, `3` screensaver, `4` idle | Y | The Apple TV's power state. It is read at connect and then follows the Apple TV's status events. |
| `CanPlay` | `can.play` | status | on/off | Y | True when the current app accepts Play. |
| `CanPause` | `can.pause` | status | on/off | Y | True when the current app accepts Pause. |
| `CanNext` | `can.next` | status | on/off | Y | True when the current app accepts Next. |
| `CanPrevious` | `can.previous` | status | on/off | Y | True when the current app accepts Previous. |
| `CanSkip` | `can.skip` | status | on/off | Y | True when the current app accepts a skip. |
| `CanSeek` | `can.seek` | status | on/off | Y | True when the current app accepts a seek. |
| `CanVolume` | `can.volume` | status | on/off | Y | True when the Apple TV last said it can control the volume. It is only a hint: a volume command is sent either way, and it can work while this is false. |
| `CanShuffle` | `can.shuffle` | status | on/off | Y | True when the current app accepts a shuffle change. |
| `CanRepeat` | `can.repeat` | status | on/off | Y | True when the current app accepts a repeat change. |
| `Volume` | `volume.level` | status | integer 0 to 100 | Y | The Apple TV volume, 0 to 100. |
| `KeyboardActive` | `text.focus` | status | on/off | Y | True while an on-screen text field has focus (a keyboard is showing). |
| `KeyboardText` | `text.current` | status | text | Y | The text in the focused text field. |
| `AppList` | `app.list` | status | list | Y | The apps installed on the Apple TV, each as a bundle ID and a name. |
| `UserList` | `user.list` | status | list | Y | The user accounts on the Apple TV, each as an account ID and a name. |
| `PlayState` | `state.play` | status | `0` idle, `1` playing, `2` paused, `3` stopped, `4` seeking, `5` loading | Y | What the player is doing. |
| `Captions` | `state.captions` | status | on/off | Y | True while captions are on. |
| `AppName` | `np.app_name` | status | text | Y | The name of the app that is playing. |
| `AppID` | `np.app_id` | status | text | Y | The bundle ID of the app that is playing. |
| `Title` | `np.title` | status | text | Y | The title of what is playing. |
| `Artist` | `np.artist` | status | text | Y | The artist. |
| `Album` | `np.album` | status | text | Y | The album. |
| `AlbumArtist` | `np.album_artist` | status | text | Y | The album artist. |
| `Genre` | `np.genre` | status | text | Y | The genre. |
| `Series` | `np.series` | status | text | Y | The series name of a TV episode. |
| `Season` | `np.season` | status | integer 0 to 9999 | Y | The season number. |
| `Episode` | `np.episode` | status | integer 0 to 9999 | Y | The episode number. |
| `MediaType` | `np.media_type` | status | text | Y | The media type the Apple TV reports. |
| `Duration` | `np.duration` | status | decimal -1 to 86400 | Y | The length of what is playing, in seconds. -1 means unknown. |
| `Position` | `np.position` | status | decimal -1 to 86400 | Y | The play position in seconds, counted on the Apple TV's own clock. -1 means unknown. |
| `Remaining` | `np.remaining` | status | decimal -1 to 86400 | Y | The time left in seconds. -1 means unknown. |
| `Progress` | `np.progress` | status | integer 0 to 65535 | Y | The play position as a share of the duration, 0 to 65535 (65535 is the end). |
| `Shuffle` | `np.shuffle` | status | `0` off, `1` on | Y | The shuffle mode of the current player. |
| `Repeat` | `np.repeat` | status | `0` off, `1` one, `2` all | Y | The repeat mode of the current player. |
| `AirPlayActive` | `np.airplay_active` | status | on/off | Y? | True while a phone or computer is casting to the Apple TV with AirPlay. |
| `SenderApp` | `np.sender_app` | status | text | Y? | The name of the app casting to the Apple TV. Empty when nothing is casting. |
| `ArtworkURL` | `np.artwork_url` | status | text | Y? | A URL for the artwork of what is playing, when the app gives one. |
| `Artwork` | `np.artwork_bytes` | status | image bytes | Y? | The artwork image itself. |
| `ArtworkState` | `np.artwork_state` | status | `0` none, `1` loading, `2` ready, `3` url_only, `4` too_large, `5` failed | Y? | Where the artwork stands. |
| through `OutputList` | `out.count` | status | integer 0 to 255 | Y? | How many speakers are in the speaker list. |
| `OutputList` | `out.name` | status | list | Y? | The speaker list: the pasted speakers first, then the Apple TV's group, then any scan results. On this surface: pasted entries first, scan results behind; selection only from the Apple TV group report (DC-38). |
| `OutputSelected` | `out.selected` | status | list | Y? | For each speaker in the list, whether the Apple TV's group report says it is playing. |
| `OutputVolume` | `out.volume` | status | list | Y? | For each speaker in the list, its volume, 0 to 100. |
| `OutputStatus` | `out.status` | status | `0` none, `1` working, `2` changed, `3` no_change, `4` add_remove_failed, `5` not_groupable, `6` no_multi_device, `7` device_not_found, `8` scan_failed | Y? | The result of the last speaker change. |
| `DeviceName` | `dev.name` | status | text | Y | The Apple TV's name. |
| `Model` | `dev.model` | status | text | Y | The Apple TV's model identifier. |
| `OSBuild` | `dev.os_build` | status | text | Y | The tvOS build number. |
| `TvosVersion` | `dev.tvos_version` | status | text | Y | The tvOS version. |
| `StatusText` | `status.text` | status | text | Y | A short status line for a panel. |
| `ErrorCode` | `status.error_code` | status | `0` none, `1` pairing_disabled, `2` allow_access, `3` auth_failed, `4` repair_needed, `5` unreachable, `6` port_unknown, `7` timeout, `8` tvos_too_old, `9` platform_too_old, `10` speaker_refused, `11` sender_refused, `12` not_available, `13` credential_invalid, `14` credential_missing, `15` pin_rejected, `16` protocol_error, `17` busy | Y | The last error, as a number. |
| `LastError` | `status.last_error` | status | text | Y | The text of the most recent error. It goes blank once the connection reaches Ready. |
| `PairStatus`, `PairBusy` | `pair.state` | status | `0` idle, `1` wait_companion_pin, `2` wait_airplay_pin, `3` working, `4` done, `5` failed | Y? | Where pairing on the controller stands. |
| `PINRequested` | `pair.pin_requested` | status | on/off | Y? | True while the driver waits for the PIN shown on the TV. |
| `PairedCompanion` | `pair.paired_companion` | status | on/off | Y | True when a Companion credential is stored. |
| `PairedAirPlay` | `pair.paired_airplay` | status | on/off | Y | True when an AirPlay credential is stored. |
| `Speaker Scan` | `speaker_scan` | setting | on/off, default off | Y? (H-18) | On: a speaker refresh also sends one AirPlay speaker query on the network and adds what answers within 3 seconds to the speaker list. A scan goes out only on a refresh. |
| `Speakers` | `speakers` | setting | text, default empty | Y? | The speaker list to offer, pasted from the PC pairing tool's `speakers` command: `Name=UID` entries separated by `;` (a speaker's host address can stand in for the UID). A pasted entry gives only a name and an ID, and the Apple TV's own group report decides which speakers are selected. |

### Not on this surface

| Name on that surface | Feature id | Kind | Type and values | Support | What it does |
|---|---|---|---|---|---|
| - | `conn.tunnel_state` | status | `0` off, `1` parked, `2` opening, `3` up, `4` backoff | C | The state of the AirPlay now-playing connection. Not available here: no surface. |
| - | `app.active_index` | status | integer 0 to 255 | C | The position of the playing app in the app list, counted from 1. It is 0 when no app is known, when the app is not in the list and when the position is above 255. Not available here: no surface. |
| - | `np.artwork_file` | status | text | C | The path of the artwork image file the driver saved. Not available here: no surface. |
| - | `np.artwork_local_url` | status | text | C | A URL on the processor, with an access key, that a panel loads to show the artwork image. Not available here: no surface. |
| - | `np.artwork_cws_path` | status | text | C | A path on the processor's own HTTPS web server, behind its login, that a browser XPanel loads to show the artwork image. Not available here: no surface. |
| - | `np.artwork_image_url` | status | text | C | A URL the panel can load to show the artwork image. Not available here: no surface. |
<!-- END GENERATED reference -->

## Features with no control of their own

Four rows in the table name a control with "through". No Q-SYS control can send the first three. The fourth is a count you read from a list.

| Feature | On Q-SYS |
|---|---|
| `nav.hold` (through `Up`) | No control sends it. To hold a key, hold its Momentary button: key down goes on press and key up on release. From a script, set `.Boolean` to true, wait, then set it to false |
| `nav.double_tap` (through `Up`) | No control sends it. Press the key twice |
| `text.append` (through `KeyboardText`) | No control sends it. `KeyboardText` replaces the whole text of the focused field. To add text, set `KeyboardText` to the old text with the new text after it |
| `out.count` (through `OutputList`) | The number of speakers is the number of choices in `OutputList` |

## Address controls

Three controls aren't in the registry, so the generated table leaves them out. They sit at the top of the Setup page's CONNECTION section, and they change the address while the design runs. The [install guide](../install-qsys.md#change-the-address-while-the-design-runs) covers what happens on a change.

| Control | Type | Accepts | Empty means |
|---|---|---|---|
| `IPAddress` | Text, with a pin | An IPv4 address or a host name | Use the `IP Address` property |
| `CompanionPort` | Text, with a pin | 0 to 65535. 0 finds the port by discovery | Use the `Companion Port` property |
| `AirPlayPort` | Text, with a pin | 0 to 65535 | Use the `AirPlay Port` property |

Each control starts with its property's value. A write applies 500 ms after the last edit. A value that doesn't parse leaves the connection as it is, and `StatusText` names the control and the problem.

## Notes on the table

- `Position` (seek), `Shuffle`, `Repeat` and the speaker commands fail as "Command not available now" while `NowPlayingConnected` is off.
- The now-playing fields and `PlayState` stay empty while `NowPlayingConnected` is off. They clear when the Apple TV goes to sleep.
- `OutputList` shows the pasted `Speakers` entries from the start of the design, even while `NowPlayingConnected` is off. The speaker commands still need the now-playing connection.
- `PowerState` is read at connect, then follows the Apple TV's events. tvOS 26.5 may not answer at connect, so it may read `unknown` until the next event.
- `Position` counts on the Apple TV's own clock, so a wrong Core clock does not move it.
- `PowerOn` sent within 6 s of `PowerOff` waits until the 6 s are up, and is sent once more if the Apple TV hasn't woken 6 s later.
- `PairPIN` accepts exactly four digits, and they must arrive within about 25 s of the PIN appearing on the TV.
- `CompanionCredential` and `AirPlayCredential` are secrets. Read the Security section of the [install guide](../install-qsys.md#security).
