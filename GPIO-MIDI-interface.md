You can build a simple circuit based on an opto-isolator, a diode, and a few resistors. If mt32-pi does not detect any USB MIDI devices present on startup, it will expect to receive input on the UART RX pin (pin 10).

> 💡 **Tip:** You can disable detection of USB MIDI interfaces by setting `usb = off` in the config file. This can shave off a couple of seconds of boot time as USB initialization is then skipped on startup.

## Schematic
![](images/gpio_midi_schem.svg)

## Breadboard example
![](images/gpio_midi_bb.svg)

***

Alternative version based on 6N138 chip (see first picture with schematic): [http://sandsoftwaresound.net/5-pin-midi-interface-arduino/](http://sandsoftwaresound.net/5-pin-midi-interface-arduino/)