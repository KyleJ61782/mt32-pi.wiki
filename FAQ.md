**Q:** _**Why would I want to use mt32-pi instead of just running Munt and/or FluidSynth on Linux?**_  
**A:** With mt32-pi's baremetal implementation, you get a more "appliance-like" experience: extremely fast startup times, simple configuration, and more predictable behavior. mt32-pi tries to do one job well; a single, cohesive piece of software that is completely dedicated to the task. With a baremetal project, the software has full control over the hardware and doesn't need to compete with other tasks for resources. This gives us very low audio latency, which matters a lot if you are a musician! It is also often difficult for non-experts to persuade Linux and its various audio stacks (i.e. ALSA, PulseAudio, JACK) to work reliably together and with low latency, especially on the Raspberry Pi. mt32-pi has direct access to the audio hardware, so we don't have to worry about these issues. If none of this sounds appealing, this project may not be for you.

**Q:** _**Why would I want to use mt32-pi with a MiSTer? Can't I just run Munt and FluidSynth on the built-in ARM CPU (HPS)?**_  
**A:** The Hard Processor System (HPS) in the DE-10 Nano is a dual-core ARM Cortex-A9 CPU that is clocked at 800MHz. Only one core is available to user tasks. Whilst this is more than enough power to perform MiSTer's "house-keeping" duties (bridging USB I/O to the FPGA core, running SSH/FTP/Samba services etc.), there are simply not enough clock cycles to run Munt's MT-32 emulation properly, resulting in stutters/audio distortion. No amount of compiler optimizations can replace the missing ~400MHz Munt needs to run correctly. FluidSynth **can** be used on the HPS fairly well, but only with basic SoundFonts. If you try to use a high-quality SoundFont that uses lots of real-time effects such as GeneralUser GS, FluidSynth will also bring the HPS to its knees very quickly. The HPS was not designed to do heavy-lifting, so there is a limit to what can be expected of it. Adding mt32-pi to your MiSTer lets you benefit from uncompromised MT-32 emulation and SoundFont-based synthesis.

**Q:** _**I'm trying to play sounds on mt32-pi in MT-32 mode using my MIDI keyboard controller but I'm not hearing anything - what's wrong?**_  
**A:** Your keyboard is probably sending note data on **channel 1**, but by default, on power-up the MT-32 is set to receive on MIDI **channels 2-10**. Check your keyboard's documentation to see if you can change the transmit channel. If this isn't possible, [[see this wiki page|MIDI channel assignment]] for more information on how to reassign the emulated MT-32's channels.

**Q:** _**I'm getting sound distortion and/or the power LED on my Raspberry Pi is blinking - why?**_  
**A:** It's possible that the Pi is not receiving enough power. When an undervoltage situation is detected, the Pi's firmware can throttle the CPU, causing sound distortion (buffer underruns). Try swapping the USB cable being used to power the Pi, or try another power supply. Check the [Raspberry Pi power supply page] for recommended power supply specifications.

**Q:** _**I'm using a MiSTer interface PCB with a USB A-A cable and the OLED display is scrambled/the OSD controls don't work/audio is distorted - what's wrong?**_  
**A:** Your cable is probably too long and the I²C and/or I²S signals are being degraded. Please try a short cable as explained [[in this section of the MiSTer wiki page|MiSTer FPGA user port connection#-important-cabling-considerations]].

**Q:** _**Why don't I see any video output on my HDMI-connected monitor or television? Has the Pi has failed to boot?**_  
**A:** This is completely normal - mt32-pi is designed to run headless and therefore there is no video output. For troubleshooting purposes, it's possible to compile mt32-pi with HDMI debug logs enabled, but these builds will hang on a Raspberry Pi 4 if **no** HDMI display is attached due to a quirk of the Pi 4 and Circle. Hence, for regular use, video output is disabled.

**Q:** _**What does the Japanese writing say in the logo?**_  
**A:** It says 「ベアメタルシンセサイザーシステム」, which reads as "beametaru shinsesaizā shisutemu", or "baremetal synthesizer system" in English.

**Q:** _**What happened to the old mt32-pi project that was based on a minimal Linux distro built with Buildroot?**_  
**A:** That's been archived in the [`old-buildroot`](https://github.com/dwhinham/mt32-pi/tree/old-buildroot) branch.

[Raspberry Pi power supply page]: https://www.raspberrypi.org/documentation/hardware/raspberrypi/power/README.md
