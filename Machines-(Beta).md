Machines are a way of adding new capabilities to the synthesizer. To create and use machines you'll need to know two things.

1. How to use the Web Audio API. (See [documentation](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) and [tutorials](https://www.html5rocks.com/en/tutorials/webaudio/intro))
1. The names of the internal components of a `Channel` object and how they're wired together.

The second requirement is a problem from a software maintainability point of view. I haven't finished developing the software yet and can't guarantee that nothing will change, so machines are a bit of an experimental feature.

The main feature of the Web Audio API is that everything is created by linking together nodes. An audio signal flows into a typical node (imagine a wire plugged into an analogue effects unit) and the node does some processing and spits out the processed audio signal. Like the built-in synthesizer components, our machines can have parameters which are adjusted using a standardized interface, either in real-time or using the sequencer.

To create a machine we need to do three things.
1. Create one or more Web Audio nodes and wire them together.
1. Take the graph inside a `Channel` object and break apart two connected nodes and rewire the output of one to become the input to our machine and the output of our machine to become the new input to the other node.
1. Give our machine a `setParameters()` method that'll be called by the channel's own `setParameters()` method when our machine's parameters need to changed.

# The ChebyshevMachine Example
I built the Chebyshev machine because I wanted something that would both be suitable as a simple example to explain the general machines concept but also practical and a genuinely useful audio component rather than a contrived example. There's also a [blank template](https://github.com/ElizabethHudnott/sound-synth/blob/master/machines/blank-template.js) that doesn't do anything except provide the code outline that every machine needs.

The [`ChebyshevMachine`](https://github.com/ElizabethHudnott/sound-synth/blob/master/machines/chebyshev.js) uses a Web Audio component called a [`WaveShaperNode`](https://developer.mozilla.org/en-US/docs/Web/API/WaveShaperNode). Imagine a graph of a simple waveform with time on the x-axis and amplitude values between -1 and 1 on the y-axis. A waveshaper node uses a graph with values between -1 and 1 on the x-axis *and* values between -1 and 1 on the y-axis. At any instant in time the waveshaper looks at our input waveform's amplitude, finds the same value on the x-axis of the waveshaping graph and reads off the matching value from the y-axis of the waveshaping graph and places that value into the output waveform.  Thus, if our waveshaping graph is a straight line between (-1,-1) and (1,1) then the output signal will be the same as the input, but if you have a waveshaping graph with a curve then you can create some interesting distortion effects.
