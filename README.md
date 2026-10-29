# BR2-Efinix

Welcome to BR2-Efinix.

BR2-Efinix is a custom Buildroot external tree for building Linux for Efinix Sapphire RISC-V SoC. Customized configurations to support Sapphire SoC is given, where OpenSBI, U-boot, Linux, Buildroot configuration files as well as patches are provided.

## Overview

### Buildroot

Buildroot is a simple, efficient and easy-to-use tool to generate embedded Linux systems through cross-compilation. Learn more at [Buildroot](https://buildroot.org/) official website.

### OpenSBI

OpenSBI project provide an open-source reference implementation of the RISC-V SBI specifications for platform-specific firmwares executing in M-mode. Learn more at [OpenSBI](https://github.com/riscv-software-src/opensbi) repository.

### U-Boot

U-Boot is a boot loader for Embedded boards based on RISCV, PowerPC, ARM, MIPS and several other processors, which can be installed in a boot ROM and used to
initialize and test the hardware or to download and run application code. Learn more at [U-Boot](https://github.com/u-boot/u-boot) repository.

### RISC-V Boot Sequence

![alt text](docs/img/boot_sequence.jpg)

image from https://riscv.org/wp-content/uploads/2019/12/Summit_bootflow.pdf

When the board power on, the first stage bootloader copy OpenSBI and U-Boot from SPI flash to external memory (RAM). Then, OpenSBI get executed to initialize the memory, stack pointer, cpus and jump to U-Boot. U-Boot load the Linux kernel and start the Linux.

### Efinix Sapphire RISC-V SoC

The Sapphire SoC is based on the VexRiscv core created by Charles Papon. The VexRiscv core is a 32-bit CPU using the ISA RISCV32I with M, A, F, D, and C extensions, has six pipeline stages (fetch, injector, decode, execute, memory, and writeback), and a configurable feature set. See [RISC-V Sapphire User Guide](https://www.efinixinc.com/docs/riscv-sapphire-ug-v3.2.pdf) from Efinix Support page for more detail on Sapphire SoC.

## Requirements

### System Dependencies

Some libraries and tools are needed to be installed for building Linux.

Tested on Ubuntu 24.04 LTS

```
sudo apt-get update && sudo apt-get upgrade -y
sudo apt-get install -y sed make binutils build-essential bash patch gzip \
bzip2 perl tar cpio unzip rsync file bc wget autoconf automake libtool \
mtools jq minicom python3-pip flex bison python3-jinja2 dosfstools
```

### Buildroot Dependencies

This repo require specific version of Buildroot to work with. See the [VERSION](VERSION) file for the compatible Buildroot version.

### Efinix RISC-V Sapphire SoC version

- 2.2 and above

### Efinity software version version

- [Efinity](https://www.efinixinc.com/support/efinity.php) 2025.2 with patch 4 and above
- Follow the official [documentation](https://www.efinixinc.com/docs/efinity-installation-v2.6.pdf) on installation process.

### Efinity RISC-V Embedded Software IDE

- [v2025.2](https://www.efinixinc.com/support/efinity.php) and above

- Follow the official [documentation](https://www.efinixinc.com/docs/efinity-riscv-ide-2022.2.3.readme.txt) on installation process

- Learn more at the [official website](https://www.efinixinc.com/products-efinity-riscv-ide.html)

### Supported RISC-V Architecture

- This repo provide BSP for Efinix RISC-V SoC
  
  - [Sapphire RV32 SoC](https://www.efinixinc.com/products-riscv.html#pills-riscv)
  
  - [High-Performance Sapphire RV32 SoC](https://www.efinixinc.com/products-riscv.html#pills-hardened)

- List of Supported Linux and U-Boot Drivers
  
  - See the list of supported drivers [document](docs/list_of_supported_drivers.md)

### Supported Boards

| Development board                                                                | RV32 |
| -------------------------------------------------------------------------------- | ---- |
| [Ti375C529](https://www.efinixinc.com/products-devkits-titaniumti375c529.html)   | Y    |
| [Ti375N1156](https://www.efinixinc.com/products-devkits-titaniumti375n1156.html) | Y    |
| [Ti180J484](https://www.efinixinc.com/products-devkits-titaniumti180j484.html)   | Y    |
| [Ti60F225](https://www.efinixinc.com/products-devkits-titaniumti60f225.html)     | Y    |
| [T120F324](https://www.efinixinc.com/products-devkits-triont120bga324.html)      | Y    |

### Hardware Requirements

- Supported Efinix devkit
- 1GB micro SD card
- PMOD microSD card module*
- UART module*
- 3x male-to-female jumper cable*
- 1x MIPI and LVDS extension daughter card
- 2x USB micro cable*
- USB C cable
- External SD Card reader (if integrated SD Card Reader unavailable)
- MicroSD Adapter to adapt MicroSD to SD Card Reader (if MicroSD Card Reader unavailable)
- Ethernet cable

`Note: * only required for Trion T120F324.`

### Hardware Setup

For hardware setup please refer to [setup development board](docs/setup_development_board.md) document.

## Development Flow

The development flow divided into hardware and software. The hardware part more to generating the SoC FPGA bitstream while software more to build Linux kernel and related user space packages.

![alt text](docs/img/development_flow.jpg)

## Hardware: Generate Efinix Sapphire RISC-V SoC

Efinity software is required to generate the Sapphire RISC-V SoC. There are two ways to generate the Efinix Sapphire RISC-V SoC.

### 1. Use preconfigure Efinity project

Preconfigure Efinity project with Linux also provided in the repository for quick start. User just need to unzip the project and load the `soc.xml` project file in the Efinity software and click `Synthesize` button to generate the fpga bitstream.

- **T120F324**
  
  - [boards/efinix/t120f324/hardware/singlecore](boards/efinix/t120f324/hardware/singlecore/)

- **Ti60F225**
  
  - [boards/efinix/ti60f225/hardware/ethernet](boards/efinix/ti60f225/hardware/ethernet/)

- **Ti180J484**
  
  - [boards/efinix/ti180j484/hardware/unified_hw](boards/efinix/ti180j484/hardware/unified_hw/)

- **Ti375C529**
  
  - [boards/efinix/ti375c529/hardware/unified_hw](boards/efinix/ti375c529/hardware/unified_hw)

- **Ti375N1156**
  
  - [boards/efinix/ti375n1156/hardware/soc](boards/efinix/ti375n1156/hardware/soc)

The precompiled bitstream file also provided for quick start in the `hex` format. This file stored in the Efinity project file for each supported development board. By using these files, user are not require to load and compile the Efinity project.

### 2. Generate Custom SoC

Follow these documents to generate the custom soc.

- For Sapphire High Performance SoC on Ti375C529
  
  - [generate Efinix Sapphire High Performance SoC](docs/hw/generate_sapphirehpsoc.md)

- For Sapphire SoC on T120F324, Ti60F225 and Ti180J484
  
  - [generate Efinix Sapphire RISC-V SoC](docs/hw/generate_sapphire_soc_for_linux.md)

## Software: Build OpenSBI, U-Boot and Linux

This build flow uses the Ti375C529 development kit preconfigure Efinity project as an example. For other supported preconfigure Efinity project, refer to the corresponding links provided in the [Use Preconfigured Efinity Project](#1-use-preconfigure-efinity-project) section.

Before proceeding, ensure that the SoC has been generated, or that a suitable precompiled FPGA bitstream is available. This guide describes how to build the Linux image, OpenSBI, and U-Boot for the Ti375C529 development kit preconfigure Efinity project.

To build Linux image on other supported devices see [Build Linux Image](docs/buildroot/build_linux_image.md) document.

1. Set the username and email address on gitconfig
   
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "your@email.com"
   ```

2. Clone this repository.
   
   ```bash
   git clone https://github.com/Efinix-Inc/br2-efinix
   cd br2-efinix
   ```

3. Run `init.sh` script to configure Linux kernel, generate device tree for Linux and U-Boot then, initialize build directory.
   
   ```bash
   source init.sh ti375c529 \
   boards/efinix/ti375c529/hardware/unified_hw/soc.h -u
   ```

   The corresponding precompiled bitstream is available at:
   boards/efinix/ti375c529/hardware/unified_hw/unified_hw.zip

4. Build the Linux.
   
   ```bash
   make -j$(nproc)
   ```

5. The output images are located in `<path/to/br2-efinix/../build_ti375c529/build/images`.
   
   - `sdcard.img` is a Linux image
   
   - `fw_jump.bin` is an OpenSBI image
   
   - `u-boot` is an U-boot image

6. Flash firmware images.
   
   - Follow [Flash firmware image](docs/setup/flash_firmware_image.md) document for flashing the fpga bitstream, opensbi and u-boot into the Ti375C529 devkit.

7. Flash Linux image `sdcard.img` in to SD card.
   
   - you can use [Etcher](https://www.balena.io/etcher/) for Linux
   
   - or, Linux command line to flash the Linux image into SD card. See [flash linux](docs/setup/flash_linux.md) document.

8. Access the board serial console over USB UART. See [accessing uart terminal](docs/setup/accessing_uart_terminal.md) document.

9. Example of Linux boot.

   Note: For the Ti375C529 unified hardware configuration, U-Boot boots Linux from eMMC by default.
   To boot Linux from the SD card, enter the following command in the U-Boot shell after each power-on:

   ```bash
   run sd_bootcmd
   ```

   Alternatively, change the U-Boot bootcmd environment variable to boot from the SD card by default, then save the environment and reboot:
   After saving the environment, U-Boot will use the updated boot command on subsequent boots.

   ```bash
   setenv bootcmd 'run sd_bootcmd'
   saveenv
   ```
   
   ![alt text](docs/img/boot_linux_smp.gif)

10. Use the login prompt as `root` at linux prompt.

11. Run the [demo](docs/demo.md) applications.

## Known Issues

See [known issues](docs/known_issues.md) document.

## Notice

If you use br2-efinix prior to version 2021.05.12, the project might not able to boot up the Linux kernel due to change in bootloader, OpenSBI and U-Boot starting address. You need to recompile the whole project and update the FPGA bootloader accordingly. Refer to [modify bootloader](docs/setup/modify_fpga_bootloader.md) document to update the newer bootloader. Please disregard this notice if you are using Ti60F225 devkit.

## What's Next?

1. You might want to write you own driver or custom application but do no know how to integrate it with Buildroot. See [kernel module and package](docs/buildroot/kernel_module_and_packages.md) tutorial.

2. [Debugging application using GDB/GDBserver](docs/debugging/linux_application_debugging.md)

3. [Debugging Linux Kernel](docs/debugging/debugging_linux_kernel.md)

4. [Build Linux with X11 graphics](boards/efinix/ti375c529/hardware/unified_hw/README.md)

5. [Write to MTD SPI device in Linux](docs/devices/spi/write_to_mtd_device.md)

6. [Configure watchdog](docs/devices/watchdog/watchdog.md)

7. [Boot Linux using eMMC](docs/devices/emmc/emmc.md)

8. [WiFi solution using SDIO](docs/devices/sdio/sdio.md)

9. [Linux network boot](docs/devices/ethernet/uboot_ethernet.md)

## Documentation

1. [Buildroot documentation](https://buildroot.org/docs.html).  
2. [RISCV Sapphire SoC datasheet](https://www.efinixinc.com/support/docsdl.php?s=ef&pn=SAPPHIREDS)  
3. [Sapphire SoC Device Tree Generator](https://github.com/Efinix-Inc/sapphire-soc-dt-generator)
4. [Others documentation](https://github.com/Efinix-Inc/br2-efinix/tree/main/docs)

## License

This project is licensed under the [GPLv2](https://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html) or later.

Buildroot is licensed under the [GPLv2](https://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html) or later with exceptions.
