The system supports basic note input using both hardware MIDI devices and a communication protocol between web pages called [WebMidiLink](https://www.g200kg.com/en/docs/webmidilink).

Presently, the following MIDI messages are supported:
* Note On (with velocity information)
* Note Off (release velocity ignored)
* All Sound Off

More message types may be supported in the future based on user feedback.

The system doesn't currently support sending output to MIDI devices and my priority isn't currently to develop such functionality.

# Requesting Access to MIDI Hardware
````javascript
promise = Midi.open();
````
This requests permission to use hardware MIDI devices. It's not required for WebMidiLink.

# Letting the User to Choose a MIDI Port
A `HTMLSelectElement` for your GUI can be obtained from the `Midi.ports` property. Each port can support up to sixteen channels and a device occupies one or more channels.

# Accessing a MIDI Port
````javascript
port = Midi.port(id);
````
The ID is normally obtained from the `value` attribute of one of the `<option>` elements enclosed within the `<select>` element obtained from `Midi.ports`. The ID for WebMidiLink is always `'WebMidiLink'`.

# Listening for MIDI Input
````javascript
port.addEventListener('synthinput', function (event) {
  const parameterMap = event.changes;
  for (let channelNumber of event.channels) {
    /* Do something with the changes.
     * E.g. call setParameters or save them into a Phrase.
     */
  }
}
````

# Stopping Listening for MIDI Input
````javascript
promise = port.close();
````
The promise resolves to the port itself. This method frees up most of the resources used by the MIDI port (everything except the configuration info and the event listeners) and makes the port available for other applications to use. Additionally you might want to call `removeEventListener()` as well.

# Reopening a MIDI Port
````javascript
promise = port.open();
````
The promise resolves to the port itself.

# Obtaining Metadata About a Port
Metadata might be available from the `name`, `manufacturer` and `version` properties. The manufacturer and version properties might be null.

# Choosing a MIDI Channel's Mode
A MIDI keyboard permits multiple keys pressed down simultaneously. There are two ways of mapping these notes to synthesizer channels.

In arpeggio mode the MIDI channel plays notes on a single synthesizer channel. If multiple keys are pressed down then the pitch switches rapidly between the different notes.

In polyphonic mode the MIDI channel is allotted one or more synthesizer channels, although to actually be polyphonic requires allocating more than one channel. Each note is played on a different synthesizer channel. If there more keys pressed down than the number of allotted synthesizer channels then a *last down* priority scheme is used. For example, if a MIDI channel is allocated two synthesizer channels and three keys are held down then the notes corresponding to the key pressed down most recently and the penultimate keypress are both played and the note corresponding to key pressed down earliest is silenced but possibly only temporarily. If the last key or the penultimate key are released then there will be two keys pressed down and two synthesizer channels available, so the note that was silenced will start playing again. Polyphonic mode is the default mode.

A single MIDI port can have up to sixteen MIDI channels. Conventionally user interfaces label them as 1 through 16 but as programmers we number them 0 to 15 in our code.

## To Use Arpeggio Mode
````javascript
port.enableArpeggio(channelNumber, true);
````

## To Revert to Polyphonic Mode
````javascript
port.enableArpeggio(channelNumber, false);
````

## Control Whether Reviving a Note Includes Retriggering
````javascript
port.retrigger[channelNumber] = true;
````
The channel number refers to the MIDI channel number. The default is not to retrigger revived notes.

# Mapping MIDI Channels to Synthesizer Channels
Each MIDI channel is mapped to zero or more synthesizer channels using the `fromChannel` and `toChannel` array properties of the MIDI port object.
````javascript
// Map MIDI channel 1 to synthesizer channels 0 and 1.
port.fromChannel[0] = 0;
port.toChannel[0] = 1;
````

If a MIDI channel's "from channel" is undefined then MIDI messages arriving on that channel are ignored. If a MIDI channel's "to channel" is undefined then it behaves as if its "to channel" were set to the same value as its "from channel". In the initial configuration the only MIDI channel mapped to a synthesizer channel is MIDI Channel 1, which has a "from channel" value of 0.

# Configuring the Gate Used for Note On Messages
````javascript
port.gate[midiChannel] = Synth.Gate.TRIGGER;
````
The default gate is `Synth.Gate.OPEN`.

# Controlling the Glide
By default notes only glide smoothly from one pitch to another (slur) when one note is revived while another is turned off. Turning on new notes causes an immediately change in pitch. This is called legato mode. If you also want new notes to glide then simply turn legato mode off.

````javascript
port.legato[midiChannel] = false;
````

You can also control the way the pitch glides.
````javascript
port.glide[midiChannel] = Synth.ChangeType.LINEAR;
````

The default method is `Synth.ChangeType.EXPONENTIAL`. Using `Synth.ChangeType.SET` will disable the glide feature entirely.

# Stopping All Sound Started by MIDI
````javascript
port.allSoundOff();
````

# Releasing MIDI Resources
## Releasing Resources for a Particular Port
````javascript
promise = port.close();
````
The promise resolves to the port itself.

## Releasing Resources for All Ports
````javascript
Midi.close();
````
In addition to closing every port this also deletes the ports' configuration data (except for WebMidiLink) and stops the system reacting to new ports being connected to the computer until `Midi.open()` is called again.

# Simulated Ports
You may wish to use the last note priority scheme for own purposes, for example if you're using the computer keyboard to input notes or if you're processing a `.mid` file.

## Create a Simulated Port
````javascript
myPort = new Midi.MidiPort(name);
````

## Add a synthinput Event Listener
Add an event listener just as you would for a real MIDI port.

## Adding a Simulated Port to the Port Selector UI
````javascript
Midi.addPort(id, myPort);
````
This step is optional.

## Send Simulated MIDI Messages
````javascript
// Send a Note On message for middle C, maximum velocity on MIDI Channel 1
bytes = [0x90, 60, 127];
timestamp = performance.now();
myPort.parseAndDispatch(bytes, timestamp);
````

The web site of the [MIDI Association](https://www.midi.org/specifications/item/table-1-summary-of-midi-message) has more information about MIDI message encoding.

## Removing a Simulated Port from the Port Selector UI
````javascript
Midi.removePort(myPort);
````
