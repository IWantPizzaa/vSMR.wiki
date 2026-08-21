# Native RDF

vSMR includes a native radio-direction-finding overlay for surface views. It draws transmission rings with the projection of each view, keeping the main display, AVISO inset, and SRW 1 inset geographically aligned even when they use different pan, zoom, size, or aspect ratio.

## Requirements

The native RDF client currently uses **TrackAudio** at this fixed local endpoint:

```text
ws://127.0.0.1:49080/ws
```

Start TrackAudio before expecting rings. The Audio for VATSIM standalone client's hidden-window RDF feed is not a native vSMR source in 2.0.0-beta.3.

## Ring colors

- A normal transmission is shown with a white 20-pixel ring.
- Simultaneous transmissions from more than one station are shown in red.

## Commands

Show the current state:

```text
.smr rdf
.smr rdf status
```

Enable and remember the setting:

```text
.smr rdf on
```

Disable and remember the setting:

```text
.smr rdf off
```

Native RDF is enabled by default and its state is stored in EuroScope's plug-in settings.

## Using the external EuroScope RDF plug-in too

The official [RDF Plugin for EuroScope](https://github.com/KingfuChan/RDF) can remain loaded for approach displays, but it must not create an instance for vSMR's exact display name, **SMR radar display**.

If it draws on the vSMR surface view, it renders using the parent screen projection and cannot correctly follow the independently transformed AVISO and SRW 1 insets.

vSMR distributes `vSMR_Data\Tools\RDF-vSMR-ground-view.patch` for the official RDF source at commit `a4bd0ae5272088286acee1c2495ed3e4a2e627c6`. Applying it and rebuilding the official plug-in makes that plug-in skip only the `SMR radar display`, while continuing on other views.

Do not rely only on `.RDF ASR DRAW 0` when surface and approach screens are open together. At the pinned RDF revision, different ASRs can replace the shared draw setting during refresh.

## Troubleshooting

If rings do not appear:

1. Run `.smr rdf status` and enable RDF if needed.
2. Confirm TrackAudio is running.
3. Confirm its local WebSocket endpoint is available at port `49080`.
4. Remember that Audio for VATSIM standalone is not supported as the native source.
5. Check whether an external RDF plug-in is drawing a second, misaligned overlay.
6. Use `.smr log verbose` only while reproducing the problem, then turn logging off.
