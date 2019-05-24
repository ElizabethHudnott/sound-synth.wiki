# Structure of a Sampled Instrument
The notes of a sampled instrument are created from one or more sound samples (WAV, MP3, MP4...). More than one sample is sometimes needed in order to realistically recreate a complex real world instrument. The mechanism can also be usefully abused to play samples originating from two entirely different instruments using the left and right hands on different parts of the keyboard.

# Creating a Sampled Instrument
1) Create an instance of the `SampledInstrument` class. This will act as a container for storing the samples and some common parameters.

````javascript
let myInstrument = new Synth.SampledInstrument();
````

2) Add one or more samples to the instrument. Samples can be loaded over HTTP using AJAX, recorded using the user's microphone or uploaded from a file on the user's computer.

3) Add the instrument to the synthesizer system.

````javascript
system.sampledInstruments[0] = myInstrument;
````

# Loading a Sample from a URL
````javascript
myInstrument.loadSampleFromURL(audioContext, startingNote, url, callback);
````

The `startingNote` parameter allows you to have more than one sample for a single instrument. If `startingNote` equals 69 (for instance) then notes from middle C upwards will use this sample and you can load a second sample that'll be used to play notes lower than Middle C.

`loadSampleFromURL` returns an instance of the `Synth.Sample` class. It's useful to keep a reference to it because this can be used to configure a sample loop and to perform some simple waveform editing functions.

Specifying a callback function to invoke when the loading process has completed is mandatory. The callback is called with three arguments.

Argument | Value
-|-
1st argument | The requested URL.
2nd argument | `true` if the sample was loaded successfully, or `false` if an error occurred.
3rd argument | An error message, if an error occurred.

# Loading a Sample from a HTML Form (Input Element / File object)
````javascript
myInstrument.loadSampleFromFile(audioContext, startingNote, file, callback)
````
If you have an \<input\> element on your page then an appropriate value to use for the `file` parameter of the `loadSampleFromFile()` method can be obtained by accessing the value of the input element's `.files[0]`.

The callback is invoked with a single argument, which is the `File` object originally supplied. `loadSampleFromFile` also returns an instance of the `Synth.Sample` class.

# Recording a Sample using the Computer's Microphone
## Begin Recording
````javascript
Sampler.requestPermission(constraints)
.then(function () {
	Sampler.startRecording();
});
````

The constraints parameter can be omitted or it can be an object like `{ sampleRate: 22050 }`. The names of possible constraint fields can be found using `navigator.mediaDevices.getSupportedConstraints();`. An [MDN page](https://developer.mozilla.org/en-US/docs/Web/API/Media_Streams_API/Constraints) describes the structure of the constraints object in detail.

## Obtaining the Recording
````javascript
Sampler.ondatarecorded = function (buffer) {
	const mySample = new Synth.Sample(buffer);
	const startingNote = 0;
	myInstrument.addSample(startingNote, mySample);
}
````

When recording is complete this function will be invoked. The argument is an [AudioBuffer](https://developer.mozilla.org/en-US/docs/Web/API/AudioBuffer/AudioBuffer), which must be wrapped inside an instance of `Synth.Sample` before it can be added to an instrument.

## Stopping Recording
````javascript
Sampler.stopRecording();
````

After calling this method the `Sampler.ondatarecorded` function will be invoked asynchronously.

## Letting the User Choose a Recording Device
A suitable `HTMLSelectElement` for your GUI can obtained from the `Sampler.devices` property.

## Checking if The System is Currently Recording
The `Sampler.recording` property can be used for this.

# Setting the Sampled Note
In order to reproduce the correct pitch for each note the system needs to know which note was being played on the real instrument when the sample was recorded. This can be set at any time after `loadSampleFromURL()` or `loadSampleFromFile()` is invoked (even before the callback executes).

````javascript
mySample.sampledNote = midiNoteNumber;
````

# Making a Sample Loop
## Turn Looping On or Off
````javascript
myInstrument.loop = true;
````

## Changing the Beginning or End of the Looped Portion
````javascript
mySample.loopStart = timeInSeconds;
mySample.loopEnd = time2InSeconds;
````

Again, these can be set at any time after invoking `loadSampleFromURL()` or `loadSampleFromFile()`.

# Obtaining an Array of an Instrument's Samples or Starting Notes
These are accessible from the instrument's `samples` and `startingNotes` properties respectively. However, **the `startingNotes` array should not be modified directly and the length of the `samples` array should not be changed directly.**

# Removing Samples from an Instrument
````javascript
myInstrument.removeSample(index);
````

`index` refers to the position of the sample within the instrument's `samples` array.

# Removing an Instrument from the Instrument Bank
````javascript
system.sampledInstruments[n] = undefined;
````

# Sound File Formats
When trying to decode a sample, the system will attempt the following methods.
1. First, it will attempt to use the browser's built-in capabilities to decode audio files.
1. Second, if the browser cannot identify the file type as being one which it natively supports, then the synthesizer will check if it's an Amiga 8SVX / IFF file, and if it is then it'll decode it using a decoder I've written in JavaScript.
1. Otherwise, the synthesizer will assume it's an 8KHz mono LPCM RAW file and interpret it as such.

# Parameters of a Sound Channel
Parameter | Function
-|-
`Synth.Param.SOURCE` | Set to `Synth.Source.SAMPLE` to use a sampled instrument.
`Synth.Param.SAMPLE` | To select which sampled instrument to use by referring to its instrument number.
`Synth.Param.SAMPLE_OFFSET` | To have sample playback start from a position other than the beginning of the sample.
`Synth.Param.GATE` | Set to `Synth.Gate.TRIGGER` or `Synth.Gate.RETRIGGER` to start a sample playing, `Synth.Gate.CLOSED` to fade out, or `Synth.Gate.CUT` to stop playback.
`Synth.Param.ATTACK`, `Synth.Param.DECAY`, `Synth.Param.SUSTAIN` | Often you will want to set the attack and decay times to 0 and the sustain level to 100, as the sampled sound itself will usually already contain volume fluctuations corresponding to the attack and decay periods.
