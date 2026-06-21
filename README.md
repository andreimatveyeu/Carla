# ![Carla Logo](resources/48x48/carla.png) Carla Plugin Host
[![build](https://github.com/falkTX/Carla/actions/workflows/build.yml/badge.svg)](https://github.com/falkTX/Carla/actions/workflows/build.yml)

What is Carla?
---------------

Carla is a fully-featured audio plugin host, with support for many audio drivers and plugin formats.<br>
It's open source and licensed under the GNU General Public License, version 2 or later.

Features
---------

* LADSPA, DSSI, LV2 and VST2, VST3 and AU plugin formats
* SF2/3 and SFZ sound banks
* Internal audio and midi file player
* Automation of plugin parameters via MIDI CC
* Remote control over OSC
* Rack and Patchbay processing modes, plus Single and Multi-Client if using JACK
* Native audio drivers (ALSA, DirectSound, CoreAudio, etc) and JACK

In experimental phase / work in progress:
* Export any Carla loadable plugin or sound bank as an LV2 plugin
* Plugin bridge support (such as running 32bit plugins on a 64bit Carla, or Windows plugins on Linux)
* Run JACK applications as audio plugins
* Transport controls, sync with JACK Transport or Ableton Link

Carla is also available as an LV2 plugin and VST2 plugin.

Multiple patchbay outputs (JACK)
--------------------------------

When running as a standalone JACK client in Patchbay mode, Carla exposes a stereo
pair of audio ports to JACK by default (`audio-in1`/`audio-in2` and
`audio-out1`/`audio-out2`). This can be raised to an arbitrary number of ports so
that individual modules inside the patchbay can be routed to separate JACK outputs.

The port counts are read from two environment variables at startup:

* `CARLA_PATCHBAY_AUDIO_OUTS` — number of audio output ports
* `CARLA_PATCHBAY_AUDIO_INS` — number of audio input ports

Both default to `2` and are clamped to the range `2`–`64`. For example, to start
Carla with 6 outputs (and the default 2 inputs):

```sh
CARLA_PATCHBAY_AUDIO_OUTS=6 Carla
```

This registers JACK ports `audio-out1` through `audio-out6` (the first two keep
their usual names, so existing connections and saved projects keep working). The
extra ports appear on the *Audio Output* node in the patchbay canvas and as regular
JACK ports that other clients can connect to. Only `audio-out1`/`audio-out2` are
auto-connected to the system playback ports; the additional outputs are left free
for manual routing.

Human-friendly port names
-------------------------

By default the ports are simply numbered, which is awkward when routing many of
them. The names can be overridden with two more environment variables, each a
comma-separated list applied positionally to the ports:

* `CARLA_PATCHBAY_AUDIO_OUT_NAMES` — names for the audio output ports
* `CARLA_PATCHBAY_AUDIO_IN_NAMES` — names for the audio input ports

An empty or missing entry falls back to the default `audio-out%u` / `audio-in%u`
name for that port, and surplus names (beyond the configured count) are ignored.
For example, four outputs named for a dual NAM + raw routing:

```sh
CARLA_PATCHBAY_AUDIO_OUTS=4 \
CARLA_PATCHBAY_AUDIO_OUT_NAMES=nam_l,nam_r,raw_l,raw_r Carla
```

This registers JACK ports `nam_l`, `nam_r`, `raw_l` and `raw_r` instead of
`audio-out1`–`audio-out4`.

Notes:

* This applies to **Patchbay** mode only (not Rack mode) when using the JACK driver.
* Reopen a project with the same variables set — connections to the extra ports
  (`audio-out3` and above) are dropped if Carla is started with fewer ports than the
  project expects.

Screenshot
----------

![Screenshot](https://kx.studio/screenshots/carla.png)


See the [official webpage](https://kx.studio/Applications:Carla) also.
