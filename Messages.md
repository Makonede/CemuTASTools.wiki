For communication between the CemuTASTools GUI and the tool DLLs injected in Cemu, a duplex named pipe is used (`\\.\pipe\CemuTASTools`). The GUI program is the pipe server, while the tool DLLs are clients. The pipe uses message mode. This page documents the types of messages sent.

<hr>

# `i`/`input` messages
`i` messages, also known as `input` messages, are messages sent by the GUI to the TASInput DLL. They instruct the virtual controller state to be updated. Their syntax is as follows:

```
i<btn>/<lx>/<ly>/<rx>/<ry>[/<tx>/<ty>]
```

## `btn`/`buttons`
`btn`, also known as `buttons`, is a bitmap representing pressed buttons and touch screen state. It uses the [same values for buttons](https://wiiubrew.org/wiki/Vpad.rpl#Buttons) as `vpad.rpl`, plus an extra bit (`0x80000`) for touch screen state (`1` if touched, `0` if not touched).

## `lx`/`left-x`
`lx`, also known as `left-x`, is the X position of the left joystick, expressed in the Wii U's format and as a traditional float (`a.xyz...`): `-1` to `1`, `-1` being all the way left, `1` being all the way right, and `0` being centered.

## `ly`/`left-y`
`ly`, also known as `left-y`, is the Y position of the left joystick, expressed in the Wii U's format and as a traditional float: `-1` to `1`, `-1` being all the way up, `1` being all the way down, and `0` being centered.

## `rx`/`right-x`
Like `lx`, but for the right joystick.

## `ry`/`right-y`
Like `ly`, but for the right joystick.

## `tx`/`touch-x`
`tx`, also known as `touch-x`, is the X position of the pixel on the touch screen that is being touched, expressed in the Wii U's format. If the touch screen is not beng touched, the touch screen data, denoted by the square brackets in the `i` message format above, is omitted. A pixel position ranging from `0` to `1920` where `0` is all the way left and `1920` is all the way right can be converted to the Wii U's format as follows:

```
floor(x / 1920 * 3883 + 92)
```

## `ty`/`touch-y`
`ty`, also known as `touch-y`, is the Y position of the pixel on the touch screen that is being touched, expressed in the Wii U's format. If the touch screen is not beng touched, the touch screen data, denoted by the square brackets in the `i` message format above, is omitted. A pixel position ranging from `0` to `1080` where `0` is all the way up and `1080` is all the way down can be converted to the Wii U's format as follows:

```
floor(3841 - y / 1080 * 3694)
```

<hr>

# `f`/`frame-advance` messages
`f` messages, also known as `frame-advance` messages, are messages sent by the GUI to the frame advance DLL. They instruct frame rendering to temporarily pause, to resume, or to render a single frame. Their syntax is as follows:

```
f<mode>
```

## `mode`
`mode` is the type of `f` message being sent. It is `0` to pause rendering, `1` to resume rendering, or `2` to render one frame and pause further rendering if not already paused.

<hr>

# `m`/`movie` messages
`m` messages, also known as `movie` messages, are messages sent by the GUI to the movie recording DLL. They instruct a TAS movie to start recording, stop recording, or play back from a file. Their syntax is as follows:

```
m<mode><fname>
```

## `mode`
`mode` is the type of `m` message being sent. It is `0` to start recording, `1` to stop recording, or `2` to play back a movie.

## `fname`/`filename`
`fname`, also known as `filename`, is the full path and file name to save the TAS movie under if the `mode` is `0` or `1`, or of the movie to play back if it is `2`.

<hr>

# `s`/`savestate` messages
`s` messages, also known as `savestate` messages, are messages sent by the GUI to the savestate DLL. They instruct a savestate to be saved, loaded, or deleted. Their syntax is as follows:

```
s<mode><slot>
```

## `mode`
`mode` is the type of `s` message being sent. It is `0` to save a savestate, `1` to load a savestate, or `2` to delete a savestate.

## `slot`
`slot` is a number between `0` and `9` representing the savestate slot to operate on. It is `0`-based, so a `slot` value of `0` would be slot `1` and a value of `9` is slot `10`.

<hr>

# `p`/`preview` messages
`p` messages, also known as `preview` messages, are messages sent by the preview DLL to the GUI. They are used to show a preview of the game screen on the TASInput GUI's touch screen every frame to easily choose an accurate touch position. Their syntax is as follows:

```
p<fname>
```

## `fname`/`filename`
`fname`, also known as `filename`, is the full path and file name of the saved screenshot of the game screen.

<hr>

# `e`/`error` messages
`e` messages, also known as `error` messges, are messages sent by every DLL to the GUI. Their syntax is as follows:

```
e<msg><code>
```

## `msg`/`message`
`msg`, also known as `message`, is the name of the message normally sent by the DLL that sent the `e` message. For example, an `e` message sent by the savestate DLL would have the syntax `es<code>`.

## `code`
`code` is the error code. It is `0` for success or `1` for failure.
