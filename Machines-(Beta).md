Machines are a way of adding new capabilities to synthesizer. To create and use machines you will need to know two things.

1. How to use the Web Audio API. (See [documentation](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) and [tutorials](https://www.html5rocks.com/en/tutorials/webaudio/intro))
1. The names of the internal components of a `Channel` object and how they are wired together.

The second one is a problem from a software maintainability point of view. I haven't finished developing the software yet and I cannot guarantee that nothing will change. This is why machines are a bit of an experimental feature.

The main feature of the Web Audio API is that everything is created by linking together nodes. An audio signal flows into a typical node (imagine a wire plugged into an analogue effects unit) and the node does some processing and spits out the processed audio signal.

To create our machine we need to do three things.
1. Create one or more Web Audio nodes and wire them together.
1. Take the graph inside a `Channel` object, break apart two connected nodes and rewire the output of one to become the input to our machine and the output of our machine as the input to the other node.
1. Give our machine a `setParameters()` method that'll be called by the channel's own `setParameters()` method when our machine's parameters need to changed.
