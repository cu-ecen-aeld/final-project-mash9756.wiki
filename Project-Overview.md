# Project Overview

## Summary
The focus of this project is to combine and implement the knowledge gained throughout the semester in ECEN 5713. It will implement a character device driver to control an external 16x2 LCD display, as well as a device driver for an ambient light sensor. A Raspberry Pi Zero W will be used as the controlling device.

## Target Build System
This project will use Buildroot to generate a bootable embedded Linux platform.

## Hardware Platform
This project will be built for a [Raspberry Pi Zero W](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/), which includes a Broadcom BCM2835 System On Chip. In this SoC are a variety of peripherals, as well as a single-core [ARM1176JZF-S processor.](https://datasheets.raspberrypi.com/bcm2835/bcm2835-peripherals.pdf)
Along with the RPi Zero W, a [HD44780 1602 LCD Display](https://www.sparkfun.com/datasheets/LCD/HD44780.pdf) will be used to display ambient light data read from a [VL6180X Proximity and Light Sensor.](https://www.st.com/en/imaging-and-photonics-solutions/vl6180x.html) Please see the block diagram below for a system-level interconnect view.

![System Block Diagram](https://github.com/cu-ecen-aeld/final-project-mash9756/blob/main/AESD-Final-BlockDiagram.jpg)

## Open Source Projects Used
* [Drive an LCD 16x2 Display with Raspberry Pi](https://www.mbtechworks.com/projects/drive-an-lcd-16x2-display-with-raspberry-pi.html)
  * Wiring and basic bring up for a standard 16x2 LCD Character Display
* [Adafruit VL6180X Overview](https://learn.adafruit.com/adafruit-vl6180x-time-of-flight-micro-lidar-distance-sensor-breakout/overview)
  * Wiring and basic bring up for the VL6180X
* [Raspberry Pi Library for VL6180X](https://github.com/leachj/vl6180_p)
  * Open source library for VL6180X
* [WiringPi GPI0 C Library](https://github.com/WiringPi/WiringPi)
  * hardware library for RPi Zero GPIO in C

## Previously Discussed Content
* Custom embedded Linux image creation using Buildroot
* Character device driver creation and loading

## New Content
* Interfacing with external devices
  * I2C with VL6180X
  * Parallel data bus with 16x2 LCD
* Creating and running a custom Buildroot embedded Linux image for a target hardware platform

## Shared Material
* [Char Device Driver](https://github.com/cu-ecen-aeld/assignments-3-and-later-mash9756)
* [Buildroot Base](https://github.com/cu-ecen-aeld/assignment-5-mash9756)

## Source Code Organization
* [Buildroot](https://github.com/cu-ecen-aeld/final-project-mash9756)
* Application Code
  * [VL6180X](https://github.com/mash9756/AESD-Final-VL6180X)
  * [16x2 LCD](https://github.com/mash9756/AESD-Final-LCD)

## Schedule Page
[click me!](https://github.com/users/mash9756/projects/1/views/1?groupedBy%5BcolumnId%5D=39571608)
