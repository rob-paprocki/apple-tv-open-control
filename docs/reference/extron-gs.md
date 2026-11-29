# Extron Global Scripter module reference

Every command and status of the Global Scripter module `atvoc_mp_AppleTV_v1_0_0_0.py`, and how to call them from `main.py`. The tables under [Commands and statuses](#commands-and-statuses) are generated from the feature registry the drivers are built from.

> [!IMPORTANT]
> Supported processors: Extron Pro xi processors (the IPCP Pro xi family, including the Q xi models) on ControlScript firmware 1.8.10 or later, which runs Python 3.11.8. So far it has run on an IPCP Pro PCS1 xi running firmware 1.14. On xi firmware 1.0.5 to 1.7.10 (Python 3.5.2) the module still runs, but that firmware isn't supported or tested, and now playing may be slow: when the processor's OpenSSL can't be used, the module decrypts in Python, which took about 2 seconds per 64 KB on a PCS1 xi. Processors that aren't Pro xi, such as the IPCP Pro and IPL Pro models without xi, aren't supported: the module logs one line and stays off.

For installing, pairing and worked examples, read [Install on Extron Global Scripter](../install-extron-gs.md) first.

## How to call Set

```python
device.Set(command, value, qualifier=None)
```

`command` is the name in the first column of the tables below, such as `'Navigation'` or `'LaunchApp'`. Command names are case-sensitive. A name the module does not know logs `Invalid Command for Set`.

Send commands only after `Connect()`. Before that, each `Set` is dropped and logs `<command> ignored: not connected`.

### Values

| Kind of command | What `value` is | Example |
|---|---|---|
| A choice of words (`Power`, `Navigation`, `VolumeStep`, `Transport`, `Touch`, `Pair`, `OutputDevice`) | One of the words after the `/` in the table, such as `'Play/Pause'` for `Transport/Play/Pause` | `Set('Transport', 'Play/Pause')` |
| On or off (`Captions`, `Monitor`) | The text `'On'` or `'Off'`. A Python `True` or `False` is refused | `Set('Monitor', 'Off')` |
| A mode (`Shuffle`, `Repeat`) | A word: `'Off'` or `'On'` for `Shuffle`; `'Off'`, `'One'` or `'All'` for `Repeat` | `Set('Repeat', 'All')` |
| A whole number (`Volume`, `Skip`, `OutputVolume`) | An `int`, or text that holds a whole number, inside the range in the table | `Set('Volume', 35)` |
| A decimal (`Seek`) | An `int`, a `float`, or text that holds a number, from 0 to 86400 | `Set('Seek', 90.5)` |
| Text (`LaunchApp`, `SwitchUser`, `PairPIN`, `ImportCredential`) | A Python `str`. It may not be empty, except for `ImportCredential`. Anything else logs `bad value for <command>` | `Set('LaunchApp', 'com.apple.TVMusic')` |
| Keyboard text (`KeyboardText`) | Any value. The module sends `str(value)` without checking it, so `''` is sent as empty text and `None` as the text `None`. Pass a `str` | `Set('KeyboardText', 'star wars')` |
| A trigger (`RefreshApps`, `RefreshUsers`, `KeyboardClear`) | Anything. It is ignored, so pass `None` | `Set('RefreshApps', None)` |

Words are matched without regard to case, and `_`, `-` and `/` count as spaces. So `'Play/Pause'`, `'play pause'` and `'PLAY_PAUSE'` all mean the same. A value outside the list or the range logs `bad value for <command>` and sends nothing. `True` and `False` are refused wherever a number is expected.

### Qualifiers

A qualifier is a `dict`. Only these commands read one:

| Command | Qualifier | Values | Default when absent |
|---|---|---|---|
| `Navigation`, `VolumeStep`, `Transport` `Play/Pause` | `Action` | `'Tap'`, `'Press'`, `'Release'`, `'Hold'`, `'Double Tap'` | `'Tap'` |
| `KeyboardText` | `Mode` | `'Set'` (replace the text), `'Append'` (add to the end). Another word logs `bad Mode for KeyboardText` | `'Set'` |
| `ImportCredential` | `Protocol` | `'Companion'`, `'AirPlay'` | Read from the `ATVC1.` or `ATVA1.` prefix. Required for a pyatv-form string |
| `OutputDevice` `Only`, `Add`, `Remove` | `Device` | A speaker name from `OutputDeviceList` | Required |
| `OutputVolume` | `Device` | A speaker name from `OutputDeviceList` | Required |

About `Action`:

- `Press` sends the key down and `Release` sends it up. Pair them with a panel button's `Pressed` and `Released` events to get the same hold behaviour as the Siri Remote.
- `Hold` holds the key for 1 second, then releases it. `Double Tap` taps it twice. Both work only on `Up`, `Down`, `Left`, `Right`, `Select`, `Menu` and `Home`; on another key the module logs `Navigation cannot hold Guide` (or the key you sent).
- `VolumeStep` and `Transport` `Play/Pause` take `Tap`, `Press` or `Release` only.
- In the tables, the "key" rows list the action codes `0` to `4` that other platforms use. On Global Scripter you send the words above.

### Examples of every kind

```python
lounge.Set('Power', 'On')
lounge.Set('Navigation', 'Menu')
lounge.Set('Navigation', 'Select', {'Action': 'Hold'})      # context menu
lounge.Set('Navigation', 'Home', {'Action': 'Double Tap'})  # app switcher
lounge.Set('Navigation', 'Down', {'Action': 'Press'})
lounge.Set('Navigation', 'Down', {'Action': 'Release'})
lounge.Set('VolumeStep', 'Up')
lounge.Set('Volume', 40)
lounge.Set('Transport', 'Skip Forward')                    # 10 s
lounge.Set('Skip', -30)                                    # back 30 s
lounge.Set('Seek', 600)                                    # to 10:00
lounge.Set('Shuffle', 'On')
lounge.Set('Touch', 'Swipe Left')
lounge.Set('LaunchApp', 'com.netflix.Netflix')
lounge.Set('SwitchUser', account_id)                       # an account ID; see the note below
lounge.Set('KeyboardText', 'star wars')
lounge.Set('KeyboardText', ' episode iv', {'Mode': 'Append'})
lounge.Set('KeyboardClear', None)
lounge.Set('Pair', 'Start')
lounge.Set('PairPIN', '1234')
lounge.Set('ImportCredential', companion_string)
lounge.Set('Monitor', 'Off')
lounge.Set('OutputDevice', 'Only', {'Device': 'Kitchen'})
lounge.Set('OutputVolume', 25, {'Device': 'Kitchen'})
```

When the Apple TV side refuses a command that was sent, the Program Log shows `<feature id> rejected: <reason>`, such as `transport.seek rejected: not_available`. `Seek`, `Shuffle` and `Repeat` need the now-playing connection and are refused without it.

## How statuses come back

```python
device.SubscribeStatus(command, qualifier, callback)   # callback(command, value, qualifier)
device.Update(command, qualifier=None)
device.ReadStatus(command, qualifier=None)
```

- `SubscribeStatus` calls `callback` each time the value changes. A value written again unchanged calls nothing. One callback that raises an error does not stop the others; the module logs `subscriber for <command> raised <error>`.
- `Update` sends the stored value to the subscribers once more. It sends nothing to the Apple TV, so use it after `Connect()` to fill a panel at start-up. With no qualifier, it resends every stored qualifier of that status.
- `ReadStatus` returns the stored value. Every status without a qualifier holds its default from the moment the instance is created: empty text, `0`, `'Off'`, `'Disconnected'`, and the first word of each list below. So before `Connect()`, `ConnectionState` already reads `'Unconfigured'` and `Power` reads `'Unknown'`. `ReadStatus` returns `None` only for a status with a qualifier (see [Statuses with a qualifier](#statuses-with-a-qualifier)) when that qualifier was never written.
- `Connect()` and `Disconnect()` write the defaults again. A subscriber hears only the values that change, so after a fresh start `Connect()` notifies nothing. That is why the examples call `Update` after `Connect()`, to fill a panel at start-up.
- `SubscribeStatus` does not check the status name. A misspelt name logs nothing and its callback never runs.

### Value forms

| Kind of status | Value you get | Statuses |
|---|---|---|
| Connection | `'Connected'` or `'Disconnected'` | `ConnectionStatus`, `NowPlayingStatus` |
| On or off | `'On'` or `'Off'` | `Available`, `KeyboardFocus`, `Captions`, `AirPlayActive`, `PINRequested`, `PairedCompanion`, `PairedAirPlay`, `OutputDeviceSelected` |
| A word from a list | One of the words in [Status words](#status-words) | `ConnectionState`, `Power`, `PlaybackState`, `Shuffle`, `Repeat`, `ArtworkState`, `OutputDeviceStatus`, `ErrorCode`, `PairingStatus` |
| Whole number | `int` | `Volume`, `Season`, `Episode`, `OutputDeviceVolume` |
| Decimal seconds | `float`; `-1.0` means unknown, `0.0` means nothing playing | `Position`, `Duration`, `Remaining` |
| Text | `str`, empty when unknown | All the others |

The numbers in the generated tables are the codes other platforms use. Global Scripter turns them into the words below.

### Status words

| Status | Words, in the order of the codes `0`, `1`, `2` ... |
|---|---|
| `ConnectionState` | `Unconfigured`, `Idle`, `Resolving`, `Connecting`, `Verifying`, `Session`, `Ready`, `Standby`, `Backoff`, `Auth Failed`, `Unsupported` |
| `Power` | `Unknown`, `Asleep`, `Awake`, `Screensaver`, `Idle` |
| `PlaybackState` | `Idle`, `Playing`, `Paused`, `Stopped`, `Seeking`, `Loading` |
| `Shuffle` | `Off`, `On` |
| `Repeat` | `Off`, `One`, `All` |
| `ArtworkState` | `None`, `Loading`, `Ready`, `Url Only`, `Too Large`, `Failed` |
| `OutputDeviceStatus` | `None`, `Working`, `Changed`, `No Change`, `Add Remove Failed`, `Not Groupable`, `No Multi Device`, `Device Not Found`, `Scan Failed` |
| `PairingStatus` | `Idle`, `Wait Companion Pin`, `Wait Airplay Pin`, `Working`, `Done`, `Failed` |
| `ErrorCode` | `None`, `Pairing Disabled`, `Allow Access`, `Auth Failed`, `Repair Needed`, `Unreachable`, `Port Unknown`, `Timeout`, `Tvos Too Old`, `Platform Too Old`, `Speaker Refused`, `Sender Refused`, `Not Available`, `Credential Invalid`, `Credential Missing`, `Pin Rejected`, `Protocol Error`, `Busy` |

`LastError` holds the text of the last error, and `StatusText` holds a short line for a panel: the error text while an error stands, otherwise the connection state in lower case, such as `ready` or `backoff`.

| `ErrorCode` | `LastError` and `StatusText` text |
|---|---|
| `Pairing Disabled` | Apple TV has pairing disabled |
| `Allow Access` | Set Allow Access to Everyone on the Same Network |
| `Auth Failed` | Authentication failed |
| `Repair Needed` | Re-pair needed |
| `Unreachable` | Apple TV unreachable |
| `Port Unknown` | Port unknown: set the port or enable discovery |
| `Timeout` | Timed out |
| `Tvos Too Old` | Update tvOS (15 or later required), or Update tvOS (found <version>, 15 or later required) |
| `Platform Too Old` | Platform firmware too old |
| `Speaker Refused` | Speaker change refused |
| `Sender Refused` | Refused by the AirPlay sender |
| `Not Available` | Command not available now |
| `Credential Invalid` | Credential invalid |
| `Credential Missing` | No credential: pair or import one |
| `Pin Rejected` | PIN rejected |
| `Protocol Error` | Unexpected reply from Apple TV |
| `Busy` | Pairing already in progress |

### Statuses with a qualifier

Some statuses are kept as one value per qualifier. A subscription has to name that exact qualifier; one with `None` gets nothing for these.

| Status | Qualifier | One value per |
|---|---|---|
| `AppListName`, `AppListID` | `{'Index': n}`, `n` from 0 | Installed app. Same index, same app |
| `UserListName` | `{'Index': n}` | User account |
| `OutputDeviceList`, `OutputDeviceSelected` | `{'Index': n}` | Speaker in the speaker list |
| `OutputDeviceVolume` | `{'Device': name}` | Speaker, by name |
| `Available` | `{'Command': word}`, where word is `Play`, `Pause`, `Next`, `Previous`, `Skip`, `Seek`, `Volume`, `Shuffle` or `Repeat` | Command the current app accepts |

```python
def show_app(command, value, qualifier):
    row = int(qualifier['Index'])   # a number on a change, text after Update
    app_buttons[row].SetText(value)

for row in range(8):
    lounge.SubscribeStatus('AppListName', {'Index': row}, show_app)

lounge.SubscribeStatus('Available', {'Command': 'Seek'}, show_seek_allowed)
lounge.SubscribeStatus('OutputDeviceVolume', {'Device': 'Kitchen'}, show_kitchen_volume)
```

When a list gets shorter, the indexes past its new end are set to empty text. The user list carries names only. No Global Scripter status carries the account IDs that `SwitchUser` takes, and the PC pairing tool does not print them, so this guide names no source for them. Use `SwitchUser` only if you already know an account ID. `out.count` has no status of its own: count the non-empty `OutputDeviceList` entries.

## Commands and statuses

Read the columns this way. **Name on that surface** is what you pass to `Set`, `SubscribeStatus` or `Update`. A name with a `/` splits at the first `/`. For a command, the left part is the command and the right part is usually the value: `Transport/Play/Pause` is `Set('Transport', 'Play/Pause')`. Two kinds of row are exceptions, where the right part is a qualifier:

| Row in the table | Call |
|---|---|
| `KeyboardText/Set`, `KeyboardText/Append` | `Set('KeyboardText', text, {'Mode': 'Append'})`. The text is the value and `Set` or `Append` is the `Mode` qualifier |
| `Available/Play` and the other `Available` rows | `SubscribeStatus('Available', {'Command': 'Play'}, callback)` |

So `Set('KeyboardText', 'Append')` would put the word `Append` in the text field. "Through `Navigation`" means the `Action` qualifier of `Navigation` (`Hold` or `Double Tap`). **Type and values** gives the codes that other platforms use; on Global Scripter you send and receive the words from [How to call Set](#how-to-call-set) and [Status words](#status-words).

<!-- BEGIN GENERATED reference -->
Support codes: **Y** supported; **Y?** supported, but the platform mechanism is unverified (a named H-test); **C** platform ceiling: no surface exists; **U** artwork URL as text only; **U?** artwork URL as text, with an image only if a named H-test passes; **S** static list fixed at package build.

121 features and settings are on this surface.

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
| through `Navigation` | `nav.hold` | command | `0` up, `1` down, `2` left, `3` right, `4` select, `5` menu, `6` home | Y | Holds one remote key for 1 second, then releases it (for context menus and the app switcher). The value names the key. |
| through `Navigation` | `nav.double_tap` | command | `0` up, `1` down, `2` left, `3` right, `4` select, `5` menu, `6` home | Y | Taps one remote key twice in a row. The value names the key. |
| `Navigation/Guide` | `nav.guide` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Guide. |
| `Navigation/Page Up` | `nav.page_up` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Page Up. |
| `Navigation/Page Down` | `nav.page_down` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Page Down. |
| `Navigation/Control Center` | `nav.control_center` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Opens Control Center. It sends the same key code as Page Down. |
| `Navigation/Screensaver` | `nav.screensaver` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Starts the screensaver. |
| `Navigation/Siri` | `nav.siri` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses the Siri key. |
| `Navigation/Channel Up` | `nav.channel_up` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Channel Up. |
| `Navigation/Channel Down` | `nav.channel_down` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Channel Down. |
| `VolumeStep/Up` | `volume.up` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Steps the volume up. The Apple TV passes it on to the TV or receiver through HDMI-CEC or IR. |
| `VolumeStep/Down` | `volume.down` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Steps the volume down. The Apple TV passes it on to the TV or receiver through HDMI-CEC or IR. |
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
| `LaunchApp` | `app.launch` | command | text | Y | Opens an app. The value is a bundle ID (for example `com.netflix.Netflix`) or a URL; a value that starts with a URL scheme opens as a URL. |
| `RefreshApps` | `app.refresh` | command | trigger, no value | Y | Asks the Apple TV for its list of installed apps again. |
| `SwitchUser` | `user.switch` | command | text | Y | Switches to another user account. The value is an account ID from the user list. |
| `RefreshUsers` | `user.refresh` | command | trigger, no value | Y | Asks the Apple TV for its list of user accounts again. |
| `KeyboardText/Set` | `text.set` | command | text | Y | Replaces the text in the on-screen text field that has focus. |
| `KeyboardText/Append` | `text.append` | command | text | Y | Adds text to the end of the focused text field. |
| `KeyboardClear` | `text.clear` | command | trigger, no value | Y | Clears the focused text field. |
| `Pair/Start` | `pair.start` | command | trigger, no value | Y | Starts pairing on the controller. The Apple TV shows a PIN. With now playing on it pairs Companion and then AirPlay, and with now playing off Companion only. |
| `Pair/Cancel` | `pair.cancel` | command | trigger, no value | Y | Stops a pairing that is running. |
| `PairPIN` | `pair.pin` | command | text | Y | Enters the PIN the Apple TV shows. Type it within about 25 seconds: the Apple TV closes a quiet connection after about 30 seconds. |
| `ImportCredential` | `cred.import` | command | text | Y | Loads a credential string printed by the PC pairing tool (`export --compact`). Treat the string as a secret, the same as a password. |
| `Monitor` | `monitor.set` | command | on/off | Y | On: stay connected and keep feedback live. Off: connect only to carry a command, and disconnect 5 minutes after the Apple TV reports it is asleep. With Monitor on, a processor reboot or a reconnect may wake the Apple TV and its display. |
| `OutputDevice/Refresh` | `out.refresh` | command | trigger, no value | Y? | Reads the Apple TV's speaker group again. On this surface: re-reads the Apple TV group; also scans when the speaker scan setting is on. |
| `OutputDevice/Only` | `out.only` | command | text | Y? | Plays the Apple TV audio on this one AirPlay speaker only. The value is a speaker name from the speaker list. |
| `OutputDevice/Add` | `out.add` | command | text | Y? | Adds an AirPlay speaker to the Apple TV's audio group. The value is a speaker name from the speaker list. |
| `OutputDevice/Remove` | `out.remove` | command | text | Y? | Removes an AirPlay speaker from the Apple TV's audio group. The value is a speaker name from the speaker list. |
| `OutputVolume` | `out.volume_set` | command | device: text; value: integer 0 to 100 | Y? | Sets the volume of one AirPlay speaker, 0 to 100. |
| `ConnectionState` | `conn.state` | status | `0` unconfigured, `1` idle, `2` resolving, `3` connecting, `4` verifying, `5` session, `6` ready, `7` standby, `8` backoff, `9` auth_failed, `10` unsupported | Y | The state of the driver's connection to the Apple TV. |
| `ConnectionStatus` | `conn.companion` | status | on/off | Y | True while the Companion (control) connection is up. |
| `NowPlayingStatus` | `conn.tunnel` | status | on/off | Y | True while the AirPlay now-playing connection is up. |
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
| `KeyboardFocus` | `text.focus` | status | on/off | Y | True while an on-screen text field has focus (a keyboard is showing). |
| `KeyboardText` | `text.current` | status | text | Y | The text in the focused text field. |
| `AppListName`, `AppListID` | `app.list` | status | list | Y | The apps installed on the Apple TV, each as a bundle ID and a name. |
| `UserListName` | `user.list` | status | list | Y | The user accounts on the Apple TV, each as an account ID and a name. |
| `PlaybackState` | `state.play` | status | `0` idle, `1` playing, `2` paused, `3` stopped, `4` seeking, `5` loading | Y | What the player is doing. |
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
| `Shuffle` | `np.shuffle` | status | `0` off, `1` on | Y | The shuffle mode of the current player. |
| `Repeat` | `np.repeat` | status | `0` off, `1` one, `2` all | Y | The repeat mode of the current player. |
| `AirPlayActive` | `np.airplay_active` | status | on/off | Y? | True while a phone or computer is casting to the Apple TV with AirPlay. |
| `SenderApp` | `np.sender_app` | status | text | Y? | The name of the app casting to the Apple TV. Empty when nothing is casting. |
| `ArtworkURL` | `np.artwork_url` | status | text | Y? | A URL for the artwork of what is playing, when the app gives one. |
| through `ArtworkImageURL` | `np.artwork_bytes` | status | image bytes | Y? | The artwork image itself. |
| `ArtworkImageURL` | `np.artwork_image_url` | status | text | Y? | A URL the panel can load to show the artwork image. |
| `ArtworkState` | `np.artwork_state` | status | `0` none, `1` loading, `2` ready, `3` url_only, `4` too_large, `5` failed | Y? | Where the artwork stands. |
| through `OutputDeviceList` | `out.count` | status | integer 0 to 255 | Y? | How many speakers are in the speaker list. |
| `OutputDeviceList` | `out.name` | status | list | Y? | The speaker list: the pasted speakers first, then the Apple TV's group, then any scan results. On this surface: pasted entries first, scan results behind; selection only from the Apple TV group report (DC-38). |
| `OutputDeviceSelected` | `out.selected` | status | list | Y? | For each speaker in the list, whether the Apple TV's group report says it is playing. |
| `OutputDeviceVolume` | `out.volume` | status | list | Y? | For each speaker in the list, its volume, 0 to 100. |
| `OutputDeviceStatus` | `out.status` | status | `0` none, `1` working, `2` changed, `3` no_change, `4` add_remove_failed, `5` not_groupable, `6` no_multi_device, `7` device_not_found, `8` scan_failed | Y? | The result of the last speaker change. |
| `DeviceName` | `dev.name` | status | text | Y | The Apple TV's name. |
| `Model` | `dev.model` | status | text | Y | The Apple TV's model identifier. |
| `OSBuild` | `dev.os_build` | status | text | Y | The tvOS build number. |
| `TvosVersion` | `dev.tvos_version` | status | text | Y | The tvOS version. |
| `StatusText` | `status.text` | status | text | Y | A short status line for a panel. |
| `ErrorCode` | `status.error_code` | status | `0` none, `1` pairing_disabled, `2` allow_access, `3` auth_failed, `4` repair_needed, `5` unreachable, `6` port_unknown, `7` timeout, `8` tvos_too_old, `9` platform_too_old, `10` speaker_refused, `11` sender_refused, `12` not_available, `13` credential_invalid, `14` credential_missing, `15` pin_rejected, `16` protocol_error, `17` busy | Y | The last error, as a number. |
| `LastError` | `status.last_error` | status | text | Y | The text of the most recent error. It goes blank once the connection reaches Ready. |
| `PairingStatus` | `pair.state` | status | `0` idle, `1` wait_companion_pin, `2` wait_airplay_pin, `3` working, `4` done, `5` failed | Y | Where pairing on the controller stands. |
| `PINRequested` | `pair.pin_requested` | status | on/off | Y | True while the driver waits for the PIN shown on the TV. |
| `PairedCompanion` | `pair.paired_companion` | status | on/off | Y | True when a Companion credential is stored. |
| `PairedAirPlay` | `pair.paired_airplay` | status | on/off | Y | True when an AirPlay credential is stored. |
| `SpeakerScan` | `speaker_scan` | setting | on/off, default on | Y? (H-18) | On: a speaker refresh also sends one AirPlay speaker query on the network and adds what answers within 3 seconds to the speaker list. A scan goes out only on a refresh. |
| `Speakers` | `speakers` | setting | text, default empty | Y? | The speaker list to offer, pasted from the PC pairing tool's `speakers` command: `Name=UID` entries separated by `;` (a speaker's host address can stand in for the UID). A pasted entry gives only a name and an ID, and the Apple TV's own group report decides which speakers are selected. |

### Not on this surface

| Name on that surface | Feature id | Kind | Type and values | Support | What it does |
|---|---|---|---|---|---|
| - | `conn.tunnel_state` | status | `0` off, `1` parked, `2` opening, `3` up, `4` backoff | C | The state of the AirPlay now-playing connection. Not available here: no surface. |
| - | `app.active_index` | status | integer 0 to 255 | C | The position of the playing app in the app list, counted from 1. It is 0 when no app is known, when the app is not in the list and when the position is above 255. Not available here: no surface. |
| - | `np.progress` | status | integer 0 to 65535 | C | The play position as a share of the duration, 0 to 65535 (65535 is the end). Not available here: no surface. |
| - | `np.artwork_file` | status | text | C | The path of the artwork image file the driver saved. Not available here: no surface. |
| - | `np.artwork_local_url` | status | text | C | A URL on the processor, with an access key, that a panel loads to show the artwork image. Not available here: no surface. |
| - | `np.artwork_cws_path` | status | text | C | A path on the processor's own HTTPS web server, behind its login, that a browser XPanel loads to show the artwork image. Not available here: no surface. |
<!-- END GENERATED reference -->

## Settings

The two rows of kind "setting" in the table are constructor arguments on Global Scripter:

```python
lounge = atv.EthernetClass('192.168.100.50', Name='Lounge',
                           Speakers='Kitchen=00:00:5E:00:53:29;Patio=00:00:5e:00:53:25;',
                           SpeakerScan=True)
```

- `Speakers` takes the PC tool's `Name=UID;` string, or a list of `(name, uid_or_host)` pairs. With `None` (the default), the `speakers` list inside the credential file is used, if there is one.
- `SpeakerScan` is `True` by default. A scan goes out only on `OutputDevice` `Refresh`. `SetSpeakerScan(False)` turns it off without a reconnect.

The other constructor arguments (`IPPort`, `AirPlayPort`, `NowPlaying`, `Name`, `CredentialFile`, `Monitor`, `Artwork`, `ArtworkHost`, `ArtworkPort`, `ArtworkInterface`) are in the guide's [Constructor settings](../install-extron-gs.md#constructor-settings) table.

## Methods and handlers

| Name | Returns or takes | What it does |
|---|---|---|
| `Connect()` | `'Connecting'`, `'ConnectedAlready'` or `'Disabled'` | Starts the instance. The first connect follows a random 0 to 10 s delay |
| `Disconnect()` | nothing | Stops the instance and resets every status to its default |
| `BindArtwork(UIHost, ImageID)` | `True`, or `False` when the `Image` object cannot be created: on firmware before ControlScript xi 1.12, with a wrong object ID, or with a `UIDevice` that is not a panel | Sets a Dynamic Image object's source to `ArtworkImageURL` on every change |
| `Connected`, `Disconnected` | a function `handler(instance, state)` | Runs when `ConnectionStatus` changes |
| `Debug` | `False`/`0`, `1`, `True`/`2`, `3` | Log detail, read at `Connect()`: errors, information, debug, and debug plus a wire log |
| `Commands` | a `dict` | Command names and their qualifier names, in the Extron module convention |
