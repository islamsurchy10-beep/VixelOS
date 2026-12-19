# Vixel OS

![Status](https://img.shields.io/badge/Status-Booted%20on%20Bare%20Metal-brightgreen)
![Architecture](https://img.shields.io/badge/Architecture-ARM64%20Hybrid-orange)
![Build](https://img.shields.io/badge/Build-v8-blue)
![Beta Target](https://img.shields.io/badge/Beta%20Target-SM--A145P-green)
![Developer](https://img.shields.io/badge/Developer-Solo%20Project-purple)

Welcome to **Vixel OS** (formerly known as **Arc OS**) — an independent mobile operating system lovingly built from the ground up for real **ARM64** hardware. 

The idea behind Vixel OS is simple: keep the reliability of the stock Android/Linux kernel for hardware and drivers, while gently replacing the heavy Android userspace with a clean, lightweight **Rust** stack and a **Slint** interface. What began as early experiments in Termux has now grown into a real system booting directly on physical hardware.

> **Device Availability:** Initial **Beta releases** are being prepared first for the **Samsung Galaxy A14 (`SM-A145P`)**, with plans to gradually expand support to additional smartphones and ARM64 devices as the project matures.

---

## First Bare-Metal Boot & UI Previews (`SM-A145P`)

Seeing Vixel OS come to life on a real **Samsung Galaxy A14 (`SM-A145P`)** screen for the first time has been a special milestone. Here are a few early photos straight from the device:

![Vixel OS Home Screen on Bare Metal](https://raw.githubusercontent.com/islamsurchy10-beep/VixelOS/main/bootos.jpg)
![Vixel OS UI Preview 1](https://raw.githubusercontent.com/islamsurchy10-beep/VixelOS/main/uios.jpg)
![Vixel OS UI Preview 2](https://raw.githubusercontent.com/islamsurchy10-beep/VixelOS/main/uios1.jpg)

---

## Architecture & Core Design

Vixel OS is designed to stay fast, modular, and approachable while respecting the hardware it runs on:

* **Hybrid Kernel & Custom Rust Userspace:** Keeps the stock Android/Linux kernel underneath so existing hardware drivers remain accessible, while replacing the upper Android userspace with a custom native **ARM64** stack written in **Rust**.
* **Slint UI Shell & Native Linux KMS Rendering:** Built around a **Slint-based UI shell** rendering directly via **Linux KMS** on bare metal—moving away from earlier Termux-dependent prototypes. The interface aims for a calm, modern feel with Liquid Glass styling, smooth animations, multi-touch input, and a custom on-screen keyboard.
* **Everyday Hardware Integration (v8):** The latest **v8** milestone brings native hooks for essential phone features including battery status reading, torch/flashlight control, and responsive CPU input boosting.

---

## Flashing, Builds & the `.apkg` Ecosystem

To keep installation and app management straightforward without relying on heavy external stores, Vixel OS explores its own lightweight tooling:

* **Flashable Odin Archives:** Test builds are packaged as flashable **Odin AP `.tar`** archives designed to replace the Android userspace while keeping stock firmware components intact.
* **Custom `.apkg` Package Format:** A standalone packaging format made specifically for installing and managing apps inside Vixel OS.
* **Android APK Converter:** Built-in tooling is in development to help convert and run existing Android `.apk` files inside the Vixel OS environment.
* **Developer-Friendly Stack:** Focuses on native **ARM64** binaries alongside **Rust**, **Slint**, **TypeScript**, and **JavaScript** tooling.

---

## Built-In System Suite

Vixel OS is being shaped around a thoughtful set of everyday apps designed to match its clean look and feel:

* **Web Browser** — A lightweight browser for everyday reading and navigation.
* **File Manager** — Simple, organized access to local storage and files.
* **Camera** — Direct integration for capturing photos and video.
* **Security Center** — Straightforward controls for system protection and privacy.
* **System & Process Manager** — Clear tools for checking performance, running processes, and device settings.
* **Native Games** — Small, optimized titles built specifically for the OS.

---

## Development Roadmap

Progress is taken one careful step at a time:

- [x] Hybrid kernel & Rust userspace architecture design
- [x] Transition from Termux prototyping to native Linux KMS & Slint UI shell
- [x] Matte-titanium / Liquid Glass visual styling & custom on-screen keyboard foundation
- [x] `.apkg` package format specification & Android APK converter design
- [x] v8 integration for multi-touch, battery status, torch control & CPU input boosting
- [x] First bare-metal boot on real **Samsung Galaxy A14 (`SM-A145P`)** hardware
- [ ] Live network/Weather sync & continued hardware driver tuning
- [ ] Public **Beta Release** (Odin AP `.tar` builds & `.apkg` tooling) for `SM-A145P`
- [ ] Gradual expansion to additional ARM64 smartphones

---

## About the Creator

**Vixel OS** is independently designed, engineered, and maintained as a solo project by **Islam Surchy**, a **15-year-old developer from Kurdistan**. 

Every part of this journey—from researching kernel handoffs and writing the Rust userspace to shaping the Slint interface, testing bare-metal builds on the `SM-A145P`, and sharing early previews—is built step by step out of curiosity and a love for systems programming.

Thank you for stopping by and following along as Vixel OS grows.
