# Normalized Audio Dataset

# Acoustic Side-Channel Dataset: Audio Normalization

## 1. Contributor and Allocation

- **Contributor:** aayushanand2706-hub
- **Assigned source group(s):** MBPWavs
- **Notebook:** Aayushanand_zp_audio.ipynb
- **Repository:** https://github.com/aayushanand2706-hub/Acoustic_Side_Channel_Attack

### Source and Provenance

- **Recording collection:** MBPWavs
- **Original source files:** Q.wav, R.wav
- **Processed output files:** MBPWavs_Q_norm.wav, MBPWavs_R_norm.wav

The original recordings were retained separately. Normalized outputs are stored in the `audio/` directory.

## 2. Inventory

### Dataset Summary

- **Number of source recordings processed:** 2
- **Collection:** MBPWavs
- **Labels:** Q, R
- **Normalized output format:** WAV, 32-bit floating-point
- **Sampling rate:** Original sampling rate preserved.

### Output Structure

```text
aayushanand2706-hub_zp/
├── README.md
├── [FINAL_NOTEBOOK_NAME].ipynb
├── audio/
│   ├── MBPWavs_Q_norm.wav
│   └── MBPWavs_R_norm.wav
└── metadata/
    ├── metadata_Q.csv
    └── metadata_R.csv
```

### File Properties and Results

Recording-specific properties, including duration, array shape, data type, original mean, peak amplitude, original RMS, reloaded RMS, and quality status, are documented in the corresponding metadata CSV files.

### Processing Method

Each valid recording was independently normalized using unit-RMS normalization:

\[
y[n] = rac{x[n]}{\mathrm{RMS}(x)}
\]

where:

\[
\mathrm{RMS}(x)=\sqrt{rac{1}{N}\sum_{n=1}^{N}x[n]^2}
\]

The target RMS was 1.0, with an absolute verification tolerance of \(10^{-6}\).

### Notebook and Results

The notebook documents:
- Input loading and inspection.
- Audio properties and statistical measurements.
- Independent unit-RMS normalization.
- Saving outputs as 32-bit floating-point WAV files.
- Reloading saved recordings and measuring RMS.
- Verification against the specified tolerance.
- Original versus normalized waveform comparisons, with labeled axes.
- Explanations of observed amplitude changes.

### Missing, Unreadable, or Ambiguous Inputs

- No missing, unreadable or ambiguous inputs were observed, and measures were taken to handle if any did occur

## 3. Quality and Reproducibility

### Environment and Libraries

- **Environment:** Google Colab
- **Python version:** 3.13.18 (main, Oct 26 2026, 15:28:15) [GCC 13.3.0]
- **NumPy:** 2.4.6
- **SoundFile:** 0.14.0
- **Pandas:** 2.2.3
- **Matplotlib:** 3.10.0

### Reproducibility Instructions

1. Open the submitted `.ipynb` notebook in Google Colab.
2. Make the original source recordings available at the paths specified in the notebook.
3. Execute the notebook cells in order.
4. Inspect the generated audio statistics and waveform comparisons.
5. Verify that the saved WAV files retain the original sampling rates and use 32-bit floating-point encoding.
6. Reload the saved WAV files and verify that their measured RMS values are within the specified tolerance.
7. Inspect the generated metadata CSV files.

### Quality Checks

- Independent normalization of each valid recording.
- Preservation of original sampling rates.
- 32-bit floating-point WAV output.
- Reloading and RMS verification after saving.
- Absolute RMS error no greater than \(10^{-6}\).
- Metadata consistency and source identity preservation.
- Original and normalized waveform comparison.

### Limitations and Observed Issues

[Document any implementation issues, missing inputs, unusual audio properties, or limitations encountered.]

### Completion Status

[INSERT FINAL STATUS: COMPLETED / PARTIALLY COMPLETED]

All processed recordings and their corresponding metadata are included in the submission directory.
