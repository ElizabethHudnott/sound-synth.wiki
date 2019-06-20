At present composing a tune requires writing an unwieldy amount of code.  Eventually I'll write both a graphical composition tool and routines for saving tunes as binary files and reloading them, in which case the code on this page will be mostly redundant because the objects will be created automatically by the forthcoming tools. Nonetheless this page should remain informative with respect to explaining the underlying concepts irrespective of the final interface.

I'll start by configuring two channels in a way that'll be useful for our short demo song.

````javascript
system.set(Synth.Param.LINE_TIME, 8, 0, Synth.ChangeType.SET, -1);
system.set(Synth.Param.WAVEFORM, Synth.Wave.CUSTOM + 0.5);
system.set(Synth.Param.WAVEFORM, Synth.Wave.TRIANGLE, 0, Synth.ChangeType.SET, 1);
````

So far nothing is new. I could have embedded these initial parameter settings into the song itself but for simplicity I've left them separate.

So far we have used:
* `set()` to set one parameter at one instant in time. Although automated parameter fades are possible we still only provide one value as the endpoint for the fade. `set()` can adjust either a single channel or all channels uniformly.
* `setParameters()` to set several parameters simultaneously at one instant in time on one channel.

We'll now look at:
* *Phrases*, which allow us to describe parameter changes across a range of different points in time, either on a single channel or applied to all channels uniformly.
* *Patterns*, which allow us to set parameters across a range of different points in time, with *different* parameter settings applied to different channels.
* *Songs*, which allow us to organize patterns into larger compositions and reuse patterns more than once.
