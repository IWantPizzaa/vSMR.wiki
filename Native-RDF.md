# Native RDF

Beta 5 can draw radio-direction-finding cues directly on the vSMR radar display using TrackAudio's local WebSocket feed.

## Prerequisites

- TrackAudio is installed and running on the same computer.
- Its local WebSocket service is available at <code>127.0.0.1:49080/ws</code>.
- The transmitting callsign can be matched to a target in the current vSMR scene.
- The vSMR screen has the appropriate airport and map view.

No remote RDF server is configured in vSMR; the connection is to the local loopback address.

## Enable or disable RDF

Enter:

~~~text
.smr rdf on
~~~

vSMR confirms **Native RDF enabled**. The choice is persistent.

To disable it:

~~~text
.smr rdf off
~~~

vSMR confirms **Native RDF disabled**.

These commands are part of the maintained Beta 5 interface. Older generic vSMR/RDF alias command families should not be used.

## How the overlay is produced

~~~mermaid
flowchart LR
    T[TrackAudio local websocket] --> C[Current transmitting callsigns]
    C --> M[Match callsigns to captured vSMR targets]
    M --> Q{Target inside viewport?}
    Q -->|Yes| R[Draw 20 px radius / 40 px diameter ring at target]
    Q -->|No| B[Draw bearing line from viewport center]
~~~

The overlay consumes the same immutable target scene as the main display and radar insets, keeping target position and callsign matching aligned with the current frame.

## Read the display

- One matched transmitter: white cue.
- More than one matched transmitter: red cues.
- Transmitter inside the viewport: a ring centered on the target.
- Transmitter outside the viewport: a line from the viewport center toward its projected position.

Color indicates the number of matched transmitting positions, not priority or clearance state.

## Avoid a duplicate overlay

Native RDF replaces the need for a separate RDF overlay on **SMR radar display**. If your installation also builds or loads the older RDF plug-in, prevent that plug-in from creating its overlay on the vSMR screen.

The package includes <code>vSMR_Data/Tools/RDF-vSMR-ground-view.patch</code> for maintainers of that external plug-in. Normal users should not apply source patches unless they build that plug-in themselves.

## Troubleshoot missing cues

1. Enter <code>.smr rdf on</code> again and confirm the enabled message.
2. Confirm TrackAudio is running locally.
3. Confirm the local service is listening on port <code>49080</code>.
4. Confirm somebody is currently transmitting.
5. Confirm the transmitting callsign corresponds to a target visible to the current EuroScope session.
6. Check whether the target is off-screen; the expected cue is then a bearing line, not a ring.
7. Run <code>.smr diagnostics</code> to confirm the plug-in/version context and capture frame-performance evidence.
8. Follow [[Troubleshooting and Diagnostics|Troubleshooting-and-Diagnostics]] for connection log messages if the local feed still does not connect.

The RDF worker is isolated so a connection or parsing failure should not unwind through EuroScope's radar refresh. A missing cue still requires operationally conservative treatment: do not infer transmitter identity from RDF alone.

## Privacy and screenshots

RDF uses callsigns from the local TrackAudio feed and the current EuroScope scene. Before capturing a wiki or issue screenshot, use a safe test scenario or redact operational callsigns without changing the meaning of the cue.
