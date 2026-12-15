<h1 align="center">Plot average epochs by conditions</h1>

<p align="center">
  Averages epoched MEG/EEG data per condition with MNE-Python and plots each evoked response (butterfly plus topographies), outputting PNG figures and an HTML report.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.894"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.894-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Averages epoched MEG/EEG data per condition with MNE-Python and plots each evoked response (butterfly plus topographies), outputting PNG figures and an HTML report.**

Computes `Epochs.average()` for every event type in the epochs and draws an `Evoked.plot_joint` figure for each, saved as PNG files in `out_figs` and collected in an HTML report with `Report.add_evokeds`. It also writes a `product.json` with dataset statistics (number of epochs, conditions, channels, sampling rate) and the condition plots embedded. Use it as a visual check of ERPs/ERFs after epoching. It takes the epochs file as its only input and has no other parameters.

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/epochs` |
| **Outputs** | `generic/image/png` · `report/html` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 1 CPU · 20 GB memory · 0.33 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.894](https://doi.org/10.25663/brainlife.app.894) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `epo` | `neuro/meeg/mne/epochs` | yes | Epoched MEG/EEG data in MNE epochs .fif format, with event labels for each condition. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_figs` | `generic/image/png` | One joint (butterfly plus topographies) plot per condition, `erp_<condition>.png`. |
| `out_report` | `report/html` | HTML report with the evoked response of every condition (`report.html`). |

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

Open the App at [doi.org/10.25663/brainlife.app.894](https://doi.org/10.25663/brainlife.app.894), choose the `neuro/meeg/mne/epochs` dataset (e.g. produced by the `epoch` app) from your project as the `epo` input and press **Execute**. The HTML report is saved to your project as `report/html`; the dataset statistics and the condition plots are shown in the `product.json` view of the process.

### Locally

You need [Singularity/Apptainer](https://apptainer.org/) (the App runs in `brainlifemeeg/mne:1.12.1`).

1. Clone this repository:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/plot-epochs.git
   cd plot-epochs
   ```

2. Create `config.json` with the path to your input:

   ```json
   {
       "epo": "/path/to/sub-01_task-example_epo.fif"
   }
   ```

3. Run `./main`.

## Configuration Parameters

This app reads no configuration parameters beyond its input file (see Inputs above).

## Local Testing

```bash
# Edit config.json to point "epo" at real epoched data, then:
python main.py
```

## Technical Details

- One `Evoked` is computed per event type of the epochs (`Epochs.average()`), in order of increasing event id, and each is drawn with `Evoked.plot_joint`.
- Figure files are named `erp_<condition>.png`, with `/` and spaces in the condition name replaced by `_`.
- The report is only written when at least one condition has epochs.
- The plots embedded in `product.json` are screen-resolution copies of the full-resolution files in `out_figs/`; if there are so many that `product.json` would exceed its 1 MB limit, the largest are left out with a warning (they stay in `out_figs/`).

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Plot average epochs by conditions. brainlife.io App. [doi:10.25663/brainlife.app.894](https://doi.org/10.25663/brainlife.app.894)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Maximilien Chaumon (https://github.com/dnacombo)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
