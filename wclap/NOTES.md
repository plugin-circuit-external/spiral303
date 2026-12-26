# Spiral303

A WCLAP port of [Spiral303](https://github.com/Spiralfractalplugins/spiral303) by Spiralfractal (GPL-3.0, release v0.37.2). It is not
an official build. It is made from the author's own WebAssembly version in `Source/wclap/` and `web/`.

Build: `scripts/build-port.sh ../spiral303` in `circuit-forge`. No submodules are needed.

## Presets that are left out

11 of the 102 factory presets are in the bundle: Init and the ten psy patterns 17 to 26. By their own credits the others carry patterns
from acidtabs.com, commercial sample packs, other people's sound banks and well-known records, and we could not verify a licence for
them. `factory-presets.txt` lists what is embedded. The files are all still in `presets/`.

## What is different from the native plugin

- User presets are kept in the browser's storage for the page. Where the page has none (a sandboxed frame, some private windows) the
  plugin keeps them, but only as long as this instance of it lives: they are neither in the project nor in other instances. Loading
  one puts its settings into the project as usual.
- The metal and wood skins lack the noise textures of the native editor, as in the author's own page.
- A MIDI file is chosen with the MIDI button. Files can't be dropped on the editor.

## What was changed

- The audio thread takes no locks and allocates nothing. Parameters are atomic.
- Loaded states: values are limited to their range, one that is no number becomes the default, and so does one that is missing.
- The plugin has a note port. Before, a mono audio input called "Notes In" stood in for it.
- The page asks before it replaces a user preset. MIDI import reads files as the native plugin does and says why it refuses one. Import
  and export use the right step length.

The sound is the same bit for bit as that of the author's build: all 11 presets, with the host's transport stopped, playing and changing
its tempo, and with the plugin's own clock.

## The author's checks

`wclap/tools/check_wclap.sh` checks the author's own build. Its step `--api` (`audioPortsAreAdvertised` in `wclap-host.mjs`) expects the
removed audio input "Notes In" and fails with this version. We have not run the script: `check-port.sh` of the kit is used instead.

Not tested: a native host with a real MIDI keyboard, long sessions.
