On this page you can find some useful utilities for controlling mt32-pi by sending [[custom System Exclusive messages]] from your favorite host platform.

## Dedicated mt32-pi control utilities

These utilities have been written with mt32-pi in mind and offer specific commands/options to control mt32-pi's features.

| Name              | Platform(s)                             | Comments                                                           |
|-------------------|-----------------------------------------|--------------------------------------------------------------------|
| [mpuctl]          | MS-DOS                                  | Included with the MiSTer FPGA project, aimed at AO486 users.       |
| [mt32-pi-control] | Amiga, Atari ST, MS-DOS, Linux, Windows | Has some nice features for sending SC-55 graphics from .BMP files. |
| [RaspMIDI]        | Amiga                                   | Graphical tool for Workbench built with MUI.                       |

## Generic SysEx utilities

These utilities can be used for either sending binary .SYX files, or ASCII hex strings of bytes to any MIDI device.

| Name              | Platform(s) | .SYX files | Byte strings |
|-------------------|-------------|:----------:|:------------:|
| [amidi]           | Linux       |     ✔      |      ✔       |
| [DUMP]            | MS-DOS      |     ✔      |      ❌       |
| [MIDI Data Filer] | MS-DOS      |     ✔      |      ❌       |
| [MIDI-OX]         | Windows     |     ✔      |      ✔       |
| [Pocket MIDI]     | Windows     |     ✔      |      ✔       |
| [SendSX]          | Windows     |     ✔      |      ✔       |

[amidi]: https://linux.die.net/man/1/amidi
[DUMP]: http://www.midimusicadventures.com/queststudios/mt32-resource/utilities/
[MIDI Data Filer]: http://www.hitsquad.com/smm/programs/MIDI_Data_Filer/
[MIDI-OX]: http://www.midiox.com/
[mpuctl]: https://github.com/MiSTer-devel/ao486_MiSTer/tree/master/sw/mpuctl
[mt32-pi-control]: https://github.com/gmcn42/mt32-pi-control
[Pocket MIDI]: https://www.morson.jp/pocketmidi-webpage/
[RaspMIDI]: http://aminet.net/package/mus/midi/RaspMIDI
[SendSX]: https://www.bome.com/products/sendsx
