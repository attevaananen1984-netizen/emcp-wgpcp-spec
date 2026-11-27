# emcp-wgpcp-spec

# EMCP & WGPCP Open Specification Suite

> **Dual-Licensing Notice:** Hardware, reader/terminal interface, and sensor-integration specifications in this repository are released under **CERN-OHL-S v2** (`LICENSE-HARDWARE.md`). Protocol specifications, on-device inference architectures, and reference schemas are released under **GNU AGPLv3** (`LICENSE-SOFTWARE.md`).

## Overview

This repository defines two **strictly separated** open-source architectures designed for public safety, emergency medicine, and judicial investigations:

1. **Emergency Medical Context Protocol (`01-EMCP-CORE.md`):** An on-device, privacy-preserving pre-hospital triage protocol. It processes recent symptom context, call/message/biometric signals, and slang/toxicological cues locally within a rolling 24-hour buffer and shares a concise clinical summary **only** with cryptographically authenticated first responders (*sapeurs-pompiers*, SAMU, EMS) via close-range **NFC / UWB** handshake.
2. **Warrant-Gated Proximity Correlation Protocol (`02-WGPCP-FORENSIC.md`):** A completely isolated forensic module with separate keys, buffers, and judicial-warrant authorization gates intended for investigating severe crimes (such as drug-facilitated assaults) without turning medical triage into surveillance.

## Architectural Boundaries

* **No Continuous Cloud Surveillance:** Raw messages and personal histories remain on the device; clinical extraction occurs locally on-device with a rolling 24-hour purge window.
* **Separation of Medical & Forensic Keys:** Responder PKI certificates used for medical triage cannot unlock forensic proximity logs, and forensic queries require explicit judicial/oversight authorization.
* **Dual-Shield Security Model:** Combines hardware cryptographic gates (Secure Enclave / TEE + NFC/UWB distance bounding + certificate revocation) with statutory protections for critical life-safety infrastructure.

## Repository Structure

```text
emcp-wgpcp-spec/
├── README.md
├── LICENSE-HARDWARE.md
├── LICENSE-SOFTWARE.md
├── specs/
│   ├── 01-EMCP-CORE.md
│   ├── 02-WGPCP-FORENSIC.md
│   └── 03-THREAT-MODEL.md
└── schemas/
    └── emcp-triage-summary.json
