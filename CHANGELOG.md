# Changelog

- **New:** the result names the sounds that were left out because their audio file is missing. They used to be skipped without a word.
- **Fixed:** a sound that is in two groups of a preset is exported through the first one, as it plays.
- **Changed:** the video style "Spectrum" is now "Spectrogram", and its exported files are named "Spectrogram viz".

## 1.3.1 — Time estimate

- **The summary card shows "Time: about N min" before you export.** It learns from your own finished exports of the same preset (median of the last three, scaled to the new length), so it appears from the second export of a preset on; it can't be guessed from the settings alone because the work depends on the sounds. Shown per audio or video output.

## 1.3.0 — The 2.0 look

- **New layout.** The form sits beside a summary card that shows what you get (sounds, length, file type and about how big) before you press Export.
- **Tiles and switches.** Formats and video choices are tiles; Faster export, Info file and Parallel mixdown are one-line switches; fades sit on one row.
- **Progress you can read.** While it runs, a ring shows the percent, each step lists how long it took, and the running step shows the time left. The full log is one click away (Show log, Copy log).
- **A clear result.** When it ends: file, size and time taken, every file it wrote, and any warnings.
- Needs Noctívago 2.0 (Nightly).

## 1.2.0 — Pick the export type first

- **Choose "Audio or video file" or "For phone" at the top.** "For phone" now shows only the preset picker; length, format, fades, video, info file and speed options appear only for a file export, where they apply.
- **Your choices are remembered.** Export type, length, format and fades stay as you left them for the next export.
- **The preset starts on the one loaded in the Mixer** each time you open the tab.

## 1.1.0 — Export for phone

- **New format: "For phone (Noctívago mobile)".** Saves a preset file for the Noctívago phone app, with every sound's Remix settings and all reverb baked in so the phone only mixes. Length, fades and video don't apply. Needs Noctívago 0.1.268 or newer.

## 1.0.0

- First release as its own plugin, moved out of the app.
