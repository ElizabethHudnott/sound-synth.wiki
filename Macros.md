Macros allow you to modify several parameters at once without specifying exact values for each one. Instead you set up mathematical relationships between the parameters which are maintained as you increase and decrease them as a group.

This walk-through will create a macro where the `MAX_WAVEFORM` parameter is always set one number higher than the `MIN_WAVEFORM` parameter. For example, when `MIN_WAVEFORM` is set to 0 (sine wave) then we'll automate setting `MAX_WAVEFORM` to 1 (triangle wave), and when `MIN_WAVEFORM` is set to 3 (sawtooth) then `MAX_WAVEFORM` will be set to 4 (pulse wave).

First we create an empty macro.

````javascript
waveformMacro = new Synth.Macro();
````

Our formula for the `MIN_WAVEFORM` parameter will be the identity function. When our new macro parameter is set to 0 then `MIN_WAVEFORM` will be set to 0, and when our macro is set to 1 then `MIN_WAVEFORM` will be set to 1, etc.

````javascript
waveformMacro.set(Synth.Param.MIN_WAVEFORM, Synth.MacroFunction.ID);
````

Now we need to write a formula for the `MAX_WAVEFORM`parameter.

````javascript
waveformMacro.set(Synth.Param.MAX_WAVEFORM, new Synth.MacroFunction(1, 1, 2, 1));
````

The first argument to the `Synth.MacroFunction` constructor tells us that when the macro parameter is set to 0 then `MAX_WAVEFORM` will be set to 1. The second and third arguments indicate that when the macro parameter is set to 1 then `MAX_WAVEFORM` will be set to 2. The final argument indicates that the formula used to interpolate values for `MAX_WAVFORM` for other input values. In this case it'll be a straight line between (0, 1) and (1, 2) and it'll also extrapolated beyond (1, 2). If the final argument was 2 then a quadratic curve would be used, and so on for any positive power (even non-integer ones). If the final argument were -2 then a quadratic curve would be used. The difference between positive and negative values is that the curve is concave with respect to the x-axis when the curviness parameter is greater than +1 and convex when the curviness parameter is less than -1. A curviness value of 0.5 will use a square root curve (convex). The interval -1 ≤ *curviness* ≤ 0 is particularly confusing.

We can now use our macro in a similar way to how we'd change any other parameter. Lets use a combination of saw and pulse waves.

````javascript
changes = new Map();
changes.set(Synth.Param.MACRO, new Synth.MacroChange(Synth.ChangeType.SET, waveformMacro, Synth.Wave.SAWTOOTH));
changes.set(Synth.Param.GATE, new Synth.Change(Synth.ChangeType.SET, Synth.Gate.TRIGGER));
channel1.setParameters(changes);
````
