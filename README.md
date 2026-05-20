# Pulse Dye Densitometer Recorder

**Orthopaedics Translational Research Lab (Dartmouth Health)**
[https://www.otelresearch.io/](https://www.otelresearch.io/)
Prof. Jonathan Thomas Elliott

---

## Overview

The Pulse Dye Densitometer Recorder is a real-time photoplethysmography (PPG) acquisition and analysis tool designed to work with the custom Arduino-based Pulse Dye Densitometer hardware. It displays live IR and RED pleth waveforms, estimates heart rate, computes the pulse-oximetry ratio-of-ratios, and during a recording converts that ratio into an ICG concentration curve. Each session is saved both as a full per-sample CSV and as a compact arterial input function (AIF) file for downstream kinetic analysis.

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
│       BOTTOM PLOT — AC Amplitude & R  (→ Δ[ICG] when recording) │
├─────────────────────────────────────────────────────────────────┤
│  [ Record ]   [ Stop ]                                          │
└─────────────────────────────────────────────────────────────────┘
```

### Metadata Fields

Fill in the fields at the top of the window **before pressing Record**. These values are written into the CSV header and the final metadata snapshot at the end of every recording. The **tHb (g/dL)** field is also used to convert the optical ratio into ICG concentration (see below).

| Field | Description |
|-------|-------------|
| SaO2 (%) | Arterial oxygen saturation at time of recording |
| tHb (g/dL) | Total haemoglobin concentration (used for the ICG conversion; defaults to 15.0 g/dL if left blank) |
| Patient ID | Patient or subject identifier |
| Injection ID | Dye injection identifier or run number |
| Notes | Any free-text notes for the session |

### Recording a Session

1. Fill in the metadata fields. Plan to begin recording with a short pre-injection baseline period **before** administering dye.
2. Click **Record**. The button changes to **● REC** and is disabled; the **Stop** button becomes active.
3. The filename being recorded is shown in the centre of the window.
4. Administer the dye once a stable baseline is established.
5. Click **Stop** when the session is complete. The Record button re-enables and a confirmation message appears in the bottom-right corner: `✔ <filename> saved successfully.`

The **Stop** button is disabled until a recording is in progress, and the **Record** button is disabled while recording, to prevent accidental double-starts.

Each session produces **two files**, saved automatically to the same directory as the executable and sharing a common timestamp:

```
ppg_<PatientID>_<InjectionID>_YYYYMMDD_HHMMSS.csv   (full per-sample data)
aif_<PatientID>_<InjectionID>_YYYYMMDD_HHMMSS.csv   (arterial input function)
```

If Patient ID or Injection ID fields are left blank they are omitted from the filenames.

---

## Live Display

### Heart Rate

Heart rate is estimated continuously from the IR channel using a bandpass filter (0.5–3.5 Hz) and a two-stage adaptive peak detector. An initial pass estimates the beat interval, and a second pass enforces a minimum peak spacing scaled to that interval, which reliably rejects the dicrotic notch (preventing it from being miscounted as a second beat). The BPM readout and signal quality indicator update approximately every 0.5 seconds. Signal quality is shown as:

| Indicator | Meaning |
|-----------|---------|
| ●●●●● Excellent | Confidence ≥ 70% |
| ●●●●○ Good | Confidence ≥ 50% |
| ●●●○○ Fair | Confidence ≥ 30% |
| ●●○○○ Poor | Confidence ≥ 10% |
| ●○○○○ Searching… | Confidence < 10% |

### Top Plot — Pleth Waveform

Displays a 10-second rolling window of the IR (dark red) and RED (red) signals in millivolts, with detected systolic peaks overlaid as green markers. The IR and RED channels are drawn on **independent y-axes** so each is scaled to fill the plot, making dye-induced amplitude changes easy to see on both channels regardless of their relative magnitudes.

### Bottom Plot

**When not recording**, the bottom plot displays the beat-by-beat AC amplitude for both the IR and RED channels along with the ratio-of-ratios **R** on a secondary axis. The adaptive bandpass filter used to extract AC amplitude is centred on the detected heart rate frequency (±1.0 Hz); the current filter range is shown above the plots.

**When recording**, the bottom plot switches to a single, clean **ICG concentration** trace (Δ[ICG] in mM) on the primary axis. The AC amplitude traces and the secondary ratio axis are hidden for clarity. The time origin is anchored to the moment Record was pressed, and the axis expands over the course of the session so the entire dilution curve remains visible. The plot reverts to the AC + R view automatically when recording stops.

---

## Ratio-of-Ratios and ICG Concentration

The IR/RED ratio is computed as the standard pulse-oximetry ratio-of-ratios:

```
R = (AC_IR / DC_IR) / (AC_RED / DC_RED)
```

where AC is the peak-to-valley amplitude of the bandpassed beat and DC is the mean signal level over that beat.

During a recording, a baseline value of `R` is automatically captured as the **median of the first three valid beats** after Record is pressed. The displayed and exported ICG concentration is then the baseline-relative change:

```
Δ[ICG] (mM) = (R − R_baseline) × [Hb] (g/dL) × 0.6206
```

`[Hb]` is taken from the **tHb (g/dL)** metadata field. If that field is blank or invalid, a default of **15.0 g/dL** is used. The ICG y-axis auto-scales to fit the data, bounded to a minimum of −0.25 mM and a maximum of 40 mM.

> The ICG conversion requires at least three detected beats after Record is pressed before the baseline is established. Recording a short pre-injection baseline before administering dye satisfies this automatically.

---

## Output Files

### `ppg_*.csv` — full per-sample recording

A plain-text CSV file with a metadata header followed by one row per sample.

**Header (lines beginning with `#`)**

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

**Data Columns**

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
| `R_ratio_of_ratios` | Most recent ratio-of-ratios value, `(AC/DC)_IR / (AC/DC)_RED` |

> **Note for existing analysis scripts:** the final column was previously named `Ratio_IR_RED` and held a simple `AC_IR / AC_RED` ratio. It is now `R_ratio_of_ratios` and holds the perfusion-normalized ratio-of-ratios. Scripts that read this column by name should be updated.

### `aif_*.csv` — arterial input function

A compact file containing the baseline-relative ICG concentration curve, intended for downstream pharmacokinetic / indicator-dilution analysis.

```
SaO2,<value>
[Hb] (g/dL),<value used>
time_s,ICG_mM
0.0000,0.000000
0.8123,0.014300
...
```

- Row 1: SaO2 metadata value
- Row 2: the [Hb] value actually used for the conversion (the entered value, or 15.0 if defaulted)
- Row 3 onward: `time_s, ICG_mM`, with time measured **relative to when Record was pressed**

AIF points are captured at full beat-by-beat resolution, independent of any on-screen display compression, so the saved curve is not degraded by the live view.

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
Ensure the device is connected via USB and that the correct firmware is loaded. Try a different USB cable or port. Check Device Manager to confirm the device appears as a COM port. The application exits cleanly after this dialog — reconnect the hardware and relaunch.

**Heart rate reads "--" or signal quality stays at "Searching…"**
Allow 8–10 seconds for the heart rate algorithm to acquire a lock. Ensure the sensor is properly positioned and the subject is relatively still. The algorithm requires a minimum sampling rate of 10 Hz and at least 20 samples in the analysis window.

**ICG trace does not appear after pressing Record**
The ICG conversion needs at least three detected beats to establish the baseline. During the first few seconds after Record, before the baseline is set, the bottom plot continues to show the AC + R view. Allow a brief baseline period before administering dye.

**Windows Defender or antivirus blocks the .exe**
This is a false positive common with PyInstaller-built executables. Add an exception for the file in your antivirus software, or contact your IT department if you are on a managed system.

**CSV file is empty or missing data columns**
Ensure you press Record before the session begins. The application only writes data to disk while recording is active.

---

## PulseDye Diagnostic Tool

`pulsedye_diagnostic.exe` is a standalone Windows utility for diagnosing
issues with the Pulse Dye Densitometer hardware (ProtoCentral AFE44xx +
Arduino). Run it when the main recorder won't show a waveform or when
you need to report a hardware problem to engineering.

### Usage
Double-click `pulsedye_diagnostic.exe`, or from a command prompt:
pulsedye_diagnostic.exe              # auto-detect COM port
pulsedye_diagnostic.exe COM3         # specify port explicitly


A console window will open and display progress as the diagnostic runs.
When finished (~20 seconds), a popup dialog appears with the full report
and a **Copy to Clipboard** button.

### What it checks

The tool runs nine diagnostic sections in sequence:

| # | Section | Purpose |
|---|---------|---------|
| 1 | Port Scan | Lists every COM port with VID/PID and description |
| 2 | Board Identity | Identifies the Arduino model from a 25-entry VID/PID lookup table (Uno R3, R4 Minima/WiFi, Mega, Nano variants, common clone chips) |
| 3 | Firmware Fingerprint | Resets the device and captures boot output (init messages, version strings, AFE init status, errors) |
| 4 | Raw Bytes | Hex + ASCII dump of post-handshake serial traffic |
| 5 | Line Decode | Tags the first 60 decoded lines as text/status, 4-column candidate, or malformed |
| 6 | Parse Attempt | Token extraction with format detection (integer raw ADC vs float scaled) |
| 7 | Statistics | Per-column mean, std, range; saturation check; column convention verdict |
| 8 | Signal Quality Classifier | Classifies the signal as NORMAL PULSE, FLATLINE, SATURATION, HIGH-FREQ NOISE, or SIGNAL PRESENT |
| 9 | Pipeline Trace | Shows the exact mV values that would reach the recorder's plotter |

### Auto-detection

The tool transparently handles both hardware revisions without any
configuration:

- **Baud rate** — probes 115200, 230400, 57600, 9600 in sequence
- **Numeric format** — INT (raw ADC) vs FLOAT (scaled)
- **Column convention** — IR-first vs RED-first
- **AFE settling** — discards the first ~1 second after init since
  the AFE4490 LED driver and transimpedance amplifier need time to
  stabilise before producing valid samples

### Signal classification

The classifier runs five tests in strict order, each terminal:

1. **SATURATION** — Absolute photodetector channel pinned at the ADC
   rail. Caused by ambient light flooding the detector, bright surfaces,
   poor finger contact, or excessive LED drive current.
2. **FLATLINE** — Sensor not connected, or no finger present.
3. **HIGH-FREQ NOISE** — Defective connector pins (known QC issue with
   the NK7 → DB9 adapter) or unseated probe cable.
4. **NORMAL PULSE** — Healthy waveform: dominant frequency in 30–220
   BPM band, ≥50% of spectral power in that band, ≥0.3% modulation
   depth (real PPG is typically 0.3–5% of DC).
5. **SIGNAL PRESENT — NO CLEAR PULSE** — Signal varies but pattern is
   ambiguous; usually means poor finger placement.

### Results dialog

When the diagnostic completes, a window opens with:

- Colour-coded verdict banner (green for healthy, yellow for fixable
  issues, red for hardware problems)
- Full scrollable diagnostic log
- **Copy to Clipboard** button (turns into "✓ Copied!" for confirmation)
- Instructions to email the output to the engineering team.
- OK button (Enter or Escape also dismisses)

### Reporting issues

If the diagnostic identifies a problem you cannot resolve:

1. Click **Copy to Clipboard** in the results dialog
2. Paste the full output into an email
3. Send to engineering team at OTEL
4. Include a brief description of what you were trying to do and any
   relevant context (sensor type, recent changes, etc.)

The diagnostic output contains everything the engineering team needs
to identify the issue: hardware ID, firmware behaviour, serial format,
column convention, signal statistics, and the classifier's verdict.

### Log file

A copy of the most recent diagnostic output is also written to
`pulsedye_error_log.txt` in the same folder as the executable.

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
| ICG conversion | Δ[ICG] (mM) = (R − baseline) × [Hb] × 0.6206 |
| Default [Hb] | 15.0 g/dL (if tHb field blank) |
| ICG axis bounds | −0.25 to 40 mM |

---

## Version History

| Version | Notes |
|---------|-------|
| v2.0.0 | ICG concentration display and AIF export; ratio-of-ratios calculation; recording-relative compressed display; two-stage adaptive heart-rate detection; independent IR/RED axes; recording-control state handling; multiple stability and shutdown fixes |
| v1.0.0 | Initial release |

---

## Contact

For hardware and firmware enquiries, or to report bugs, please contact the OTEL Research group at Dartmouth Health:
[https://www.otelresearch.io/](https://www.otelresearch.io/)
