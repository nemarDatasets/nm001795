# Data and code for: Neurocomputational Mechanisms Underlying Dynamic Impression Updating in Cooperative Partner Choice

This EEG derivative contains outcome-locked event-related potential (ERP) averages for 45 university students. The earlier export labelled two files as 500 Hz resting recordings. The cited release contains no such data and provides no basis for assigning those files to two individuals. The source distributes processed measures, with no continuous EEG or individual EEG trials.

## Source

Qiang Xu, Mengting Qian, Yuman Jiang and Peng Li. [Zenodo release 1.0](https://zenodo.org/records/24333989), DOI [10.5281/zenodo.24333989](https://doi.org/10.5281/zenodo.24333989). The data and this conversion are licensed under CC BY 4.0 (see LICENSE). The source README describes the study, exclusions and processing.

## Participants and scope

Of 48 students tested, one had interrupted recordings and one met a response exclusion criterion. Of the 46 analysed, one had fewer than eight artefact-free trials in a condition. The participant folders contain all 45 remaining participants in the condition-average analysis. The conversion uses the data, channel names, conditions and time axis from data/eeg/erp_condition_averages.npz in partner_learning_data.zip. The ERP conversion excludes the regression coefficients, behavioural data, model results, tabulated EEG measures, preprocessing log and software. These are separate analyses or supporting materials.

## Task and processing

In each of two 144-trial reversal-learning tasks, students predicted whether a partner would cooperate or succeed, rated confidence and saw the outcome. The partnerchoice label covers both tasks. Will denotes willingness to cooperate and Ability denotes ability to succeed. Good and bad indicate positive and negative outcomes. Confirmed and contradicted refer to whether the outcome matched the prediction.

The authors acquired EEG with 64 electrodes (Brain Products) at 1,000 Hz with FCz as reference. They downsampled to 250 Hz, re-referenced to the mastoids, removed ocular components by ICA, filtered at 0.1–30 Hz and baseline-corrected outcome epochs using −200 to 0 ms. The averages retain 60 channels in microvolts.

## Reading the files

Each participant’s eeg folder contains a BrainVision header (.vhdr), float32 data (.eeg), markers (.vmrk), an EEG JSON sidecar and channel and event tables. Each of eight successive segments is a separate condition mean. Reshape the sample axis into eight blocks of 251 samples. Within each block the first sample is −200 ms, sample 51 is outcome onset and the last sample is +800 ms. Events mark block starts at 1.004 s intervals in file order. These times describe storage only. Do not filter across boundaries or interpret file duration as time spent in the experiment.

## Quality control

The NeuralReport summary covers the 45 condition-average files. Its 0.1004 hours measure stored averages only. See derivatives/neuralreport/README.md for the reader limitation and the scope of the check.

## Ethics

The Zenodo record states

> The study was approved by the Ethics Committee of Shenzhen University (SZU_PSY_2024_083); all participants gave written informed consent.

## Earlier conversion

The sourcedata/legacy folder preserves both obsolete exports and their superseded report. Their sizes correspond to the complete 45-person ERP array and 46-person regression array, respectively. The old headers and subject assignments are invalid. Use only the 45 participant folders at the dataset root for analysis.

## File layout
- , , , , , 
-  .. : 
- : , , , 
- : quarantined legacy  and  BrainVision exports retained for provenance

## File layout
- dataset_description.json, participants.tsv, participants.json, CHANGES, LICENSE, README.md
- sub-001/ .. sub-045/: eeg/sub-XXX_task-partnerchoice_{eeg.vhdr,eeg.vmrk,eeg.eeg,eeg.json,channels.tsv,events.tsv}
- derivatives/neuralreport/: report.html, summary.json, dataset_description.json, README.md
- sourcedata/legacy/: quarantined legacy sub-01 and sub-02 BrainVision exports retained for provenance
