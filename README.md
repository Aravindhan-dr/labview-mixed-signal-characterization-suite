# labview-mixed-signal-characterization-suite
Automated LabVIEW test suite (QMH/Producer-Consumer) for simulated mixed-signal &amp; sensor characterization with FFT, SNR, THD, ENOB, Bode sweep, and Pass/Fail report generation
# LabVIEW-Based Automated Mixed-Signal & Sensor Characterization Test Suite

> **Category:** Software (100% Simulated — No Physical Hardware Required)  
> **Platform:** NI LabVIEW Community Edition (64-bit)  
> **Architecture:** Queued Message Handler (QMH) / Producer-Consumer State Machine

---

## Problem Statement

Validating mixed-signal blocks (amplifiers, filters, ADCs) and automotive/industrial sensors manually is slow, repetitive, and prone to human error. Engineers need an automated, repeatable test framework that can:

- Generate controlled stimulus waveforms (frequency sweeps, step inputs, harmonic distortion, and noise).
- Measure key time-domain and frequency-domain parameters automatically.
- Evaluate every measurement against configurable specification limits (`PASS` / `FAIL`).
- Export structured, timestamped test reports for traceability.

This project builds a **100% software-based LabVIEW Automated Test Suite** using simulated waveforms and modular subVIs—requiring zero external DAQ or benchtop instruments.

---

## Key Features

- **Modular QMH Architecture:** Responsive UI Event Loop decoupled from a Queue-driven Test Engine State Machine.
- **Simulated Signal & Fault Injection:** Configurable sine/step/chirp generator with controllable Gaussian noise, DC offset, and 2nd/3rd harmonic distortion.
- **Simulated DUT Model:** Software-based filter/amplifier transfer function supporting automated frequency sweeps (**Bode Magnitude & Phase Plot**).
- **Spectral & Dynamic Characterization:** Automated calculation of **FFT Power Spectrum, SNR, THD, SINAD, ENOB, Gain, -3 dB Bandwidth, Rise Time, and Overshoot**.
- **Configurable Pass/Fail Engine:** Loads min/max test tolerances from `configs/test_specs.csv` and flags out-of-spec results immediately.
- **Automated Reporting:** Exports timestamped **CSV** and summary **HTML** test reports.

---

## System Architecture

```mermaid
flowchart LR
    A["UI Event Loop\n(Start / Stop / Load Spec / Export)"] -->|"Queue Messages"| B["Test Engine State Machine\n(QMH Loop)"]
    B --> C["Signal_Generator.vi\n(Stimulus + Noise/Harmonics)"]
    C --> D["DUT_Model.vi\n(Simulated Filter / Sensor)"]
    D --> E["Spectral_Analysis.vi\n(FFT, SNR, THD, SINAD, ENOB)"]
    E --> F["Spec_Evaluator.vi\n(Pass/Fail Limits from CSV)"]
    F --> G["Report_Generator.vi\n(CSV / HTML Export)"]
```

---

## Repository Structure

```text
labview-mixed-signal-characterization-suite/
├── README.md
├── .gitignore
├── MixedSignalSuite.lvproj        # Main LabVIEW project file
├── Main.vi                        # Top-level QMH Front Panel & Block Diagram
├── subVIs/
│   ├── Signal_Generator.vi        # Simulated waveform + noise/distortion injection
│   ├── DUT_Model.vi               # Simulated filter/amplifier/sensor model
│   ├── Spectral_Analysis.vi       # FFT, SNR, THD, SINAD, ENOB calculation
│   ├── Spec_Evaluator.vi          # Limit checker against CSV specs
│   └── Report_Generator.vi        # Timestamped CSV/HTML exporter
├── configs/
│   └── test_specs.csv             # Configurable min/max spec limits
└── sample_reports/
    └── sample_report.csv          # Sample automated test report
```

---

## Prerequisites & Setup

1. Install **NI LabVIEW Community Edition** (free for personal/learning use).
2. Clone or download this repository.
3. Open `MixedSignalSuite.lvproj` in LabVIEW.
4. Run `Main.vi`, load `configs/test_specs.csv`, and click **Start Test**.

---

## Evaluation Metrics & Results Template

| Parameter | Target Spec | Measured Value | Status |
| :--- | :---: | :---: | :---: |
| SNR (dB) | `>= 60 dB` | *TBD* | *TBD* |
| THD (%) | `<= 1.0 %` | *TBD* | *TBD* |
| SINAD (dB) | `>= 58 dB` | *TBD* | *TBD* |
| ENOB (bits) | `>= 9.3 bits` | *TBD* | *TBD* |
| -3 dB Bandwidth (Hz) | *Per spec CSV* | *TBD* | *TBD* |
| Test Execution Time (s) | `< 5 s / sweep` | *TBD* | *TBD* |

---

## Roadmap

- [ ] **Step 1:** Create `MixedSignalSuite.lvproj` and `Signal_Generator.vi`
- [ ] **Step 2:** Implement `DUT_Model.vi` and automated Bode sweep
- [ ] **Step 3:** Build `Spectral_Analysis.vi` (FFT, SNR, THD, SINAD, ENOB)
- [ ] **Step 4:** Add `Spec_Evaluator.vi` and `Report_Generator.vi`
- [ ] **Step 5:** Integrate all subVIs into `Main.vi` (QMH) and record demo screenshots

---

## Future Enhancements

- Add optional NI-DAQmx / VISA instrument wrapper so the same test engine can switch seamlessly between **Simulated Mode** and **Hardware Mode**.
- Add statistical yield analysis across N Monte Carlo runs (histogram & Cpk calculation).
