# Pulse Dye Densitometer Recorder

**Orthopaedics Translational Research Lab (Dartmouth Health)**
[https://www.otelresearch.io/](https://www.otelresearch.io/)
Prof. Jonathan Thomas Elliott

---

## Overview

The Pulse Dye Densitometer Recorder is a real-time photoplethysmography (PPG) acquisition and analysis tool designed to work with the custom Arduino-based Pulse Dye Densitometer hardware. It displays live IR and RED pleth waveforms, estimates heart rate, extracts beat-by-beat AC amplitudes, and saves timestamped recordings to CSV for offline analysis.

---

## System Requirements

- **Operating System:** Windows 10 or Windows 11 (64-bit)
- **Hardware:** Arduino Uno R4 WiFi (or compatible Renesas-based device) running the PulseDye firmware, connected via USB
- **No Python installation required** — this is a standalone compiled application

---

## Installation

No installation is needed. Simply download the latest `DH PulseDye.exe` from the [Releases](../../releases) page and place it in a folder of your choosing. CSV recordings will be saved to the same folder as the executable.

> **Windows SmartScreen warning:** Because the executable is not code-signed, Windows may show a "Windows protected your PC" prompt the first time you run it. Click **More info → Run anyway** to proceed. This is expected behaviour for unsigned software distributed outside of the Microsoft Store.

---

## Connecting the Device

1. Connect the Pulse Dye Densitometer to your PC via USB before launching the application.
2. The application will automatically scan all available COM ports and connect to the device. No manual port selection is required.
3. If no device is detected at startup, a dialog will appear prompting you to connect the hardware and restart. The application will not open the main window until a valid device is found.

**Supported device identifiers (auto-detected):**

| VID | PID | Description |
|-----|-----|-------------|
| 0x2341 | 0x1002 | Arduino Uno R4 WiFi |
| 0x2341 | 0x0069 | Arduino Uno R4 (alt) |
| 0x2341 | 0x0369 | Arduino Uno R4 (alt) |
| 0x2341 | 0x1102 | Arduino Uno R4 (alt) |
| 0x045B | any | Renesas-based fallback |

---

## Using the Application

### Startup

On launch, a splash screen is displayed for approximately 3 seconds while the application initialises and scans for the connected device. Click anywhere or press any key to dismiss it early.

### Main Window Layout

```
┌─────────────────────────────────────────────────────────────────┐
│  SaO2 (%)  │  tHb (g/dL)  │  Patient ID  │  Injection ID       │
│  Notes                                                          │
├─────────────────────────────────────────────────────────────────┤
│                        ♥  XX BPM                                │
│              Signal quality: ●●●●● Excellent                    │
│                                                                 │
│         TOP PLOT — Live IR + RED Pleth Waveform                 │
│                                                                 │
│       BOTTOM PLOT — Beat-by-Beat AC Amplitude & IR/RED Ratio    │
├─────────────────────────────────────────────────────────────────┤
│  [ Record ]   [ Stop ]                                          │
└─────────────────────────────────────────────────────────────────┘
```

### Metadata Fields

Fill in the fields at the top of the window **before pressing Record**. These values are written into the CSV header and the final metadata snapshot at the end of every recording.

| Field | Description |
|-------|-------------|
| SaO2 (%) | Arterial oxygen saturation at time of recording |
| tHb (g/dL) | Total haemoglobin concentration |
| Patient ID | Patient or subject identifier |
| Injection ID | Dye injection identifier or run number |
| Notes | Any free-text notes for the session |

### Recording a Session

1. Fill in the metadata fields.
2. Click **Record**. The button will change to **● REC** and grey out. The Stop button will become active.
3. The filename being recorded is shown in the centre of the window.
4. Click **Stop** when the session is complete. The Record button re-enables and a confirmation message appears in the bottom-right corner: `✔ <filename> saved successfully.`

Files are saved automatically to the same directory as the executable, with names in the format:

```
ppg_<PatientID>_<InjectionID>_YYYYMMDD_HHMMSS.csv
```

If Patient ID or Injection ID fields are left blank they are omitted from the filename.

---

## Live Display

### Heart Rate

Heart rate is estimated continuously from the IR channel using a bandpass filter (0.5–3.5 Hz) and peak detection. The BPM readout and signal quality indicator update approximately every 0.5 seconds. Signal quality is shown as:

| Indicator | Meaning |
|-----------|---------|
| ●●●●● Excellent | Confidence ≥ 70% |
| ●●●●○ Good | Confidence ≥ 50% |
| ●●●○○ Fair | Confidence ≥ 30% |
| ●●○○○ Poor | Confidence ≥ 10% |
| ●○○○○ Searching… | Confidence < 10% |

### Top Plot — Pleth Waveform

Displays a 10-second rolling window of the raw IR (dark red) and RED (red) signals in millivolts, with detected systolic peaks overlaid as green markers.

### Bottom Plot — AC Amplitude & Ratio

Displays beat-by-beat AC amplitude for both the IR and RED channels, and the IR/RED amplitude ratio. The adaptive bandpass filter used to extract AC amplitude is centred on the detected heart rate frequency (±1.0 Hz). The current filter range is shown above the plots.

---

## Output CSV Format

Each recording is a plain-text CSV file with a metadata header followed by one row per sample.

### Header (lines beginning with `#`)

```
# PPG Recording
# Date/Time: YYYY-MM-DD HH:MM:SS
# Patient ID: ...
# Injection ID: ...
# SaO2 (%): ...
# tHb (g/dL): ...
# Notes: ...
# Port: COMx  Baud: 115200
# Input format: integer (raw ADC) | float (scaled)
# LSB (mV): 0.000287
# Float scale divisor: 1747627
# AC bandpass half-width: 1.0 Hz
```

A second metadata snapshot is appended at the end of the file when recording stops, capturing any field values that may have been updated during the session.

### Data Columns

| Column | Description |
|--------|-------------|
| `timestamp_sec` | Elapsed time since application start (seconds) |
| `IR_abs_raw` | IR absolute channel — raw ADC counts |
| `RED_abs_raw` | RED absolute channel — raw ADC counts |
| `IR_amb_raw` | IR ambient channel — raw ADC counts |
| `RED_amb_raw` | RED ambient channel — raw ADC counts |
| `IR_abs_mV` | IR absolute channel — millivolts |
| `RED_abs_mV` | RED absolute channel — millivolts |
| `IR_amb_mV` | IR ambient channel — millivolts |
| `RED_amb_mV` | RED ambient channel — millivolts |
| `HR_bpm` | Estimated heart rate at time of sample (BPM) |
| `AC_IR_mV` | Most recent IR beat AC amplitude (mV) |
| `AC_RED_mV` | Most recent RED beat AC amplitude (mV) |
| `Ratio_IR_RED` | Most recent IR/RED AC amplitude ratio |

### Signal Scaling

Raw ADC values can be converted to millivolts using:

```
mV = raw_counts × (1200 mV / 2^22)
     = raw_counts × 0.000287 mV/count
```

For float-format firmware output, raw counts are reconstructed as:

```
raw_counts = float_value × 1747627
```

---

## Troubleshooting

**"No Device Detected" dialog appears on startup**
Ensure the device is connected via USB and that the correct firmware is loaded. Try a different USB cable or port. Check Device Manager to confirm the device appears as a COM port.

**Heart rate reads "--" or signal quality stays at "Searching…"**
Allow 8–10 seconds for the heart rate algorithm to acquire a lock. Ensure the sensor is properly positioned and the subject is relatively still. The algorithm requires a minimum sampling rate of 10 Hz and at least 20 samples in the analysis window.

**Windows Defender or antivirus blocks the .exe**
This is a false positive common with PyInstaller-built executables. Add an exception for the file in your antivirus software, or contact your IT department if you are on a managed system.

**CSV file is empty or missing data columns**
Ensure you press Record before the session begins. The application only writes data to disk while recording is active.

---

## Signal Specifications

| Parameter | Value |
|-----------|-------|
| ADC resolution | 22-bit |
| Full-scale voltage | 1.2 V |
| LSB size | ~0.287 µV |
| Serial baud rate | 115200 |
| Nominal sampling rate | ~100–250 Sa/s (firmware dependent) |
| HR detection range | 30–220 BPM |
| HR bandpass | 0.5–3.5 Hz |
| AC extraction bandpass | HR ± 1.0 Hz |

---

## Version History

| Version | Notes |
|---------|-------|
| v1.0.0 | Initial release |

---

## Contact

For hardware and firmware enquiries, or to report bugs, please contact the OTEL Research group at Dartmouth Health:
[https://www.otelresearch.io/](https://www.otelresearch.io/)
