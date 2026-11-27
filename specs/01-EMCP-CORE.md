---

## `specs/01-EMCP-CORE.md`

```markdown
# 01 — Emergency Medical Context Protocol (EMCP) Core Specification

**Version:** `0.1.0-draft`  
**Hardware / Terminal Interface License:** CERN-OHL-S v2 (see `LICENSE-HARDWARE.md`)  
**Protocol & Software Specification License:** GNU AGPLv3 (see `LICENSE-SOFTWARE.md`)

---

## 1. Purpose

When a person experiences sudden incapacitation—such as acute appendicitis with bloating, seizure, severe dehydration/electrolyte collapse, anaphylaxis, or accidental drug/medication overdose—static lock-screen **Medical ID** cards often lack acute timeline context from the hours immediately before collapse.

**EMCP** provides first responders (*sapeurs-pompiers*, SAMU, paramedics) with a minimal, structured, **24-hour pre-hospital clinical summary** directly from the patient's locked device via a proximity-authenticated handshake, while preserving strict privacy and preventing mass surveillance.

---

## 2. Core Design Principles

1. **On-Device Execution Only:** All ingestion, classification, and summarization run locally inside the device's **Secure Enclave / Trusted Execution Environment (TEE)** and Neural Processing Unit (NPU). No raw message or call content is uploaded to external clouds for EMCP triage.
2. **Rolling 24-Hour Ephemeral Window:** Only signals within the trailing **24 hours** are retained in the EMCP volatile buffer. Expired records are overwritten automatically.
3. **Slang & Multilingual Clinical Normalization:** Uses a locally running, quantized **Small Language Model (SLM)** (typically 1B–3B parameters) rather than rigid keyword lists to interpret symptoms, dosage/timing clues, street slang, abbreviations, emojis, and multilingual expressions into standardized clinical categories.
4. **Physical Proximity + Hardware PKI Gate:** Data release requires close-range physical verification (**NFC** tap and/or **UWB** short-range bounds) plus cryptographic verification of an authorized responder's hardware-backed certificate.
5. **Immutable Local Audit Log:** Every handshake attempt (granted or rejected) writes a tamper-evident entry with timestamp, responder certificate ID/org, and summary scope.

---

## 3. Data Pipeline

### Stage A: Local Signal Ingestion (Trailing 24 Hours)
* **Messaging & Notifications:** Recent incoming/outgoing SMS/chat notifications containing symptom reports, pain descriptions, or substance/medication mentions (filtered to reduce non-clinical chatter).
* **Voice-to-Text Summaries:** Local on-device transcripts/call logs where available under OS permissions.
* **Biometric & Motion Anomalies:** Sudden fall detection, sustained immobility, or abnormal heart-rate/SpO2 alerts from paired wearables or phone sensors.
* **Static Baseline:** Optional user-configured baseline (blood type, known allergies, chronic conditions, ICE contact).

### Stage B: On-Device Toxicological & Clinical SLM
* Classifies **clinical intent** vs. figurative speech (e.g., distinguishing *"lower right stomach pain getting worse"* or *"took two extra pills + dizzy"* from idioms).
* Normalizes street terms, abbreviations, emojis, and code-switched phrasing into structured clinical tags (e.g., `GI_ABDOMINAL_PAIN`, `NEURO_SEIZURE_SYNCOPAL`, `SUSPECTED_CNS_DEPRESSANT_OR_TOXICOLOGY`, `ELECTROLYTE_GI_LOSS`).
* Generates a concise timeline of high-signal events (recommended cap: **5 to 8 entries**).

### Stage C: NFC / UWB Mutual Handshake & Release
1. Responder terminal initiates close-range contact (**NFC** `< 4 cm` and/or **UWB** distance-bounded link) with the locked phone.
2. Responder terminal presents a hardware-bound **X.509 / PKI responder certificate** issued by a recognized health or civil-defense authority, checked against a current Certificate Revocation List (CRL) / OCSP status.
3. Phone validates signature, freshness nonce, and proximity bound.
4. Phone transmits the distilled **EMCP Triage Summary** (`emcp-triage-summary.json`) over an encrypted session and records the access event in the local audit log.

---

## 4. Dual-Shield Security & Legal Model

* **Technical Shield:** Hardware-backed keys inside the Secure Element/TEE, short-lived responder credentials, rapid revocation for lost/stolen responder tablets, and automatic 24-hour buffer expiration.
* **Legal & Humanitarian Shield:** Designed to pair with national cybercrime/critical-infrastructure statutes and international protections for emergency medical/civil-defense systems so spoofing or maliciously targeting emergency medical handshakes carries severe criminal and cross-border accountability.

---

## 5. Strict Boundary from Forensic Correlation (`WGPCP`)

EMCP is strictly for **immediate medical triage**. Any forensic proximity-correlation capability for investigating crimes (such as drug-facilitated assaults) is specified separately in `02-WGPCP-FORENSIC.md` with separate cryptographic keys and judicial-warrant authorization gates.
