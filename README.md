# Audio Pattern Detection and Repeated Phrase Counting Using MATLAB

## Project Overview
This project was developed as a group academic assignment for the Digital Signal Processing (DSP) course at the Islamic University of Technology (IUT).

The objective was to detect and count occurrences of a target word or phrase within a longer audio recording using MATLAB and digital signal processing techniques.

The approach uses cross-correlation to measure similarity between an audio template and a longer recording. Peak detection is then applied to identify potential occurrences and estimate their corresponding timestamps.

## Technical Approach

The project follows these main processing stages:

1. **Audio Preprocessing**
   - Load the target audio sample and the longer recording.
   - Resample signals when necessary to ensure matching sampling frequencies.
   - Convert stereo signals to mono.
   - Normalize signal amplitudes.

2. **Cross-Correlation**
   - Apply MATLAB's `xcorr()` function to calculate similarity between the template and the input recording.
   - Analyze the correlation output to identify potential matching regions.

3. **Peak Detection**
   - Use MATLAB's `findpeaks()` function to identify candidate occurrences.
   - Apply peak height, distance, and prominence thresholds to reduce false detections.

4. **Timestamp Estimation**
   - Convert detected correlation lags into timestamps.
   - Estimate the positions of repeated words or phrases within the recording.

5. **Visualization and Reporting**
   - Visualize the audio waveform and correlation response.
   - Generate a detection count and corresponding timestamps in a text report.

## Technologies and Concepts

- MATLAB
- Digital Signal Processing (DSP)
- Audio Signal Processing
- Cross-Correlation
- Peak Detection
- Signal Normalization
- Audio Resampling
- Time-Domain Signal Analysis

## Academic Context

- **Course:** EEE 4601 – Digital Signal Processing
- **Institution:** Islamic University of Technology (IUT)
- **Project Type:** Group Academic Project
- **Tools:** MATLAB

## Team Contribution

This project was completed collaboratively as part of a university team assignment.

My Contributions

Performed audio editing and preparation for the project.

Debugged the MATLAB code by identifying and resolving implementation errors.

Assisted in testing the code to ensure the audio-processing workflow functioned correctly.

This project was developed collaboratively. Credit is given to all team members who contributed to its implementation and documentation.

## Project Report

The accompanying project report documents the methodology, implementation approach, parameter selection, and experimental results.

