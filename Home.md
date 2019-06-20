# What This Is
This project is an attempt at doing some sound synthesis and sequencing in the browser. I'm not a musician or all that knowledgeable about synthesizers. I just love programming, math, learning new things, using modern browser APIs and creative exploration of new topics.

Some sources of inspiration:
* The Commodore 64 SID chip
* The original Sound Blaster card
* Tracker programs on the Amiga and other platforms

This project isn't an attempt to directly emulate any of these but it will contain aspects inspired by each of them. The new software hopes to become a modern refresh of the tracker concept and specifically targets the capabilities of browsers and the web.

# Requirements
The synthesizer uses Audio Worklets and `cancelAndHoldAtTime()`, both of which are features only found in recent versions of Chrome browser (as of April 2019) although there is polyfill available for other browsers [[1](/GoogleChromeLabs/audioworklet-polyfill), [2](/the-monochord/cancelandholdattime-polyfill)].

A development server is also required because Audio Worklets can't be loaded from file:// URLs.

# Getting Started

1) Create an empty sound system.

````javascript
let audioContext = new AudioContext();
let system = new Synth.System(audioContext, callback);
````
The code for steps 2–4 should be placed inside your callback function to ensure everything is loaded before you create a sound channel.

2) Add one or more sound channels.

````javascript
let channel1 = new Synth.SubtractiveSynthChannel(system);
````

3) Start the system going.

````javascript
system.start();
````

4) Schedule your first parameter change.

````javascript
let changes = new Map();
changes.set(Synth.Param.Gate, new Synth.Change(Synth.ChangeType.SET, Synth.Gate.TRIGGER));
channel1.setParameters(changes, 0);
````

The second argument to the `setParameters()` method determines when the parameter change occurs. It's measured by the number of steps since `system.start()` was called. Each step lasts 1/50th of a second. The timer can be reset to 0 by calling `system.begin()`. The step number can be omitted, in which case the changes are applied almost immediately. When you have parameter changes scheduled at multiple times then each successive call to `setParameters()` should use a higher step number than the previous one (unless `system.begin()` is called). I don't officially support scheduling changes out of order.

For more information see the [Parameters](Parameters) and [Change Types](Change-Types) pages.

Should you need to then the last value set for a particular parameter can be read directly from the parameters array. For example:

````javascript
gate = channel1.parameters[Synth.Param.GATE];
````

## Simplified Syntax
If you only need to change one parameter at a time then an alternative, simpler syntax is available.

````javascript
system.set(Synth.Param.GATE, Synth.Gate.TRIGGER);
````
If you need a change that doesn't happen immediately then add a delay value, measured in steps.

````javascript
system.set(Synth.Param.GATE, Synth.Gate.TRIGGER, 100); // 2 second delay
````
Note that this parameter specifies the time relative to the current time, whereas `setParameters()` interprets times relative to some Time 0.

If you want to fade the change in gradually then add a [change type](Change-Types).

````javascript
system.set(Synth.Param.VOLUME, 0, 100, Synth.ChangeType.LINEAR); // 2 second fade out
````

By default, the `set()` method alters the first channel. To affect a different channel, add a channel number. Channels are numbered from zero.

````javascript
system.set(Synth.Param.VOLUME, 0, 100, Synth.ChangeType.LINEAR, 1); // 2 second fade out on the 2nd channel
````

`set()` also accepts the special value `-1` in place of a channel number, which applies the change to all channels.
