# Crestron SIMPL+ and SIMPL# reference

Every signal of the SIMPL+ module `Apple TV Open Control v1.0` and every feature id of the SIMPL# Pro class `AppleTvDevice`, both in `AppleTvOpenControl.clz`. For installing, pairing and commissioning, read the [install guide](../install-crestron-simpl.md) first.

The sections before [Signals and feature ids](#signals-and-feature-ids) explain how the module turns signal values into commands and back, and document the SIMPL# Pro API. The tables in that section are generated from the feature registry the drivers are built from.

## Reading the tables

| Column | Meaning |
|---|---|
| Name on that surface | The SIMPL+ signal or parameter name. For the SIMPL# Pro class it is a label for the feature. Your C# code passes the feature id, as shown in [SIMPL# Pro API](#simpl-pro-api). |
| Feature id | The id shared by every platform of this project, such as `power.on`. |
| Kind | `command` (an input), `status` (an output) or `setting` (a parameter). |
| Type and values | The value in the library's own units. The SIMPL+ scaling below can differ. |
| Support | **Y** works; **Y?** works in the library, unverified on this platform (the H-n is named); **C** not available on this surface. |

A row whose name reads "through `X`" has no signal of its own on SIMPL+. It is reached through signal `X`:

| Feature | Reached on SIMPL+ by |
|---|---|
| `nav.hold`, `nav.double_tap` | Holding or tapping a level input such as `Nav_Up` yourself. SIMPL+ has no separate hold or double-tap input. |
| `transport.scan_stop` | The falling edge of `Fast_Forward` or `Rewind`. |
| `np.episode` | The `E` part of `Season_Episode$`. |
| `np.shuffle` | `Shuffle_Is_On`. |
| `np.repeat` | `Repeat_Is_Off`, `Repeat_Is_One`, `Repeat_Is_All`. |
| `pair.state` | `Pairing_Busy` (high while the processor works on a PIN) and `PIN_Requested`. |

## SIMPL+ signal behaviour

### Parameters

| Parameter | SIMPL type | Default | Meaning |
|---|---|---|---|
| `Host` | `STRING_PARAMETER [64]` | `""` | Apple TV IP address or host name |
| `Instance_Name` | `STRING_PARAMETER [32]` | `""` | Log prefix and credential file key; unique per module |
| `Companion_Port` | `INTEGER_PARAMETER` | `0d` | Fallback port, used only when the discovery query before each connect gets no answer; 0 means none |
| `AirPlay_Port` | `INTEGER_PARAMETER` | `7000d` | Fallback AirPlay port, used the same way |
| `Now_Playing` | `INTEGER_PARAMETER` | `1d` | 1 opens the AirPlay now-playing connection; 0 is Companion only |
| `Skip_Seconds` | `INTEGER_PARAMETER` | `10d` | Seconds a skip moves over Companion; see [Skips](#skips) |
| `Debug_Level` | `INTEGER_PARAMETER` | `0d` | 0 errors, 1 information, 2 debug, 3 wire |
| `Monitor_Default` | `INTEGER_PARAMETER` | `1d` | Monitor is on from program start until the `Monitor` input first changes |
| `Artwork` | `INTEGER_PARAMETER` | `1d` | 1 saves artwork to the file on `Artwork_File$` (JPEG, PNG or GIF bytes, always named `.jpg`); 0 keeps only `Artwork_URL$` |
| `Speakers` | `STRING_PARAMETER [255]` | `""` | `Name=UID` or `Name=host` entries separated by `;`; empty uses the credential file's list |
| `Speaker_Scan` | `INTEGER_PARAMETER` | `0d` | 1 lets `Out_Refresh` also scan for speakers (H-18) |
| `Artwork_Port` | `INTEGER_PARAMETER` | `8099d` | TCP port of the module's artwork server for panels (`Artwork_Local_URL$`); 0 turns it off. Each module needs its own port |
| `Artwork_Cws` | `INTEGER_PARAMETER` | `0d` | 1 also serves the artwork through the processor's own HTTPS web server, behind its login, for a browser XPanel (`Artwork_Cws_Path$`); see [A browser XPanel over HTTPS](#a-browser-xpanel-over-https) |

The module reads the parameters once at program start. The credential file is `\user\atvoc\<name>.json`, where `<name>` is `Instance_Name` with every character outside `A-Z`, `a-z`, `0-9`, `_` and `-` replaced by `_`, cut to 32 characters, and `AppleTv` when empty.

### Artwork for panels

With `Artwork` 1 and `Artwork_Port` above 0, the module runs a small HTTP server on that port (DC-46). It answers one request, `GET /artwork?k=<key>` (or `HEAD`), with the picture that is showing and the type the core read from its first bytes: `image/jpeg`, `image/png`, `image/gif` or `image/svg+xml`. `Artwork_Local_URL$` holds the whole address, such as `http://192.168.100.20:8099/artwork?k=<key>&v=3`, built from the processor's LAN address. The `v` number goes up with each new picture, so the text changes and a panel loads it again. The output is empty while there is no picture, or when the server could not open its port.

A panel can't use `Artwork_File$` instead. With authentication on, a 4-Series processor's web server answers a request for a file in `\html` with a redirect to its login page (seen on an RMC4 on firmware 2.8006), and a touch panel never signs in to that web server.

The server needs no login. It only reads: it serves the picture that is showing and nothing from the file system, and it accepts no upload. The key is 128 random bits, made when the program starts, so every program start or restart gives a new one, and the panel follows the new URL on `Artwork_Local_URL$`. The key leaves the module only on that output, which reaches the panel over the processor's own panel connection, and it never goes into a log line. A wrong or missing key gets the same 404 as any other request. Anyone who can read the program's signals, or sniff the panel's connection, can read the key and load the album art, and nothing else. Set `Artwork_Port` to 0 to turn the server off.

The 4-Series firewall lets in traffic to the ports a program listens on (Crestron, 4-Series Security Reference Guide, Doc. 9063F), so no console command opens the port. Stay off the ports the processor uses itself: 22, 80, 443, 41794, 41796, 49200 and 64000 to 64299. The server speaks plain HTTP. A TSW panel and Crestron Virtual Panel load an `http://` picture, but a browser shows a web XPanel from the processor over HTTPS and blocks an `http://` picture from an IP address as mixed content, so a browser XPanel shows only `Artwork_URL$` pictures. The URL carries the LAN address, so a panel on a processor's control subnet may need a route to it (not checked).

#### A browser XPanel over HTTPS

For a web XPanel that a browser loads from the processor over HTTPS, set `Artwork_Cws` to 1 (DC-48). The module then also serves the picture through the processor's own web server, using Crestron Web Scripting, and `Artwork_Cws_Path$` holds its path, such as `/cws/atvoc/LivingRoom/artwork?v=3`. The path has no host and no key. A page from the same processor loads it as a relative path, so the browser sends the session cookie from the processor's web login and nothing is mixed content. `LivingRoom` is `Instance_Name` with each character other than A to Z, a to z, 0 to 9, `_` and `-` turned into `_`, cut to 32 characters. The output is empty while `Artwork_Cws` is 0, while there is no picture, and when the module could not set up the route. `v` is the same number as in `Artwork_Local_URL$`.

The processor's login protects the route. On an RMC4 on firmware 2.8006 with authentication on, `https://<processor>/cws/atvoc/<name>/ping` without a login answered 301 to `/userlogin.html`, and after a login in the same browser it answered `atvoc cws ok`. The path has no program slot in it: `/cws/app01/atvoc/...` got 404. A TSW panel and Crestron Virtual Panel never hold that login, so they keep using `Artwork_Local_URL$`. A panel can pick by its page's protocol: `Artwork_URL$` when it is set and loads, then `Artwork_Cws_Path$` on `https:`, and `Artwork_Local_URL$` otherwise.

| Request | Answer |
|---|---|
| `GET` or `HEAD /cws/atvoc/<name>/artwork` | 200 with the picture and its type, the same headers as the port server (`no-store`, `nosniff`, the sandboxing `Content-Security-Policy`); 404 `Not Found` while there is no picture |
| `GET /cws/atvoc/<name>/ping` | 200 `atvoc cws ok` while the module with that name is running, for a check from a browser |
| A name no module of the program has | 404 `atvoc: unknown instance` |
| Any other method, or a path under `/cws/atvoc` that no route matches | 404 `atvoc: no such route` or `atvoc: unrouted` |
| Not logged in | The processor's 301 to its login page |

Every module of one program shares one registration of `/cws/atvoc`, made when the first module with `Artwork_Cws` 1 starts and removed when the last one stops or the program stops. Only one program on a processor can hold `/cws/atvoc`; a second one logs that its registration failed.

SPlusCC refuses a SIMPL# library for SIMPL+ that refers to Crestron's Web Scripting assembly (`SimplSharpCWSHelperInterface`) at compile time ("User S# assembly ... cannot be resolved"), so the library finds that assembly when the program runs and reaches it by name. When something there is missing, the module logs one line and runs on without the route:

| Log line (error log, any `Debug_Level`) | Meaning |
|---|---|
| `cws: Register /atvoc ok` | The route is registered. |
| `cws: artwork at /cws/atvoc/<name>/artwork` | This module serves its picture there. |
| `cws: Register /atvoc failed (path taken?)` | Another program already holds `/cws/atvoc`. |
| `cws: binding failed (<type> [member])` | The Web Scripting assembly, or one of its members, can't be found on this firmware. |
| `cws: new HttpCwsServer(/atvoc) threw <type>` | The processor refused to create the web server. |
| `cws: AuthenticateAllRoutes not set (<type>)` | Only the per-route login applies (firmware before 2.7000.00032). |
| `cws: setup failed (<type>)` | Adding a route, the request handler or the registration failed. |
| `cws: request failed (<type>)` | One request got a 500. |

### Inputs

| Input kind | Signals | What the module sends |
|---|---|---|
| Level digital (a key) | `Nav_Up`, `Nav_Down`, `Nav_Left`, `Nav_Right`, `Select`, `Menu`, `Home`, `Guide`, `Page_Up`, `Page_Down`, `Control_Center`, `Screensaver`, `Siri`, `Channel_Up`, `Channel_Down`, `Volume_Up`, `Volume_Down`, `Play_Pause` | Key down on the rising edge, key up on the falling edge. A second rising edge while held is ignored. After 10 seconds high the module sends key up itself and ignores the next falling edge. |
| Level digital (scan) | `Fast_Forward`, `Rewind` | Scan starts on the rising edge and stops on the falling edge, with the same 10-second guard. |
| Level digital | `Monitor` | The level is the Monitor setting. Before the program starts its value is kept and wins over `Monitor_Default`. |
| Pulse digital | `Power_On`, `Power_Off`, `Power_Toggle`, `Play`, `Pause`, `Stop`, `Next`, `Previous`, `Skip_Forward`, `Skip_Back`, `Shuffle_Toggle`, `Repeat_Cycle`, `Captions_On`, `Captions_Off`, `Swipe_Up`, `Swipe_Down`, `Swipe_Left`, `Swipe_Right`, `Tap`, `Refresh_Apps`, `Refresh_Users`, `Keyboard_Clear`, `Pair_Start`, `Pair_Cancel`, `Out_Refresh`, `Out_Only`, `Out_Add`, `Out_Remove` | One command on the rising edge. The falling edge does nothing. |
| Analog | `Set_Volume`, `Out_Volume_Set` | 0 to 65535 becomes 0 to 100 % (rounded). `Out_Volume_Set` applies to the speaker at `Out_Index`. |
| Analog | `Seek_To` | Seconds, so the furthest seek is 65535 seconds. |
| Analog | `Set_Shuffle` | 0 off, 1 on. Larger values are ignored. |
| Analog | `Set_Repeat` | 0 off, 1 one, 2 all. Larger values are ignored. |
| Analog | `Launch_App_Index`, `Switch_User_Index` | A row of the app or user list, from 1. Out of range (0 included) is logged and ignored. |
| Analog | `Out_Index` | Selects a speaker row, from 1. It sends nothing itself, and `Out_Volume` follows it. |
| Serial | `Launch_App$` | A bundle ID or a URL. Trimmed; empty is ignored. |
| Serial | `Keyboard_Set$` | Replaces the focused text field's text, empty included. |
| Serial | `Keyboard_Append$` | Adds to the focused text field; empty is ignored. |
| Serial | `Pair_PIN$` | Up to 8 characters. Trimmed; empty is ignored. |
| Serial | `Import_Credential$` | One `ATVC1.` or `ATVA1.` string per change, trimmed. Anything else is refused and logged without its value. |

Some pulses read the current state first:

| Input | What it does |
|---|---|
| `Power_Toggle` | Wake when the power state is asleep or unknown, sleep when it is awake, screensaver or idle |
| `Shuffle_Toggle` | Shuffle on when it is off, off when it is on |
| `Repeat_Cycle` | Off, then one, then all, then off again |

Every analog input acts in a SIMPL+ `change` handler, so it acts only when its value changes. The same value sent twice does nothing the second time. To launch the same app row again, send 0 to `Launch_App_Index` first. This follows from the SIMPL+ change rules and is not checked on hardware.

An input that changes before the module has started is dropped and logged at level 1, except `Monitor`.

### Skips

`Skip_Forward` and `Skip_Back` (`transport.skip_forward` and `transport.skip_back` on SIMPL# Pro) take one of two paths:

| Now-playing connection | How the skip goes out | How far it moves |
|---|---|---|
| Up (`Now_Playing_Connected` high) | AirPlay, as SkipForward or SkipBackward | The playing app's own skip interval, or 15 seconds when the app gives none. `Skip_Seconds` is not used. |
| Down, or `Now_Playing` is 0 | Companion | `Skip_Seconds` (default 10) |

The generated rows below say "by the driver's skip seconds". On this library that holds only for the Companion path. On SIMPL# Pro, `transport.skip` with a value other than 0 moves by that many seconds on either path (over AirPlay the value is cut to whole seconds).

### Outputs

| Output kind | Rule |
|---|---|
| Digital | High or low. A digital output that names an enum value, such as `Is_Playing`, is high while the enum has that value. `Error` is high while `Error_Code` is not 0. |
| Analog enum | The enum's number, from the tables below. |
| `Volume`, `Out_Volume` | 0 to 100 % scaled to 0 to 65535. |
| `Duration`, `Position`, `Remaining` | Whole seconds, rounded. An unknown time (-1 in the library) reads 0. `Position` is counted on the Apple TV's own clock, so a wrong processor clock does not shift it. |
| `Progress` | Position divided by duration, 0 to 65535. 0 when the duration is unknown. |
| `App_Count`, `User_Count`, `Out_Count` | The list length, capped at the slots (48, 12, 16). |
| Serial | One byte per character. A Unicode space such as the no-break space U+00A0 (tvOS writes `App Store` with one) becomes a plain space, and so does a NUL. Other characters up to U+00FF keep their byte, so `é` is 0xE9, and the SIMPL Debugger shows such a byte as `\xE9`. Curly quotes and primes (U+2018 to U+201F, U+2032, U+2033) become `'` or `"`, dashes U+2010 to U+2015 and the minus sign U+2212 become `-`, the ellipsis U+2026 becomes `...` and the bullet U+2022 becomes `*`. The soft hyphen U+00AD and the zero-width characters U+200B to U+200D, U+2060 and U+FEFF are dropped. Other characters above U+00FF become `?`. The text is cut at 255 characters after all of that, so an expanded `...` never runs past 255. |
| `Artwork_URL$` | Blank when the URL is longer than 255 characters, since a cut URL would not load. |
| `Season_Episode$` | `S01E02` with season and episode, `S01` with the season only, empty without a season. |
| `Status$` | The error text while an error is set, else the connection state name (`ready`, `standby` and so on). |
| `Last_Error$` | The text of the most recent error. It goes blank once the connection reaches Ready (`Connection_State` 6). |
| `Artwork_File$` | `\user\atvoc\<name>-artwork.jpg` while `Artwork_State` is 2 (ready), else empty. The file holds the image bytes as received (JPEG, PNG or GIF), whatever the extension says. |
| `App_List_Name$[n]`, `App_List_ID$[n]` | Name and bundle ID of app `n`. Rows past the list are empty. |
| `User_List_Name$[n]` | Name of user `n`. |
| `Out_Name$[n]`, `Out_Is_Selected[n]` | Name of speaker `n`, and high while the Apple TV's group report says it plays. |

An output is sent only when its value changes. When a new output callback is registered, the module sends every output again.

### Enum values on analog outputs

| Output | Values |
|---|---|
| `Connection_State` | 0 unconfigured, 1 idle, 2 resolving, 3 connecting, 4 verifying, 5 session, 6 ready, 7 standby, 8 backoff, 9 auth_failed, 10 unsupported |
| `Power_State` | 0 unknown, 1 asleep, 2 awake, 3 screensaver, 4 idle |
| `Play_State` | 0 idle, 1 playing, 2 paused, 3 stopped, 4 seeking, 5 loading |
| `Artwork_State` | 0 none, 1 loading, 2 ready, 3 url_only, 4 too_large (over 524,288 bytes), 5 failed |
| `Out_Status` | 0 none, 1 working, 2 changed, 3 no_change, 4 add_remove_failed, 5 not_groupable, 6 no_multi_device, 7 device_not_found, 8 scan_failed |
| `Error_Code` | See the table below |

### Error codes

| `Error_Code` | `Last_Error$` text | SIMPL# Pro name |
|---|---|---|
| 0 | OK | `None` |
| 1 | Apple TV has pairing disabled | `PairingDisabled` |
| 2 | Set Allow Access to Everyone on the Same Network | `AllowAccess` |
| 3 | Authentication failed | `AuthFailed` |
| 4 | Re-pair needed | `RepairNeeded` |
| 5 | Apple TV unreachable | `Unreachable` |
| 6 | Port unknown: set the port or enable discovery | `PortUnknown` |
| 7 | Timed out | `Timeout` |
| 8 | Update tvOS (15 or later required) | `TvosTooOld` |
| 9 | Platform firmware too old | `PlatformTooOld` |
| 10 | Speaker change refused | `SpeakerRefused` |
| 11 | Refused by the AirPlay sender | `SenderRefused` |
| 12 | Command not available now | `NotAvailable` |
| 13 | Credential invalid | `CredentialInvalid` |
| 14 | No credential: pair or import one | `CredentialMissing` |
| 15 | PIN rejected | `PinRejected` |
| 16 | Unexpected reply from Apple TV | `ProtocolError` |
| 17 | Pairing already in progress | `Busy` |

A refused credential import adds the reason in brackets to the text, for example `Credential invalid (wrong_protocol)`.

The module never sets `Error_Code` to 17. `Busy` appears only as the result of a refused command: the return value of `Execute` on SIMPL# Pro, and the console line `<feature id> rejected: Busy` at `Debug_Level` 1 or higher on SIMPL+. Error 8 on the connect path reads `Update tvOS (15 or later required): this Apple TV reports <version>`.

## SIMPL# Pro API

All public types are in the namespace `AppleTvOpenControl.SimplSharp`. Reference `AppleTvOpenControl.dll`, the main entry inside `AppleTvOpenControl.clz` (a zip file). This route is unverified on a processor (H-10).

### `AppleTvDevice`

| Member | What it does |
|---|---|
| `AppleTvDevice(string name, AppleTvConfig config)` | Stores a copy of the config, with `name` as the instance name. Opens nothing. A null config means all defaults. |
| `void Start()` | Opens the connection work on the library's own thread and returns at once. A second call does nothing. If the instance name is in use, it logs `Start failed: InvalidOperationException instance_name_in_use` and a later `Start()` may try again. |
| `void Stop()` | Releases held keys, closes every connection and frees the instance name. The object cannot start again; create a new one. The library also stops each device when the program stops. |
| `void Dispose()` | Same as `Stop()`. |
| `bool Monitor { get; set; }` | Monitor on or off. Before `Start()` it sets the starting value; after `Start()` it sends `monitor.set`. |
| `string Execute(string featureId, IDictionary<string, object> args)` | Runs any command by feature id. Returns null when the command was accepted, else an error name from the table above, such as `NotAvailable`. |
| `void Press(string featureId)`, `void Release(string featureId)` | Key down and key up for a key feature (`nav.*`, `volume.up`, `volume.down`, `transport.play_pause`). Always send a release after a press. |
| `void LaunchApp(string bundleId)` | `app.launch` with a bundle ID or URL |
| `void SeekTo(double seconds)` | `transport.seek`; needs the now-playing connection |
| `void StartPairing()` | `pair.start`: Companion, then AirPlay when `NowPlaying` is true |
| `void SubmitPin(string pin)` | `pair.pin` |
| `void ImportCredential(string value)` | `cred.import` for an `ATVC1.` or `ATVA1.` string |
| `IList<OutputDeviceInfo> OutputDevices { get; }` | The speaker list now: `Name`, `Uid`, `Selected`, `Volume` (0 to 100). Empty before `Start()`. |
| `void RefreshOutputDevices()` | `out.refresh` |
| `void SetOutputDevices(IList<string> uids)` | The first entry becomes the only speaker, every further entry is added |
| `void AddOutputDevice(string uid)`, `void RemoveOutputDevice(string uid)` | `out.add`, `out.remove` |
| `void SetOutputVolume(string uid, int level)` | `out.volume_set`, level clamped to 0 to 100 |
| `string Diagnostics { get; }` | One line: `conn.companion=<value>; conn.tunnel_state=<value>; error=<name>; self-check=<result>; version=<release version, for example 1.0.0>`. It never holds credential text. The first read runs the full crypto self-check on the calling thread unless the start-up check has already finished, so it can take a while. Later reads use the saved result. |
| `event EventHandler<StateChangedEventArgs> StateChanged` | Raised when a status value changes. `FeatureId` is the feature id, `Value` the new value. |
| `event EventHandler<ArtworkChangedEventArgs> ArtworkChanged` | Raised with the artwork bytes (`Jpeg`) and their type (`Mime`). The `Jpeg` property holds the bytes as received, which can be PNG or GIF, so read `Mime` for the type. Empty or null bytes mean the artwork was cleared. |

No public member throws. A failure is logged at level 0 as `<member> failed: <exception type>` and the call returns. Before `Start()`, `Execute` returns `NotAvailable` for every feature id, unknown ids included. After `Start()` it returns `ProtocolError` for an unknown feature id.

### Arguments for `Execute`

| Feature kind | `args` |
|---|---|
| Trigger (`power.on`, `transport.next` and others) | `null` |
| Key (`nav.up` and others) | `null` for a tap, or `action`: 0 tap, 1 press, 2 release, 3 hold, 4 double tap |
| `nav.hold`, `nav.double_tap` | `value`: 0 up, 1 down, 2 left, 3 right, 4 select, 5 menu, 6 home |
| One value (`volume.set`, `transport.skip`, `app.launch`, `text.set` and others) | `value` |
| `out.only`, `out.add`, `out.remove` | `device`: a speaker UID or name |
| `out.volume_set` | `device` and `value` (0 to 100) |
| `cred.import` | `value`, plus `protocol` (`"companion"` or `"airplay"`) for the pyatv form |
| `pair.start` | `null` for both protocols, or `protocol`: `"companion"` or `"airplay"` to pair one |

Pass enum values as `int`. `transport.skip` (a signed number of seconds) is on SIMPL# Pro only.

### Value types in `StateChanged`

| Feature type | `Value` type | Notes |
|---|---|---|
| on/off | `bool` | |
| enum | `int` | The numbers in the enum tables above |
| integer | `int` | `volume.level` is 0 to 100; `np.progress` is 0 to 65535 |
| decimal (times) | `double` | Seconds; -1 means unknown |
| text | `string` | Full Unicode, no length cut |
| list | `List<KeyValuePair<string, string>>` | `app.list` and `user.list`: (id, name). `out.name` and `out.selected`: (uid, name). `out.volume`: (uid, volume as text 0 to 100) |

Read values with `Convert.ToInt32`, `Convert.ToDouble` and `Convert.ToBoolean` to stay safe if a number arrives as another numeric type.

`StateChanged` fires only on a change. Every value starts at its default (0, false, empty text, empty list), so subscribe before `Start()` and keep your own copy of the values you need. The events run on the library's thread for that Apple TV. Keep handlers short and do not block in them. An exception in a handler is caught and logged, and the next handler still runs.

## Signals and feature ids

<!-- BEGIN GENERATED reference -->
Support codes: **Y** supported; **Y?** supported, but the platform mechanism is unverified (a named H-test); **C** platform ceiling: no surface exists; **U** artwork URL as text only; **U?** artwork URL as text, with an image only if a named H-test passes; **S** static list fixed at package build.

### SIMPL+ module `Apple TV Open Control v1.0`

123 features and settings are on this surface.

| Name on that surface | Feature id | Kind | Type and values | Support | What it does |
|---|---|---|---|---|---|
| `Power_On` | `power.on` | command | trigger, no value | Y | Wakes the Apple TV (Companion `_hidC` Wake). Within 6 s of a power off it waits until the 6 s are up, since the Apple TV ignores an earlier wake. If the Apple TV hasn't woken 6 s after the wake, it is sent once more. |
| `Power_Off` | `power.off` | command | trigger, no value | Y | Puts the Apple TV to sleep (Companion `_hidC` Sleep). |
| `Power_Toggle` | `power.toggle` | command | trigger, no value | Y | Sends Wake when the power state is asleep or unknown, and Sleep when it is awake, screensaver or idle. |
| `Nav_Up` | `nav.up` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Up on the remote. |
| `Nav_Down` | `nav.down` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Down on the remote. |
| `Nav_Left` | `nav.left` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Left on the remote. |
| `Nav_Right` | `nav.right` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Right on the remote. |
| `Select` | `nav.select` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Select (the centre of the touch surface or click pad). |
| `Menu` | `nav.menu` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Menu (Back). |
| `Home` | `nav.home` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses the TV/Home button. |
| through `Nav_Up` | `nav.hold` | command | `0` up, `1` down, `2` left, `3` right, `4` select, `5` menu, `6` home | Y | Holds one remote key for 1 second, then releases it (for context menus and the app switcher). The value names the key. |
| through `Nav_Up` | `nav.double_tap` | command | `0` up, `1` down, `2` left, `3` right, `4` select, `5` menu, `6` home | Y | Taps one remote key twice in a row. The value names the key. |
| `Guide` | `nav.guide` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Guide. |
| `Page_Up` | `nav.page_up` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Page Up. |
| `Page_Down` | `nav.page_down` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Page Down. |
| `Control_Center` | `nav.control_center` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Opens Control Center. It sends the same key code as Page Down. |
| `Screensaver` | `nav.screensaver` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Starts the screensaver. |
| `Siri` | `nav.siri` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses the Siri key. |
| `Channel_Up` | `nav.channel_up` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Channel Up. |
| `Channel_Down` | `nav.channel_down` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Channel Down. |
| `Volume_Up` | `volume.up` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Steps the volume up. The Apple TV passes it on to the TV or receiver through HDMI-CEC or IR. |
| `Volume_Down` | `volume.down` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Steps the volume down. The Apple TV passes it on to the TV or receiver through HDMI-CEC or IR. |
| `Set_Volume` | `volume.set` | command | integer 0 to 100 | Y | Sets the Apple TV volume, 0 to 100. |
| `Play` | `transport.play` | command | trigger, no value | Y | Starts playback. It does not toggle. |
| `Pause` | `transport.pause` | command | trigger, no value | Y | Pauses playback. It does not toggle. |
| `Play_Pause` | `transport.play_pause` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Toggles between play and pause. |
| `Stop` | `transport.stop` | command | trigger, no value | Y | Stops playback. With the now-playing connection down it is sent as Pause. |
| `Next` | `transport.next` | command | trigger, no value | Y | Next track or chapter. |
| `Previous` | `transport.previous` | command | trigger, no value | Y | Previous track or chapter. |
| `Fast_Forward` | `transport.fast_forward` | command | trigger, no value | Y | Starts scanning forward. End it with scan stop. |
| `Rewind` | `transport.rewind` | command | trigger, no value | Y | Starts scanning backward. End it with scan stop. |
| through `Fast_Forward` | `transport.scan_stop` | command | trigger, no value | Y | Ends the fast forward or rewind that is running. |
| `Skip_Forward` | `transport.skip_forward` | command | trigger, no value | Y | Skips forward by the driver's skip seconds (10 unless the platform sets another value). |
| `Skip_Back` | `transport.skip_back` | command | trigger, no value | Y | Skips back by the driver's skip seconds (10 unless the platform sets another value). |
| `Seek_To` | `transport.seek` | command | decimal 0 to 86400 | Y | Jumps to an absolute position in seconds. It needs the now-playing connection, and fails as not available without it. |
| `Set_Shuffle`, `Shuffle_Toggle` | `shuffle.set` | command | `0` off, `1` on (`Shuffle_Is_On` high) | Y | Sets shuffle off or on. It needs the now-playing connection, and fails as not available without it. |
| `Set_Repeat`, `Repeat_Cycle` | `repeat.set` | command | `0` off (`Repeat_Is_Off` high), `1` one (`Repeat_Is_One` high), `2` all (`Repeat_Is_All` high) | Y | Sets repeat to off, one or all. It needs the now-playing connection, and fails as not available without it. |
| `Captions_On`, `Captions_Off` | `captions.set` | command | on/off | Y | Asks for captions on or off. The value field of this request is not yet known, so the request goes without it and the captions state stays as it was until hardware testing confirms the field. |
| `Swipe_Up` | `touch.swipe_up` | command | trigger, no value | Y | Swipes up across the touch surface (200 ms). |
| `Swipe_Down` | `touch.swipe_down` | command | trigger, no value | Y | Swipes down across the touch surface (200 ms). |
| `Swipe_Left` | `touch.swipe_left` | command | trigger, no value | Y | Swipes left across the touch surface (200 ms). |
| `Swipe_Right` | `touch.swipe_right` | command | trigger, no value | Y | Swipes right across the touch surface (200 ms). |
| `Tap` | `touch.tap` | command | trigger, no value | Y | Taps the touch surface: a Select tap, then a touch click. |
| `Launch_App$`, `Launch_App_Index` | `app.launch` | command | text | Y | Opens an app. The value is a bundle ID (for example `com.netflix.Netflix`) or a URL; a value that starts with a URL scheme opens as a URL. |
| `Refresh_Apps` | `app.refresh` | command | trigger, no value | Y | Asks the Apple TV for its list of installed apps again. |
| `Switch_User_Index` | `user.switch` | command | text | Y | Switches to another user account. The value is an account ID from the user list. |
| `Refresh_Users` | `user.refresh` | command | trigger, no value | Y | Asks the Apple TV for its list of user accounts again. |
| `Keyboard_Set$` | `text.set` | command | text | Y | Replaces the text in the on-screen text field that has focus. |
| `Keyboard_Append$` | `text.append` | command | text | Y | Adds text to the end of the focused text field. |
| `Keyboard_Clear` | `text.clear` | command | trigger, no value | Y | Clears the focused text field. |
| `Pair_Start` | `pair.start` | command | trigger, no value | Y | Starts pairing on the controller. The Apple TV shows a PIN. With now playing on it pairs Companion and then AirPlay, and with now playing off Companion only. |
| `Pair_Cancel` | `pair.cancel` | command | trigger, no value | Y | Stops a pairing that is running. |
| `Pair_PIN$` | `pair.pin` | command | text | Y | Enters the PIN the Apple TV shows. Type it within about 25 seconds: the Apple TV closes a quiet connection after about 30 seconds. |
| `Import_Credential$` | `cred.import` | command | text | Y | Loads a credential string printed by the PC pairing tool (`export --compact`). Treat the string as a secret, the same as a password. |
| `Monitor` | `monitor.set` | command | on/off | Y | On: stay connected and keep feedback live. Off: connect only to carry a command, and disconnect 5 minutes after the Apple TV reports it is asleep. With Monitor on, a processor reboot or a reconnect may wake the Apple TV and its display. |
| `Out_Refresh` | `out.refresh` | command | trigger, no value | Y? | Reads the Apple TV's speaker group again. On this surface: re-reads the Apple TV group; also scans when the speaker scan setting is on. |
| `Out_Only` | `out.only` | command | text | Y? | Plays the Apple TV audio on this one AirPlay speaker only. The value is a speaker name from the speaker list. |
| `Out_Add` | `out.add` | command | text | Y? | Adds an AirPlay speaker to the Apple TV's audio group. The value is a speaker name from the speaker list. |
| `Out_Remove` | `out.remove` | command | text | Y? | Removes an AirPlay speaker from the Apple TV's audio group. The value is a speaker name from the speaker list. |
| `Out_Volume_Set`, `Out_Index` | `out.volume_set` | command | device: text; value: integer 0 to 100 | Y? | Sets the volume of one AirPlay speaker, 0 to 100. |
| `Connection_State` | `conn.state` | status | `0` unconfigured, `1` idle, `2` resolving, `3` connecting, `4` verifying, `5` session, `6` ready, `7` standby, `8` backoff, `9` auth_failed, `10` unsupported | Y | The state of the driver's connection to the Apple TV. |
| `Connected` | `conn.companion` | status | on/off | Y | True while the Companion (control) connection is up. |
| `Now_Playing_Connected` | `conn.tunnel` | status | on/off | Y | True while the AirPlay now-playing connection is up. |
| `Power_State` | `power.state` | status | `0` unknown, `1` asleep (`Is_Asleep` high), `2` awake (`Is_Awake` high), `3` screensaver (`Is_Screensaver` high), `4` idle | Y | The Apple TV's power state. It is read at connect and then follows the Apple TV's status events. |
| `Can_Play` | `can.play` | status | on/off | Y | True when the current app accepts Play. |
| `Can_Pause` | `can.pause` | status | on/off | Y | True when the current app accepts Pause. |
| `Can_Next` | `can.next` | status | on/off | Y | True when the current app accepts Next. |
| `Can_Previous` | `can.previous` | status | on/off | Y | True when the current app accepts Previous. |
| `Can_Skip` | `can.skip` | status | on/off | Y | True when the current app accepts a skip. |
| `Can_Seek` | `can.seek` | status | on/off | Y | True when the current app accepts a seek. |
| `Can_Volume` | `can.volume` | status | on/off | Y | True when the Apple TV last said it can control the volume. It is only a hint: a volume command is sent either way, and it can work while this is false. |
| `Can_Shuffle` | `can.shuffle` | status | on/off | Y | True when the current app accepts a shuffle change. |
| `Can_Repeat` | `can.repeat` | status | on/off | Y | True when the current app accepts a repeat change. |
| `Volume` | `volume.level` | status | integer 0 to 100 | Y | The Apple TV volume, 0 to 100. |
| `Keyboard_Active` | `text.focus` | status | on/off | Y | True while an on-screen text field has focus (a keyboard is showing). |
| `Keyboard_Text$` | `text.current` | status | text | Y | The text in the focused text field. |
| `App_Count`, `App_List_Name$`, `App_List_ID$` | `app.list` | status | list; 48 slots | Y | The apps installed on the Apple TV, each as a bundle ID and a name. |
| `User_Count`, `User_List_Name$` | `user.list` | status | list; 12 slots | Y | The user accounts on the Apple TV, each as an account ID and a name. |
| `Active_App_Index` | `app.active_index` | status | integer 0 to 255 | Y | The position of the playing app in the app list, counted from 1. It is 0 when no app is known, when the app is not in the list and when the position is above 255. |
| `Play_State` | `state.play` | status | `0` idle (`Is_Idle` high), `1` playing (`Is_Playing` high), `2` paused (`Is_Paused` high), `3` stopped (`Is_Stopped` high), `4` seeking (`Is_Seeking` high), `5` loading (`Is_Loading` high) | Y | What the player is doing. |
| `Captions_Are_On` | `state.captions` | status | on/off | Y | True while captions are on. |
| `App_Name$` | `np.app_name` | status | text | Y | The name of the app that is playing. |
| `App_ID$` | `np.app_id` | status | text | Y | The bundle ID of the app that is playing. |
| `Title$` | `np.title` | status | text | Y | The title of what is playing. |
| `Artist$` | `np.artist` | status | text | Y | The artist. |
| `Album$` | `np.album` | status | text | Y | The album. |
| `Album_Artist$` | `np.album_artist` | status | text | Y | The album artist. |
| `Genre$` | `np.genre` | status | text | Y | The genre. |
| `Series$` | `np.series` | status | text | Y | The series name of a TV episode. |
| `Season_Episode$` | `np.season` | status | integer 0 to 9999 | Y | The season number. |
| through `Season_Episode$` | `np.episode` | status | integer 0 to 9999 | Y | The episode number. |
| `Media_Type$` | `np.media_type` | status | text | Y | The media type the Apple TV reports. |
| `Duration` | `np.duration` | status | decimal -1 to 86400 | Y | The length of what is playing, in seconds. -1 means unknown. |
| `Position` | `np.position` | status | decimal -1 to 86400 | Y | The play position in seconds, counted on the Apple TV's own clock. -1 means unknown. |
| `Remaining` | `np.remaining` | status | decimal -1 to 86400 | Y | The time left in seconds. -1 means unknown. |
| `Progress` | `np.progress` | status | integer 0 to 65535 | Y | The play position as a share of the duration, 0 to 65535 (65535 is the end). |
| through `Shuffle_Is_On` | `np.shuffle` | status | `0` off, `1` on (`Shuffle_Is_On` high) | Y | The shuffle mode of the current player. |
| through `Repeat_Is_Off` | `np.repeat` | status | `0` off (`Repeat_Is_Off` high), `1` one (`Repeat_Is_One` high), `2` all (`Repeat_Is_All` high) | Y | The repeat mode of the current player. |
| `AirPlay_Active` | `np.airplay_active` | status | on/off | Y? | True while a phone or computer is casting to the Apple TV with AirPlay. |
| `Sender_App$` | `np.sender_app` | status | text | Y? | The name of the app casting to the Apple TV. Empty when nothing is casting. |
| `Artwork_URL$` | `np.artwork_url` | status | text | Y | A URL for the artwork of what is playing, when the app gives one. |
| `Artwork_File$` | `np.artwork_file` | status | text | Y | The path of the artwork image file the driver saved. |
| `Artwork_Local_URL$` | `np.artwork_local_url` | status | text | Y? | A URL on the processor, with an access key, that a panel loads to show the artwork image. |
| `Artwork_Cws_Path$` | `np.artwork_cws_path` | status | text | Y? | A path on the processor's own HTTPS web server, behind its login, that a browser XPanel loads to show the artwork image. |
| `Artwork_State` | `np.artwork_state` | status | `0` none, `1` loading, `2` ready (`Artwork_Ready` high), `3` url_only, `4` too_large, `5` failed | Y | Where the artwork stands. |
| `Out_Count` | `out.count` | status | integer 0 to 255 | Y? | How many speakers are in the speaker list. |
| `Out_Name$` | `out.name` | status | list; 16 slots | Y? | The speaker list: the pasted speakers first, then the Apple TV's group, then any scan results. On this surface: pasted entries first, scan results behind; selection only from the Apple TV group report (DC-38). |
| `Out_Is_Selected` | `out.selected` | status | list; 16 slots | Y? | For each speaker in the list, whether the Apple TV's group report says it is playing. |
| `Out_Volume` | `out.volume` | status | list | Y? | For each speaker in the list, its volume, 0 to 100. |
| `Out_Status` | `out.status` | status | `0` none, `1` working (`Out_Busy` high), `2` changed, `3` no_change, `4` add_remove_failed, `5` not_groupable, `6` no_multi_device, `7` device_not_found, `8` scan_failed | Y? | The result of the last speaker change. |
| `Device_Name$` | `dev.name` | status | text | Y | The Apple TV's name. |
| `Model$` | `dev.model` | status | text | Y | The Apple TV's model identifier. |
| `OS_Build$` | `dev.os_build` | status | text | Y | The tvOS build number. |
| `Tvos_Version$` | `dev.tvos_version` | status | text | Y | The tvOS version. |
| `Status$` | `status.text` | status | text | Y | A short status line for a panel. |
| `Error_Code`, `Error` | `status.error_code` | status | `0` none, `1` pairing_disabled, `2` allow_access, `3` auth_failed, `4` repair_needed, `5` unreachable, `6` port_unknown, `7` timeout, `8` tvos_too_old, `9` platform_too_old, `10` speaker_refused, `11` sender_refused, `12` not_available, `13` credential_invalid, `14` credential_missing, `15` pin_rejected, `16` protocol_error, `17` busy | Y | The last error, as a number. |
| `Last_Error$` | `status.last_error` | status | text | Y | The text of the most recent error. It goes blank once the connection reaches Ready. |
| through `Pairing_Busy` | `pair.state` | status | `0` idle, `1` wait_companion_pin, `2` wait_airplay_pin, `3` working (`Pairing_Busy` high), `4` done, `5` failed | Y | Where pairing on the controller stands. |
| `PIN_Requested` | `pair.pin_requested` | status | on/off | Y | True while the driver waits for the PIN shown on the TV. |
| `Paired_Companion` | `pair.paired_companion` | status | on/off | Y | True when a Companion credential is stored. |
| `Paired_AirPlay` | `pair.paired_airplay` | status | on/off | Y | True when an AirPlay credential is stored. |
| `Speaker_Scan` | `speaker_scan` | setting | on/off, default off | Y? (H-18) | On: a speaker refresh also sends one AirPlay speaker query on the network and adds what answers within 3 seconds to the speaker list. A scan goes out only on a refresh. |
| `Speakers` | `speakers` | setting | text, default empty | Y? | The speaker list to offer, pasted from the PC pairing tool's `speakers` command: `Name=UID` entries separated by `;` (a speaker's host address can stand in for the UID). A pasted entry gives only a name and an ID, and the Apple TV's own group report decides which speakers are selected. |

#### Not on this surface

| Name on that surface | Feature id | Kind | Type and values | Support | What it does |
|---|---|---|---|---|---|
| - | `transport.skip` | command | integer -3600 to 3600 | C | Skips by a number of seconds: a positive value goes forward, a negative value goes back. Not available here: no surface. |
| - | `conn.tunnel_state` | status | `0` off, `1` parked, `2` opening, `3` up, `4` backoff | C | The state of the AirPlay now-playing connection. Not available here: no surface. |
| - | `np.artwork_bytes` | status | image bytes | C | The artwork image itself. Not available here: no surface. |
| - | `np.artwork_image_url` | status | text | C | A URL the panel can load to show the artwork image. Not available here: no surface. |

### SIMPL# Pro class `AppleTvDevice` (`AppleTvOpenControl.clz`)

124 features and settings are on this surface.

| Name on that surface | Feature id | Kind | Type and values | Support | What it does |
|---|---|---|---|---|---|
| `PowerOn` | `power.on` | command | trigger, no value | Y | Wakes the Apple TV (Companion `_hidC` Wake). Within 6 s of a power off it waits until the 6 s are up, since the Apple TV ignores an earlier wake. If the Apple TV hasn't woken 6 s after the wake, it is sent once more. |
| `PowerOff` | `power.off` | command | trigger, no value | Y | Puts the Apple TV to sleep (Companion `_hidC` Sleep). |
| `PowerToggle` | `power.toggle` | command | trigger, no value | Y | Sends Wake when the power state is asleep or unknown, and Sleep when it is awake, screensaver or idle. |
| `NavUp` | `nav.up` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Up on the remote. |
| `NavDown` | `nav.down` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Down on the remote. |
| `NavLeft` | `nav.left` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Left on the remote. |
| `NavRight` | `nav.right` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Right on the remote. |
| `NavSelect` | `nav.select` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Select (the centre of the touch surface or click pad). |
| `NavMenu` | `nav.menu` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Menu (Back). |
| `NavHome` | `nav.home` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses the TV/Home button. |
| `NavHold` | `nav.hold` | command | `0` up, `1` down, `2` left, `3` right, `4` select, `5` menu, `6` home | Y | Holds one remote key for 1 second, then releases it (for context menus and the app switcher). The value names the key. |
| `NavDoubleTap` | `nav.double_tap` | command | `0` up, `1` down, `2` left, `3` right, `4` select, `5` menu, `6` home | Y | Taps one remote key twice in a row. The value names the key. |
| `NavGuide` | `nav.guide` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Guide. |
| `NavPageUp` | `nav.page_up` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Page Up. |
| `NavPageDown` | `nav.page_down` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Page Down. |
| `NavControlCenter` | `nav.control_center` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Opens Control Center. It sends the same key code as Page Down. |
| `NavScreensaver` | `nav.screensaver` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Starts the screensaver. |
| `NavSiri` | `nav.siri` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses the Siri key. |
| `NavChannelUp` | `nav.channel_up` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Channel Up. |
| `NavChannelDown` | `nav.channel_down` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Presses Channel Down. |
| `VolumeUp` | `volume.up` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Steps the volume up. The Apple TV passes it on to the TV or receiver through HDMI-CEC or IR. |
| `VolumeDown` | `volume.down` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Steps the volume down. The Apple TV passes it on to the TV or receiver through HDMI-CEC or IR. |
| `VolumeSet` | `volume.set` | command | integer 0 to 100 | Y | Sets the Apple TV volume, 0 to 100. |
| `TransportPlay` | `transport.play` | command | trigger, no value | Y | Starts playback. It does not toggle. |
| `TransportPause` | `transport.pause` | command | trigger, no value | Y | Pauses playback. It does not toggle. |
| `TransportPlayPause` | `transport.play_pause` | command | key; optional action: `0` tap, `1` press, `2` release, `3` hold, `4` double_tap; tap when absent | Y | Toggles between play and pause. |
| `TransportStop` | `transport.stop` | command | trigger, no value | Y | Stops playback. With the now-playing connection down it is sent as Pause. |
| `TransportNext` | `transport.next` | command | trigger, no value | Y | Next track or chapter. |
| `TransportPrevious` | `transport.previous` | command | trigger, no value | Y | Previous track or chapter. |
| `TransportFastForward` | `transport.fast_forward` | command | trigger, no value | Y | Starts scanning forward. End it with scan stop. |
| `TransportRewind` | `transport.rewind` | command | trigger, no value | Y | Starts scanning backward. End it with scan stop. |
| `TransportScanStop` | `transport.scan_stop` | command | trigger, no value | Y | Ends the fast forward or rewind that is running. |
| `TransportSkipForward` | `transport.skip_forward` | command | trigger, no value | Y | Skips forward by the driver's skip seconds (10 unless the platform sets another value). |
| `TransportSkipBack` | `transport.skip_back` | command | trigger, no value | Y | Skips back by the driver's skip seconds (10 unless the platform sets another value). |
| `TransportSkip` | `transport.skip` | command | integer -3600 to 3600 | Y | Skips by a number of seconds: a positive value goes forward, a negative value goes back. |
| `TransportSeek` | `transport.seek` | command | decimal 0 to 86400 | Y | Jumps to an absolute position in seconds. It needs the now-playing connection, and fails as not available without it. |
| `ShuffleSet` | `shuffle.set` | command | `0` off, `1` on | Y | Sets shuffle off or on. It needs the now-playing connection, and fails as not available without it. |
| `RepeatSet` | `repeat.set` | command | `0` off, `1` one, `2` all | Y | Sets repeat to off, one or all. It needs the now-playing connection, and fails as not available without it. |
| `CaptionsSet` | `captions.set` | command | on/off | Y | Asks for captions on or off. The value field of this request is not yet known, so the request goes without it and the captions state stays as it was until hardware testing confirms the field. |
| `TouchSwipeUp` | `touch.swipe_up` | command | trigger, no value | Y | Swipes up across the touch surface (200 ms). |
| `TouchSwipeDown` | `touch.swipe_down` | command | trigger, no value | Y | Swipes down across the touch surface (200 ms). |
| `TouchSwipeLeft` | `touch.swipe_left` | command | trigger, no value | Y | Swipes left across the touch surface (200 ms). |
| `TouchSwipeRight` | `touch.swipe_right` | command | trigger, no value | Y | Swipes right across the touch surface (200 ms). |
| `TouchTap` | `touch.tap` | command | trigger, no value | Y | Taps the touch surface: a Select tap, then a touch click. |
| `AppLaunch` | `app.launch` | command | text | Y | Opens an app. The value is a bundle ID (for example `com.netflix.Netflix`) or a URL; a value that starts with a URL scheme opens as a URL. |
| `AppRefresh` | `app.refresh` | command | trigger, no value | Y | Asks the Apple TV for its list of installed apps again. |
| `UserSwitch` | `user.switch` | command | text | Y | Switches to another user account. The value is an account ID from the user list. |
| `UserRefresh` | `user.refresh` | command | trigger, no value | Y | Asks the Apple TV for its list of user accounts again. |
| `TextSet` | `text.set` | command | text | Y | Replaces the text in the on-screen text field that has focus. |
| `TextAppend` | `text.append` | command | text | Y | Adds text to the end of the focused text field. |
| `TextClear` | `text.clear` | command | trigger, no value | Y | Clears the focused text field. |
| `PairStart` | `pair.start` | command | trigger, no value | Y | Starts pairing on the controller. The Apple TV shows a PIN. With now playing on it pairs Companion and then AirPlay, and with now playing off Companion only. |
| `PairCancel` | `pair.cancel` | command | trigger, no value | Y | Stops a pairing that is running. |
| `PairPin` | `pair.pin` | command | text | Y | Enters the PIN the Apple TV shows. Type it within about 25 seconds: the Apple TV closes a quiet connection after about 30 seconds. |
| `CredImport` | `cred.import` | command | text | Y | Loads a credential string printed by the PC pairing tool (`export --compact`). Treat the string as a secret, the same as a password. |
| `MonitorSet` | `monitor.set` | command | on/off | Y | On: stay connected and keep feedback live. Off: connect only to carry a command, and disconnect 5 minutes after the Apple TV reports it is asleep. With Monitor on, a processor reboot or a reconnect may wake the Apple TV and its display. |
| `OutRefresh` | `out.refresh` | command | trigger, no value | Y? | Reads the Apple TV's speaker group again. On this surface: re-reads the Apple TV group; also scans when the speaker scan setting is on. |
| `OutOnly` | `out.only` | command | text | Y? | Plays the Apple TV audio on this one AirPlay speaker only. The value is a speaker name from the speaker list. |
| `OutAdd` | `out.add` | command | text | Y? | Adds an AirPlay speaker to the Apple TV's audio group. The value is a speaker name from the speaker list. |
| `OutRemove` | `out.remove` | command | text | Y? | Removes an AirPlay speaker from the Apple TV's audio group. The value is a speaker name from the speaker list. |
| `OutVolumeSet` | `out.volume_set` | command | device: text; value: integer 0 to 100 | Y? | Sets the volume of one AirPlay speaker, 0 to 100. |
| `ConnState` | `conn.state` | status | `0` unconfigured, `1` idle, `2` resolving, `3` connecting, `4` verifying, `5` session, `6` ready, `7` standby, `8` backoff, `9` auth_failed, `10` unsupported | Y | The state of the driver's connection to the Apple TV. |
| `ConnCompanion` | `conn.companion` | status | on/off | Y | True while the Companion (control) connection is up. |
| `ConnTunnel` | `conn.tunnel` | status | on/off | Y | True while the AirPlay now-playing connection is up. |
| `ConnTunnelState` | `conn.tunnel_state` | status | `0` off, `1` parked, `2` opening, `3` up, `4` backoff | Y | The state of the AirPlay now-playing connection. |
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
| `VolumeLevel` | `volume.level` | status | integer 0 to 100 | Y | The Apple TV volume, 0 to 100. |
| `TextFocus` | `text.focus` | status | on/off | Y | True while an on-screen text field has focus (a keyboard is showing). |
| `TextCurrent` | `text.current` | status | text | Y | The text in the focused text field. |
| `AppList` | `app.list` | status | list | Y | The apps installed on the Apple TV, each as a bundle ID and a name. |
| `UserList` | `user.list` | status | list | Y | The user accounts on the Apple TV, each as an account ID and a name. |
| `AppActiveIndex` | `app.active_index` | status | integer 0 to 255 | Y | The position of the playing app in the app list, counted from 1. It is 0 when no app is known, when the app is not in the list and when the position is above 255. |
| `StatePlay` | `state.play` | status | `0` idle, `1` playing, `2` paused, `3` stopped, `4` seeking, `5` loading | Y | What the player is doing. |
| `StateCaptions` | `state.captions` | status | on/off | Y | True while captions are on. |
| `NpAppName` | `np.app_name` | status | text | Y | The name of the app that is playing. |
| `NpAppId` | `np.app_id` | status | text | Y | The bundle ID of the app that is playing. |
| `NpTitle` | `np.title` | status | text | Y | The title of what is playing. |
| `NpArtist` | `np.artist` | status | text | Y | The artist. |
| `NpAlbum` | `np.album` | status | text | Y | The album. |
| `NpAlbumArtist` | `np.album_artist` | status | text | Y | The album artist. |
| `NpGenre` | `np.genre` | status | text | Y | The genre. |
| `NpSeries` | `np.series` | status | text | Y | The series name of a TV episode. |
| `NpSeason` | `np.season` | status | integer 0 to 9999 | Y | The season number. |
| `NpEpisode` | `np.episode` | status | integer 0 to 9999 | Y | The episode number. |
| `NpMediaType` | `np.media_type` | status | text | Y | The media type the Apple TV reports. |
| `NpDuration` | `np.duration` | status | decimal -1 to 86400 | Y | The length of what is playing, in seconds. -1 means unknown. |
| `NpPosition` | `np.position` | status | decimal -1 to 86400 | Y | The play position in seconds, counted on the Apple TV's own clock. -1 means unknown. |
| `NpRemaining` | `np.remaining` | status | decimal -1 to 86400 | Y | The time left in seconds. -1 means unknown. |
| `NpProgress` | `np.progress` | status | integer 0 to 65535 | Y | The play position as a share of the duration, 0 to 65535 (65535 is the end). |
| `NpShuffle` | `np.shuffle` | status | `0` off, `1` on | Y | The shuffle mode of the current player. |
| `NpRepeat` | `np.repeat` | status | `0` off, `1` one, `2` all | Y | The repeat mode of the current player. |
| `NpAirplayActive` | `np.airplay_active` | status | on/off | Y? | True while a phone or computer is casting to the Apple TV with AirPlay. |
| `NpSenderApp` | `np.sender_app` | status | text | Y? | The name of the app casting to the Apple TV. Empty when nothing is casting. |
| `NpArtworkUrl` | `np.artwork_url` | status | text | Y | A URL for the artwork of what is playing, when the app gives one. |
| `NpArtworkFile` | `np.artwork_file` | status | text | Y | The path of the artwork image file the driver saved. |
| `NpArtworkBytes` | `np.artwork_bytes` | status | image bytes | Y | The artwork image itself. |
| `NpArtworkState` | `np.artwork_state` | status | `0` none, `1` loading, `2` ready, `3` url_only, `4` too_large, `5` failed | Y | Where the artwork stands. |
| `OutCount` | `out.count` | status | integer 0 to 255 | Y? | How many speakers are in the speaker list. |
| `OutName` | `out.name` | status | list | Y? | The speaker list: the pasted speakers first, then the Apple TV's group, then any scan results. On this surface: pasted entries first, scan results behind; selection only from the Apple TV group report (DC-38). |
| `OutSelected` | `out.selected` | status | list | Y? | For each speaker in the list, whether the Apple TV's group report says it is playing. |
| `OutVolume` | `out.volume` | status | list | Y? | For each speaker in the list, its volume, 0 to 100. |
| `OutStatus` | `out.status` | status | `0` none, `1` working, `2` changed, `3` no_change, `4` add_remove_failed, `5` not_groupable, `6` no_multi_device, `7` device_not_found, `8` scan_failed | Y? | The result of the last speaker change. |
| `DevName` | `dev.name` | status | text | Y | The Apple TV's name. |
| `DevModel` | `dev.model` | status | text | Y | The Apple TV's model identifier. |
| `DevOsBuild` | `dev.os_build` | status | text | Y | The tvOS build number. |
| `DevTvosVersion` | `dev.tvos_version` | status | text | Y | The tvOS version. |
| `StatusText` | `status.text` | status | text | Y | A short status line for a panel. |
| `StatusErrorCode` | `status.error_code` | status | `0` none, `1` pairing_disabled, `2` allow_access, `3` auth_failed, `4` repair_needed, `5` unreachable, `6` port_unknown, `7` timeout, `8` tvos_too_old, `9` platform_too_old, `10` speaker_refused, `11` sender_refused, `12` not_available, `13` credential_invalid, `14` credential_missing, `15` pin_rejected, `16` protocol_error, `17` busy | Y | The last error, as a number. |
| `StatusLastError` | `status.last_error` | status | text | Y | The text of the most recent error. It goes blank once the connection reaches Ready. |
| `PairState` | `pair.state` | status | `0` idle, `1` wait_companion_pin, `2` wait_airplay_pin, `3` working, `4` done, `5` failed | Y | Where pairing on the controller stands. |
| `PairPinRequested` | `pair.pin_requested` | status | on/off | Y | True while the driver waits for the PIN shown on the TV. |
| `PairPairedCompanion` | `pair.paired_companion` | status | on/off | Y | True when a Companion credential is stored. |
| `PairPairedAirplay` | `pair.paired_airplay` | status | on/off | Y | True when an AirPlay credential is stored. |
| `SpeakerScan` | `speaker_scan` | setting | on/off, default off | Y? (H-18) | On: a speaker refresh also sends one AirPlay speaker query on the network and adds what answers within 3 seconds to the speaker list. A scan goes out only on a refresh. |
| `Speakers` | `speakers` | setting | text, default empty | Y? | The speaker list to offer, pasted from the PC pairing tool's `speakers` command: `Name=UID` entries separated by `;` (a speaker's host address can stand in for the UID). A pasted entry gives only a name and an ID, and the Apple TV's own group report decides which speakers are selected. |

#### Not on this surface

| Name on that surface | Feature id | Kind | Type and values | Support | What it does |
|---|---|---|---|---|---|
| - | `np.artwork_local_url` | status | text | C | A URL on the processor, with an access key, that a panel loads to show the artwork image. Not available here: no surface. |
| - | `np.artwork_cws_path` | status | text | C | A path on the processor's own HTTPS web server, behind its login, that a browser XPanel loads to show the artwork image. Not available here: no surface. |
| - | `np.artwork_image_url` | status | text | C | A URL the panel can load to show the artwork image. Not available here: no surface. |
<!-- END GENERATED reference -->

## Examples

### SIMPL# Pro: one Apple TV with now-playing text

This sketch shows the calls. Put the device in your `ControlSystem` class, create it in `InitializeSystem()`, and connect the panel parts to your own code.

```csharp
using System;
using System.Collections.Generic;
using AppleTvOpenControl.SimplSharp;
using Crestron.SimplSharp;

public class LivingRoomTv
{
    private AppleTvDevice tv;
    private string title = "";
    private int playState;

    public void Initialize()
    {
        var config = new AppleTvConfig
        {
            Host = "192.168.100.50",
            DebugLevel = 1,
        };
        tv = new AppleTvDevice("Living Room", config);
        tv.StateChanged += OnState;   // subscribe before Start()
        tv.Start();
    }

    private void OnState(object sender, StateChangedEventArgs e)
    {
        // Runs on the library's thread: copy the value and return.
        switch (e.FeatureId)
        {
            case "np.title":
                title = (string)e.Value;
                break;
            case "state.play":
                playState = Convert.ToInt32(e.Value);   // 1 playing, 2 paused
                break;
            case "status.error_code":
                if (Convert.ToInt32(e.Value) != 0)
                    CrestronConsole.PrintLine("Apple TV error {0}", e.Value);
                break;
        }
    }

    public void UpPressed() { tv.Press("nav.up"); }
    public void UpReleased() { tv.Release("nav.up"); }
    public void PowerOn() { tv.Execute("power.on", null); }
    public void Netflix() { tv.LaunchApp("com.netflix.Netflix"); }
    public void SkipBack30()
    {
        tv.Execute("transport.skip", new Dictionary<string, object> { { "value", -30 } });
    }
}
```

### SIMPL# Pro: load credentials and re-pair AirPlay

```csharp
// The two strings from: python tools/pairing/atvoc_pair.py export bundle.json --compact
// Read them from a protected source. Do not compile them into the program.
tv.ImportCredential(companionString);   // starts with ATVC1.
tv.ImportCredential(airplayString);     // starts with ATVA1.

// A pyatv-form credential needs its protocol named.
tv.Execute("cred.import", new Dictionary<string, object>
{
    { "value", pyatvAirplayCredential },
    { "protocol", "airplay" },
});

// After a tvOS update: pair AirPlay alone on the processor (unverified, H-10 and H-6).
string refused = tv.Execute("pair.start", new Dictionary<string, object> { { "protocol", "airplay" } });
// When pair.pin_requested turns true, pass the PIN shown on the TV within about 25 seconds.
tv.SubmitPin("1234");
```

### SIMPL# Pro: hold, double tap and speakers

```csharp
tv.Execute("nav.hold", new Dictionary<string, object> { { "value", 6 } });       // hold Home for 1 second
tv.Execute("nav.double_tap", new Dictionary<string, object> { { "value", 6 } }); // double tap Home

foreach (OutputDeviceInfo s in tv.OutputDevices)
    CrestronConsole.PrintLine("{0} {1} selected={2} volume={3}", s.Name, s.Uid, s.Selected, s.Volume);
tv.SetOutputDevices(new List<string> { "Kitchen", "Patio" });   // UID or name; unverified (H-18)
tv.SetOutputVolume("Kitchen", 40);
```

### SIMPL+: what a press sends

| Panel action | Module input | Sent to the Apple TV |
|---|---|---|
| Finger down on Up | `Nav_Up` rises | Up key down |
| Finger up after 0.2 s | `Nav_Up` falls | Up key up: a tap |
| Finger held on Select for 2 s | `Select` high for 2 s | Select down, then up 2 s later: a long press |
| Finger held on Up for 12 s | `Nav_Up` high for 12 s | Up down, then up after 10 s from the guard; the fall at 12 s sends nothing |
| Slider at 50 % | `Set_Volume` = 32768 | Volume 50 % |
| Number 90 | `Seek_To` = 90 | Seek to 1:30 |
