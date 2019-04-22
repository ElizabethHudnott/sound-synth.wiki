# What This Is
An attempt at doing some sound synthesis and sequencing in the browser.

Sources of inspiration:
* Commodore 64 SID chip
* The original Sound Blaster card
* Tracker programs on the Amiga, particularly ProTracker

This project isn't an attempt to directly emulate any of these but it does contain aspects inspired by each of them.

# Requirements
The synthesizer uses Audio Worklets and `cancelAndHoldAtTime`, both of which are features currently only found in recent versions of Chrome browser (as of April 2019) although there is polyfill available for other browsers [[1](/GoogleChromeLabs/audioworklet-polyfill), [2](/the-monochord/cancelandholdattime-polyfill)].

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
let channel1 = new Synth.SubtractiveSynthChannel(system, true);
````

The second parameter determines whether the channel pans left (`true`) or right (`false`) when stereo panning is enabled.  The idea is to create the same number of left channels as right side channels, for example like the Amiga's 2+2 system. Panning isn't enabled on a newly created channel. It has to be activated by sending a parameter change instruction.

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

The second argument to the `setParameters` method determines when the parameter change occurs. It's measured by the number of steps since `system.start()` was called. Each step lasts 1/50th of a second. The timer can be reset to 0 by calling `system.begin()`. When invoking `setParameters` the step number can be omitted, in which case the changes are applied at the next time step which falls after the present time.

For more information see the [Parameters](Parameters) and [Change Types](Change-Types) pages.

Should you need to, the last value set for a particular parameter can be read directly from the parameters array. For example:

````javascript
gate = channel1.parameters[Synth.Param.GATE];
````

# Design Philosophy
Some limitations—such as 1/50th second being the smallest unit of time available and the limited panning options (left, right or centre)—are intentional and have been put there to give the system a retro feel. The underlying Web Audio API which I use to build this project doesn't impose these restrictions.