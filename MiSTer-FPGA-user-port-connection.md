[<img width="280rem" align="right" src="images/mister_logo.svg">][MiSTer]

The [MiSTer FPGA platform][MiSTer] is an open-source project that can emulate vintage computing and gaming systems. The FPGA approach has the potential for greater accuracy and lower latency than what would be possible with traditional software-based emulation, and MiSTer provides an affordable route to benefitting from it, with community-supported hardware and emulation cores.

Many cores are available, and some are able to use external MIDI hardware, such as the [AO486], [Atari ST], and [Minimig (Amiga)][Amiga] cores. This makes it possible to use mt32-pi with these cores.

Whilst MiSTer does allow you to run Munt and FluidSynth on its built-in Hard Processor System (HPS), there are severe limitations. See the [[FAQ]] for more information on why you might consider using mt32-pi with your MiSTer.

## User port connection

For convenience, mt32-pi and the MiSTer project have collaborated to develop a solution to directly connect the Raspberry Pi to the MiSTer, without the need for separate power, audio, or MIDI cabling.

MiSTer's I/O board provides a "user port" that provides direct access to some of the FPGA's GPIO pins, as well as power. The physical connector is a USB 3.0 Standard-A receptacle.

> ⚠ **Note**: MiSTer's user port is **not** a USB port - the USB receptacle was chosen because they are inexpensive and widely available.

The user port connection offers the following benefits:

- Can power the Raspberry Pi.
- Transmits MIDI data directly to the Raspberry Pi's UART.
- Receives digital audio back from the Raspberry Pi via I²S and mixes it with the FPGA core's audio output.
- Provides a control channel via I²C so that mt32-pi settings can be changed from the MiSTer's OSD menu system.
- MiSTer can simulate an SSD1306 OLED display so that you can see mt32-pi's output right on your MiSTer's display!

## Custom hardware

[<img width="280rem" align="right" src="images/mt32pi_mister.jpg">](images/mt32pi_mister.jpg)

An official MiSTer-endorsed HAT PCB design for the Raspberry Pi is available for a plug and play solution. You can purchase one from the following MiSTer hardware suppliers:

- 🇦🇺 [CAMinventions]
- 🇺🇸 [LegacyPixels]
- 🇬🇧 [MiSTerFPGA.co.uk]

> ⚠ **Note**: The author of this project has **no affiliation** with any of the above suppliers. Requests for support pertaining to the hardware should be made with your supplier and not here.

If you have the means to assemble your own, you can find the PCB designs and further information over at the [MiSTer hardware repository](https://github.com/MiSTer-devel/Hardware_MiSTer/tree/master/Addons/MT32PiHat).

> ⚠ **Note**: A MiSTer I/O board is required to use the HAT, ideally version 5.6 or later. If you have a version 5.5 I/O board, it may be necessary to carry out minor modifications if you experience problems. Compare the schematics for [I/O board 5.5] and [I/O board 5.6], paying close attention to the six 10K pull-up resistors R39 to R44 that were added in version 5.6, and try adding them to your 5.5 board if you have have issues related to sound or the mt32-pi menu not appearing in the OSD.

> ⚠ **Note**: Some I/O boards (especially those purchased from AliExpress or eBay) have been found to have issues with their user ports due to poor soldering (e.g. bridges/shorts) or missing pins [[1]], [[2]]. If you have problems such as missing audio or OSD controls not working, check that all of the P7 header's pins are present and that there is good continuity between them and the USB 3.0 port (refer to the [I/O board schematic][I/O board 6.1]). Also check for bridges/shorts on resistor networks RN12, RN13, RN14, and RN15.

<br clear="right"/>

## ⚠ IMPORTANT: Cabling considerations

Whether you are connecting the Raspberry Pi to the MiSTer using an off-the-shelf USB 3.0 A-A cable and the MiSTer HAT PCB, or with home-made cabling (e.g. cutting up a USB 3.0 cable or using jumper wires), you **must** use a short cable to ensure reliable operation.

This is because I²C is not really designed to be used over lengths of cable, and so signal degradation can occur due to capacitance in the cable and/or signal reflection. If you experience a corrupted OLED screen display or erratic synth switching behavior (e.g. as in [issue #59]), try a shorter cable.

The **maximum** USB cable length that has been tested successfully is ~50cm, and so this should be considered an "extreme" configuration. It is recommended that you try to find a cable **<30cm** long for a reliable connection. Anything longer is very likely to fail, so please consider this carefully when choosing a cable. Some users have used short jumper wires and still experienced failures because of poor quality of the wires and lack of shielding.

The following USB cables have been tested by users of the MiSTer HAT PCB.

| Name                                                  | Length | Success? | Comments                                                                                          |
|-------------------------------------------------------|:------:|:--------:|---------------------------------------------------------------------------------------------------|
| [ADT-LINK USB 3.0 flat cable]                         | 5-20cm |    ❌     | I²C corruption. 5cm, 10cm, 15cm, and 20cm all fail. Tested by @anakin.                            |
| [AFUNTA A-A USB 3.0 adaptor]                          |  N/A   |    ✔     | Sold by Amazon in several countries. Note: tested with adapter only, no cable! Tested by @bzeiss. |
| [CY black right-angle A-A]                            |  20cm  |    ✔     | Tested by @darkymtp.                                                                              |
| [deleyCON black/blue A-A]                             |  50cm  |    ❌     | I²C corruption. Tested by @anakin.                                                                |
| [Delock 65341]/[Delock 65342] right-angle adaptors    |  N/A   |    ❌     | Pi does not boot, no OLED, no communication with MiSTer. Tested by @ottj.                         |
| [DTECH 0.25m USB 3.0 black A-A]                       |  25cm  |    ✔     | Sold by Amazon in at least Australia and US. Tested by @wizdude and @Dinierto.                    |
| [Good Connections black A-A]                          |  50cm  |    ❌     | I²C corruption. Tested by @bzeiss.                                                                |
| [InLine USB 3.0 A-A (35203)]                          |  30cm  |    ✔     | Tested by @bzeiss.                                                                                |
| [Innov8 black right-angle A-A]                        |  15cm  |    ✔     | Tested by @dwhinham.                                                                              |
| [Innov8 blue A-A]                                     |  50cm  |    ✔     | Tested by @dwhinham.                                                                              |
| [Innov8 white A-A]                                    |  30cm  |    ✔     | Tested by @dwhinham.                                                                              |
| [MyCableMart USB 3.2 A-A]                             |  15cm  |    ✔     | Tested by @hernan43.                                                                              |
| [Tomost Short USB 3.0 A-A]                            |  20cm  |    ✔     | Sold by Amazon UK. Tested by @allyourbasekris and @zoopster.                                      |
| [TUPower TP-U3-K55]                                   |  50cm  |    ❌     | Sold by Amazon DE. I²C corruption/OLED screen black. Power & I²S ok. Tested by @bzeiss.           |
| [Ugreen 10369]                                        |  50cm  |    ❌     | Sold on Amazon US as "1.5ft". I²C corruption. Tested by @dwhinham.                                |
| [Ugreen 80789]                                        |  50cm  |    ❌     | I²C corruption. Tested by @anakin.                                                                |
| [USB 3.0 extension] with [AFUNTA A-A USB 3.0 adaptor] |  15cm  |    ✔     | Tested by @anakin.                                                                                |
| [www.cable.cc black right-angle USB 3.0 A-A]          |  15cm  |    ✔     | Tested by @danbee.                                                                                |
| [zdyCGTime black USB 3.0 A-A]                         |  30cm  |    ✔     | Sold on Amazon US. Tested by @birdybro.                                                           |

## Setup

Follow the [quick-start guide in the main README](https://github.com/dwhinham/mt32-pi#-quick-start-guide), but ignore the last two steps regarding MIDI and audio connections.

You must then edit the `mt32-pi.cfg` file to make the MiSTer user port interface fully functional. The settings shown below will work for the MiSTer mt32-pi HAT:

```ini
[audio]
output_device = i2s

[control]
# Required for physical buttons
scheme = simple_buttons

# Required for OSD controls
mister = on

[lcd]
# Required for OSD "LCD-On" and "LCD-Auto" modes even if you don't have a real OLED display connected 
type = ssd1306_i2c

# You can use either 32 or 64 pixel height
height = 64
```

Here are some tips to successfully edit your configuration:
 
- Use a text editor such as [Visual Studio Code] or [Notepad++] to edit `mt32-pi.cfg`; they provide color highlighting features to make it easier to read and edit.
- The file is grouped into sections. Section names are written inside square brackets, e.g. settings related to audio will appear under the `[audio]` section.
- Comment lines start with a `#`. These lines do not perform any configuration; they simply provide explanation.
- Each setting is represented by a line in the format `setting_name = value`.
- Below is a list of settings you need to change from the defaults.
- For each setting given below, use your text editor to search for the name (e.g. `output_device`) and change its value to match the value given below (e.g. `i2s`).
- All other settings in the configuration file can be left at their defaults.

## Usage

1. Connect the Raspberry Pi to the user port on the MiSTer and switch it on. mt32-pi should start up.
2. If you see `Low voltage! Chk PSU` on the Raspberry Pi's LCD, see the [next section](#low-voltage-warnings).
3. On the MiSTer, start a core that includes mt32-pi support (currently AO486, Atari ST, or Minimig).
4. You should see the MiSTer logo appear on the Raspberry Pi's LCD briefly - this means that I²C communications between Pi and MiSTer are working.
5. mt32-pi is now ready for use - try some games!

### MiSTer OSD options

If mt32-pi is detected by the MiSTer, a new "MT32-pi" submenu will appear in the MiSTer's OSD.

When changing these options, remember to save your configuration to ensure they persist.

- **Use MT32-pi**: Enables/disables MIDI output to mt32-pi.
- **Show Info**: Selects OSD information display mode.
  * **No**: Disables information display.
  * **Yes**: Brief "pop-up" notifications (similar to video mode/joystick notifications) are shown when mt32-pi's synthesizer/MT-32 ROM/SoundFont are changed, e.g. via button press, or sending a custom SysEx message from within the core.
  * **LCD-On(non-FB)**: Shows a copy of mt32-pi's LCD display on your MiSTer's video output (may not work for certain higher-resolution video modes).
  * **LCD-Auto(non-FB)**: As above, but automatically hides when the display is idle.
- **Default Config** section: Allows you to set the synth, MT-32 ROM and SoundFont you'd like the core to start up with. mt32-pi will switch immediately when you change these from the OSD, and will also switch when the core is re-loaded.
- **Current Config**: Shows the currently selected configuration as reported by mt32-pi. This may not necessarily match the **Default Config** above if you have changed the configuration from a button press or custom SysEx message.
- **Reset Hanging Notes**: Tells mt32-pi to switch off all notes on all synthesizers. Useful for if a game crashes and you want to silence any stuck notes.

> 💡 **Tip**: If you reset the AO486 core using **CTRL-ALT-ALT** instead of **CTRL-ALT-DEL**, a core hardware reset will be performed, and mt32-pi will silence all notes. This may be a more convenient way to recover from a crashed system with hanging notes.

## Low voltage warnings

It is possible that some voltage drop may occur if the Raspberry Pi is being powered by the MiSTer, which could cause mt32-pi to display `Low voltage! Chk PSU` on the LCD. Although it's not ideal, in practice there shouldn't be any issues so long as the voltage reaching the Pi isn't too far below +4.8V.

In most cases, this is **completely normal** and you just need to disable the warnings as explained below. You should **not** need to replace your power supply with a stronger one unless the Pi or MiSTer is rebooting spontaneously or crashing.

The voltage drop is believed to be caused by a current protection circuit within the DE-10 Nano and so it is **unavoidable** when powering the Pi using the MiSTer, even with a strong 4A 5V power supply. For example, the popular [Mean Well GST25B05-P1J] is more than capable of delivering enough current for both MiSTer and Pi, and will measure +5V across the DC barrel connector with everything powered. However, by the time power makes its way through the DE-10 Nano, I/O board and USB cable, there's just enough voltage drop to exceed the Pi's detection threshold.

The "low voltage" message is triggered by the Raspberry Pi's GPU-based firmware, which will also throttle the CPU when it notices a low voltage condition. This will cause the audio to stutter. This mechanism exists to prevent data loss when using the Raspberry Pi as a computer, but for mt32-pi we should be able to safely disable it.

To do this, edit your `config.txt` and add the following line above the `[pi3]` section. This disables the warnings and the throttling:

```ini
avoid_warnings=2
```

> ⚠ **Note**: Please ensure your Raspberry Pi's CPU is heatsinked, as it's not known if this option disables thermal throttling!

Alternatively, you can cut the +5V connection between MiSTer and Raspberry Pi, and use a dedicated power supply for the Raspberry Pi. If you use the MiSTer HAT, simply turn off the switch to achieve this.

> ⚠ **Note**: Make sure you turn off the switch when powering the Raspberry Pi externally. Otherwise, the Pi's PSU will begin powering the MiSTer, resulting in further loss of power to the Pi.

## Pinout

Use this pinout if you'd like to build your own custom MiSTer interface.

- The leftmost five columns are for when constructing a USB cable to connect between the user port and a Raspberry Pi.
- If you want to connect a DE-10 Nano directly to a Raspberry Pi without an I/O board or USB cable, use the rightmost two columns and refer to your DE-10 Nano's manual for the pin positions.
- You can omit some of the connections if you don't want certain features. For example, if you don't want to use the MiSTer OSD integration, don't connect the I²C SDA and SCL signals. If you don't want to send audio back to the MiSTer for mixing, don't connect any of the I²S signals.
- You can connect a real SSD1306 OLED display too, if you'd like to have both a real display and make use of the OSD integration. Just connect your display as usual to the I²C SCL and SDA signals of both the Pi and the MiSTer.

| USB pin (user port) | USB signal name* | MiSTer signal name* |      Wire color‡       | Raspberry Pi pin | DE-10 Nano Arduino pin§ |
|:-------------------:|:----------------:|:-------------------:|:----------------------:|:----------------:|:-----------------------:|
|          1          |       VBUS       |        +5V          |         ![Red]         |        2†        |          VCC5           |
|          2          |        D-        |    TX (MIDI out)    |        ![White]        |        10        |           SDA           |
|          3          |        D+        |       I²C SDA       |        ![Green]        |        3         |           SCL           |
|          4          |       GND        |         GND         |        ![Black]        |        6         |           GND           |
|          5          |       RX-        |       I²S DAT       |  ![Blue] or ![Purple]  |        40        |         D10/SS          |
|          6          |       RX+        |      I²S BCLK       | ![Yellow] or ![Orange] |        12        |        D11/MOSI         |
|          7          |    GND_DRAIN     |       I²C SCL       |       Bare wire        |        5         |        D12/MISO         |
|          8          |       TX-        |       I²S WS        |  ![Purple] or ![Blue]  |        35        |         D13/SCK         |
|          9          |       TX+        |    RX (MIDI in)     | ![Orange] or ![Yellow] |        8¶        |           D8            |

### Notes
- __*__ Signal names are as seen from the MiSTer side (i.e. USB pin 2 is MIDI out FROM the MiSTer). The "USB signal name" is simply for cross-referencing the original purpose of the USB pin; the "MiSTer signal name" is what is **actually** being delivered on that pin.
- __†__ Do not connect +5V if you want to use an external power supply for the Raspberry Pi.
- __‡__ Wire colors for the RX and TX differential pairs could be swapped depending on which half of a cut USB cable you may be using.
- __¶__ Optional, not currently used by mt32-pi.
- __§__ This column is for connecting a DE-10 Nano directly to a Raspberry Pi. Refer to page 30 of the [DE-10 Nano User Manual] to locate the pin positions.

[Black]: https://via.placeholder.com/64x16/000000/000000?text=+
[Blue]: https://via.placeholder.com/24x16/0000ff/000000?text=+
[Green]: https://via.placeholder.com/64x16/008000/000000?text=+
[Orange]: https://via.placeholder.com/24x16/ffa500/000000?text=+
[Purple]: https://via.placeholder.com/24x16/800080/000000?text=+
[Red]: https://via.placeholder.com/64x16/ff0000/000000?text=+
[White]: https://via.placeholder.com/64x16/ffffff/000000?text=+
[Yellow]: https://via.placeholder.com/24x16/ffff00/000000?text=+

[CAMinventions]: https://caminventions.com/product/pre-order-mt32-misterfpga-rasppi-interface/
[LegacyPixels]: https://www.legacypixels.com/mister/
[MiSTerFPGA.co.uk]: https://misterfpga.co.uk/product/mister-fpga-mt32-pi-hat-v2-1/

[1]: https://github.com/dwhinham/mt32-pi/discussions/75
[2]: https://github.com/dwhinham/mt32-pi/discussions/98
[Amiga]: https://github.com/MiSTer-devel/Minimig-AGA_MiSTer
[AO486]: https://github.com/MiSTer-devel/ao486_MiSTer
[Atari ST]: https://github.com/MiSTer-devel/AtariST_MiSTer
[DE-10 Nano User Manual]: https://software.intel.com/content/www/us/en/develop/articles/de10-nano-development-board-user-manual.html
[I/O board 5.5]: https://github.com/MiSTer-devel/Hardware_MiSTer/blob/master/releases/iobrd_5.5.pdf
[I/O board 5.6]: https://github.com/MiSTer-devel/Hardware_MiSTer/blob/master/releases/iobrd_5.6.pdf
[I/O board 6.1]: https://github.com/MiSTer-devel/Hardware_MiSTer/blob/master/releases/iobrd_6.1.pdf
[Issue #59]: https://github.com/dwhinham/mt32-pi/issues/59
[Mean Well GST25B05-P1J]: https://www.meanwell-web.com/en-gb/ac-dc-industrial-desktop-adaptor-output-5vdc-at-4a-gst25b05--p1j
[MiSTer]: https://misterfpga.org/
[Notepad++]: https://notepad-plus-plus.org/
[Visual Studio Code]: https://code.visualstudio.com/

[ADT-LINK USB 3.0 flat cable]: https://www.aliexpress.com/item/4000300793063.html
[AFUNTA A-A USB 3.0 adaptor]: https://www.amazon.com/AFUNTA-Adapters-Micro-B-Extension-Connector/dp/B073PWP5FW
[CY black right-angle A-A]: https://www.aliexpress.com/item/32888943640.html
[deleyCON black/blue A-A]: https://www.amazon.de/dp/B00WHZ6VEU
[Delock 65341]: https://www.delock.de/produkte/G_65341/merkmale.html?setLanguage=en
[Delock 65342]: https://www.delock.de/produkte/G_65342/merkmale.html?setLanguage=en
[DTECH 0.25m USB 3.0 black A-A]: https://www.amazon.com/dp/B082XVW2DJ
[Good Connections black A-A]: https://www.amazon.de/gp/product/B007GLGLQ8
[InLine USB 3.0 A-A (35203)]: https://www.ebay.de/itm/0-3m-USB-3-0-Daten-Kabel-kurz-A-Stecker-auf-A-Stecker-Superspeed-5-Gb-s-schwarz/292685703862
[Innov8 black right-angle A-A]: https://www.ebay.co.uk/itm/USB-3-0-Type-A-90-Right-Angle-Male-to-Right-Angle-Male-Data-Cable-Connector/232760169263
[Innov8 blue A-A]: https://www.ebay.co.uk/itm/0-5m-USB-3-0-A-type-Male-to-Male-M-M-Extension-Cable-For-Hard-Disk-Radiator/233805560223
[Innov8 white A-A]: https://www.ebay.co.uk/itm/0-3m-White-USB-3-0-Type-A-Male-to-Male-Cable-Connector-for-Radiator-Car-Speaker/233757709167
[MyCableMart USB 3.2 A-A]: https://www.mycablemart.com/store/cart.php?m=product_detail&p=7270
[Tomost Short USB 3.0 A-A]: https://www.amazon.co.uk/gp/product/B07SMW2766
[TUPower TP-U3-K55]: https://www.amazon.de/gp/product/B07TMK4RBJ/
[Ugreen 10369]: https://www.amazon.co.uk/UGREEN-10369-Data-Transfer-SuperSpeed-etc-Gold-plated/dp/B00P0E3954
[Ugreen 80789]: https://www.amazon.de/dp/B089FBV4DQ
[USB 3.0 extension]: https://www.amazon.com/Seadream-SuperSpeed-Female-Extension-2Pack/dp/B06VWQVHZC
[www.cable.cc black right-angle USB 3.0 A-A]: https://www.cablecc.com/usb-30-typea-90-degree-right-angled-to-right-angled-data-cable-for-hard-disk-computer-p-4205.html
[zdyCGTime black USB 3.0 A-A]: https://www.amazon.com/gp/product/B07SR4GQLL/
