# ECG-Analog-Front-End
Project Overview

A multistage electrocardiogram (ECG) analog front-end designed in LTspice for the acquisition, amplification, and conditioning of low-amplitude cardiac signals. The circuit incorporates instrumentation amplification, analog filtering, and power-line interference rejection to support biomedical signal processing.

Circuit Architecture

The circuit consists of six primary stages:

Instrumentation Amplifier: Three-op-amp configuration for differential signal amplification and common-mode rejection.

High-Pass Filter: Designed to reduce DC offsets and low-frequency baseline drift.

Low-Pass Filter: Designed to attenuate high-frequency noise.

Active Twin-T Notch Filter: Designed to suppress 60 Hz power-line interference.

Passive Twin-T Notch Filter: Provides an additional stage of frequency-selective attenuation.

Output Signal Conditioning: Adjusts the output signal for subsequent processing.

<img width="1346" height="365" alt="image" src="https://github.com/user-attachments/assets/bd92ada5-48a6-450d-96c0-3119048bf384" />
