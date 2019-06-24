Macros allow you to modify several parameters at once without specifying exact values for each one. Instead you configure mathematical relationships between the parameters and these are maintained as you increase and decrease them as a group.

This walk-through will create a macro where the `MAX_WAVEFORM` parameter is always set one number higher than the `MIN_WAVEFORM` parameter. For example, when `MIN_WAVEFORM` is set to 0 (sine wave) then we'll automate setting `MAX_WAVEFORM` to 1 (triangle wave), and when `MIN_WAVEFORM` is set to 3 (sawtooth) then `MAX_WAVEFORM` will be set to 4 (pulse wave).

First we create an empty macro.

````javascript
waveformMacro = new Synth.Macro();
````

Our formula for the `MIN_WAVEFORM` parameter will be the identity function. When our new macro parameter is set to 0 then `MIN_WAVEFORM` will be set to 0 and when our macro is set to 1 then `MIN_WAVEFORM` will be set to 1, etc.

````javascript
waveformMacro.set(Synth.Param.MIN_WAVEFORM, Synth.MacroFunction.ID);
````

Now we need to write a formula for the `MAX_WAVEFORM`parameter.

````javascript
waveformMacro.set(Synth.Param.MAX_WAVEFORM, new Synth.MacroFunction(1, 1, 2, 1));
````

The first argument to the `Synth.MacroFunction` constructor tells us that when the macro parameter is set to 0 then `MAX_WAVEFORM` will be set to 1. The second and third arguments indicate that when the macro parameter is set to 1 then `MAX_WAVEFORM` will be set to 2. The final argument indicates that the formula used to interpolate values for `MAX_WAVFORM` for other input values will be a straight line between (0, 1) and (1,2), in this case `MAX_WAVEFORM = x + 1` (where x is whatever value we set our macro parameter to).