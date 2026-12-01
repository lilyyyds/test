# Kilobot Mikros Emulator — M.Eng. Group Weekly Report

**Week Ending:** November 19, 2026

## 1. Progress This Week

- **Swarm behavior:** Investigated a 3 × 3 Kilobot formation in which robots identify center, edge, and corner positions. Tested coordinated rotation; some robots moved, but the group behavior was not consistently reproduced.
- **Wireless MCU research:** Compared the nRF52840 and ESP32-C6 as compact, integrated-radio options for a revised robot PCB. Examined BLE/Bluetooth Mesh, IEEE 802.15.4, and proprietary 2.4 GHz communication, particularly broadcast and individually addressed commands from the overhead controller (OHC).
- **Hardware and software integration:** Discussed retaining vibration motors and exploring a legless mechanical design. The team also reviewed GitHub-hosted GUI development and cross-platform serial-interface/driver requirements; compatibility testing remains ongoing.

## 2. Plan for the Coming Week

- Complete a five-candidate wireless MCU comparison covering communication modes, software support, package size, cost, power, and available development boards; recommend boards for ordering.
- Begin development-board validation of OHC-to-robot broadcast/unicast messaging and connections to existing sensors, before committing to a custom PCB.
- Investigate inconsistent rotation and localization measurements; check GUI/serial operation on Windows, macOS, and Linux.

## 3. Problems

- **Resolved / clarified:** The proposed communication architecture separates local robot-to-robot IR links from a 2.4 GHz OHC-to-robot channel. A full wireless mesh is not currently required for the OHC link.
- **Open:** Inconsistent robot motion and possible communication gaps remain; earlier four-anchor localization tests showed missing-anchor failures and biased, uncalibrated range estimates. Reliable multi-robot wireless delivery, firmware transfer, GUI driver compatibility, and the final MCU/pin budget have not yet been validated.

## 4. Long-Term Plan / Timeline

The overall goal remains a usable swarm emulator coupled with improved Kilobot hardware and communication. The next critical milestone is selection and hands-on evaluation of a wireless MCU before PCB design. The hardware timeline may be affected if protocol reliability or motion/localization issues are not resolved; the precise status against the original proposal schedule still needs team confirmation.
