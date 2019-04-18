# What This Is
An attempt at doing some sound synthesis and sequencing in the browser.

Sources of inspiration:
* Commodore 64 SID chip
* The original Sound Blaster card
* ProTracker on the Amiga

This project isn't an attempt to directly emulate any of those but it does contain aspects inspired by each of them.

# Getting Started

1) Create an empty sound system.

````javascript
system = new Synth.System(audioContext);
````

2) Add one or more sound channels.

````javascript
channel1 = new Synth.SubtractiveSynthChannel(system, true);
````

The second parameter determines whether the channel pans left (`true`) or right (`false`) when stereo panning is enabled.  The idea is to create the same number of left side channels as right side channels, for example like the Amiga's 2+2 system. Panning isn't enabled on a newly created channel. It has to be activated by sending a parameter change instruction.

3) Start the system going.

````javascript
system.start();
````

4) Schedule your first parameter change.

````javascript
changes = new Map();
changes.set(Synth.Param.Gate, new Change(Synth.ChangeType.SET, Synth.Gate.TRIGGER));
channel1.setParameters(changes, 0);
````

The second argument to the `setParameters` method determines when the parameter change occurs. It's measured by the number of steps since `system.start()` was called. Each step lasts 1/50th of a second. The timer can be reset to 0 by calling `system.begin()`.

For more information see the [Parameters](Parameters) and [Change Types](Change-Types) pages.