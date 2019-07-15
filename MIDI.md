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
