
# Stock-GuardPro — Components and Bill of Materials

## 1. Overview

This document records the hardware identified for Stock-GuardPro, its intended functions and outstanding technical requirements.

## 2. Component Register

| Component | Quantity | Intended Function | Status |
|---|---:|---|---|
| Half-bridge load cells | 4 | Detect force and shelf-weight changes | Identified |
| HX711 amplifier module | 1 | Amplify and digitise load-cell signals | Identified |
| ESP32 development board | 1 | Process readings, classify events and transmit data | Identified |

## 3. Component Details

**Half-bridge load cells**

Four sensors are planned beneath the shelf platform to work together in the intended weight-measurement arrangement. A 50 kg rating is currently referenced, but the individual sensor rating and final platform capacity require confirmation.

**HX711 amplifier**

Receives the load-cell bridge signal, amplifies it and converts it into digital readings for the ESP32.

**ESP32 development board**

The intended processing and communication controller. It will calibrate readings into weight values, evaluate weight changes, classify inventory events and transmit structured records to the cloud.

The exact ESP32 board and WROOM module variant remain to be confirmed.

## 4. System Arrangement

**Load cells → HX711 → ESP32 → Cloud service → Monitoring dashboard**

The mechanical shelf arrangement has been developed at the design stage. Hardware mounting and integration are awaiting component procurement and validation.

## 5. Power System

**Status: Under research.**

Current investigation includes battery-cell selection, battery management systems (BMS), power regulation and distribution across four intended locations.

## 6. Outstanding Requirements

- Confirm load-cell models, ratings and bridge wiring.
- Verify complete shelf capacity and mechanical load distribution.
- Confirm ESP32 board and module version.
- Identify the exact HX711 module.
- Complete power-system research.
- Document additional wiring, mounting and enclosure materials.

**Development status:** Components identified; procurement, integration and testing remain pending.

**Project:** Stock-GuardPro | **Organisation:** Smart Sentinel Infrastructure (SSI)

