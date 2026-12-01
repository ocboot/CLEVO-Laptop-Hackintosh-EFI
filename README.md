# CLEVO Laptop — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-2-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **CLEVO Laptop** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Clevo P770DM** | - | - | macOS | [Download 7z](https://github.com/ocboot/CLEVO-Laptop-Hackintosh-EFI/releases/download/latest/Clevo-P770DM-EFI.7z) · [Details](https://ocboot.com/clevo-p770dm-efi/) |
| **Clevo U953** | - | - | macOS | [Download 7z](https://github.com/ocboot/CLEVO-Laptop-Hackintosh-EFI/releases/download/latest/Clevo-U953-EFI.7z) · [Details](https://ocboot.com/clevo-u953-efi/) |

## Model Notes & BIOS Settings

### Clevo P770DM

A rather wild machine: Clevo P770DM (200-series motherboard) with a modded BIOS running a 9th Gen i9-9900T ES with no iGPU, paired with a Kepler-based Quadro K3100M dGPU — amazingly, the dGPU actually works under Big Sur 11.6, making it a true unicorn among Hackintosh machines.

Three key points: the CPU is an ES sample with a modded BIOS; there is no iGPU so everything relies on the K3100M; and there is a Samsung PM981 inside that must be explicitly disabled, requiring a separate drive for macOS installation.

Includes a Xigua Video installation tutorial.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/CLEVO-Laptop-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
