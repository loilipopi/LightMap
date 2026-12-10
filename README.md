<div align="center">

<h1>LightMap</h1>

<p><strong>Mapping Volume and Frequency to a Colour Map for a Single Colour Output</strong></p>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=3000&pause=1000&color=42B8D5&center=true&vCenter=true&width=550&lines=Real-time+audio+visualization;From+sound+to+colour;Visual+feedback+for+accessible+gaming" alt="LightMap: real-time audio visualization, from sound to colour, and visual feedback for accessible gaming" />

<p>
  <a href="#overview"><img alt="Overview" src="https://img.shields.io/badge/Overview-4464AD?style=for-the-badge" /></a>
  <a href="#installation"><img alt="Installation" src="https://img.shields.io/badge/Installation-397A66?style=for-the-badge" /></a>
  <a href="#usage"><img alt="Usage" src="https://img.shields.io/badge/Usage-316CBB?style=for-the-badge" /></a>
  <a href="#testing"><img alt="Testing" src="https://img.shields.io/badge/Testing-496A91?style=for-the-badge" /></a>

  <a href="#contributors"><img alt="Contributions" src="https://img.shields.io/badge/Contributions-A15D87?style=for-the-badge" /></a>
  <a href="#license"><img alt="Licenses" src="https://img.shields.io/badge/Licenses-C18A36?style=for-the-badge" /></a>
</p>

</div>

---

## Overview

LightMap turns Windows playback audio into a live colour overlay. It gives players who are deaf or hard of hearing another way to notice changes in game audio.

LightMap analyses 1,024-sample windows with a Hann window and a Fast Fourier Transform (FFT). It maps each frequency bin onto an image with a logarithmic frequency axis and a loudness axis measured in decibels. Bins below the noise floor are excluded. LightMap interpolates between pixels and combines the sampled colours into one RGB value, giving louder bins more weight.

<p align="center">
  <img src="https://github.com/user-attachments/assets/58797190-01c4-4eaa-9415-030f20fd47b4" width="860" alt="LightMap frequency-and-volume colour mapping diagram" />
</p>

## Source Code

All application code is written in Python and lives in [`src/lightmap/`](src/lightmap/). The launch script and test workflow sit at the repository root and under [`.github/workflows/`](.github/workflows/), respectively.

| Start here | What it does |
|---|---|
| [`__main__.py`](src/lightmap/__main__.py), [`app_model.py`](src/lightmap/app_model.py), and [`app_controller.py`](src/lightmap/app_controller.py) | Open the app, track its state, and connect the controls to audio capture and the display. |
| [`audio_capture.py`](src/lightmap/audio_capture.py) and [`_wasapi.py`](src/lightmap/_wasapi.py) | Read audio from the Windows playback device in short groups of samples. |
| [`audio_analyser.py`](src/lightmap/audio_analyser.py) and [`colour_mapper.py`](src/lightmap/colour_mapper.py) | Split the audio into frequencies, filter out quiet sounds, and combine their colours. |
| [`control_view.py`](src/lightmap/control_view.py), [`overlay_view.py`](src/lightmap/overlay_view.py), [`overlay_layout.py`](src/lightmap/overlay_layout.py), and [`placement_preview.py`](src/lightmap/placement_preview.py) | Draw the controls, preview, and on-screen overlay using Tkinter, Python's desktop GUI toolkit. |
| [`preferences.py`](src/lightmap/preferences.py) | Read, validate, and save settings. |
| [`src/map/`](src/map/) and [`src/tests/`](src/tests/) | Find colour-map images and automated tests. |

## Installation

Use **64-bit Windows 10 or 11**, **64-bit Python 3.12-3.14** with Tkinter.

1. Install Python using the [Python for Windows installer](https://www.python.org/downloads/windows/). Keep its Tcl/Tk option enabled and select the option to add Python to PATH so PowerShell can find it.
2. Inside this repository, go to **Code → Download ZIP**, and extract it. If you already use Git, you can clone the repository.
3. Open the extracted folder in File Explorer and double-click [`LightMap.cmd`](LightMap.cmd). A terminal may appear while it creates a local Python environment and installs the app's dependencies. The LightMap control window opens when setup finishes. On later runs, double-click the same file.

### Run using PowerShell

If the launcher has trouble, open the folder that contains `LightMap.cmd` in File Explorer. Type `powershell` in the address bar and press Enter. Run the commands below to set up a local Python environment for this machine and start the app. You can skip the first two lines after setup has succeeded.

```powershell
python -m venv .lightmap-venv
& .\.lightmap-venv\Scripts\python.exe -m pip install -r .\src\requirements.txt
Push-Location .\src
& ..\.lightmap-venv\Scripts\python.exe -m lightmap
Pop-Location
```

Use `--map ember` or `--map ocean` to change the default `spectrum` palette. To use your own image, pass its path with `--map "C:\path\to\my-map.png"`. The image runs from low to high frequency left to right and from loud to quiet top to bottom. For example:

```powershell
Push-Location .\src
& ..\.lightmap-venv\Scripts\python.exe -m lightmap --map ember
Pop-Location
```

## Usage

Click **Start**, check **Show overlay**, and play a sound through your default Windows output. The **Input peak** meter rises and the overlay changes colour as the sound changes. Click **Stop** to release capture. Closing the control window closes the overlay.

### Settings

1. Choose **Spectrum**, **Ember**, or **Ocean** under **Colour map**. **Import image…** opens a local image as a custom map. Frequency increases from left to right, and loudness increases from bottom to top.
2. Under **Colour transitions**, set **Fade in (ms)** for louder audio and **Fade out (ms)** for quieter audio or silence, then click **Apply timings**. Set either field to **0** for an immediate change in that direction. The default is **35 ms** in each direction. These are smoothing time constants, so about two-thirds of a change happens in the time entered. **Smooth colour changes** turns the effect on or off without clearing your timings.
3. Choose **Bar**, **Circle**, **Rectangle**, **Triangle**, **Diamond**, or **Hexagon**. Set the dimensions, rotation, position, or opacity and click **Apply layout**. Positive angles rotate clockwise. Drag the applied shape on the screen diagram to move it on the primary display. Bars snap to an edge. Use **Preview on desktop** while capture is stopped. The overlay's window is limited to 69% of the primary display area.
4. Under **Audio tuning**, use the live **Input peak** meter and its orange marker to set the **Noise floor**. Lower values let quieter sounds through. Choose a **Quiet colour** for silence or when no enabled band clears the floor. Set how strongly the low, mid and high bands contribute to the colour, then click **Apply tuning**. **100%** keeps the normal weight and **0%** mutes a band.

LightMap remembers the palette, overlay visibility and layout, smoothing and audio tuning. On Windows, these are saved in `%LOCALAPPDATA%\LightMap\settings.json`. Capture starts when you press **Start**. If a saved custom image has moved, LightMap opens with **Spectrum** and lets you select the image again.

## Testing

### Running the Tests

Use the Windows installation above. Open PowerShell in the folder containing `LightMap.cmd`. The first command adds the test tools to the same local Python environment.

```powershell
& .\.lightmap-venv\Scripts\python.exe -m pip install -r .\src\requirements-test.txt
Push-Location .\src
& ..\.lightmap-venv\Scripts\python.exe -m pytest
Pop-Location
```

Pytest finds and runs the tests in [`src/tests/`](src/tests/). The [GitHub Actions test workflow](.github/workflows/tests.yml) runs them automatically on pushes and pull requests using Linux and a virtual display. Windows-specific overlay tests need a Windows desktop and are skipped on Linux.

If a Windows test reports an `init.tcl` error, first check that `python -m tkinter` opens a sample window. For an intermittent error, rerun the affected test by name in a fresh process. For example, from `src`:

```powershell
& ..\.lightmap-venv\Scripts\python.exe -m pytest tests/test_views.py::test_overlay_starts_hidden_and_black
```

### Testing Approach

- Synthetic sounds with known frequencies check the **frequency analysis**. Hand-computed colours and bundled maps check interpolation, the noise floor, band emphasis, and the quiet colour.
- A fake audio source checks **capture behaviour**, including window size, start, stop, restart, and error handling. Tests also cover fade timings, palette changes, and saving and restoring settings.
- Tkinter tests exercise the **controls and placement preview**. Windows desktop tests compare actual overlay pixels with expected colours and check shaped overlays.
- Testing capture on real playback devices, disconnecting a device during capture, and extended in-game use requires a manual check.

### Code Coverage

From `src`, run the suite with coverage enabled:

```powershell
& ..\.lightmap-venv\Scripts\python.exe -m pytest --cov=lightmap --cov-branch --cov-report=term-missing --cov-report=json
```

Coverage counts the executable source lines and decision paths exercised in [`src/lightmap/`](src/lightmap/), so tests and build scripts are outside the reported totals. Use the `covered_lines` and `num_statements` totals in `coverage.json` for line coverage, and `covered_branches` and `num_branches` for branch coverage.

## Known Issues

| Issue or limit | What you may see and what to do |
|---|---|
| Exclusive fullscreen games | The overlay may be hidden behind the game. Use windowed or borderless windowed mode. |
| Primary-display placement | The placement preview and overlay use the primary screen. For a game on another monitor, make that monitor primary in Windows, then reopen LightMap. |
| Changing the default sound device during capture | Capture opens the default playback device when you click **Start**. After switching speakers or headphones, click **Stop** and **Start** again. |
| Custom colour maps | Some images may cause LightMap to close unexpectedly. |

## Demo

[Watch the LightMap demo](docs/demo/demo.mp4).

1. Open LightMap and turn on **Preview on desktop**. Choose a shape and drag it to a new position on the screen diagram.
2. Turn preview off, check **Show overlay**, and press **Start**. Play a sound to see the **Input peak** meter and overlay respond.
3. Switch the colour map or raise the noise floor and repeat the sound to show what changes. Press **Stop**, then reopen LightMap to show that your settings were remembered.

<details>

<summary><strong>Recommended Game Settings</strong></summary>

For games, use windowed or borderless windowed mode so the Windows desktop overlay can appear above the game.

For the best experience with LightMap, we recommend adjusting the in-game audio settings to minimize
unnecessary sounds such as background music, agent voice lines, and voice chat, while preserving important
gameplay audio cues.

<details>

<summary><strong>VALORANT</strong></summary>

Using *Valorant* as an example. Navigate to **Settings → Audio** and apply the following settings:

| Setting | Recommended Value |
|---|---|
| Overall Volume | 100% |
| Sound Effects Volume | 100% |
| Voice-over Volume | 0% |
| All Music Overall Volume | Disabled |
| Party Voice Chat | Off |
| Team Voice Chat | Off |

Even with the recommended configuration, VALORANT does not provide individual volume controls for every sound effect.

Unfortunately, you cannot completely eliminate these category through VALORANT's settings alone.
- Your own footsteps
- Your own gunshots
- Environmental ambience
- Weapon skin effects
- UI and notification sounds

</details>

<details>

<summary><strong>Counter-Strike 2</strong></summary>

- Start with the default audio mix and lower menu or round music if it dominates the overlay.
- Keep gameplay effects audible. In a practice round, test footsteps and bomb sounds separately, then adjust LightMap's **Noise floor** before tuning the frequency bands. [Valve's audio overview](https://www.counter-strike.net/cs2)

</details>

<details>

<summary><strong>Fortnite</strong></summary>

- Under **Settings → Audio**, try **Visualize Sound Effects** alongside LightMap. Fortnite's own indicators show the direction of some sounds. [Epic's setup guide](https://www.epicgames.com/help/c-34254770/c-33726977/a25071786?lang=en-US)
- Lower music if it dominates the overlay, then test footsteps and other effects in a quiet match area before adjusting the noise floor.

</details>

We also recommend muting other desktop applications, such as Discord, Spotify, and web browsers, since LightMap captures system audio.

</details>

## Contributors

| Contributor | Project role |
|---|---|
| [Joe Meritt](https://github.com/loilipopi) | Project manager and frequency analyser |
| [Robert Hoang](https://github.com/RobertHob1234) | Designer, audio capture, and the control view |
| [Lucas Lu](https://github.com/l-lu2007) | Developer and overlay view |
| [Kevin Wu](https://github.com/isnxnet) | Developer, application model, and controller |
| [Taj Sangra](https://github.com/tajsangra) | Developer and colour mapper |

## License

LightMap is licensed under the MIT License. See [LICENSE](LICENSE) for details.

Third-party dependencies retain their own licenses. See [DEPENDENCY_LICENSES.md](DEPENDENCY_LICENSES.md) and [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt).
