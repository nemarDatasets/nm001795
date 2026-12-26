# NeuralReport Quality Control & Feasibility Report

Automated signal quality and feasibility summary for `Data and code for: Neurocomputational Mechanisms Underlying Dynamic Impression Updating in Cooperative Partner Choice`.

- **QC Status**: PASSED
- **Modality**: EEG
- **Tier**: light
- **NeuralReport Mode**: metadata_timeline_qc
- **Subjects Analyzed**: 45
- **Recordings Loaded**: 45 / 45
- **Total Recording Duration**: 0.1004 hours
- **Sampling Frequencies (Hz)**: 250.0
- **Channel Counts**: {'min': 60, 'max': 60, 'median': 60.0, 'unique': [60]}
- **Bad Channel Fraction**: 0.0000

## Scope

This check covers the 45 ERP files only. The duration is the combined length of the stored condition averages. It cannot estimate acquisition time. The metadata and timeline reader requires a raw stream, so the QC input omitted RecordingType and EpochLength while retaining the same samples, event tables and segment markers. The distributed sidecars identify the epoched layout. The report does not assess the original trials or the quality of the source preprocessing.
