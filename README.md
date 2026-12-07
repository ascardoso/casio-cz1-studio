# CZ-101 Studio

A patch librarian and editor for the **Casio CZ-101**. It is a small desktop app built with
[Tauri 2](https://tauri.app): a Rust backend that handles MIDI and files, and a single-file HTML/JS frontend (`index.html`).
It reads tones from the synth, keeps them in a library on disk, lets you edit them, and sends them back.

## Features

- **Library:** patches are grouped (Preset, Internal, Cartridge, or by category), searchable, and auto-saved to disk when running as an app.
- **Patch editor:**
  - Patch settings: line select (1, 2, 1+1', 1+2'), octave range, detune (direction, octaves, semitones, fine 0 to 60), and vibrato (wave 1 to 4, delay, rate, depth).
  - Per line: waveform 1, an optional waveform 2, modulation on line 1 (none, ring, noise), and amplitude and wave key follow (0 to 9).
  - Envelopes: Amplitude (DCA), Waveform (DCW) and Pitch (DCO) for each line, with 8 steps of rate and level (0 to 99), an end step, a sustain step, and a live graph.
- **Get tones from the synth:** request one tone (Preset, Internal, Cartridge or the temp area), or dump a whole bank, or all three banks, into the library. Every dump passes a layout check first, and empty or corrupt memory is skipped.
- **Send to the synth:** send the selected patch to the temp area (stores nothing), an Internal slot, or a Cartridge slot. Your editor changes are included. Optionally the app reads the slot back and compares all 128 bytes.
- **Upload a bank:** send a library group to the Internal or Cartridge banks (16 slots), with the same read-back check.
- **Files:** import `.syx` files (several at once), export one patch as JSON, back up and restore the whole library as JSON.
- **Tools:** play a test note, all notes off, a MIDI monitor, and the last received SysEx and decoded tone as hex.

## How it works

A CZ tone is 128 bytes. The synth sends it as a SysEx dump (`F0 44 00 00 7n 30` plus 256 nibble bytes, low nibble first) and accepts it in
the send form (function `20` plus a program number). The app decodes the 128 bytes into a model you can edit. When you send,
it **starts from the patch's original bytes and rewrites only the fields you changed**, so anything the app does not understand is passed through untouched.

Program numbers: Preset 1 to 16, Internal 1 to 16 (`0x20` and up), Cartridge 1 to 16 (`0x40` and up), and the temp area (`0x60`).

## Using it

### Connect

Pick the output port (to the CZ-101's MIDI IN) and the input port (from its MIDI OUT), then press **Connect out** and **Connect in**.
Reading from the synth needs both ports; sending needs only the output.

### Get tones

- **Request tone:** choose a program, press **Request tone**, check the layout line, then **Add to library**.
- **Dump bank:** choose Presets, Internal, Cartridge or all three, then **Dump bank**. Identical tones already in the library are counted as unchanged.
  Imported tones are named `CZ Preset 1`, `CZ Internal 5`, and so on, which is how they are grouped.
- **Reset CZ edits** puts imported patches back to the data originally read from the synth.

### Edit and send

1. Select a patch, then edit it. Changes are saved automatically.
2. Choose a target in **Send to**, then **Send to CZ-101** and confirm.
3. Leave **verify by reading back** ticked to compare the slot with what was sent.

Presets are ROM and cannot be written. Internal and Cartridge slots are overwritten, and a cartridge must be writable.
**Single-message send** is an option for how the tone is transmitted: try it if the synth does not accept the default.

### Upload a bank

Choose a source group and a target bank (Internal or Cartridge), then **Upload bank**. Groups named Preset, Internal or Cartridge keep their slot
numbers (patch 5 goes to slot 5). Any other group fills slots 1, 2, 3, and so on, up to 16. The app uses the same send options as above.

## Verification status

From the code's own notes:

- **Verified against real dumps:** nibble order, line blocks, envelope end steps, key follow, and vibrato (checked on 16 presets).
- **Not verified:** the octave bits, the extra bits for the second waveform, and the detune note and octave byte.
- The decoder also approximates one gap in the published layout (a vibrato value of `0x20`).
- The tone layout check follows the community CZ-101 spec.

*Add here which of sending, bank upload and read-back have been confirmed on a real CZ-101. The code does not record that.*

## Requirements

- Node.js and npm
- Rust (stable) and Tauri's platform prerequisites: <https://tauri.app/start/prerequisites/>
- A CZ-101 with MIDI in and out, or just the app to work on the library and `.syx` files

## Run it

```bash
npm install
npm run tauri dev       # development
npm run tauri build     # installable app
```

## Where data is stored

- The library is auto-saved to disk by the app (the frontend calls `library_load` and `library_save`) and mirrored in the webview's `localStorage`
  under `cz101-studio-library-v1`. Backups made before the rename (`cz1-studio-library-v1`) are still read once for migration.
- **Backup library** writes `cz101-studio-library.json`. **Import JSON** adds patches without removing existing ones.

## Project layout

```
index.html        UI and all frontend logic: tone decoder and encoder, library, editor, SysEx import, bank dump and upload
src-tauri/        Rust backend. The frontend expects these commands:
                    midi_list_ports, midi_list_inputs, midi_connect_output, midi_connect_input,
                    midi_disconnect_output, midi_disconnect_input, midi_send_message,
                    midi_request_tone, midi_send_tone,
                    library_load, library_save, read_text_file, write_text_file, read_binary_file
```

## Notes

- The one built-in sample patch (`Init`) is illustrative. This is not a factory-patch collection.
- A sibling project, FM Studio (for DX7-format synths), was forked from this code.
