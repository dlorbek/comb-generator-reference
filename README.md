# Frequency Comb Reference Generator

A compact electronic reference device developed for **validating and characterizing measurement equipment** through the generation of a broadband frequency comb from **9 kHz to 30 MHz**.

The primary focus of the project was the **design and development of a custom PCB**, from the initial circuit design and schematic through PCB layout, assembly, and testing. The completed PCB was then integrated into a standalone device with a power switch, status LEDs, and a loop antenna for transmitting the generated frequency comb. The device operates at an input voltage of 12 V.

![Complete device](images/device1.jpg)

## Overview

The device generates a series of regularly spaced frequency components covering the **9 kHz–30 MHz** frequency range. The generated signal is coupled to a loop antenna, allowing it to be transmitted to nearby measurement equipment without requiring a direct electrical connection.

This makes the device useful as a compact reference source for quickly checking the operation and frequency response of measurement equipment such as spectrum analyzers and RF receivers.

### Key Features

* **9 kHz–30 MHz** frequency range
* Custom-designed PCB
* Frequency-comb signal generation
* Loop antenna for wireless transmission
* Integrated power switch
* LED status indicators
* Standalone enclosure
* Designed for measurement equipment validation

## System Architecture

The overall design consists of the frequency-comb generation circuitry, power supply, control and indication circuitry, and the output loop antenna.

![System block diagram](images/diagram.png)

## PCB Development

The main part of the project was the **development of the custom PCB**.

The PCB design process included:

* Circuit design and component selection
* Schematic development
* PCB layout
* Signal routing and signal integrity considerations
* Power supply and decoupling design
* Component placement
* PCB manufacturing
* Assembly and soldering
* Hardware testing and validation

Particular attention was given to the signal path and power distribution to ensure reliable operation of the frequency-comb generator while keeping the PCB compact enough to fit inside the final enclosure.

![Custom PCB](images/pcb.jpg)

### PCB Schematic

The complete schematic of the developed PCB is available below:

**[Open the PCB schematic PDF](CombGenerator/CombGenerator-eng.pdf)**

## Device Assembly

After the PCB was assembled and tested, it was integrated into the final enclosure together with the power switch, LED indicators, and loop antenna.

![Inside of the device](images/inside.jpg)

The final device was designed to be self-contained and easy to operate. The loop antenna allows the generated frequency comb to be coupled into nearby equipment without requiring a physical electrical connection.

## Frequency Comb

The completed device generates a frequency comb covering:

**9 kHz – 30 MHz**

The output consists of multiple discrete frequency components distributed across the specified frequency range. This provides a convenient broadband reference for observing the response of measurement equipment across a wide portion of the spectrum.

## Measurement Results

The completed device was measured using a specialised spectrum analyser over a distance of 10 m to verify the generated frequency comb and its spectral characteristics.

The measured output demonstrates the individual frequency components across the intended frequency range.

![Frequency comb measurement result](images/result.JPG)

## Validation

Testing of the completed device was performed to verify:

* Correct operation of the frequency-comb generator
* Operation across the intended **9 kHz–30 MHz** range
* Generation of the expected frequency components
* Successful coupling of the signal through the loop antenna
* Correct operation of the completed assembled device


## Project Goal

The goal of this project was to develop not only the frequency-comb generation circuit, but a **complete functional reference device**.

The project therefore covered the full hardware-development process:

**Circuit Design → PCB Design → Assembly → Testing → Device Integration → Measurement**

The final result is a standalone frequency-comb reference device capable of generating and transmitting signals from **9 kHz to 30 MHz** for measurement equipment validation.
