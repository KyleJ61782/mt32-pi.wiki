One peculiarity of the MT-32 is that by default, on power-up it is set to receive on MIDI **channels 2-10**. Most modern MIDI equipment, including controller keyboards, will transmit and receive on **channel 1** by default.

## Standard channel assignment

The MT-32 has 8 regular "parts", and one rhythm part. By default, these are assigned as follows:

<table>
	<tr>
		<td><b>Part</b></td>
		<td>1</td>
		<td>2</td>
		<td>3</td>
		<td>4</td>
		<td>5</td>
		<td>6</td>
		<td>7</td>
		<td>8</td>
		<td>Rhythm</td>
	</tr>
	<tr>
		<td><b>MIDI channel</b></td>
		<td>2</td>
		<td>3</td>
		<td>4</td>
		<td>5</td>
		<td>6</td>
		<td>7</td>
		<td>8</td>
		<td>9</td>
		<td>10</td>
	</tr>
</table>

## Alternate channel assignment

On a real MT-32, there is a button combination that can reassign the MIDI channels:

- Hold down the Master Volume button and press Part button 5.
- Press Part button 1.

This will result in a more natural channel assignment:

<table>
	<tr>
		<td><b>Part</b></td>
		<td>1</td>
		<td>2</td>
		<td>3</td>
		<td>4</td>
		<td>5</td>
		<td>6</td>
		<td>7</td>
		<td>8</td>
		<td>Rhythm</td>
	</tr>
	<tr>
		<td><b>MIDI channel</b></td>
		<td>1</td>
		<td>2</td>
		<td>3</td>
		<td>4</td>
		<td>5</td>
		<td>6</td>
		<td>7</td>
		<td>8</td>
		<td>10</td>
	</tr>
</table>

If the MT-32 is powered off, the channels revert back to the standard assignment.

## Reassigning channels with `mt32-pi`

`mt32-pi` does not currently support control panel buttons, so you cannot use the shortcut described above just yet, although [this is planned](/dwhinham/mt32-pi/issues/16).

As of version 0.6.0, `mt32-pi` allows you to change the default channel assignment used on startup - see the `midi_channels` option in the config file.

As an alternative, you can use a PC to send the emulated MT-32 a special SysEx command to reassign the channels at runtime.

### Using a SysEx tool that can send .SYX files

The following files can be used to set the channel assignments as described above:

- [mt32_standard_channels.syx](sysex/mt32_standard_channels.syx) - set default channel assignment.
- [mt32_alternate_channels.syx](sysex/mt32_alternate_channels.syx) - set alternate channel assignment.

Examples of software that can handle .SYX files:

- **MS-DOS:** [MIDI Data Filer], [DUMP]
- **Windows:** [MIDI-OX], [SendSX]
- **Linux:** [amidi]

### Using a SysEx tool that allows direct input

Some tools allow you to directly type or paste in a SysEx command to send. The byte sequences you need to send are:

- `F0 41 10 16 12 10 00 0D 01 02 03 04 05 06 07 08 09 36 F7` - set default channel assignment.
- `F0 41 10 16 12 10 00 0D 00 01 02 03 04 05 06 07 09 3E F7` - set alternate channel assignment.

Examples of software that can be used to send strings of bytes:

- **Windows:** [Pocket MIDI], [MIDI-OX], [SendSX]
- **Linux:** [amidi]

[amidi]: https://linux.die.net/man/1/amidi
[DUMP]: http://www.midimusicadventures.com/queststudios/mt32-resource/utilities/
[MIDI Data Filer]: http://www.hitsquad.com/smm/programs/MIDI_Data_Filer/
[MIDI-OX]: http://www.midiox.com/
[Pocket MIDI]: https://www.morson.jp/pocketmidi-webpage/
[SendSX]: https://www.bome.com/products/sendsx
