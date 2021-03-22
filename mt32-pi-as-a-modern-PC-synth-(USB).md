# MT-32 as a modern PC synth (USB)

There are reasons you might want to connect an mt32-pi to a modern PC :

* DosBOX games - running a DOS game with MT32 support
* Playing midis ripped from said games or other peices composed for the MT32
* Making music with a modern DAW (Digital Audio Workstation) that sounds/feels retro

The trouble comes in that modern machines don't have midi ports and whilst you can go mt32-pi->midi din->usb-midi device->usb on the PC, you are doing conversions for mostly no reason, and you might not have a hat that even provides midi connection.

## Connection

USB uart devices (often called USB-tty, FTDI or ttl-usb-serial devices) are cheap (in the realms of $1 from places like aliexpress!) and people who mess with pis, arduinos etc. often have them hanging about.  You might even find that some USB-MIDI devices are running something like a CP2102 internally.

They come in various forms, some with a usb plug built in (common for CP2102 devices), some with a mini or micro usb socket :
![Example of a USB-UART device](https://components101.com/asset/sites/default/files/components/CP2102-UART.jpg)

You only need to (and probably should only) connect two wires from your pi to a USB-tty device -

| USB Pin | Pi Pin |
|---------|--------|
| GND     | Any Ground pin (6,9,14,20,25,30,34,39) |
| TX*     | 10 |
| RX*†    | 8 |

\*Some very cheap usb-ttl devices might have RX/TX swapped.  Annoying but there it is

†The mt32-pi is a recieve-only device, but in case you don't want noise on the receive pin, just connect it there or to any empty ground pin.

Do not connect pins like VCC, Power, 5v etc.  as they will often fry your pi.  As long as your GND is connected, the Pi's power should be used, not the usb-tty device's.

## Software

There are two parts to the software side on Windows :

[Hairless MIDI](https://projectgus.github.io/hairless-midiserial/) - this takes data from the UART device and spits it onto a Windows Midi device
[LoopMidi](https://www.tobias-erichsen.de/software/loopmidi.html) - this creates the midi device for hairless midi to talk to

## Configuration - mt32-pi

Unfortunately, Hairless on Windows [cannot currently talk at the standard midi baud rate](https://github.com/projectgus/hairless-midiserial/pull/31) of 31250bps, so you will need to set your mt32-pi to one of the more standard baud rates (The Pi is good up to 4000000bps, so you can select the highest in the list of bauds in Hairless, usually 256000. You could also use 38400 as it's pretty close to 31250 and some midi devices actually supported this over serial connection.  You don't want to go lower than 38400 as anything that's slower is slower than the midi standard).

To do this, edit your `mt32-pi.cfg` file and set the line `gpio_baud_rate = 256000` under the [midi] section. 

___Note:___ This breaks MIDI DIN output, it's either one or the other.

## Configuration - Windows

First, launch LoopMidi and type something memorable in the box next to `New port-name:`, perhaps `mt32-pi` and click the plus to the left of the box (an odd UI choice but there you go).  Whatever you typed will appear in the list above.  You can close this window and it will sit in the tray for you.

Then Launch Hairless MIDI and go to Settings (File->Preferences) and select the baud rate you chose in the previous step.  Click OK.  In the left of the window, under `Serial port`, you should select the usb tty device, and in the right under `MIDI In` you should select the loopMidi device you created earlier.  Then check the box `Serial<->MIDI Bridge On` to start the connection.

That should connect your Windows PC to the mt32-pi and allow you to play midi to it.  I use [midiplay](https://chrishills.org.uk/ChrisHills/midiplay/) to play midi files to the mt32-pi device as a test.

## Configuration - DosBox

First, launch DosBOX as is, and type `mixer /listmidi`.  This will give you a number for the devices in your system.  One of them should be the name you chose in loopMidi above.  Make a note of it.

Then, open your DosBOX config (start->`DosBox <<version>> Options`) and find the `[midi]` section.  Set `mididevice=win32` and `midiconfig=<<number you noted down in previous step>>`

Relaunch DosBOX and tell your game you have an MT32.

## What about linux, or OSX?

Well, hairless MIDI should work on both, feel free to update this page to include the instructions on those OS'