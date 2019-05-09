# Methods and Properties of Synth.System Objects
## Adding Samples to the Sample Bank
When trying to decode a sample, the system will attempt the following methods.
1. First, it will attempt to use the browser's built-in capability to decode audio files.
1. Second, if the browser cannot identify the file type as being one which it natively supports, then the synthesizer will check if it's an Amiga 8SVX / IFF file, and if it is then it'll decode it using a decoder written in JavaScript.
1. Otherwise, the synthesizer will assume it's an 8KHz mono LPCM RAW file and interpret it as such.

### Loading a Sample from a URL
````javascript
system.loadSampleFromURL(0, url, callback);
````

This loads the sample stored at the specified URL into the first position in the sample bank (assuming your `Synth.System` object is called `system`). Specifying a callback function to call when the loading process has completed is mandatory. The callback is called with three arguments.

Argument | Value
-|-
1st argument | The requested URL.
2nd argument | `true` if the sample was loaded successfully, or `false` if an error occurred.
3rd argument | An error message, if an error occurred.

### Loading Samples from a HTML Form (Input Element / FileList)
````javascript
system.loadSamplesFromHTML(0, inputElement.files, callback);
````
In this case the number specifies the position in the sample bank to place the *first uploaded sample*. It's possible to load multiple samples into adjacent positions in the sample bank in a single operation if the `<input>` tag has a `multiple` attribute.  The callback is called once for each file.

The callback has two parameters.

Argument | Value
-|-
1st argument | The original `FileList` object.
2nd argument | The index of the particular file within the `FileList`.

### Using an Existing AudioBuffer
````javascript
system.setSample(number, buffer);
````
Audio buffers are created using [`createBuffer()`](https://developer.mozilla.org/en-US/docs/Web/API/BaseAudioContext/createBuffer) or [`decodeAudioData()`](https://developer.mozilla.org/en-US/docs/Web/API/BaseAudioContext/decodeAudioData).

## Removing Samples from the Sample Bank
````javascript
system.removeSample(sampleNumber);
````

## Setting the Sampled Note
In order to reproduce the correct pitch for each note the system needs to know which note was being played on the sampled instrument when the sample was recorded. This can be set at any time after `loadSampleFromURL()` or `loadSamplesFromHTML()` is invoked (even before the callback executes).

````javascript
system.sampledNote[sampleNumber] = midiNoteNumber;
````
## Making a Sample Loop
Again, these values can be set anytime after one of the loading methods has been called.

### Turn Looping On or Off
````javascript
system.loopSample[sampleNumber] = true;
````

### Changing the Beginning or End of the Looped Portion
````javascript
system.sampleLoopStart[sampleNumber] = timeInSeconds;
system.sampleLoopEnd[sampleNumber] = time2InSeconds;
````

# Parameters of a Sound Channel
Parameter | Function
-|-
`Synth.Param.SOURCE` | Set to `Synth.Source.SAMPLE` to use a sample.
`Synth.Param.SAMPLE` | To select which sample to use by referring to its sample number.
`Synth.Param.SAMPLE_OFFSET` | To have sample playback start from a position other than the beginning of the sample.
`Synth.Param.GATE` | Set to `Synth.Gate.TRIGGER` or `Synth.Gate.RETRIGGER` to start a sample playing, `Synth.Gate.CLOSED` to fade out, or `Synth.Gate.CUT` to stop playback.
`Synth.Param.ATTACK`, `Synth.Param.DECAY`, `Synth.Param.SUSTAIN` | Often you will want to set the attack and decay times to 0 and the sustain level to 100, as the sampled sound itself will usually already contain volume fluctuations corresponding to the attack and decay periods.
