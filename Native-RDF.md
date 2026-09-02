# Native RDF

vSMR 2.0 can draw radio-direction-finding cues directly on the vSMR display using TrackAudio's local WebSocket feed like the RDF plugin.

## Requirements

- TrackAudio is running on the same computer.
- Its local service is available at `127.0.0.1:49080/ws`.
- A transmitting callsign matches a target in the current EuroScope scene.
- The vSMR screen has the correct airport and map view.

## Enable RDF

Enter:

~~~text
.smr rdf on
~~~

vSMR confirms **Native RDF enabled** and remembers the choice. Disable it with:

~~~text
.smr rdf off
~~~

> [!WARNING]
>
> If you are useing the RDF plugin, you need to forbide it to draw on the SMR Radar Display in the Plugin-ins settings of Euroscope.