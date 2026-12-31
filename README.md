# eeg-sedation-classifier
Classifying awake vs propofol-sedated brain states from EEG
# EEG Sedation State Classifier

Can a machine learning model tell from brain waves (EEG) whether
a person is awake or sedated with propofol?

## Dataset
- 20 healthy participants, 4 recordings each (80 in total)
- Levels: baseline, mild sedation, moderate sedation, recovery
- 91 channels, 250 Hz, cleaned 10-second epochs
- Source: University of Cambridge (CC BY 2.0 UK)
  https://doi.org/10.17863/CAM.68959

## Day 1: Exploring the data
- Loaded one recording using MNE-Python
- Plotted the raw EEG and its frequency spectrum
- Saw a clear alpha peak near 11 Hz (sedation level not yet checked 
