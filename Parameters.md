# Activation
## Synth.Param.GATE
This parameter either allows sound to play or stops it from playing.

Value | Meaning
-|-
`Synth.Gate.OPEN` | Plays sound continuously.
`Synth.Gate.CLOSED` | Fades to silence over the course of the amount of time specified by the `Synth.Param.RELEASE` parameter.
`Synth.Gate.TRIGGER` | Plays sound for an amount of time specified by the `Synth.Param.DURATION` parameter and then fades to silence.
`Synth.Gate.CUT` | Immediately stops sound from playing, ignoring `Synth.Param.RELEASE`.

When sampled sounds are used the meanings attached to these values are a bit different.  In this case the value of `Synth.Param.DURATION` is ignored and `Synth.Gate.TRIGGER` does not cause the envelope generator to schedule a release phase. The sampled sound stops either when playback reaches the end of sound sample (but not if looping is enabled!) or when a release phase is explicitly scheduled using `Synth.Gate.CLOSED`, or if the note is stopped using `Synth.Gate.CUT`.

# Sound Generation
Sound is synthesized mathematically using an oscillator. The oscillator can also regulate the speed of other devices such as the noise generator. Alternatively, a recorded sound can be recreated from a sound sample (WAV, MP3, MP4...).

## Synth.Param.WAVEFORM
This parameter determines the shape of the oscillating waveform. Valid values are `Synth.Waveform.PULSE`, `Synth.Waveform.SAWTOOTH`,  `Synth.Waveform.TRIANGLE`, `Synth.Waveform.NOISE` and `Synth.Waveform.POP`. The speed of the white noise is proportional to the frequency of the oscillator although the noise waveform itself does not oscillate and neither does the pop.

A combination of values can be added together (e.g. `Synth.Waveform.TRIANGLE + Synth.Waveform.SAWTOOTH`), in which case the binary bits of the individual waveforms are ANDed together.

## Synth.Param.SOURCE
This parameter switches between using the oscillator generate the sound versus using sampled sounds. Normal values are `Synth.Source.OSCILLATOR` or `Synth.Source.SAMPLE`, although any value between 0 and 100 is technically possible.

## Synth.Param.PULSE_WIDTH
This parameter determines the widths of the peaks relative to the troughs when the pulse waveform is selected. Its value is a percentage and it specifies the percentage of time for which the oscillator outputs peaks.

## Synth.Param.SAMPLE
When using sampled sounds this parameter selects which of the available sampled sounds is played. See the [Sampled Sounds](Sampled-Sounds) page for more information about using sampled sounds.

## Synth.Param.SAMPLE_OFFSET
This parameter sets the position (in seconds) to begin playing a sample from. If you want to clip off the beginning of a sampled sound then set this parameter to a non-zero value.

## Other Parameters
Varying the pitch is discussed in a separate section about sound frequency.

# Amplitude Envelope
## Synth.Param.DELAY
This parameter gives the delay time in milliseconds. Any sound previously playing will fade out during this period.

## Synth.Param.VELOCITY
This parameter describes the velocity with which the present note was created as a percentage of the loudest possible sound. The whole ADSR envelope is scaled by this amount.

## Synth.Param.ATTACK
This parameter describes the instrument's attack time in milliseconds.

## Synth.Param.HOLD
This parameter provides the hold time in milliseconds.

## Synth.Param.DECAY
This parameter describes the instrument's decay time in milliseconds.

## Synth.Param.SUSTAIN
This parameter describes the sustain level, as a percentage.

## Synth.Param.RELEASE
This parameter describes the release time in milliseconds.

## Synth.Param.DURATION
This parameter describes the amount of time in milliseconds between the onset of a note and the beginning of its release phase when using the `Synth.Gate.TRIGGER` setting. This parameter is ignored when using sampled sounds.

# Frequency
## Synth.Param.FREQUENCY
This parameter controls the frequency of the oscillator, in Hertz.

## Synth.Param.NOTES
This parameter also controls the frequency of the oscillator but this time expressed as an array of [MIDI note numbers](http://www.inspiredacoustics.com/en/MIDI_note_numbers_and_center_frequencies). If the array contains more than one number then a broken chord is played. See the sequencing section for more information about playing chords.

## Synth.Param.DETUNE
This parameter can be used to detune the oscillator (or a sampled sound) by an amount expressed in cents (100ths of a semitone).

# Vibrato
Vibrato continuously varies the pitch up and and down around a central note. The central note is adjusted by setting one or more of the frequency parameters described above. Vibrato is an example of [modulation](https://en.wikipedia.org/wiki/Modulation), which is using one waveform to vary another.  It's also an application of a Low Frequency Oscillator (LFO) because the pitch only varies slowly.  The maximum frequency supported by the synthesizer for LFOs is 25Hz, so the fastest vibrato possible is 25 oscillations per second.

## Synth.Param.VIBRATO_WAVEFORM
The shape of the modulator waveform. Valid values are `'sine'`, `'square'`, `'sawtooth'` and `'triangle'`.

## Synth.Param.VIBRATO_RATE
The speed of the pitch oscillations, in Hertz.

## Synth.Param.VIBRATO_EXTENT
The difference between the highest frequency and the lowest frequency, in cents.

# Amplitude
## Synth.Param.VOLUME
The channel's overall volume, expressed as a percentage.

## Synth.Param.TREMOLO_WAVEFORM and Synth.Param.TREMOLO_RATE
Tremolo is similar to vibrato except that it varies volume rather than frequency. These two parameters work in the same way as their vibrato equivalents.

## Synth.Param.TREMOLO_AMOUNT
The amount of tremolo effect to apply, ranging from 0, which is no variation in volume, to 100, which varies the volume up and down between complete silence and the maximum volume set by the `Synth.Param.VOLUME` parameter.

## Other Parameters
See also the Amplitude Envelope section, in particular the `Synth.Param.VELOCITY` parameter, which functions somewhat like a second volume control.

# Filter
## Synth.Param.FILTERED_AMOUNT
This parameter controls the proportion of the signal which passes through the filter. A value of 0 means the whole signal bypasses the filter and the filter is rendered ineffective. A value of 100 means all of the signal passes through the filter.

## Synth.Param.FILTER_TYPE
This parameter controls what kind of operation the filter performs.  The filter's frequency is controlled by the `Synth.Param.FILTER_FREQUENCY` parameter.

Value | Meaning
-|-
`'lowpass'` |
`'highpass'` |
`'bandpass'` | 
`'notch'` |
`'allpass'` |
`'lowshelf'` |
`'highshelf'` |
`'peaking'` |

# Spatial
## Synth.Param.PAN
This parameter positions the instrument spatially, ranging from -100 (hard left) to 0 (central) to +100 (hard right).

# Inter-Channel Effects
To use these effects first requires connecting one channel to another.

````javascript
channel2.connect(channel1);
````
Allows `channel2` to act as a ring modulator for `channel1` and allows `channel1` to hard sync to `channel2` when the relevant parameters are adjusted.

## Synth.Param.RING_MODULATION
This parameter controls how much this channel is effected by ring modulation by a signal coming from another channel. On a scale of 0 (no ring modulation) to 100 (classic ring modulation).

## Synth.Param.SYNC
The parameter, which has a value of 0 or 1, enables or disables hard sync.
