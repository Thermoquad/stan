# Stan - AI Assistant Guide

> **Note:** This file documents the Stan test stand project specifically.
> Always read the [Thermoquad Organization CLAUDE.md](../../CLAUDE.md) first
> for organization-wide structure and conventions.

## Overview

**Stan** is the test stand system for parameter extraction and Helios verification.
It consists of firmware running on a Pico 2W and PC-based tooling for data
capture and analysis.

## Project Structure

```
apps/stan/
├── firmware/     # Zephyr firmware for Pico 2W
├── tooling/      # Go utility + Python CV subprocess
└── CLAUDE.md     # This file
```

## Purpose

Stan serves two primary functions:

1. **Parameter Extraction** - Capture hardware parameters from the original
   "Universal Diesel Air Heater Controller" during burn cycles
2. **Helios Verification** - Generate fake signals to verify Helios firmware
   behavior before first burn

## Hardware Signals

Stan monitors and/or generates these signals:

| Signal | Extraction Mode | Verification Mode |
|--------|-----------------|-------------------|
| Thermistor | Monitor ADC voltage | Generate PWM to simulate temperature |
| Motor Tach | Monitor pulses (normally high, pulled low per rotation) | Monitor |
| Pump | Monitor pulse duration and period | Monitor |
| Glow Plug | Monitor on/off state | Monitor |

## Components

### Firmware (`firmware/`)

Pico 2W firmware that:
- Streams sensor data via USB serial
- Accepts commands to generate fake signals
- No WiFi - USB serial only

**Serial Protocol:**

Streaming (Stan → Utility):
```
THERM:0.523,TACH:1234,PUMP_DUR:45,PUMP_PER:250,GLOW:0\n
```

Commands (Utility → Stan):
```
SET_THERM:0.400\n
```

### Tooling (`tooling/`)

Pure Go utility using GoCV for computer vision:

- USB serial communication with Stan firmware
- Webcam capture using GoCV (Go bindings for OpenCV)
- Temperature reading from manufacturer Bluetooth app display
- Correlates thermistor voltage with temperature
- Local file logging (CSV)
- Prometheus endpoint for Grafana visualization

**Dependencies:**
- [GoCV](https://gocv.io/) - Go bindings for OpenCV 4

## Related Documentation

- [First Burn Roadmap](../../origin/documentation/source/development/roadmap/first-burn.rst) - Full task breakdown
- [Diesel Fuel Profile](../../origin/documentation/source/specifications/fuel-profiles/diesel.rst) - Parameters to extract

---

## AI Assistant Operations

### Content Integrity Check

To verify consistency across all CLAUDE.md files in the organization, see the **Content Integrity Check** section in the [Thermoquad Organization CLAUDE.md](../../CLAUDE.md).

**How to Request:** Ask the AI assistant to "run a content integrity check on all CLAUDE.md files"

### Content Status Integrity Check

To validate that this CLAUDE.md accurately reflects the actual Stan implementation, see the **Content Status Integrity Check** section in the [Thermoquad Organization CLAUDE.md](../../CLAUDE.md).

**How to Request:** Ask the AI assistant to "run a content status integrity check on stan"

**What Gets Checked for Stan:**

**Current Implementation Status:** Stan is documented but NOT YET IMPLEMENTED. The firmware/ and tooling/ directories exist but contain only .gitkeep placeholder files.

When Stan is implemented, the following should be checked:
- firmware/ directory contains Zephyr project structure (CMakeLists.txt, prj.conf, src/)
- tooling/ directory contains Go project (go.mod, main.go)
- Serial protocol format matches documented examples (THERM:, TACH:, PUMP_DUR:, etc.)
- Signal monitoring capabilities match documented table (thermistor, motor tach, pump, glow plug)
- GoCV dependency is present in go.mod
- Build succeeds for both firmware and tooling components
- Related documentation links are valid

### CLAUDE.md Reload

To reload all organization CLAUDE.md files, see the **CLAUDE.md Reload** section in the [Thermoquad Organization CLAUDE.md](../../CLAUDE.md).

---

**Last Updated:** 2026-01-15
