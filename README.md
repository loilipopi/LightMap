<div align="center">

<h1>LightMap</h1>

<p><strong>Real-time colour overlays for Windows audio</strong></p>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=3000&pause=1000&color=42B8D5&center=true&vCenter=true&width=550&lines=Real-time+audio+visualization;From+sound+to+colour;Music,+games,+and+desktop+audio" alt="LightMap: real-time audio visualization, from sound to colour, and music, games, and desktop audio" />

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

LightMap turns the sound playing on your Windows PC into a live colour overlay. Watch the bass pulse through a track, follow changes in a game's soundscape, or add a visual cue to desktop audio. The overlay reflects the combined sound from your default playback device.

[Watch the demo](docs/demo/demo.mp4) · [Download LightMap v1.0](https://github.com/loilipopi/LightMap/archive/refs/tags/v1.0.zip)

## Installation

1. Install [64-bit Python 3.12–3.14](https://www.python.org/downloads/windows/) on Windows 10 or 11. Include Tcl/Tk and add Python to PATH.
2. Download and extract LightMap, or clone this repository.
3. Double-click [`LightMap.cmd`](LightMap.cmd). The first launch needs an internet connection to install dependencies in a local virtual environment. Use the same launcher each time.

## Usage

Play audio through your default speakers or headphones. Select **Show overlay** and click **Start**. The **Input peak** meter shows the incoming level. Click **Stop** to release the audio device.

| To adjust | Use |
| --- | --- |
| Placement | With capture stopped, turn on **Preview on desktop**. Choose a shape, apply the layout, then drag it on the screen diagram. Bars snap to an edge. |
| Palette | Choose a **Colour map** or use **Import image…** to load your own. Frequency increases from left to right and loudness increases from bottom to top. |
| Sensitivity | Raise the **Noise floor** to filter out quiet sounds. Set the **Quiet colour** for silence. |
| Frequency balance | Adjust the low, mid and high bands under **Frequency emphasis**. A value of 100% keeps the original weight and 0% mutes the band. |
| Response time | Set **Fade in** and **Fade out** separately. Use 0 ms for an immediate response or longer times for smoother transitions. |

LightMap saves your settings in `%LOCALAPPDATA%\LightMap\settings.json`. If a custom map moves, LightMap falls back to Spectrum.

### Troubleshooting

- **The overlay is hidden.** Check the primary display. For fullscreen apps, try windowed or borderless mode.
- **The meter stops responding after a device change.** Click **Stop**, then **Start** to capture the new default output.
- **An image import closes the app.** Reopen LightMap and select a bundled palette or try a different image.

### How colour mapping works

LightMap splits playback audio into frequency bands using a fast Fourier transform. Each frequency and loudness pair selects a point on the colour map. LightMap blends those colours into a single RGB value, giving louder sounds more weight.

## Testing

After running the launcher once, open PowerShell in the LightMap folder and run the [test suite](src/tests/).

```powershell
& .\.lightmap-venv\Scripts\python.exe -m pip install -r .\src\requirements-test.txt
Push-Location .\src
& ..\.lightmap-venv\Scripts\python.exe -m pytest
Pop-Location
```

The [test workflow](.github/workflows/tests.yml) runs on Linux with a virtual display. Windows overlay tests require a desktop session.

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
