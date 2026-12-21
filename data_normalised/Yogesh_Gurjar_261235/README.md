 ZeroPulse – Audio Dataset Preparation and Normalization



## 1. Contributor and Allocation

- **Contributor:** Yogesh Gurjar
- **Roll Number:** 261235
- **Collection:** Zoom
- **Allocated keys:** f, g, h
- **Number of source recordings processed:** 3

## 2. Source and Provenance

- **Source repository:** https://github.com/JBFH-Dev/Keystroke-Datasets
- **Source commit:** `2ecdc09b6d1868aae50813f6a6c842bdd52dab06`
- **Source directory:** `Zoom/`
- **Original files:** `f.wav`, `g.wav`, `h.wav`

The source repository contains recordings collected for the research work *A Practical Deep Learning-Based Acoustic Side Channel Attack on Keyboards*.

According to the source README, the Zoom dataset was recorded using Zoom's built-in recording function. Each source file represents 25 keystrokes recorded in the same environment by the same person.

The source repository includes an MIT License. The source README does not separately specify licensing terms for the audio recordings.

## 3. Inventory

Three original WAV recordings were processed.

| Source file | Label | Sample rate | Duration |
|---|---|---:|---:|
| f.wav | f | 32000 Hz | 24.480 s |
| g.wav | g | 32000 Hz | 23.744 s |
| h.wav | h | 32000 Hz | 25.120 s |

All three recordings were successfully loaded and processed. Each original audio array was one-dimensional and had dtype `float64`.

No missing or unreadable allocated recordings were encountered.

## 4. Method and Results

The notebook performs the following operations:

1. Imports the required Python libraries.
2. Loads the three original WAV recordings.
3. Computes the mean amplitude, peak absolute amplitude and RMS of each original recording.
4. Plots the original audio waveforms.
5. Normalizes each recording by dividing its samples by its original RMS.
6. Saves the normalized recordings as 32-bit floating-point WAV files.
7. Reloads the saved files and verifies their sample rates, data types, shapes and RMS values.
8. Generates the metadata CSV.

The normalization formula used is:

`normalized_signal = original_signal / original_RMS`

### Results

| File | Mean before | Peak before | RMS before | RMS after |
|---|---:|---:|---:|---:|
| f.wav | -3.048914e-06 | 0.060059 | 0.001786 | 1.0 |
| g.wav | -1.210529e-06 | 0.043182 | 0.001623 | 1.0 |
| h.wav | -1.891783e-07 | 0.049164 | 0.001888 | 1.0 |

All normalized recordings retain their original sample rate of 32000 Hz and their original array shapes.

### Output files

- `audio/Zoom_f_norm.wav`
- `audio/Zoom_g_norm.wav`
- `audio/Zoom_h_norm.wav`

All output WAV files are stored as 32-bit floating-point audio.

### Software and Library Versions

- Python: Colab runtime
- NumPy: 2.4.6
- Pandas: 2.2.3
- SoundFile: 0.14.0
- Matplotlib: 3.10.0

## 5. Quality and Reproducibility

The notebook contains the preprocessing steps, waveform visualizations, metadata generation and verification checks.

The normalized audio files were reloaded after saving to verify that:

- The sample rate remained unchanged.
- The output dtype was `float32`.
- The array shapes remained unchanged.
- The RMS of each normalized recording was approximately 1.0.

All three recordings passed these checks.

The notebook can be rerun in Google Colab after making the source repository and required Python libraries available.

**Completion status:** All three allocated recordings were processed, normalized, saved and verified successfully."""
