# Native RDF

Beta 5 can draw radio-direction-finding cues directly on the vSMR display using TrackAudio's local WebSocket feed.

## Requirements

- TrackAudio is running on the same computer.
- Its local service is available at `127.0.0.1:49080/ws`.
- A transmitting callsign matches a target in the current EuroScope scene.
- The vSMR screen has the correct airport and map view.

No remote RDF server is configured in vSMR.

## Enable RDF

Enter:

~~~text
.smr rdf on
~~~

vSMR confirms **Native RDF enabled** and remembers the choice. Disable it with:

~~~text
.smr rdf off
~~~

These are the maintained Beta 5 commands; older generic vSMR/RDF alias families should not be used.

## Read the display

~~~mermaid
flowchart LR
    T[TrackAudio transmitter] --> M[Match callsign to target]
    M --> Q{Inside viewport?}
    Q -->|Yes| R[Ring around target]
    Q -->|No| B[Bearing line from view center]
~~~

- One matched transmitter produces a white cue.
- Several matched transmitters produce red cues.
- An on-screen transmitter receives a 40-pixel-diameter ring.
- An off-screen transmitter produces a line toward its projected position.

Color indicates the number of matched transmitting positions, not priority or clearance state. Treat RDF as an aid; do not infer transmitter identity from it alone.

Native RDF replaces the need for a separate RDF overlay on an **SMR radar display**. If an older RDF plug-in is installed, prevent it from creating a second overlay on the vSMR screen.

## If no cue appears

1. Enter `.smr rdf on` and check for the confirmation.
2. Confirm TrackAudio is running locally and its service is listening on port `49080`.
3. Confirm somebody is transmitting.
4. Check that the callsign matches a target visible to the current EuroScope session.
5. Check off-screen directions: the expected cue may be a bearing line instead of a ring.
6. Run `.smr diagnostics` and see [[Commands and Troubleshooting|Commands-and-Troubleshooting]] if the local feed still does not connect.
