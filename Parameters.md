# Activation
## Synth.Param.GATE
This parameter either allows sound to play or stops it from playing.

Basic Value | Meaning
-|-
`Synth.Gate.OPEN` | Plays sound continuously.
`Synth.Gate.CLOSED` | Fades to silence over the course of the amount of time specified by the `Synth.Param.RELEASE` parameter.
`Synth.Gate.TRIGGER` | Plays sound for an amount of time specified by the `Synth.Param.DURATION` parameter and then fades to silence.
`Synth.Gate.CUT` | Immediately stops sound from playing, ignoring `Synth.Param.RELEASE`.

When sampled instruments are used the meanings attached to these values are a bit different.  In this case the value of `Synth.Param.DURATION` is ignored and `Synth.Gate.TRIGGER` does not cause the envelope generator to schedule a release phase. The sampled sound stops playing either when playback reaches the end of sound sample (but not if looping is enabled!) or when a release phase is explicitly scheduled using `Synth.Gate.CLOSED` or if the note is stopped using `Synth.Gate.CUT`.

There are three further values. `Synth.Gate.MULTI_TRIGGER` and `Synth.Gate.REOPEN` are similar to `Synth.Gate.TRIGGER` and `Synth.Gate.OPEN` respectively. The difference is that `Synth.Gate.OPEN` and `Synth.Gate.TRIGGER` always fade up from silence even when there was other sound already playing, whereas `Synth.Gate.MULTI_TRIGGER` and `Synth.Gate.REOPEN` fade up (if necessary) from whatever value the volume happens to already be at.  Our final value, `Synth.Gate.MULTI_TRIGGERABLE`, isn't a valid value in itself but it can be added to either `Synth.Gate.OPEN` or `Synth.Gate.TRIGGER` to produce `Synth.Gate.REOPEN` or `Synth.Gate.MULTI_TRIGGER`.

The relationship between these different options and the stages of the AHDSR envelope (Attack, Hold, Decay, Sustain, Release) is shown below.

Value | Begins with Silence | Fades Sound In (AHD) | Fades Sound Out (Release)
-|-|-|-
`Synth.Gate.OPEN`              | Yes | Yes | No
`Synth.Gate.CLOSED`            | No  | No  | Yes
`Synth.Gate.TRIGGER`           | Yes | Yes | Yes (with oscillator) / No (with samples)
`Synth.Gate.CUT`               | Yes | No  | No
`Synth.Gate.REOPEN`            | No  | Yes | No
`Synth.Gate.MULTI_TRIGGER`     | No  | Yes | Yes (with oscillator) / No (with samples)
`Synth.Gate.MULTI_TRIGGERABLE` | No  | Yes | Depends which value you add to it

# Sound Generation
Sound is synthesized mathematically using an oscillator. The oscillator can also regulate the speed of other devices such as the noise generator. Alternatively, a recorded sound can be recreated from a sound sample (WAV, MP3, MP4...).

## Synth.Param.WAVEFORM
This parameter determines the shape of the oscillating waveform. Valid values are `Synth.Waveform.PULSE`, `Synth.Waveform.SAWTOOTH`,  `Synth.Waveform.TRIANGLE`, `Synth.Waveform.NOISE` and `Synth.Waveform.POP`. The speed of the noise is proportional to the frequency of the oscillator although the noise waveform itself does not oscillate and neither does the pop.

A combination of values can be added together (e.g. `Synth.Waveform.TRIANGLE + Synth.Waveform.SAWTOOTH`), in which case the binary bits of the individual waveforms are ANDed together.

## Synth.Param.SOURCE
This parameter switches between using the oscillator to generate sound or using sampled instruments. Normal values are `Synth.Source.OSCILLATOR` or `Synth.Source.SAMPLE`, although any value between 0 and 100 is technically possible.

## Synth.Param.PULSE_WIDTH
This parameter determines the widths of the peaks relative to the troughs when the pulse waveform is selected. Its value is a percentage and it specifies the percentage of time for which the oscillator outputs peaks. Setting the width to 50% creates a square wave.

## Synth.Param.MIN_PULSE_WIDTH and Synth.Param.MAX_PULSE_WIDTH
These are similar to the `Synth.Param.PULSE_WIDTH` parameter, but instead of using a single width and creating a chain of equal width pulses these parameters allow you to make each consecutive pulse a different width from the one that preceded it. This uses an LFO (Low Frequency Oscillator), so see the section on LFOs for further information.

## Synth.Param.SAMPLE
When using sampled instruments this parameter selects which of the available sampled instruments is played. See the [Sampled Instruments](Sampled-Instruments) page for more information about using sampled instruments.

## Synth.Param.SAMPLE_OFFSET
This parameter sets the position (in seconds) to begin playing a sample from. If you want to clip off the beginning of a sampled sound then set this parameter to a non-zero value.

## Other Parameters
Varying the pitch is discussed in a separate section about sound frequency.

# Amplitude Envelope
## Synth.Param.VELOCITY
This parameter describes the velocity at which the present note was created as a percentage of the loudest possible sound. The whole AHDSR envelope is scaled by this amount.

## Synth.Param.ATTACK
This parameter describes the instrument's attack time in milliseconds.

## Synth.Param.ATTACK_CURVE
This parameter describes the shape of the envelope during the attack stage. A value of 0.5 produces an almost linear shape (though not quite linear). A value of 3 produces a good (inverted) exponential curve. A value of 5 produces a more pronounced exponential curve, and so on.

Note that low values for the attack curve don't work well with `Synth.Gate.MULTI_TRIGGER` or `Synth.Gate.REOPEN`. A low value with one of these modes causes the attack stage to overrun its allotted time and overlap with the hold stage. In a worst case scenario (with a short hold time) a nasty pop sound can be heard.

## Synth.Param.HOLD
This parameter provides the hold time in milliseconds.

## Synth.Param.DECAY
This parameter describes the instrument's decay time in milliseconds.

## Synth.Param.DECAY_SHAPE
This parameter describes the shape of the envelope during the decay stage. Options are limited to either `ChangeType.LINEAR` or `ChangeType.EXPONENTIAL`.

## Synth.Param.SUSTAIN
This parameter describes the sustain level, as a percentage.

## Synth.Param.RELEASE
This parameter describes the release time in milliseconds.

## Synth.Param.RELEASE_SHAPE
This parameter describes the shape of the envelope during the release stage. Again, options are limited to `ChangeType.LINEAR` and `ChangeType.EXPONENTIAL`.

## Synth.Param.DURATION
This parameter describes the amount of time in milliseconds between the onset of a note and the beginning of its release phase when using the `Synth.Gate.TRIGGER` or `Synth.Gate.MULTI_TRIGGER` settings. The duration parameter is ignored when using sampled instruments. Zero, meaning "auto", can be used as a special value to indicate that the real duration should be calculated as the sum of the lengths of the attack, hold and decay stages (i.e. no sustain time is used). An alternative method of controlling a note's duration is to schedule two separate parameter changes, one that sets the `Synth.Param.GATE` parameter to `Synth.Gate.OPEN` and another that sets it to `Synth.Gate.CLOSED`.

# Frequency
## Synth.Param.FREQUENCY
This parameter controls the frequency of the oscillator, in Hertz.

## Synth.Param.NOTES
This parameter also controls the frequency of the oscillator but this time expressed as an array of [MIDI note numbers](http://www.inspiredacoustics.com/en/MIDI_note_numbers_and_center_frequencies). If the array contains more than one number then a broken chord is played. See the sequencing section for more information about playing chords.

## Synth.Param.DETUNE
This parameter can be used to detune the oscillator (or a sampled instrument) by an amount expressed in cents (100ths of a semitone).

# Vibrato
Vibrato continuously varies the pitch up and and down around a central note. The central note is adjusted by setting one of the frequency parameters previously described. Vibrato is an example of [modulation](https://en.wikipedia.org/wiki/Modulation), which is using one waveform to vary another.  It's also an application of a Low Frequency Oscillator (LFO) because the pitch only varies slowly.  The maximum frequency supported by the synthesizer for LFOs is 20Hz, so the fastest vibrato possible is 20 oscillations per second.

## Synth.Param.VIBRATO_EXTENT
The difference between the highest frequency and the lowest frequency, in cents.

## Synth.Param.VIBRATO_LFO
This parameter specifies which LFO to use to generate the vibrato effect (number 1, 2 or 3).

# LFOs
These control effects like vibrato, tremolo, pulse width modulation, and so on.

## Synth.Param.LFO1_WAVEFORM
The shape of the curve to use: `'sine'`, `'square'`, `'sawtooth'` or `'triangle'`. Using `'square'` means the thing you're modifying (such as pitch in the case of vibrato) alternates between exactly two values, whereas `'sine'` causes a smooth variation between the minimum and maximum values. `'sawtooth'` and `'triangle'` create slightly jittery transitions.

## Synth.Param.LFO1_RATE
This parameter controls the speed of the variations, in Hertz. The maximum value is 20Hz.

## Synth.Param.LFO1_GAIN
This parameter controls the amplitude (or extent) of the effect(s) driven by the LFO. Each effect has it's own individual controls for this purpose so it's rarely necessary to fine tune the value of this parameter, although it can be a handy way to adjust several different effects simultaneously. A value of -100 is particularly useful though because it causes the shape of the LFO's waveform to become inverted.

## Synth.Param.LFO1_FADE
This parameter accepts one of the two values: `Synth.Direction.UP` or `Synth.Direction.DOWN`. Each time a note is struck the sound can either begin without any effect added (vibrato, tremolo, etc.), with the intensity of the effect fading in gradually over time, or alternatively the sound can begin with the maximum amount of effect and the intensity decreasing over time.  By setting both the `Synth.Param.LFO1_DELAY` and `Synth.Param.LFO1_ATTACK` parameters to 0 it's also possible to have a consistent, fixed amount of effect.

## Synth.Param.LFO1_DELAY
This parameter controls the amount of time before the effect starts to fade in or fade out.

## Synth.Param.LFO1_ATTACK
This parameter controls the amount of time the effect takes to fade in or fade out.

## Synth.Param.LFO1_RATE_MOD
This parameter allows the rate to fade in (or fade out) in addition to the intensity of the effect. A value of 1 disables this feature and keeps the rate fixed at the rate specified by the `Synth.Param.LFO1_RATE` parameter. A value of 0.5 means that the rate begins at half the rate specified by the `Synth.Param.LFO1_RATE` parameter and increases to the full rate when the fade in is complete (or ends at half the rate in fade out mode).

## Synth.Param.LFO1_RETRIGGER
This parameter takes the value 1 (enabled) or 0 (disabled). Retrigger causes the low frequency oscillator to restart from the beginning of its waveform each time a note is struck. For example, if the LFO is wired to produce a vibrato effect using a sine wave as the LFO's waveform and retrigger is enabled then each note starts at the pitch you'd expect it to normally be tuned to because sin(0)=0, so the LFO doesn't initially cause any deviation in pitch. With retrigger turned off then depending on exactly when the note is struck the LFO's sin(x) function could output any value between -1 and 1, which will then be scaled using the value of the `Synth.Param.VIBRATO_EXTENT`, which could be quite a big variation in pitch depending on how your vibrato is set, which is pitch variation we want to have to achieve the effect, but it can sound a bit weird without the retrigger option enabled.

Because of the simplistic way I've implemented it, the retrigger option comes with some limitations.
- Retrigger mode doesn't work if the LFO's frequency is set below 1Hz.
- Retrigger mode and the `Synth.Param.LFO1_RATE_MOD` parameter can't be used simultaneously. Enabling retrigger mode will reset `Synth.Param.LFO1_RATE_MOD` to 1.
- Requests to change the value of `Synth.Param.LFO1_RATE` will be delayed slightly when retrigger mode is enabled. The change won't take place until the next time the LFO's output value reaches 0.
- Requests to change the value of `Synth.Param.LFO1_RATE` using `Synth.ChangeType.LINEAR` or `Synth.ChangeType.EXPONENTIAL` will use `Synth.ChangeType.SET` instead when retrigger mode is enabled.

# Amplitude
## Synth.Param.VOLUME
The channel's overall volume, expressed as a percentage.

## Synth.Param.TREMOLO_DEPTH
Tremolo is similar to vibrato except that it varies volume rather than frequency. The amount (or depth) of tremolo effect to apply ranges from 0, which is no variation in volume, to 100, which varies the volume up and down between complete silence and the maximum level set by the `Synth.Param.VOLUME` parameter.

## Other Parameters
See also the Amplitude Envelope section, in particular the `Synth.Param.VELOCITY` parameter, which functions somewhat like a second volume control.

# Filter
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

## Synth.Param.RING_MOD
This parameter controls how much this channel is effected by ring modulation with a signal coming from another channel. On a scale of 0 (no ring modulation) to 100 (classic ring modulation).

## Synth.Param.SYNC
The parameter, which has a value of 0 or 1, enables or disables hard sync.

# Sequencing

## Synth.Param.LOOP_START
Setting this parameter marks the starting point of a loop.  The value the parameter is set to isn't important and if you wish you can use `Synth.Change.MARK` instead of creating a new instance of the `Synth.Change` class. Loops only work when the parameter changes are executed inside a `Pattern` and the loop parameters must be set in the pattern's master column.

## Synth.Param.LOOPS
This parameter causes the sequencer to repeat a piece of the current pattern between a previous row where the `Synth.Param.LOOP_START` parameter was set (or the beginning if it wasn't set) and the current row.  The value of the parameter determines the number of repetitions.