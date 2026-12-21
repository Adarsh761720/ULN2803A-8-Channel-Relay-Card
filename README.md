# ULN2803A Based 8-Channel Relay Card

## Project Overview

This project is an 8-channel relay control board designed using the ULN2803A Darlington Transistor Array IC.

The board provides an interface for controlling eight independent relays using external digital control signals.

The PCB is designed in KiCad EDA with a focus on compact component placement, organized routing, and easy interfacing.

## Features

- 8 Independent Relay Channels
- ULN2803A Darlington Driver IC
- Individual Relay Status LEDs
- Dedicated Power Input Connector
- Relay Output Connectors (COM, NO, NC)
- Power Indicator LED
- PCB Mounting Holes
- Compact PCB Layout

## Hardware Components

| Component | Description |
|---|---|
| U1 | ULN2803A Driver IC |
| K1–K8 | Relay Modules |
| D1 | Power Indicator LED |
| D2–D17 | Relay Status/Protection LEDs |
| R1–R25 | Resistors |
| C1 | 100nF Capacitor |
| C2 | 10uF Capacitor |
| J1 | Input Connector |
| J2 | Power Input Connector |
| J3–J10 | Relay Output Connectors |
| SW1 | Power Switch |

## Working Principle

The ULN2803A IC is used to drive the eight relay channels.

1. Digital control signals are provided through the input connector.
2. The ULN2803A drives the corresponding relay coils.
3. Individual LEDs indicate relay channel activity.
4. Each relay provides COM, NO, and NC contacts for external load switching.

## Design Software

- KiCad EDA
- PCB Layout Design
- Electronic Circuit Simulation/Design

## Project Files

The repository contains:

- Circuit Schematic
- PCB Layout
- 3D PCB View
- Project Documentation

## Applications

- Home Automation
- Industrial Automation
- Embedded Systems
- Microcontroller Interfacing
- Electrical Load Control

## Important Note

Verify the relay coil voltage, power supply requirements, PCB track current capacity, and contact ratings before connecting external loads.

## Author

Electronics Hardware Design Project

Designed using KiCad EDA.

If you find this project useful, feel free to ⭐ the repository!
