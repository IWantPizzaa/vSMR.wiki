# Native RDF

vSMR 2.0.0-beta.4 includes a native, receive-only radio-direction-finding overlay for surface views. It resolves active TrackAudio transmissions against the same immutable per-frame radar scene used by the main display, AVISO inset, and SRW 1 inset.

Each viewport projects the transmission independently. Rings therefore stay geographically aligned when the views have different pan, zoom, dimensions, aspect ratio, or EuroScope screen rotation.

## Requirements and current beta.4 support

The native RDF client supports **TrackAudio** at this fixed local WebSocket endpoint:

```text
ws://127.0.0.1:49080/ws
```

Start TrackAudio before expecting rings. vSMR reconnects in the background when the local endpoint is temporarily unavailable.

The hidden-window RDF feed from the standalone Audio for VATSIM client is not a native vSMR source in beta.4. If only that client is running, native vSMR RDF has no transmission feed.

There is no RDF page in the Control Center. Native RDF is enabled by default and its on/off state is remembered in EuroScope's plug-in settings.

## What is drawn

- One position-resolved transmission uses a white ring with a 20-pixel radius.
- More than one simultaneous position-resolved transmission uses red rings.
- A transmitter inside the viewport receives a ring at its projected aircraft position.
- A transmitter outside the viewport receives a direction line from the viewport center toward its projected position.

The main view draws RDF above its aircraft and tags. AVISO and SRW 1 then draw their own correctly transformed RDF overlays inside their respective content clips.

RDF can draw only when the transmitting callsign can be matched to a valid target in the current radar scene. A TrackAudio transmission count can therefore be non-zero even when a usable surface position is unavailable.

## Commands

Show whether native RDF is enabled, whether TrackAudio is connected, and the number of active transmissions:

```text
.smr rdf
.smr rdf status
```

Enable and remember native RDF:

```text
.smr rdf on
```

Disable and remember native RDF:

```text
.smr rdf off
```

The aliases `enable`, `disable`, `1`, and `0` are also accepted.

## Using the official EuroScope RDF plug-in too

The external [RDF Plugin for EuroScope](https://github.com/KingfuChan/RDF) can remain loaded for approach displays, but it must not create an instance for vSMR's exact display name, **SMR radar display**.

An external RDF instance knows only the parent EuroScope screen projection. It cannot correctly reproduce the independently transformed AVISO and SRW 1 inset overlays and can create duplicate or misaligned marks.

The beta.4 package includes:

```text
vSMR_Data\Tools\RDF-vSMR-ground-view.patch
```

That patch targets official RDF commit `a4bd0ae5272088286acee1c2495ed3e4a2e627c6` and changes `CRDFPlugin::OnRadarScreenCreated` to skip only `SMR radar display`:

```powershell
git clone https://github.com/KingfuChan/RDF.git
Set-Location RDF
git checkout a4bd0ae5272088286acee1c2495ed3e4a2e627c6
git apply C:\path\to\vSMR_Data\Tools\RDF-vSMR-ground-view.patch
```

Rebuild the external plug-in using its upstream development instructions. It will continue to create screens for other display types.

Do not rely only on `.RDF ASR DRAW 0` while surface and approach screens are open together. At the pinned official RDF revision, different ASRs can replace one shared drawing setting during refresh. Preventing creation on the vSMR display avoids that ambiguity.

The compatibility patch modifies a GPL-3.0 project. Preserve the upstream notices and GPL license if patched source or binaries are redistributed. vSMR does not bundle the external project's source or DLL.

## Troubleshooting

If rings do not appear:

1. Run `.smr rdf status`.
2. Enable native RDF if it is disabled.
3. Confirm TrackAudio is running and status reports it as connected.
4. Confirm local port `49080` is not blocked or occupied by the wrong process.
5. Confirm the transmitting callsign has a valid target position visible to EuroScope.
6. Check that an external RDF plug-in is not drawing a second overlay on `SMR radar display`.
7. Use `.smr log verbose` only while reproducing the problem, then return logging to normal or off.

If TrackAudio is shown as waiting, vSMR will keep retrying; restarting EuroScope is normally unnecessary after TrackAudio becomes available.
