USB MIDI interfaces are commonly used to send and receive MIDI data from a modern PC. You can also use a USB MIDI interface to receive data on mt32-pi.

Additionally, many USB MIDI controller keyboards are available which you can connect directly to the Raspberry Pi for playing live.

## Compatibility

If you want to receive MIDI on the Pi using a USB MIDI interface or controller, any class-compliant device should work fine. If the device works on Windows or Linux PCs without requiring any drivers, there's a high chance it will work with mt32-pi.

If you're shopping for a USB MIDI interface, the following devices have been confirmed as working properly (or not) by our testers. Feel free to contribute test results with your own MIDI interfaces and we can list known working ones!

### Interfaces and cables

| Manufacturer  | Device                 | PC send* | mt32-pi receive† | Comments                                                                                                                                                                                                                                                                                                            |
|---------------|------------------------|:--------:|:----------------:|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| AZSMZ         | [USB MIDI Converter]   |    ❓     |       ✔/❌        | 1 in, 1 out; female DIN sockets. Received notes and passed to Pi but sounded incorrect. I assume it was missing SysEx. Tested by @cturczynskyj.                                                                                                                                                                     |
| iConnectivity | [mio]                  |    ❓     |        ✔         | 1 in, 1 out; male DIN plugs. May need [power-up delay](#power-up-delay). Tested by @sdstrowes.                                                                                                                                                                                                                      |
| IK Multimedia | [iRig MIDI 2]          |    ❓     |        ✔         | 1 in, 1 out, 1 thru; female DIN sockets. Tested by @lucjanssen.                                                                                                                                                                                                                                                     |
| M-Audio       | [MIDISport 1x1]        |    ✔     |        ✔         | 1 in, 1 out; female DIN sockets. Tested by @nswaldman.                                                                                                                                                                                                                                                              |
| M-Audio       | [Uno]                  |    ✔     |       ✔/❌        | 1 in, 1 out; male DIN plugs. May need [power-up delay](#power-up-delay). Some serial number ranges may be [defective and subject to a product recall][Uno recall], others may simply be incompatible for receiving with the Pi. Tested by @dwhinham.                                                                |
| Midiman       | MIDISport 1x1          |    ❓     |        ❌         | 1 in, 1 out; female DIN sockets. This is an older MIDISport with Midiman labeling. Would not respond to any MIDI input. No lights turned on either. Adding [power-up delay](#power-up-delay) had no effect. Testing in Raspbian I had to apt install midisport-firmware to get it to work. Tested by @cturczynskyj. |
| Miditech      | [MIDIFace II THRU 1x1] |    ❓     |        ✔         | 1 in, 1 out, 1 thru; female DIN sockets. Tested by @cturczynskyj.                                                                                                                                                                                                                                                   |
| Roland        | [UM-1EX]               |    ✔     |        ❓         | 1 in, 1 out; male DIN plugs. Tested by @Higgy69.                                                                                                                                                                                                                                                                    |
| Roland        | [UM-1G]                |    ✔     |        ✔         | 1 in, 1 out; male DIN plugs. Tested by @kuroken.                                                                                                                                                                                                                                                                  |
| Roland        | [UM-ONE mk2]           |    ✔     |        ✔         | 1 in, 1 out; male DIN plugs. Tested by @nswaldman.                                                                                                                                                                                                                                                                  |
| Yamaha        | [UX16]                 |    ❓     |        ❌         | Discontinued. Not class compliant. Tested by @jake_worrell.                                                                                                                                                                                                                                                         |

#### Notes
- __*__ The **PC send** column indicates that the device has been tested for **sending** data to mt32-pi (i.e. the **USB connection is made with a PC** or other device).
- __†__ The **mt32-pi Receive** column indicates that the device has been tested for **receiving** data (the **USB connection is made with the Raspberry Pi**).

### MIDI keyboards/controllers

| Manufacturer | Device                  | Working? | Comments                                                                     |
|--------------|-------------------------|:--------:|------------------------------------------------------------------------------|
| Arturia      | [KeyLab 61] (original)  |    ✔     | Requires [USB boost](#USB-boost) to avoid dropped data. Tested by @LuckyNES. |
| Novation     | [Launchkey Mini]        |    ✔     | Tested by @dwhinham.                                                         |
| iRig         | [Keys Pro]              |    ✔     | Tested by @danbee.                                                           |
| M-AUDIO      | [Keystation Mini 32 MK3]|    ✔     | Tested by @kuroken.                                                          |
## Troubleshooting

If you are trying to use a class-compliant USB MIDI interface and it doesn't seem to work reliably or only works in certain ports, there are a couple of things you can try.

### Power-up delay

The device may need some extra time to power up.

Try editing your `cmdline.txt` on the SD card to add `usbpowerdelay=2000` to the end of the first line, i.e. so that it reads:
```
fast=true usbpowerdelay=2000
```

This sets the number of milliseconds to wait between powering on the device and attempting to access it. The default value used when this option isn't set is **510**.

If this works, you can try lowering it in increments to optimize startup time.

### USB boost

The device may need slightly faster handling of USB bulk transactions in order to avoid lost MIDI events. If you frequently encounter stuck notes or missed key-presses, try this option.

Edit your `cmdline.txt` on the SD card to add `usbboost=true` to the end of the first line, i.e. so that it reads:
```
fast=true usbboost=true
```

This option may put more load on the system. It is currently unknown if this will have any consequences for audio quality or performance.

## Cheap/generic USB interfaces

[<img width="280rem" align="right" src="images/generic_usb_midi.png">](images/generic_usb_midi.png)

If you are looking to purchase a USB MIDI interface, it is **strongly recommended** that you avoid no-name cheap interfaces. Don't be tempted by their cheap price. The device pictured on the right is still widely available from online sellers, and is particularly notorious for its poor quality.

These devices are well known to corrupt System Exclusive data or just not function at all because of crucial missing components [[1], [2], [3]]. A quick Google search for "Chinese MIDI interface" will reveal several accounts of these devices behaving unreliably.

Some of these devices will appear to work just fine for sending simple Note On/Off commands or Control Change messages, which are only two or three bytes long. The problems occur when longer messages such as SysEx are transmitted.

The reason behind this seems to be that these devices declare that they can support packet sizes of over 4 bytes, but don't actually work with large packets. Operating systems/drivers that are unaware of this (e.g. Windows) will attempt to send large packets, and they will be corrupted in transit by the MIDI interface, which results in the connected MIDI device receiving garbage.

### Workarounds

The Linux USB MIDI driver has a list of USB Vendor/Product IDs that are known to suffer from this problem, and implements a workaround/quirk for them [[4], [5]].

If your only option is one of these devices, try using a Linux computer to send data using your cheap MIDI interface. A user in [issue #25](../issues/25) reported successfully being able to send SysEx data after connecting their cheap interface to a Linux machine, confirming that the quirk works.

Otherwise, consider purchasing a MIDI interface from a trusted manufacturer.

[1]: http://www.arvydas.co.uk/2013/07/cheap-usb-midi-cable-some-self-assembly-may-be-required/
[2]: https://karusisemus.wordpress.com/2017/01/02/cheap-usb-midi-cable-how-to-modify-it/
[3]: http://www.fm-alive.com/Pages/DXMidi.aspx
[4]: https://github.com/torvalds/linux/blob/bbf5c979011a099af5dc76498918ed7df445635b/sound/usb/midi.c#L1394-L1406
[5]: https://lists.debian.org/debian-kernel/2011/05/msg00119.html
[iRig MIDI 2]: https://www.ikmultimedia.com/products/irigmidi2/
[USB MIDI Converter]: https://www.tindie.com/products/cxandy/azsmz-opto-isolated-usb-midi-converter/
[MIDIFace II THRU 1x1]: https://miditech.de/en/portfolio/midiface-ii-thru-1x1/
[MIDISport 1x1]: https://m-audio.com/products/view/midisport-1x1
[mio]: https://www.iconnectivity.com/products/midi/mio
[UM-1EX]: https://www.roland.com/global/products/um-1ex/
[UM-1G]: https://www.roland.com/global/products/um-1g/
[UM-ONE mk2]: https://www.roland.com/global/products/um-one_mk2/
[Uno recall]: https://web.archive.org/web/20100324020051/http://www.m-audio.com/index.php?do=support.faq&ID=5f6baafd6de1313d0541d78b021b2da1
[Uno]: https://m-audio.com/products/view/uno
[UX16]: https://uk.yamaha.com/en/products/musical_instruments/keyboards/accessories/ux1

[KeyLab 61]: https://www.arturia.com/products/keylab61/resources
[Launchkey Mini]: https://novationmusic.com/en/keys/launchkey-mini
[Keys Pro]: https://www.ikmultimedia.com/products/irigkeyspro/
[Keystation Mini 32 MK3]: https://m-audio.com/keystation-mini32-mk3