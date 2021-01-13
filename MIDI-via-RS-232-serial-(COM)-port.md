You can send MIDI data to `mt32-pi` using a serial port directly using software such as [Hairless MIDI] or [SoftMPU] and suitable cabling.

Some vintage computers (e.g. old laptops, "thin client" machines) lack a game port or any sort of way to give the machine an MPU-401-like interface for connecting MIDI hardware the traditional way.

Fortunately, many of these machines feature the venerable serial port (aka. RS-232 port, or COM port). With appropriate driver software and hardware interfacing, you can use the serial port to get MIDI out of the machine and into `mt32-pi`.

The catch is that the receiving equipment must be able to handle PC baud rates. MIDI uses a baud rate of 31250bps, which is not a standard PC baud rate. The closest standard PC baud rate is 38400bps, and most synthesizers with a "PC" connection such as the Roland SC-55MkII or SC55-ST will use this baud rate.

`mt32-pi` supports a wide range of baud rates, which can be configured with the `gpio_baud_rate` option in the configuration file.

## Interfacing with the Raspberry Pi

[<img width="280rem" align="right" src="images/max3232_module.jpg">](images/max3232_module.jpg)

RS-232 ports use signalling voltages that are **dangerous to the Raspberry Pi!** In order to safely connect a Raspberry Pi to a PC's serial port, you must use an appropriate level shifter to convert the signals to suitable levels.

One example is a simple module based on the MAX3232 chip - search for "MAX3232" or "RS-232 to TTL converter". These are available very cheaply from various online suppliers.

Connect the module as follows:

| Converter pin | Raspberry Pi pin            |
|---------------|-----------------------------|
| VCC           | 1 (3.3V)                    |
| GND           | 6 (GND)                     |
| RXD           | 10 (UART RXD)               |
| TXD           | 8 (UART TXD) - not required |

You can now connect the module to the host computer's serial port. It may be convenient to use a serial port extension cable, or maybe even a null modem cable between the PC and the module, but you will need to ensure that the cable connector genders are correct and that the RXD/TXD signals are going to the right places.

## Serial port MIDI under MS-DOS with SoftMPU

[SoftMPU] is a clever piece of software for MS-DOS that emulates an "intelligent-mode" MPU-401 interface, which solves the problem of older games failing to work properly with later "non-intelligent" interfaces found on Sound Blaster cards and similar.

One of its features is to allow MIDI output via the serial port instead of the game port. To use this feature with `mt32-pi`:

1. Set the `gpio_baud_rate` option in the configuration file to **38400**.
2. Make a connection between the host computer and the Raspberry Pi as described above and power on the Raspberry Pi.
3. Install SoftMPU onto the MS-DOS machine and start it with `SOFTMPU.EXE /MPU:330 /OUTPUT:COM1`.
   - If your machine has multiple COM ports, you may need to change the output switch to `COM2` or another value.
4. Start your game. You should see the status LED on the Raspberry Pi blinking to indicate MIDI reception, and hear MIDI being played from `mt32-pi`.
5. If it doesn't work, try swapping the RXD/TXD connections between the module and the Pi - some modules may be wired differently.

[Hairless MIDI]: https://projectgus.github.io/hairless-midiserial/
[SoftMPU]: http://bjt42.github.io/softmpu/