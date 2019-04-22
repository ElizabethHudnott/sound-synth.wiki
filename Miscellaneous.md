# Master Volume Control
The `volume` property of an instance of `Synth.System` is a [`GainNode`](https://developer.mozilla.org/en-US/docs/Web/API/GainNode) that represents a master volume control for the whole sound system.

# Synth.noteFrequencies
The frequencies (in Hz) needed to generate particular notes (indexed by MIDI note number) can be read off from this array, in case you need to perform some raw calculations using frequency values. This array can even be modified, which might be useful if you wanted to use a quarter note scale or for similar applications.

# Retrigger Delay
The `retriggerDelay` property of an instance of `Synth.System` controls how quickly the volume of any existing sound fades to silence just before a note is retriggered. Ideally this would be set at zero to produce the punchiest retriggers possible but unfortunately such rapid changes in volume can produce nasty popping sounds. The default value used is 0.002s. Increase or decrease it according to your aesthetic preference.