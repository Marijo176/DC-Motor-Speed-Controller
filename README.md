# DC Motor Speed Controller
<p align="center">
  <img src="images/pcb-3d-top.png" height="250">
  <img src="images/pcb-3d-bottom.png" height="250">
</p>

## Overview

Custom analog PWM-based DC motor speed controller designed in KiCad for adjustable motor speed control.

## Hardware Features

* NE555P timer-based PWM generation
* Adjustable duty cycle using a 10 kΩ potentiometer
* N-channel MOSFET low-side switching
* Flyback diode for inductive load protection
* 1N4148W switching diodes
* Screw terminal connectors for power input and motor output

## PCB Specifications

| Parameter | Specification |
|---|---|
| PCB layers | 2 |
| PCB thickness | 1.6 mm |
| Input voltage | 5–12 V (design target) |
| Operating voltage | 5–12 V (design target) |
| Design software | KiCad |

## PCB Layout

<p align="center">
  <img src="images/pcb-layout.png" width="80%">
</p>

## Schematic

<p align="center">
  <img src="images/schematic.png" width="100%">
</p>
