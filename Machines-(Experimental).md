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
I built the Chebyshev machine because I wanted something suitable as an example to explain the machines concept but also practical and genuinely useful as an audio component because I didn't want this tutorial to use a contrived example. There's also a [blank template](https://github.com/ElizabethHudnott/sound-synth/blob/master/machines/blank-template.js) that doesn't do anything except provide the code outline that every machine needs.

[`ChebyshevMachine`](https://github.com/ElizabethHudnott/sound-synth/blob/master/machines/chebyshev.js) uses a Web Audio component called a [`WaveShaperNode`](https://developer.mozilla.org/en-US/docs/Web/API/WaveShaperNode). Imagine a graph of a simple waveform with time on the x-axis and amplitude values between -1 and 1 on the y-axis. A waveshaper node uses a graph with values between -1 and 1 on the x-axis *and* values between -1 and 1 on the y-axis. At any instant in time the waveshaper looks at our input waveform's amplitude, finds the same value on the x-axis of the waveshaping graph and reads off the matching value from the y-axis of the waveshaping graph and places that value into the output waveform.  Thus, if our waveshaping graph is a straight line between (-1,-1) and (1,1) then the output signal will be the same as the input, but if you have a waveshaping graph with a curve then you can create some interesting distortion effects.

The Chebyshev polynomials of the first kind (the kind that we're concerned with) are defined by:

*T₁(x) = x*

*T₂(x) = 2x² - 1*

*Tₙ(x) = 2xTₙ₋₁(x) - Tₙ₋₂(x)*

If we were to configure a `WaveShaperNode` to model *T₂* then the output waveform would have twice the frequency of the input waveform.

Now consider:

*f(x) = w₁T₁(x) + w₂T₂(x) + ... + * w₁₀T₁₀(x)*

By changing these weightings we can generate an output waveform that contains any mixture of the first ten harmonics of the input waveform. This gives us a rich library of sounds we can generate even when the input signal is a simple waveform like a sine wave. A feature the different possible weightings share though is that a smooth input waveform will generate a smooth output waveform. Therefore I've also incorporated a simple overdrive and hard limiting effect into `ChebyshevMachine` that'll square off the top and/or bottom of the output waveform if you want to.

````javascript
class ChebyshevMachine extends Machine {
	static Param = Synth.enumFromArray([
		'HARMONIC_1',	// Weighting of T1(x)
		'HARMONIC_2',	// Weighting of T2(x)
		'HARMONIC_3',	// Weighting of T3(x)
		'HARMONIC_4',	// Weighting of T4(x)
		'HARMONIC_5',	// Weighting of T5(x)
		'HARMONIC_6',	// Weighting of T6(x)
		'HARMONIC_7',	// Weighting of T7(x)
		'HARMONIC_8',	// Weighting of T8(x)
		'HARMONIC_9',	// Weighting of T9(x)
		'HARMONIC_10',	// Weighting of T10(x)
		'ODD',		// Odd harmonics are multiplied by this amount
		'EVEN',		// Even harmonics are multiplied by this amount
		'SLOPE',	// Higher harmonics are reduced when this parameter is less than one.
		'DRIVE',	// Non-negative number. Zero is no distortion.
		'OFFSET',	// Amount of offset to add as a proportion of the amount of drive.
		'ACCURACY',	// Affects the number of linear segments in the waveshaping graph.
	]);

	...

}
````

The `ODD`, `EVEN` and `SLOPE` parameters change aspects of the sound that are also modelled by other parameters. For instance, the `ODD` parameter lets us increase or decrease the magnitudes of all of the odd harmonics with a single parameter change rather than having to alter the first, third, fifth, seventh and ninth harmonics separately.

To model our *f(x)* function we have to provide our `WaveShaperNode` with the values of *f(x)* at a number of equally spaced values of *x* between -1 and 1. The Web Audio API will infer a waveshaping graph by performing linear interpolation between these points. We'll need to generate a few hundred points to get a good approximation to the real *f(x)* curve. The `ChebyshevMachine.Param.ACCURACY` parameter will let the user of our machine change the number sample points used so they can trade off increased accuracy versus quicker recalculation of the waveshaping graph when a parameter's changed.

````javascript
constructor(audioContext) {
	// Call the superclass constructor, passing it initial values for each of the
	// machine's parameters.
	super([
		1,	// Amount of 1st harmonic. Default to no distortion.
		0,	// Amount of 2nd harmonic. Default to no distortion.
		0,	// Amount of 3rd harmonic. Default to no distortion.
		0,	// Amount of 4th harmonic. Default to no distortion.
		0,	// Amount of 5th harmonic. Default to no distortion.
		0,	// Amount of 6th harmonic. Default to no distortion.
		0,	// Amount of 7th harmonic. Default to no distortion.
		0,	// Amount of 8th harmonic. Default to no distortion.
		0,	// Amount of 9th harmonic. Default to no distortion.
		0,	// Amount of 10th harmonic. Default to no distortion.
		1,	// Don't modify odd harmonic weightings.
		1,	// Don't modify even harmonic weightings.
		1,	// No slope. Don't modify harmonic weightings.
		0,	// No drive
		0,	// No offset
		23,	// Default accuracy (280 points)
	]);

	// Here we create the machine's internal components using the Web Audio API.
	// In this case we just need a single a WaveShaperNode.
	const shaper = audioContext.createWaveShaper();
	this.shaper = shaper;

	// Connecting a node to this machine will connect that node to each of these
	// internal destinations.
	this.inputs = [shaper];

	// Connecting this machine to an external destination will connect each of these
	// internal nodes to the external destination.
	this.outputs = [shaper];
}
````
