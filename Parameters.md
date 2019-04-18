# Activation
## Synth.Param.GATE
This parameter either allows sound to play or stops it from playing.

Value | Meaning
-|-
`Synth.Gate.OPEN` | Plays sound continuously.
`Synth.Gate.CLOSED` | Fades to silence at the rate specified by the `Synth.Param.RELEASE` parameter.
`Synth.Gate.TRIGGER` | Plays sound for the amount of time specified by the `Synth.Param.DURATION` parameter and then fades to silence.
`Synth.Gate.RETRIGGER` | Similar to `Synth.Gate.TRIGGER` but silences any previously playing sound first.
`Synth.Gate.CUT` | Immediately stops sound from playing, ignoring `Synth.Param.RELEASE`.

# Sound Generation
Sound is generated using an oscillator. The oscillator can also be used to regulate the speed of two other original sound sources, the **pulse width modulator (PWM)** and the **noise generator**. The final sound can be derived from any combination of these sources.

## Synth.Param.WAVEFORM
This parameter determines the shape of the oscillating waveform. Valid values are `'sine'`, `'square'`, `'sawtooth'` or `'triangle'`.
