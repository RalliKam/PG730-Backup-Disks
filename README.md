# Siemens SIMATIC PG 730 – Backup & System Disks (14-Disk Set)
**FlexOS 386 V2.2.3 • MS-DOS V3.3 • X/GEM • SIMATIC S5 (STEP 5)**

This repository contains raw disk images of the **14-disk backup and system set** (dated **May 22, 1992**) for the **Siemens SIMATIC PG 730** industrial programming device.

These images are preserved for historical archiving of industrial automation hardware, system recovery, and emulation (e.g., in **86Box**, **PCem**, or **QEMU**).

## Included Software Environment

* **Operating System:** Digital Research FlexOS 386 Version 2.2.3 (Real-time multitasking base for S5-DOS/MT)
* **DOS Environment:** MS-DOS Version 3.30 (Dual-boot / S5-DOS/ST partition)
* **Graphical User Interface:** Digital Research X/GEM
* **PLC Programming Software:** Siemens SIMATIC S5 / STEP 5

## Disk Set Overview (14 Disks)

| Disk | Filename | Label / Contents |
| :--- | :--- | :--- |
| **01** | `DISK_01.img` | MS-DOS SYSTEM V3.3                |
| **02** | `DISK_02.img` | FlexOS V2.2/3 1/2                 |
| **03** | `DISK_03.img` | FlexOS V2.2/3 2/2                 |
| **04** | `DISK_04.img` | X/GEM V1.2/3  1/2                 |
| **05** | `DISK_05.img` | X/GEM V1.2/3  2/2                 |
| **06** | `DISK_06.img` | TIGA-Interface V2.05 1/1          |
| **07** | `DISK_07.img` | FlexNet V1.44/A 1/1               |
| **08** | `DISK_08.img` | X/GEM New Collection 1/2          |
| **09** | `DISK_09.img` | X/GEM New Collection 2/2          |
| **10** | `DISK_10.img` | SIMATIC S5 V1.1 1/3               |
| **11** | `DISK_11.img` | SIMATIC S5 V1.1 2/3               |
| **12** | `DISK_12.img` | SIMATIC S5 V1.1 3/3               |
| **13** | `DISK_13.img` | SIMATIC S5 V3.2 1/2               |
| **14** | `DISK_14.img` | SIMATIC S5 V3.2 2/2               |

## Technical Specifications

* **Media Type:** 3.5-inch High-Density (HD) Floppy Disk (1.44 MB)
* **Disk Geometry:** 80 Tracks, 2 Sides, 18 Sectors/Track (512 Bytes/Sector)
* **Image Format:** Raw Sector Image (`.img`)
* **Target Hardware:** Siemens SIMATIC PG 730 (Intel 80386SX)
* **Release / Backup Date:** May 22, 1992

## Restoration & Usage

### 1. Write to Physical Floppy Disks (Windows)
Use **WinImage** or **RawWrite for Windows** to write the `.img` files in raw sector mode onto formatted 1.44 MB floppy disks.

### 2. Emulation (86Box / PCem)
1. Configure a virtual machine with an **Intel 80386SX** CPU, VGA graphics, and a 3.5" 1.44 MB floppy drive.
2. Mount `DISK_01.img` into drive `A:` to boot or run the installation/recovery utility.

## Legal Disclaimer

This archive is provided strictly for **historical preservation, educational purposes, and maintenance of legacy industrial systems**. 
All trademarks, copyrights, and intellectual property rights belong to their respective owners (**Siemens AG**, **Microsoft Corporation**, **Digital Research**). 
Provided "as is" without warranty of any kind.

