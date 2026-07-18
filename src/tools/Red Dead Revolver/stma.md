---
title: .STM Tools
download: https://gist.github.com/AlgumCorrupto/afddc6b41fd8b13523236eb54f03f595 
authors: Me, VGMStream contributors
description: Tool for working with .stm files in the PS2 version
---

This package contains two programs for creating and editing Red Dead Revolver (PS2) `.stm` audio files.

If you have any issues using the tool, hit me up on discord (rato.jpg)

## stmacmd

A command-line utility for converting audio files (`.mp3`, `.wav`, `.flac`, `.ogg`) into `.stm`.

### Usage

```text
stmacmd.exe mysong.wav
```

Creates `mysong.stm`.

```text
stmacmd.exe myothersong.mp3 newsong.stm
```

Creates `newsong.stm`.

---

## stmatool

A graphical utility for converting audio files (`.mp3`, `.wav`, `.flac`, `.ogg`) into `.stm`.

Unlike the command-line tool, **stmatool** allows you to visually edit loop points, making it much easier to work with looping music.

### Opening an Audio File

Select **File → Open Audio**.

Supported formats:

* `.mp3`
* `.wav`
* `.flac`
* `.ogg`
* `.stm`

### Controls

| Action        | Control                             |
| ------------- | ----------------------------------- |
| Zoom waveform | Mouse wheel                         |
| Pan waveform  | **Ctrl** + Left Mouse Button + Drag |
| Move playhead | Left Mouse Button                   |
| Play / Pause  | **Space**                           |

### Loop Editing

When **Loop** is enabled:

| Action          | Control                        |
| --------------- | ------------------------------ |
| Move loop start | **Shift** + Left Mouse Button  |
| Move loop end   | **Shift** + Right Mouse Button |
