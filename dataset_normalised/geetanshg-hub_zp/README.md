# ZeroPulse — Dataset Preparation and Audio Normalization

## 1. Contributor and allocation
- **Name / GitHub handle:** Geetansh (`geetanshg-hub`)
- **Collection:** `MBPWavs` (Phone recording collection)
- **Assigned source groups:** `MBPWavs/1.wav`, `MBPWavs/2.wav`, `MBPWavs/3.wav` (labels `1`, `2`, `3`; 3 complete recordings)
- **Notebook:** `geetanshg-hub_zp_audio.ipynb`
- **Submission directory:** `dataset_normalised/geetanshg-hub_zp/`

## 2. Source and provenance
- **Source repository:** https://github.com/JBFH-Dev/Keystroke-Datasets
- **Commit hash:** `2ecdc09b6d1868aae50813f6a6c842bdd52dab06`
- **Recording collection:** `MBPWavs` (recorded by an iPhone 13 mini placed next to a 16-inch M1 Pro MacBook Pro on top of a microfibre cloth, per source repository README)
- **Original filenames:** `MBPWavs/1.wav`, `MBPWavs/2.wav`, `MBPWavs/3.wav`
- **Attribution & license:** MIT License, Copyright (c) 2023 Josh (see `LICENSE_dataset.txt`). The MIT license permits redistribution of derived works with the license notice preserved.
- **Originals untouched:** All files in `audio/` are unit-RMS normalized copies of the full original recordings. The cloned source repository was never modified.

## 3. Inventory
- **Actual source count:** 3 assigned recordings (36 total WAV files exist in `MBPWavs` and 36 in `Zoom`).
- **Labels:** `1`, `2`, `3` (lowercase/digit labels matching original stems).
- **Missing or unreadable items:** None. All 3 files exist, are readable, non-empty, finite, and nonzero.

| Source File | Label | Sample Rate (Hz) | Channels | Frames | Duration (s) | File Subtype | Loaded Shape | Loaded Dtype | Status |
|---|---|---:|---:|---:|---:|---|---|---|---|
| `MBPWavs/1.wav` | `1` | 44100 | 2 (stereo) | 804159 | 18.234898 | `FLOAT` (32-bit float) | `(804159, 2)` | `float64` | `ok` |
| `MBPWavs/2.wav` | `2` | 44100 | 2 (stereo) | 850863 | 19.293946 | `FLOAT` (32-bit float) | `(850863, 2)` | `float64` | `ok` |
| `MBPWavs/3.wav` | `3` | 44100 | 2 (stereo) | 947021 | 21.474399 | `FLOAT` (32-bit float) | `(947021, 2)` | `float64` | `ok` |

## 4. Method and results

### Cell order
1. **Cell 1 — Install and import tools:** Ensures `soundfile` is available, imports libraries, prints working directory, Python executable, and versions.
2. **Cell 2 — Clone / locate dataset:** Clones `JBFH-Dev/Keystroke-Datasets` (or reuses an existing checkout), records commit hash, and detects Colab vs. local execution paths.
3. **Cell 3 — Inspect repository:** Lists root entries, counts WAVs in `MBPWavs` and `Zoom`, and reads the opening 1,200 characters of the dataset README.
4. **Cell 4 — Inspect file metadata:** Runs `sf.info()` on all 3 assigned recordings and builds an inventory table.
5. **Cell 5 — Inspect complete recordings:** Loads each raw WAV without modifying sample values, checks finiteness/DC offset/peak/RMS/per-channel RMS, plots full waveforms plus a 250 ms qualitative transient zoom per file.
6. **Cell 6 — Unit-RMS normalization, save, reload, and CSV:** Computes a **single overall RMS across both stereo channels** and scales both channels by the **exact same constant gain** (`1 / rms_before`), preserving original stereo channel count and inter-channel balance. Saves each full recording as 32-bit float WAV (`subtype='FLOAT'`) at 44,100 Hz, reloads from disk, verifies `abs(rms_after - 1.0) <= 1e-6`, plots original vs. normalized waveforms, and writes `metadata/metadata.csv`.
7. **Cell 7 — Validate and export:** Re-reads `metadata/metadata.csv` and all saved WAVs to verify schema, counts, uniqueness, no NaNs, sample rate, shape, subtype, and reloaded RMS tolerance. Confirms the source repo is unmodified and packages a `.zip` archive when run on Google Colab.

### Environment & library versions
- Python `3.10.11`
- `numpy` `2.2.6`
- `pandas` `2.3.3`
- `soundfile` `0.14.0`
- `matplotlib` `3.10.9`

### Measured results (all values measured directly from audio)

| Source File | Output File | `mean_before` | `peak_before` | `rms_before` | Gain Applied | `rms_after` (reloaded) | `|rms_after - 1|` | Peak After | % Samples `|y| > 1` |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `MBPWavs/1.wav` | `audio/MBPWavs_1_norm.wav` | `5.262665e-05` | `0.737748` | `0.04447309193536153` | `22.485507x` | `1.0000000001128055` | `1.13e-10` | `16.588634` | `9.32%` |
| `MBPWavs/2.wav` | `audio/MBPWavs_2_norm.wav` | `-7.140974e-05` | `0.803748` | `0.05095525757545913` | `19.625060x` | `1.0000000000041538` | `4.15e-12` | `15.773606` | `8.43%` |
| `MBPWavs/3.wav` | `audio/MBPWavs_3_norm.wav` | `-1.882592e-04` | `0.800907` | `0.05243616884302744` | `19.070806x` | `1.0000000002018665` | `2.02e-10` | `15.273942` | `7.54%` |

### Key observations & limitations
- **Channel preservation:** All 3 inputs are genuinely stereo (`1.wav` L/R RMS `0.047906` vs `0.040752`; `2.wav` `0.054727` vs `0.046881`; `3.wav` `0.056395` vs `0.048152`). Outputs remain stereo with a single joint RMS normalization factor applied identically to both channels.
- **Floating-point storage:** Unit RMS is not unit peak. After scaling, peak excursions reach ~`15.27`–`16.59` (`7.54%`–`9.32%` of samples exceed `±1`), so outputs are saved as 32-bit float WAV (`FLOAT`) to prevent clipping.
- **Waveform & press/release structure:** Each full waveform contains approximately 25 repeated keystroke bursts above a quiet floor (consistent with the dataset README). In the 250 ms zoomed windows, a sharp initial press peak is clearly visible; decaying vibrations and smaller secondary fluctuations consistent with release activity appear less starkly separated than in the textbook Figure 3 example (Compagno et al., 2017, Section 4.1.1), especially in `1.wav`.
- **Limitations:** No keystroke segmentation, event extraction, filtering, or denoising is performed. Complete recordings are preserved intact, and qualitative observations do not attempt to infer key identity from waveform shapes.

## 5. Quality and reproducibility
- **How to rerun:** Open `geetanshg-hub_zp_audio.ipynb` in Google Colab (CPU runtime) or local Jupyter with `numpy`, `pandas`, `soundfile`, and `matplotlib` installed, then run all cells from top to bottom. On Colab, Cell 2 clones the dataset into `/content/Keystroke-Datasets`, writes outputs to `/content/geetanshg-hub_zp/`, and Cell 7 packages a `.zip` for download.
- **Checks performed:**
  - All 3 input files verified readable, non-empty, finite, and nonzero.
  - Exact CSV header confirmed: `source_file,collection,label,output_file,sample_rate_hz,duration_s,array_shape,dtype,mean_before,peak_before,rms_before,rms_after,quality_status`.
  - No duplicate rows, no NaNs, array shapes containing commas properly quoted.
  - All 3 saved WAV files reloaded and confirmed `FLOAT` (32-bit float), `44100 Hz`, stereo shape preserved, and `|rms_after - 1.0| <= 1e-6` (max error `2.02e-10`).
  - Cloned `Keystroke-Datasets` working tree verified clean (`git status --porcelain` empty).
- **Observed issues:** None.
- **Completion status:** Complete.
