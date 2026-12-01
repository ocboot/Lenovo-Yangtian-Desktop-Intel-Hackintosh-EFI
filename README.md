# Lenovo Yangtian Desktop Intel — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-4-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Lenovo Yangtian Desktop Intel** (Desktop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Lenovo Yangtian M4900C** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Yangtian-Desktop-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Yangtian-M4900C-EFI.7z) · [Details](https://ocboot.com/lenovo-yangtian-m4900c-efi/) |
| **Lenovo YangTian M4900T** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Yangtian-Desktop-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-YangTian-M4900T-EFI.7z) · [Details](https://ocboot.com/lenovo-yangtian-m4900t-efi/) |
| **Lenovo Yangtian T4900-V** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Yangtian-Desktop-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Yangtian-T4900-V-EFI.7z) · [Details](https://ocboot.com/lenovo-yangtian-t4900-v-efi/) |
| **Lenovo Yangtian T4900d** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Yangtian-Desktop-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Yangtian-T4900d-EFI.7z) · [Details](https://ocboot.com/lenovo-yangtian-t4900d-efi/) |

## Model Notes & BIOS Settings

### Lenovo Yangtian M4900C

EFI for Lenovo Yangtian M4900C Desktop (i5-6500).

### Lenovo Yangtian T4900-V

Installed via direct HDMI output (few adjustable BIOS options). Tested with an NVMe SSD—SATA drives may work or encounter issues, so using an NVMe SSD is recommended. VGA is not supported.

CFG Lock cannot be disabled in BIOS.

### Lenovo Yangtian T4900d

EFI for Lenovo Yangtian T4900d Desktop (i3-7100).

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Lenovo-Yangtian-Desktop-Intel-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
