# Overview
You can use the GUI version of this application in the browser at:<br />
https://do.symphonic.lol/app.php/strip-zsnd/

Please check [README.md]( https://github.com/YamimakiReru/strip-zsnd ) for a quick introduction.

## How it works
This application detects and removes consecutive zeros caused by buffer underflows during recording.
Waveforms that have cliffs in the middle cannot be repaired.

Audio glitches can generally be categorized into two patterns: skips and spikes.

Skips are consecutive zeros caused by buffer underflows.
This application can mitigate these issues by trimming the gaps.
![Zero Fill](./images/zero-fill.jpg)

Spikes are abrupt, discontinuous jumps in the waveform caused by buffer overflows.
They cannot be repaired by this application.
![Discontinuity Spike](./images/discontinuity-spike.jpg)
(The screenshot above is from RX 10 Audio Editor.
 strip-zsnd's waveform preview cannot represent this kind of glitch accurately due to the 8000 Hz limitation)

## GUI
![Main Screen]( ./images/main-screen-en.jpg )

### Main Screen
- **Rescan**: Performs dropout detection again using the current parameters.
- **Minimum Duration**: The minimum length to be detected as a dropout (in milliseconds).
    - Zero samples shorter than this value are ignored.
- **Volume Threshold**: Audio levels below this value are detected as silent gaps (in dB).
- **Play/Pause**: When paused, the audio returns to where it last started.
- **Waveform View**: Auto-normalized based on the maximum amplitude in the current view.
    - Note that even low-volume audio may appear as large waveforms.
    - Waveforms are rendered at 8000 Hz for preview only. Processing use the file's original sample rate.
- **Detected Dropouts**: Highlighted in red within the waveform view.
- **Dropout List**: Click an item to jump to its location in the waveform.
- ✂(**Remove a Dropout**): Click the scissor icon to trim the selected dropout.
- **Area Divider**: Drag to resize the view areas.

### System Menu
- **Save**: Exports the process file as a `.wav` file.
    - Output format is fixed at 32-bit float. The sample rate remains the same as the source file.
- **Trim all dropouts**
- **Language**
- **Theme**: Choose from multiple [daisyUI color themes]( https://daisyui.com/docs/themes/ )
- **About**

## CLI
See the GUI section for common options.

```sh
strip-zsnd.py [OPTIONS] INPUT_PATH [OUTPUT_PATH]
```
- **OUTPUT_PATH**: Defaults to `[INPUT_PATH]-fixed.wav`
- **--duration (-d)**
- **--threshold (-t)**
- **--detect**: Detect zero-runs without creating any output file
- **--force (-f)**: Overwrite the output file without confirmation, if it already exists
- **--help**
- **--version**
