<h1 align="center">Codesys - PLC Programming IDE on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-6366f1?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Codesys - PLC programming, industrial automation, IEC 61131-3, multi-vendor PLC IDE</i></p>

<p align="center"><img src="./assets/cover.png" alt="Codesys on Windows, reference page banner" width="100%"></p>

<h2 align="center">🖱️ Grab the Installer</h2>

<p align="center">
  <a href="https://jordanjudith1990.github.io/codesys/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Codesys

Codesys is a Windows development environment from CODESYS GmbH for programming programmable logic controllers. It implements the IEC 61131-3 languages, supports fieldbus configuration, and lets engineers target PLCs from many hardware vendors from a single project.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 4 GB | 16 GB |
| Network | 100 Mbit Ethernet adapter | Gigabit Ethernet adapter |
| Storage | 5 GB free space | 20 GB SSD free space |
| Runtime | CODESYS Control Win SL | CODESYS Control Win V3 (64-bit) |

## Recipes

### Recipe 1: Create a new standard project for a target PLC

Start a clean project bound to the controller you actually own.

1. Open File > New Project, select Standard project, and click OK.
2. In the device dialog, pick your PLC vendor and exact model, then choose the programming language.
3. Click OK and confirm the device tree shows the PLC and a PLC_PRG program.
4. Save the project as a `.project` file in a versioned folder.

**Gotcha:** If your exact controller is missing from the list, install its device description file via Tools > Device Repository before creating the project.
​
### Recipe 2: Build and download a program to the PLC

Get your logic compiled and running on the hardware.

1. Press F11 to build the project and read the Messages panel for errors.
2. Click Online > Login and confirm the target address.
3. When prompted that the application differs, choose to download it.
4. Click Online > Start to set the controller to Run.

**Gotcha:** Downloading wipes the PLC's current application and retained data unless you enable the retain flags in the download dialog.

### Recipe 3: Add and configure an EtherCAT master

Bring a fieldbus segment under the project tree.

1. Select the PLC node, then Add Device > EtherCAT Master.
2. Right-click the master and choose Add EtherCAT Slave from the context menu.
3. Enter the vendor and slave name, then assign the station alias or auto-increment address.
4. Double-click the slave to map process data to your I/O variables.

**Gotcha:** The network adapter must be bound in the master settings, and a wrong NIC choice triggers a red bus error at runtime.

### Recipe 4: Trace a live variable with the sampling trace

Capture how a signal behaves over time without an oscilloscope.

1. Open the device tree, right-click Application and choose Add Object > Trace.
2. Click Add Variable and type the instance path of the signal you want.
3. Set the sampling period and click the Start button on the trace toolbar.
4. Let it run, click Stop, then export the recording as a `.trace` file.

**Gotcha:** Variables added to a trace must be reachable in the current application; local variables of unloaded POUs silently record nothing.
​
### Recipe 5: Compare a project against the PLC's running code
​
Find out whether the online application still matches your source.

1. Log in to the controller without downloading.
2. Open Project > Compare and select the active application on the PLC.
3. Review the diff tree; expand modified POUs to see line-level changes.
4. Fix differences or re-download if the running code is stale.

**Gotcha:** Timestamps and compiler version strings often show as differences even when source code matches, so read the diff before re-downloading.

### Recipe 6: Export a library for reuse across vendors

Package shared logic so other projects can consume it.

1. Create a new Library project and add your POUs and interfaces.
2. Open Project > Project Information, fill in title and version, then Save.
3. Right-click the library node and choose Save as Library (`.library`).
4. In another project, open Tools > Library Repository and install the file.

**Gotcha:** The library version string must change on every release or the repository refuses to overwrite the installed copy.

## FAQ

### Can I program PLCs from different vendors in the same Codesys installation?
Yes. Each vendor ships device description files that plug into the single IDE, so the same environment manages mixed fleets as long as the descriptions are installed.
​
### What file types does a Codesys project use?
The main project is a `.project` file. Compiled output, library packages (`.library`), device descriptions (`.devdesc.xml`), and trace recordings (`.trace`) are separate formats you will encounter.

### Does Codesys need a separate runtime on the target machine?
For soft PLCs on a Windows PC, yes. CODESYS Control Win runs as a service that the IDE connects to. Hardware PLCs run their own firmware.

### Can I use Codesys offline without a network connection?
Yes. Project editing, compiling, and simulation all work offline. Only logging into a remote PLC or fetching online changes needs connectivity.

## Notes

CODESYS is a registered trademark of CODESYS GmbH. Vendor names and device models referenced in recipes belong to their respective manufacturers. Feature names and menu paths may differ between Codesys releases and vendor-specific builds.

<!-- m:ced2e65f38 -->
