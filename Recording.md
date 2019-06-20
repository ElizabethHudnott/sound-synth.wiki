Sound produced by the synthesizer can be captured and turned into an audio file containing sampled sound.

# Properties of Synth.System Objects
## ondatarecorded
You should set this property to hold the callback function you want to use when new recorded data is available. The callback should have a single parameter, which is a blob object containing the audio data. You can use `URL.createObjectURL(blob)` to convert the blob into a URL you can easily use in DHTML code.

## appendRecording
When this property is set to `true` and you make multiple recordings the results will be joined together as one large sound. When this property is set to `false` then starting a new recording erases any previous ones. The default is *not* to concatenate multiple recordings.

## recordingState
A read-only property that holds one the values `'inactive'`, `'recording'` or `'paused'`.

# Methods of Synth.System Objects
## setRecordingFormat(mimeType, bitRate)
This method can in theory be used to alter the format used to encode the captured sound. However, it's not very interesting because from the popular audio formats I tried (see [`MediaRecord.isTypeSupported()`](https://developer.mozilla.org/en-US/docs/Web/API/MediaRecorder/isTypeSupported)) Chrome only supports *encoding* files in WebM format (`'audio/webm'`), although it can *decode* many other formats when they're embedded in web pages, while Firefox supports both WebM and Ogg. The `bitRate`parameter can be omitted, in which case a suitable one will be calculated automatically from the sample rate of the `AudioContext` object. Changing the recording format will halt any recording in progress and erase the data captured so far.

## startRecording()
Starts recording.

## stopRecording()
Stops recording.

## cancelRecording()
Stops recording (if recording is in progress) and erases the captured data.

## pauseRecording()
Pauses recording.

## resumeRecording()
Restarts recording after a pause. Note that pausing and resuming a recording is a different process and is implemented entirely separately from the option to append multiple recordings, although the results are ultimately the same in both cases.

## requestRecording()
Gathers the captured data together and asynchronously invokes the `ondatarecorded` callback.

