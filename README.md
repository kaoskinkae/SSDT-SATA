# SSDT-SATA · Renaming a SATA controller in macOS

> **Original work and credits**
>
> **[Dortania](https://dortania.github.io/Getting-Started-With-ACPI/)** is credited for the Rename-SSDT approach in the [original acknowledgment](./License). This guide applies that approach to SATA controller naming.

[![focus · SAT0](https://img.shields.io/badge/focus-SAT0-166b72?style=flat)](https://github.com/kaoskinkae/SSDT-SATA/releases) [![GitHub release downloads](https://img.shields.io/github/downloads/kaoskinkae/SSDT-SATA/total?label=downloads&color=385878)](https://github.com/kaoskinkae/SSDT-SATA/releases)

This optional example presents a controller named `SAT0` or `SAT1` as `SATA`. If your goal is to recover missing drives, first diagnose the controller and driver. A display name alone cannot restore access to a disk.

The [SSDT-SATA.zip (SSDT-SATA)](https://github.com/kaoskinkae/SSDT-SATA/releases/tag/SSDT-SATA) release includes the DSL source and compiled AML. Start with the source so you can compare the paths before loading anything.

## What the archive contains

The supplied source targets `\_SB.PCI0.SAT0` and creates `SATA` at `_ADR = 0x00170000` (device 23, function 0). A SAT1 controller needs an adapted source. With iASL 20200925 the bundled DSL compiled to a byte-for-byte match for the bundled AML. That checks the package, not the target machine.

## Match the firmware

Open your DSDT in MaciASL and search for `SAT`. Record the full path, including the parent PCI bus. Match each external reference and scope in the example to your own tables. Check for an existing `SATA` device and any existing `_STA` methods before adding definitions.

## How the example works

The Darwin-specific branch hides the original device with a status of `Zero` and exposes the replacement with `0x0F`. Review the non-Darwin branch as well if you boot other systems through OpenCore.

## Verify the change

1. Save a working EFI on a separate bootable drive. Record the attached disks before testing.
2. Compile the adapted source as `SSDT-SATA.aml`. Copy it to `EFI/OC/ACPI/` on the test EFI and enable it under **ACPI → Add**.
3. Boot macOS and compare the controller path in IORegistryExplorer with the PCIe entry in Hackintool. Confirm every original disk is present. If any are missing, revert to the backup.

## Screenshots

![Screenshot](https://github.com/user-attachments/assets/96ed2781-c61d-499d-a685-7e50b11d20db)

![Screenshot](https://github.com/user-attachments/assets/c0680600-786f-4232-923b-bc326d7df99e)

![Screenshot](https://github.com/user-attachments/assets/03ed820c-5395-45dd-b67e-6de3c7d687ad)

![Screenshot](https://github.com/user-attachments/assets/fdbf3a17-c51b-483b-b2da-0896178aa1f0)

![Screenshot](https://github.com/user-attachments/assets/0eba83c5-5d7b-4c40-86c8-1c166f40a054)

[Verify the ZIP checksum](https://github.com/kaoskinkae/kaoskinkae/blob/main/CHECKSUMS.md#ssdt-sata) · [Creator directory](https://github.com/kaoskinkae/kaoskinkae/blob/main/CREDITS.md)

[![GitHub · kaoskinkae | YouTube · Hackintosh España — More than a club...](https://raw.githubusercontent.com/kaoskinkae/kaoskinkae/main/assets/signature.svg)](https://www.youtube.com/channel/UC9ZWGmlQehkUruNIhNRYwBw)
