This page contains information about techniques that manipulate a sample's raw sound data. For information about other aspects of using samples (including configuring loops) see [Sampled Instruments](Sampled-Instruments).

# Methods & Properties of Synth.Sample Objects
Some methods modify the sample "in place", that is, they overwrite the previous sample data, while others leave the original sample unchanged and return a new `Synth.Sample` object.

Category | Applies To
-|-
Modification in place | `amplify()`, `removeOffset()`, `reverse()`
Returns a new sample | `clone()`, `pingPong()`
Returns a promise resolving to a new sample | `chord()`
Returns some other value / Read-Only property | `amplitude`
Modify buffer directly / Replace buffer | `buffer`

## Increasing or Decreasing a Sample's Volume
````javascript
mySample.amplify(gain);
````
If `gain` is greater than 1 then the sample's volume is increased (using a linear scale) and if `gain` is less than 1 then the sample's volume is decreased.

## Removing DC Offset
````javascript
mySample.removeOffset();
````

## Reversing a Sample
To reverse a sample:
````javascript
mySample.reverse();
````

To create a new sample that has the sound of the original sample followed by a reversed copy:
````javascript
newSample = mySample.pingPong();
````

## Copying a Sample
````javascript
newSample = mySample.clone();
````

## Creating Chords
Because the synthesizer system has a limited number of sound channels, it's useful to be able to mix a sample with pitch shifted versions of itself so that a chord pattern can be played with a single playback instruction.  For example, to create a new sample that plays a C, E, G chord with 0.6 cents/semitone of stretched tuning:
````javascript
mySample.chord([60, 64, 67], system.getNotes(0.6)).then(function (newSample) {
  ...
});
````
It's a good idea to normalize the instrument after creating chords to prevent distorted playback.

## Finding a Sample's Peak Amplitude
````javascript
sampleAmplitude = mySample.amplitude;
````

# Methods & Properties of Synth.SampledInstrument Objects
## Reversing All of an Instrument's Samples
Simple reversal:
````javascript
myInstrument.reverse();
````

Ping pong variant:
````javascript
myInstrument.pingPong();
````

## Normalizing an Instrument's Samples
````javascript
myInstrument.normalize();
````
The instrument's samples will be amplified so that the peak amplitude (across all samples) becomes 1.
