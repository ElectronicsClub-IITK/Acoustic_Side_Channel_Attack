# ZeroPulse Audio Normalization Submission

## Contributor and Allocation

* **Contributor:** `pixelpirate33_zp`

* **Assigned Source Groups:** `MBPWavs` (`K`, `L`)

* **Notebook Name:** `pixelpirate33_zp_audio.ipynb`

## Source and Provenance

* **Repository URL:** `https://github.com/JBFH-Dev/Keystroke-Datasets`

* **Commit Hash:** `2ecdc09b6d1868aae50813f6a6c842bdd52dab06`

* **Recording Collection:** `MBPWavs`

* **Original Filenames:** `MBPWavs/K.wav`, `MBPWavs/L.wav`

* **Attribution and License:** MIT License

## Inventory

* **Actual Source Count:** 2 assigned WAV files (`K.wav`, `L.wav` out of 36 files in `MBPWavs` and 36 in `Zoom`)

* **Labels:** `k` (from `K.wav`), `l` (from `L.wav`)

* **File Properties:**

  * `MBPWavs/K.wav` (`k`): 44,100 Hz, 2 channels, 896,212 frames, 20.322268 s, `FLOAT` (`32 bit float`), loaded as `float32`

  * `MBPWavs/L.wav` (`l`): 44,100 Hz, 2 channels, 915,901 frames, 20.768730 s, `FLOAT` (`32 bit float`), loaded as `float32`

* **Missing or Unreadable Items:** None. Both assigned files existed, opened with `soundfile`, and were non-empty

## Method and Results

* **Cell Order:**

  1. **Setup & Formatting (Cell 1):** Installs `soundfile`, imports `pathlib`, `sys`, `numpy`, `pandas`, `soundfile`, and `matplotlib.pyplot`, prints working directory and Python executable, and disables axis formatter offsets/scientific limits.

  2. **Dataset Clone & Commit Check (Cell 2):** Changes to `/content`, runs `git clone` for `Keystroke-Datasets`, lists contents, and prints `rev-parse HEAD` (`2ecdc09b6d1868aae50813f6a6c842bdd52dab06`).

  3. **Dataset Overview (Cell 3):** Counts WAV files in `MBPWavs` and `Zoom` and previews the upstream `README.md`.

  4. **Assigned File Inspection (Cell 4):** Prints `sf.info` metadata for `K.wav` and `L.wav`.

  5. **Plotting Helpers & Original Inspection (Cell 5):** Defines `labelString()` and `plot()` (with optional `overlayDict` and outside legend), loads `float32` arrays, stores `(info, shape)` in `fileParams`, transposes to `(2, n)`, and plots the original waveforms.

  6. **Normalization, Export, Reload & CSV (Cell 6):** Normalizes each track to unit RMS, plots `Normalized vs Original` with `rawFiles` overlaid in orange, verifies `|rms - 1| <= 1e-6`, writes 32-bit `FLOAT` WAVs to `/content/pixelpirate33_zp/audio/`, reloads each WAV to re-check RMS and sample rate, builds the 13-column metadata records (`source_file`, `collection`, `label`, `output_file`, `sample_rate_hz`, `duration_s`, `array_shape`, `dtype`, `mean_before`, `peak_before`, `rms_before`, `rms_after`, `quality_status`), and exports `metadata.csv`.

  7. **Packaging & Download (Cell 7):** Creates `pixelpirate33_zp.zip` via `shutil.make_archive` and triggers `files.download`.

* **Library Versions:** 
    * NumPy: `2.4.6`
    * Pandas: `2.2.3`
    * SoundFile: `0.14.0`
    * Matplotlib: `3.10.0`.

* **Measured RMS Before/After & Validation:** Both `K` and `L` passed in-memory and post-reload RMS tolerance checks (`|rms - 1| <= 1e-6`) with `quality_status` recorded as `ok`.

* **Limitations:** Full-recording plots compress roughly 25 keystrokes over \~20 seconds, obscuring individual press/release peaks.

## Quality and Reproducibility

* **How to Rerun:** Open the notebook in Google Colab and run **Runtime -> Restart session and run all** so execution counts are sequential and all disk artifacts match the outputs.

* **Checks Performed:** Non-empty and finite checks via plots and `soundfile` metadata/array loading,, post-reload RMS tolerance (`<= 1e-6`).

* **Observed Issues:**

  * Cell 2 reported `fatal: destination path 'Keystroke-Datasets' already exists and is not an empty directory.` because the repo was already present in `/content`.

* **Completion Status:** Completed