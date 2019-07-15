The system supports basic note input using both hardware MIDI devices and a communication protocol between web pages called [WebMidiLink](https://www.g200kg.com/en/docs/webmidilink).

Presently, the following MIDI messages are supported:
* Note On (with velocity information)
* Note Off (release velocity ignored)
* All Sound Off

More message types may be supported in the future based on user feedback. The system doesn't currently support sending output to MIDI devices and my priority isn't currently to develop such functionality.

# Requesting Access to MIDI
````javascript
promise = Midi.open();
````
This requests permission to use hardware MIDI devices. It's not required for WebMidiLink.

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
This also stops the system reacting to new ports being connected to the computer.
