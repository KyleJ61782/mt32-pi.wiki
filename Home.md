## Welcome to the mt32-pi wiki!

<h3 align="center" margin>
    <img width="80%" title="mt32-pi - Baremetal synthesizer system" src="https://github.com/dwhinham/mt32-pi/raw/master/images/mt32pi_logo.svg">
    <br><br>
    🚧 This wiki is a work-in-progress, and needs your help. 🚧
    <br>
    🚧 Please feel free to add new pages or improve existing ones! 🚧
</h3>

---

<img title="mt32-pi running on the Raspberry Pi 3 A+ with the Arananet PI-MIDI HAT." width="330rem" align="right" src="images/mt32pi_pimidi.png">

**mt32-pi** is a free and open-source MIDI synthesizer for the [Raspberry Pi] series of single-board computers that is inexpensive to build and easy to set up. It is aimed at hobbyists, MIDI enthusiasts, musicians, and retro gamers. The software is a "baremetal" project - no operating system, no Linux - just a small self-contained kernel that starts up in seconds.

The project originally started as an emulation solution for the legendary [Roland MT-32] synth module from 1987, using the open-source [Munt] emulation core. These synthesizers are now hard to find, yet still highly sought-after by fans of vintage PC games which relied heavily on them. With mt32-pi, the popular Raspberry Pi can be transformed into a faithful clone of the MT-32.

mt32-pi recently gained SoundFont support via the [FluidSynth] engine, which opens up more possibilities, such as [General MIDI] and [Roland GS] compatibility. Users can switch between synthesizer engines and SoundFonts at runtime with SysEx commands or a button press.

In its most basic configuration, a Raspberry Pi 3 or above and [[USB MIDI interface|USB MIDI interfaces]] is all that is required. The user can expand it with a [[Hi-Fi DAC|I²S DACs]] for higher-quality sound, LCD/OLED screens for displaying information, and [[buttons/knobs for physical control|Control surface]] of the device. Users can enjoy fast startup times and and very low latency due to running directly on the hardware.

mt32-pi has inspired hobbyists around the world to build and share their own custom installations and accessories for the project. [[All-in-one "HAT" boards|Custom hardware]] for the Raspberry Pi (both free and commercial) have been developed that add MIDI input, stereo output, and [[LCD/OLED displays|LCD and OLED displays]] to the device. The project has also enabled people to try MIDI synthesis for the very first time and discover its flexibility and compatibility with both vintage and modern hardware. mt32-pi is a synthesizer that anyone can build - take a look at the [[showcase page|Showcase]] for ideas and inspiration!

mt32-pi connects to any kind of MIDI-enabled computer, sequencer, or control keyboard by means of the classic DIN connector, which can be [[added to the Raspberry Pi's GPIO pins|GPIO MIDI interface]] with some simple electronics, or an off-the-shelf [[USB interface|USB MIDI interfaces]]. Some classic computers such as the Atari ST, Commodore Amiga, and Sharp X68000 have been popular host devices among vintage games enthusiasts. Music producers have been using mt32-pi as a way of integrating SoundFonts and MT-32 sounds into their live performances.

If you own a [MiSTer] FPGA computer, you can use mt32-pi to overcome the limitations of the embedded ARM CPU (aka. Hard Processor System, or HPS) and expand its MIDI capabilities. You can then enjoy classic games that make use of the MT-32 for their soundtracks, such as those that can be run on the AO486 core, for example. See the [[MiSTer FPGA user port connection]] page for more information.

[FluidSynth]: https://www.fluidsynth.org
[General MIDI]: https://en.wikipedia.org/wiki/General_MIDI
[MiSTer]: https://github.com/MiSTer-devel/Main_MiSTer/wiki
[Munt]: https://github.com/munt/munt
[Raspberry Pi]: https://www.raspberrypi.org/
[Roland GS]: https://en.wikipedia.org/wiki/Roland_GS
[Roland MT-32]: https://en.wikipedia.org/wiki/Roland_MT-32
