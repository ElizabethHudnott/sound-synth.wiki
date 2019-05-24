# Master Volume Control
The `volume` property of an instance of `Synth.System` is a [`GainNode`](https://developer.mozilla.org/en-US/docs/Web/API/GainNode) that represents a master volume control for the whole sound system.

# Note Frequencies
The frequencies (in Hz) needed to generate notes can be read off from the `noteFrequencies` property of a channel object in case you need to perform raw calculations using frequency values. It's an array indexed by MIDI note number. The array can even be directly modified, which might be useful if you wanted to use a quarter note scale or for similar applications. You can also set the `a4Pitch` property of a `Synth.System` object, e.g. `system.a4Pitch = 415;` to change the system's pitch standard.

# Keymap
`Synth.keymap` is a [`Map`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) object which maps [`KeyboardEvent.code`](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent) values to MIDI note numbers ranging from B2 to G5. This can be used to turn the computer keyboard into a makeshift music keyboard. [View layout](https://tutorials.renoise.com/wiki/Playing_Notes_with_the_Computer_Keyboard).