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

**Go Utility:**
- USB serial communication with Stan firmware
- Receives CV-read temperatures via TCP from Python tool
- Correlates thermistor voltage with temperature
- Local file logging (CSV)
- Prometheus endpoint for Grafana visualization

**Python CV Tool:**
- Webcam capture
- OpenCV-based temperature reading from manufacturer Bluetooth app
- Outputs temperature via TCP socket (localhost, text float per line)

## Related Documentation

- [First Burn Roadmap](../../origin/documentation/source/development/roadmap/first-burn.rst) - Full task breakdown
- [Diesel Fuel Profile](../../origin/documentation/source/specifications/fuel-profiles/diesel.rst) - Parameters to extract

---

**Last Updated:** 2026-01-14
