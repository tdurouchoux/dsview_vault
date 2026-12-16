---
already_read: true
date: '2026-12-13'
link: https://github.com/facebookincubator/muse-gadget-sdk
read_priority: 0
relevance: 4
source: null
tags:
- Development_tool
type: Content
upload_date: '2026-12-13'
---

https://github.com/facebookincubator/muse-gadget-sdk

## Summary

Muse Gadgets is an open-source framework for building custom DIY devices (e.g., ESP32, Raspberry Pi) that integrate with Muse, enabling displays, sensors, and other hardware to interact with the AI assistant.

**Core Offerings**
- Open-source SDKs for ESP32, Linux (Raspberry Pi), and Zephyr (BLE push-to-talk for Seeed XIAO nRF54L15).
- Prebuilt ESP32 firmware flashable via [Muse Gadget Web Flasher](https://facebookincubator.github.io/muse-gadget-sdk/) (Chrome/Edge).
- SDK token required for pairing (obtainable via [Gadget SDK Terms](https://gadgets.muse.ai/sdk-terms)).
- Community devices must enable **Allow community devices** in Muse app settings (Developer mode).

**Key Features**
- ESP32: Supports screens, audio I/O, sensors, and H.264/VP8 video streaming (30 fps on 466px round boards).
- Linux: Turns spare hardware into Muse gadgets for sysadmin tasks or Home Assistant integration.
- Zephyr: Offline BLE push-to-talk for Seeed XIAO nRF54L15 (button + mic required).
- Shared C codebase (`xplat/`) for codecs, device sessions, and BLE protocols.

**Technical Details**
- Video streaming: H.264/VP8 decoded on-device (ESP32) via Wi-Fi.
- BLE audio: Uses LC3/SBC codecs (liblc3, libsbc) for ESP32/Zephyr gadgets.
- Wake word: Opt-in via ExecuTorch (ESP-NN) or TensorFlow Lite Micro.
- Power profiling: Board-neutral diagnostic core with USB-free sweeps (PPK2 rules apply).

**Licensing**
- Primary license: Apache 2.0.
- Third-party components retain original licenses (MIT, BSD, CC0, GPL, etc.).
- Full list in repository (e.g., minimp3, Material Icons, LovyanGFX, Twemoji).

**Community & Resources**
- Discord: [Muse Gadgets Community](https://discord.gg/3bhjCkZdd6).
- Documentation: Protocol specs (`protocols/DEVICE.md`, `protocols/ERROR_REPORT.md`), power profiling guides.

## Links

- [Muse Code Developer Documentation](https://developer.meta.com/ai/lp/muse-code/) : Documentation for Muse Code, an agentic coding assistant integrated with the Muse platform, relevant for developers building gadgets or customizing SDKs.
- [ESP Web Tools](https://github.com/esphome/esp-web-tools) : A collection of web-based tools for flashing ESP32 devices, including the Muse Gadget Web Flasher mentioned in the content for easy firmware installation.
- [ExecuTorch Runtime](https://github.com/pytorch/executorch) : A runtime for executing PyTorch models on edge devices, referenced for its ESP-NN delegate used in the opt-in wake word feature of the Muse Gadget SDK.
- [Zephyr RTOS](https://github.com/zephyrproject-rtos/zephyr) : An open-source real-time operating system for resource-constrained devices, relevant for the Zephyr Device SDK mentioned in the content.
- [TinyH264](https://github.com/udevbe/tinyh264) : A lightweight H.264 decoder derived from the Android Open Source Project, used in the Muse Gadget SDK for video decoding on ESP32 devices.


## Topics

![[topics/Library/LVGL]]

![[topics/Library/libvpx]]

![[topics/Library/libopus]]

![[topics/Library/ExecuTorch]]

![[topics/Library/TensorFlow Lite Micro]]

![[topics/Platform/ESP32]]

![[topics/Platform/Raspberry Pi]]

![[topics/Tool/ESP Web Tools]]

![[topics/Tool/BLE]]

![[topics/Model/hey_muse]]