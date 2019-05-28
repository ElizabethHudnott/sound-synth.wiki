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

The second argument to the `setParameters()` method determines when the parameter change occurs. It's measured by the number of steps since `system.start()` was called. Each step lasts 1/50th of a second. The timer can be reset to 0 by calling `system.begin()`. The step number can be omitted, in which case the changes are applied at the next time step that falls after the present time. When you have parameter changes scheduled at multiple times then each successive call to `setParameters()` needs to use a monotonically increasing step number (unless `system.begin()` is called).

For more information see the [Parameters](Parameters) and [Change Types](Change-Types) pages.

Should you need to then the last value set for a particular parameter can be read directly from the parameters array. For example:

````javascript
gate = channel1.parameters[Synth.Param.GATE];
````
