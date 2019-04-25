# Master Volume Control
The `volume` property of an instance of `Synth.System` is a [`GainNode`](https://developer.mozilla.org/en-US/docs/Web/API/GainNode) that represents a master volume control for the whole sound system.

# Note Frequencies
The frequencies (in Hz) needed to generate particular notes can be read off from the `noteFrequencies` property of a channel object, in case you need to perform raw calculations using frequency values. It's an array indexed by MIDI note number. The array can even be modified, which might be useful if you wanted to use a quarter note scale or for similar applications. You can also call the `tune()` method (for example `channel1.tune(442, 0.3)`) to retune the channel. The first parameter is the pitch to use for A4 and the second is the amount of stretched tuning to apply in semitones per note.

# Keymap
`Synth.keymap` is a [`Map`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) object which maps [`KeyboardEvent.code`](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent) values to MIDI note numbers ranging from B2 to G5. This can be used to turn the computer keyboard into a makeshift music keyboard. [See layout](https://tutorials.renoise.com/wiki/Playing_Notes_with_the_Computer_Keyboard).