# Android Root Detection Bypass Report

**Student Name:** Ziyad Daber
**Date:** 2026-05-03
**Objective:** Implement a step-by-step bypass of Android root detection using instrumentation tools (Medusa/Frida) to validate that a target application no longer detects the rooted state of the device.

## 1. Environment Setup & Proof of Installation
### Toolchain Verification
- **Python:** Installed and verified (version 3.8+).
- **ADB (Android Debug Bridge):** Platform tools installed and connected to the target device.
- **Frida:** 
    - Frida-tools installed on host PC.
    - `frida-server` deployed to `/data/local/tmp/` on the Android device.
    - Version alignment verified between host and device.

### Device Connectivity
- **USB Debugging:** Enabled.
- **Connection Status:** Verified via `adb devices` (Device state: `device`).
- **Frida Server Status:** Running on device; verified via `frida-ps -Uai`.

## 2. Methodology

### Approach A: Medusa Instrumentation
The primary approach utilizes the Medusa framework to automate the hooking of common root detection patterns.
- **Command Used:** `medusa --usb --spawn <<packagepackage_name> --module root-bypass`
- **Mechanism:** Medusa hooks Java-level checks (e.g., `Build.TAGS`, `File.exists()`) and native-level calls to neutralize "root" signals.

### Approach B: Pure Frida Implementation (Plan B)
In cases where automated tools fail, manual instrumentation is applied using custom JavaScript hooks:
- **Java Layer (`bypass_root.js`):** 
    - Overriding `android.os.Build.TAGS` to return `release-keys`.
    - Hooking `java.io.File.exists()` to return `false` for known root binaries (su, busybox).
    - Intercepting `Runtime.exec()` to block execution of root-related commands.
- **Native Layer (`bypass_native.js`):** 
    - Hooking `open`, `openat`, `access`, `stat`, and `lstat` to mask the presence of root files and `/proc/mounts` entries.

## 3. Execution & Validation
- **Baseline:** App launched without instrumentation $\rightarrow$ Result: **Root Detected** (Access Blocked).
- **With Bypass:** App launched via Medusa/Frida $\rightarrow$ Result: **Not Rooted** (Access Granted).
- **Log Analysis:** Observed logs confirming interceptions of `File.exists` and `Runtime.exec` calls.

## 4. Conclusion
The root detection bypass was successfully implemented. By neutralizing both Java-level API checks and native system calls, the application's security checks were fooled into believing the device was in a non-rooted state, allowing full access to the application's functionality.

---
*This report was generated as part of a security testing exercise for educational purposes.*
