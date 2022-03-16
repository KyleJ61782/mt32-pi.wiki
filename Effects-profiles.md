As of version 0.10.0, mt32-pi allows you to configure FluidSynth's built-in gain, chorus and reverb effects, which are used in [[SoundFont mode|SoundFont synthesis]].

The [[configuration file]] can be used to configure them in two ways:

- Globally - these settings are the defaults used for all SoundFonts.
- Per-SoundFont - these settings override the global settings and are applied to individual SoundFont on a per-index basis.

## Global effects profile

The `[fluidsynth]` section of the configuration file contains the global effects settings. The default values correspond to the FluidSynth recommended defaults, and are as follows:

```ini
[fluidsynth]

gain = 0.2

reverb = on
reverb_damping = 0.0
reverb_level = 0.9
reverb_room_size = 0.2
reverb_width = 0.5

chorus = on
chorus_depth = 8.0
chorus_level = 2.0
chorus_voices = 3
chorus_speed = 0.3
```

These settings correspond to the FluidSynth-native equivalents, and so full descriptions of the [gain], [reverb] and [chorus] parameters can be found in the FluidSynth documentation.

## Per-SoundFont effects profiles

As described in the [[SoundFont Synthesis]] page, SoundFonts are referred to by a **zero-based index** after having their filenames sorted into lexicographical order (0-9, A-Z). Effects profiles use the same index to apply settings per-SoundFont.

To create a new profile, add a new section to the configuration file called `[fluidsynth.soundfont.x]`, where `x` is the index.

You can then copy some or all of the effects settings from the global profile and redefine them for this SoundFont. The global setting will be used when you don't override it.

For example, this section redefines only some of the settings for the **fourth SoundFont** in the sorted list on your SD card (remember it's a zero-based index!):

```ini
[fluidsynth.soundfont.3]

gain = 0.4
reverb_room_size = 0.7
reverb_width = 0.75
chorus_speed = 0.35
```

### GeneralUser GS

mt32-pi comes with the [GeneralUser GS] SoundFont by S. Christian Collins. The author recommends the following settings for this SoundFont:

```ini
[fluidsynth.soundfont.0]

gain = 0.2

reverb = on
reverb_damping = 0.19
reverb_level = 0.5
reverb_room_size = 0.7
reverb_width = 0.75

chorus = on
chorus_depth = 4.5
chorus_level = 0.5
chorus_voices = 3
chorus_speed = 0.35
```

> ⚠️ **Note:** mt32-pi's configuration file has these settings already defined for GeneralUser GS at index 0, as it is the only SoundFont included. However, if you add your own SoundFonts to your installation, GeneralUser GS may no longer be at index 0. Therefore, either rename your SoundFonts so that GeneralUser GS is guaranteed to be the first in the list (e.g `000 GeneralUser GS v1.511.sf2`, or edit the configuration file so that the name of the effects profile points to the correct index.

[Chorus]: https://www.fluidsynth.org/api/fluidsettings.xml#synth.chorus.active
[Gain]: https://www.fluidsynth.org/api/fluidsettings.xml#synth.gain
[GeneralUser GS]: http://schristiancollins.com/generaluser.php
[Reverb]: https://www.fluidsynth.org/api/fluidsettings.xml#synth.reverb.active
