Please add your success/failure reports to this table to help us try to understand issues such as [#21](/dwhinham/mt32-pi/issues/21).

Copy the following row template, replace the words as necessary, and add it directly below the table so that it appears as a new row:
```
| User | Pi | Pi PSU | MIDI interface | DAC | Sources | Remarks |
```

| User        | Pi     | Pi PSU             | MIDI interface                                                                        | DAC     | Sources                                                                                              | Remarks                                                                                                  |
|-------------|--------|--------------------|---------------------------------------------------------------------------------------|---------|------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| dwhinham    | 3B+, 4 | Sony UCH32 (5V 3A) | Pi-MIDI GPIO                                                                          | Pi-MIDI | PC, M-AUDIO USB Uno, ScummVM<br>486 PC, keropi/Marmes PCMIDI card<br>Yamaha DX7-IIFD<br>Yamaha QY-70 | All working fine                                                                                         |
| dwhinham    | 3B+, 4 | Sony UCH32 (5V 3A) | [Breadboard 6N138](https://github.com/dwhinham/mt32-pi#gpio-midi-interface)           | Pi-MIDI | ""                                                                                                   | All working fine                                                                                         |
| dwhinham    | 3B+, 4 | Sony UCH32 (5V 3A) | [Breadboard H11L1](https://e2e.ti.com/support/microcontrollers/msp430/f/166/t/584083) | Pi-MIDI | ""                                                                                                   | All working fine                                                                                         |
| glaucon1984 | 4      | GeekPi (5V 3A)     | Pi-MIDI GPIO                                                                          | Pi-MIDI | MiSTer + Roland UM-ONE, Retro PC + keropi/Marmes PCMIDI card                                         | Real PC works fine with MT32-PI, MiSTer FPGA has hanging notes, but works fine with real Roland hardware |
