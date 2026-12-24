---
layout: page
title: Telescope software
permalink: /software/
meta_description: "Set up gr-radio_astro, the software for DSPIRA telescopes. Find installation steps, programs, receiver settings, and the folder for your observations."
lead: For observers and programmers. Check your computer and receiver, then install gr-radio_astro.
---

## Before you install

What you need depends on what you want to do:

- **Take the course:** [GNU Radio]({{ '/installing-gnu-radio/' | relative_url }}) is enough for Labs 1 to 5. Lab 2 also needs a receiver and its driver.
- **Use a telescope:** you need GNU Radio 3.10 on Ubuntu 22.04, 24.04 or 26.04, gr-radio_astro, and a compatible SDR receiver.

[gr-radio_astro](https://github.com/WVURAIL/gr-radio_astro/tree/new-site) is our package for GNU Radio. It has the telescope programs and the blocks they use.

Check your computer, receiver model, and GNU Radio version together.
Installation success alone does not verify receiver operation or calibration. Test both with your own telescope before class.

Email [rail@wvu.edu](mailto:rail@wvu.edu) with your operating system, GNU Radio version, and receiver model for setup guidance.

## Prepare a single-horn spectrometer

1. [Choose a computer and an installation route]({{ '/telescope-computer-requirements/' | relative_url }}): an Ubuntu computer, a bootable USB drive or a Raspberry Pi.
2. On an Ubuntu computer, follow [the installation steps]({{ '/telescope-software-overview/' | relative_url }}).
3. [Install gr-radio_astro]({{ '/install-software/' | relative_url }}) and the packages it needs.
4. Open `examples/dspira/spectrometry/calibrated-spectrometer.grc` from your `gr-radio_astro` folder.
5. Set [your receiver source block]({{ '/spectrometer-source-settings/' | relative_url }}) and follow [the running instructions]({{ '/running-the-spectrometer/' | relative_url }}).

Older videos and bootable images call this program `spectrometer_w_cal.grc`. gr-radio_astro also opens [older flowgraphs]({{ '/install-software/#older-packages' | relative_url }}).

Older instructions may target GNU Radio 3.8. Do not assume they apply unchanged to newer releases.

### Software download

[Download gr-radio_astro (ZIP)](https://github.com/WVURAIL/gr-radio_astro/archive/refs/heads/new-site.zip){: .btn .btn-wvu-blue}

The [installation steps]({{ '/install-software/' | relative_url }}) download gr-radio_astro with Git, so they do not need this file.
To install from the ZIP instead, extract it and open a terminal in its folder, `gr-radio_astro-new-site`. Then start at the first `cmake` command.

Install the receiver's GNU Radio plugin too. Osmocom and LimeSDR source blocks come from `gr-osmosdr` and `gr-limesdr`, respectively.
A PlutoSDR has [its own setup page]({{ '/installing-plutosdr/' | relative_url }}).

### Choose where observations are saved

The spectrometers and interferometers save files in your home folder by default.
To choose another folder, create it and set `DSPIRA_OUTPUT_DIR` before launching GNU Radio Companion:

```bash
mkdir -p "$HOME/dspira-data"
export DSPIRA_OUTPUT_DIR="$HOME/dspira-data"
gnuradio-companion
```

The folder must exist and be writable. Older downloaded applications may still contain someone else's output path.
Check the [recording instructions]({{ '/running-the-spectrometer/' | relative_url }}) before collecting data.

## Process recorded observations

The [sky mapping page]({{ '/lesson-examples/sky-mapping/' | relative_url }}) has scripts for calibration, mapping, CSV export, and power plots.
Follow the [Observations lesson]({{ '/observing-and-mapping-the-sky/' | relative_url }}) for the analysis workflow.
These scripts can process saved HDF5 files without GNU Radio installed.

## Other programs

A first single-horn observation needs only the calibrated spectrometer. gr-radio_astro has more programs:

| Folder | What it holds |
| --- | --- |
| `examples/dspira` | Spectrometers for other receivers, two [interferometers]({{ '/setting-up-a-two-horn-interferometer/' | relative_url }}), and [signal-processing exercises]({{ '/dsp-examples/' | relative_url }}) |
| `examples/nsf` | Glen Langston's programs, such as `NsfIntegrate24.py`. They record hydrogen spectra and detect events. Their [guide](https://github.com/WVURAIL/gr-radio_astro/blob/new-site/examples/nsf/README.md) shows which one fits your receiver |
| `examples/lightning` | Four experimental lightning detectors by Kevin Bandura |
| `examples/transient` | A search for pulsars by Andrew Dyck, with simulated data. It needs no receiver |

[Pulsar search]({{ '/research-examples/' | relative_url }}) explains how the search for pulsars works.

## Contribute

Changes to programs and blocks belong in [gr-radio_astro](https://github.com/WVURAIL/gr-radio_astro/tree/new-site).
Include software versions, receiver details, and test results.

The [list of blocks](https://github.com/WVURAIL/gr-radio_astro/blob/new-site/docs/blocks.md#old-names) has the old names of blocks.
For the amplifier's design files, see [Amplifier]({{ '/hardware/' | relative_url }}).
