# Vixel OS

![Status](https://img.shields.io/badge/Status-Booted%20on%20Bare%20Metal-brightgreen)
![Architecture](https://img.shields.io/badge/Architecture-ARM64%20Hybrid-orange)
![Beta Target](https://img.shields.io/badge/Beta%20Target-SM--A145P-green)
![Developer](https://img.shields.io/badge/Developer-Solo%20Project-purple)

**Vixel OS** (formerly known as Arc OS) is an independent, high-performance mobile operating system booted on real **ARM64** hardware. Built on a hybrid architecture that keeps the stock Android/Linux kernel while replacing the Android userspace with a custom **Rust** stack, Vixel OS delivers a fast, modular, hardware-accelerated mobile experience.

> **Device Availability:** Initial **Beta releases** target the **Samsung Galaxy A14 (`SM-A145P`)** first, with support for **additional smartphones and ARM64 devices** planned in future updates.

---

## First Bare-Metal Boot & UI Previews (`SM-A145P`)

Vixel OS running natively on the **Samsung Galaxy A14 (`SM-A145P`)**:

![Vixel OS Home Screen on Bare Metal](https://raw.githubusercontent.com/islamsurchy10-beep/VixelOS/main/vixel-os-bare-metal.jpg)
![Vixel OS UI Preview 2](https://raw.githubusercontent.com/islamsurchy10-beep/VixelOS/main/vixel-os-ui-2.jpg)
![Vixel OS UI Preview 3](https://raw.githubusercontent.com/islamsurchy10-beep/VixelOS/main/vixel-os-ui-3.jpg)

---

## Architecture & Core Design

* **Hybrid Kernel & Rust Userspace:** Retains the stock Android/Linux kernel for hardware and driver compatibility while replacing the Android userspace and system logic with a custom native **ARM64** stack written in **Rust**.
* **Flagship Shell & Liquid Glass UI:** Engineered with a custom UI shell built using **Rust, TypeScript, JavaScript, HTML, and CSS**, combining a matte-titanium industrial aesthetic, **Liquid Glass shaders**, native touchscreen input, and a built-in custom on-screen keyboard.
* **Hardware-Accelerated & Modular:** Designed without heavy Android framework layers for responsive rendering, process control, and sandboxed app execution.

---

## App Ecosystem & `.apkg` Format

* **Proprietary `.apkg` Package Format:** Standalone application packaging and installation system designed to work independently of traditional app stores.
* **Integrated Android APK Converter:** Includes built-in tooling to convert and run existing Android `.apk` packages inside Vixel OS.
* **Developer-Friendly Stack:** Supports native **ARM64** binaries alongside **Rust**, **TypeScript**, and **JavaScript** for building applications.

---

## Built-In System Suite

Vixel OS ships with native core applications designed around its interface:
* **Web Browser:** Fast, lightweight native browser.
* **File Manager:** Built-in storage and file management tool.
* **Camera:** Direct hardware-integrated camera app.
* **Security Center:** System protection and security controls.
* **System & Process Manager:** Real-time process management, system tools, and advanced settings.
* **Native Games:** Built-in playable titles optimized for Vixel OS rendering.

---

## Development Roadmap

- [x] Hybrid kernel & Rust userspace architecture strategy
- [x] Matte-titanium UI, Liquid Glass shaders & custom on-screen keyboard
- [x] `.apkg` format specification & Android APK converter design
- [x] First bare-metal boot on **Samsung Galaxy A14 (`SM-A145P`)**
- [ ] Live network/Weather sync & full hardware driver tuning
- [ ] Initial **Beta Release** for Samsung Galaxy A14 (`SM-A145P`)
- [ ] Expanding hardware support to additional smartphones

---

## About the Creator

**Vixel OS** is independently designed, engineered, and built entirely from scratch by **Islam Surchy**, a **15-year-old solo developer from Kurdistan**. Every part of the project—from system architecture and UI shaders to the `.apkg` ecosystem and built-in tools—is developed single-handedly without an external team.
