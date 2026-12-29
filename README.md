# LibreSDR / ZynqSDR Rev.5 Firmware Workspace

This workspace contains firmware builds, device backups, overclock profiles, upstream source patches, and custom optimization packages for the **LibreSDR / ZynqSDR Rev.5** SDR board.

---

## Hardware Specifications

| Component | Specification |
|-----------|---------------|
| SoC / FPGA | AMD/Xilinx Zynq XC7Z020-1CLG400 (Dual ARM Cortex-A9) |
| Memory | 1 GB DDR3 SDRAM |
| RF Transceiver | AD9363 (configured as `ad9361` / `2r2t`; 70 MHz–6.0 GHz, up to 56 / 61.44 MHz RF bandwidth) |
| Networking | Cadence GEM Gigabit Ethernet (`eth0`, RGMII PHY), mDNS `libre.local`, Web UI port 80, IIO streaming port 30431 |
| Debug Console | FTDI FT4232H USB Serial, Channel C (`/dev/ttyUSB2` on Linux), `115200 8N1` |
| Thermal Baseline | ~45.0 °C die temperature at baseline (per `README_OPTIMIZED.md`) |

---

## Repository / Workspace Layout

| Directory | Contents |
|-----------|----------|
| `device_backup/` | Original SD-card boot partition files: `BOOT.bin`, `boot.bif`, `devicetree.dtb`, `fsbl.elf`, `system_top.bit`, `u-boot.elf`, `uImage`, `ramdisk.image.gz`, `uramdisk.image.gz`, `uEnv.txt` |
| `extracted_base/build_sdimg/` | Extracted upstream `hz12_releases/baseclock_cpu750_ddr525.tar.gz` (750 MHz CPU / 525 MHz DDR) |
| `extracted_overclock1000/build_sdimg/` | Extracted upstream `hz12_releases/overclock_cpu1000_ddr700.tar.gz` (1000 MHz CPU / 700 MHz DDR) |
| `hz12_libresdr_source/` | Upstream patch repository (`LICENSE`: GNU GPLv3); includes `apply.sh`, `patches/`, `README.md`, `zynqsdr_rev5.pdf`; requires Vivado/Vitis 2022.2 |
| `hz12_releases/` | Prebuilt tarballs: `baseclock_cpu750_ddr525.tar.gz`, `overclock_cpu850_ddr600.tar.gz`, `overclock_cpu900_ddr650.tar.gz`, `overclock_cpu1000_ddr700.tar.gz`, `overclock_cpu1100_ddr750.tar.gz` |
| `tezuka_releases/` | Alternative firmware: `tezuka-libre-v0.3.4-rc1-485a315.zip` |
| `libresdr_optimized_package/` | Packaged SD-card firmware: `sdcard_root/`, `overclock_profiles/`, `README_OPTIMIZED.md`; also zipped as `libresdr_optimized_v0.38_package.zip` |
| `libresdr_optimized_build_v2/` | Custom SD-card build with FPGA Optimization Suite v2.0 utilities and sysctl tuning |

---

## Firmware Variants & Overclock Profiles

| Profile | CPU / DDR Clock | `BOOT.bin` SHA-256 Prefix | Source Tarball | Notes |
|---------|-----------------|---------------------------|----------------|-------|
| Base | 750 MHz / 525 MHz | `c18ff0416472` | `baseclock_cpu750_ddr525.tar.gz` | ~20 MSPS continuous; within Zynq 766 MHz CPU spec |
| 850 MHz | 850 MHz / 600 MHz | `f69495bcc0b7` | `overclock_cpu850_ddr600.tar.gz` | Mild overclock |
| 900 MHz | 900 MHz / 650 MHz | `17f7c62969d7` | `overclock_cpu900_ddr650.tar.gz` | Intermediate |
| 1000 MHz | 1000 MHz / 700 MHz | `d56acb629f09` | `overclock_cpu1000_ddr700.tar.gz` | Recommended high-rate profile (~25 MSPS) |
| 1100 MHz | 1100 MHz / 750 MHz | `afae7c7391a1` | `overclock_cpu1100_ddr750.tar.gz` | Max overclock (~27.5 MSPS continuous reported) |

The base profile is in `libresdr_optimized_package/sdcard_root/` (and `libresdr_optimized_build_v2/`), the four overclock profiles are in `libresdr_optimized_package/overclock_profiles/`, and all five release tarballs are in `hz12_releases/`.

---

## What's in `libresdr_optimized_build_v2`

FPGA Optimization Suite v2.0 utilities and sysctl tuning included in the expanded ramdisk (`ramdisk.image.gz` 8,182,568 B / `uramdisk.image.gz` 8,182,632 B, 768 cpio entries):

- `etc/sysctl.conf` — High-bandwidth streaming socket tuning (`net.core.rmem_max=33554432`, `net.core.wmem_max=33554432`, etc.)
- `etc/motd` — Diagnostic command banner
- `etc/init.d/S40network` — Updated network startup script
- `usr/bin/fpga_status` — FPGA Manager state, XADC temp/rails, LOs, ENSM, DMA telemetry
- `usr/bin/dump_axi_regs` — Reads AD9361 RX (`0x7C400000`) and TX (`0x7C420000`) DMA AXI registers via `devmem2`
- `usr/bin/devmem2` — ELF binary for physical memory/AXI register access
- `usr/bin/load_fpga` — Hot-reload FPGA bitstreams via Linux FPGA Manager
- `usr/bin/bench_dma_rx` — RX DMA benchmark (`iio_readdev` on `cf-ad9361-lpc`, defaults: 10,000,000 samples, 1,048,576-byte buffer)
- `usr/bin/bench_network` — Network benchmark (`iperf3`, defaults: `192.168.0.114:5201`, `-t 10 -w 4M`)
- `usr/bin/dsp_ctrl` — ELF binary for hardware DSP control (DDC, packing, TX BRAM, watchdog)

---

## `uEnv.txt` Changes (Optimized vs Base)

| Feature | Optimized (`libresdr_optimized_package/sdcard_root/`) | Base (`extracted_base/`) |
|---------|------------------------------------------------------|--------------------------|
| Line endings | Unix LF (27 lines, 3,794 B) | Unix LF (56 lines, 7,588 B); `device_backup/` has mixed CRLF/LF (59 CRLF, 4 LF; 7,772 B) |
| `uenvboot` | `run loadbootenv; run importbootenv;` | Contains `if test -n $uenvcmd` check |
| `modeboot` | `sdboot` | Not set |
| `bootargs` | `console=ttyPS0,115200 rootfstype=ramfs root=/dev/ram0 rw quiet loglevel=4 clk_ignore_unused` | Not set |
| `attr_name` / `attr_val` | `compatible` / `ad9361` | Not set |
| `mode` | `2r2t` | `1r1t` |
| `ipaddr_eth` | `auto` | Not set |
| `eth_gateway` | `192.168.0.1` (hardcoded) | Not set |
| Removed variables | DFU/Thor/JTAG/QSPI/USB U-Boot variables | Present |

> **Note:** `eth_gateway=192.168.0.1` is hardcoded; adjust if your LAN uses a different subnet/gateway.

---

## Quick Start: Flashing & Connecting

1. **Format** a micro-SD card as FAT32 (MBR).
2. **Copy** contents of `libresdr_optimized_package/sdcard_root/` (base) or `libresdr_optimized_build_v2/` (v2.0 suite) to the SD card root.
3. **Optional**: Replace `BOOT.bin` with one from `libresdr_optimized_package/overclock_profiles/<profile>/BOOT.bin`.
4. **Insert** SD card, connect Gigabit Ethernet, and power via USB.
5. **Connect via**:
   - **SDR++**: PlutoSDR source, DHCP IP or `libre.local`, buffer block size `1000000` for high rates
   - **GNU Radio**: IIO / PlutoSDR Source, URI `ip:<device-ip>`
   - **Web UI**: `http://<device-ip>/`
   - **SSH**: `ssh root@<device-ip>` (password `analog`)
   - **Serial console**: 115200 8N1 (FT4232H Channel C `/dev/ttyUSB2`)
6. **Recovery**: Restore files from `device_backup/` to SD card root.

---

## Building from Source

1. Clone `https://github.com/analogdevicesinc/plutosdr-fw.git` (recursive, branch `v0.38`) into `hz12_libresdr_source/plutosdr-fw_0.38_libre`.
2. Apply the patches and build:
   ```bash
   cd hz12_libresdr_source/
   ./apply.sh
   cd plutosdr-fw_0.38_libre
   export VIVADO_SETTINGS=/opt/Xilinx/Vivado/2022.2/settings64.sh
   export TARGET=libre
   make
   make sdimg
   ```
3. Output: SD-card files in `build_sdimg/`.

> Requires Vivado and Vitis 2022.2 on Ubuntu.

---

## Notes & Caveats

- `libresdr_optimized_v0.38_package.zip` ships the v1 ramdisk (760 cpio entries), *not* `libresdr_optimized_build_v2/` (768 entries).
- `eth_gateway=192.168.0.1` in `uEnv.txt` is hardcoded; adjust for your LAN.
- The `adi_loadvals_pluto` check in `uEnv.txt` is kept verbatim from upstream and resets `attr_val` from `ad9361` to `ad9363a` unless the DTB `model` matches `"Analog Devices PlutoSDR Rev.C (Z7010/AD9363)"`.
- `bench_network` defaults to `192.168.0.114:5201`; adjust target IP as needed.
- For >20 MSPS in SDR++, increase libiio block buffer (e.g., `1000000`) and remove the 20 MSPS cap in SDR++.

---

## License & Attribution

- Upstream source (`hz12_libresdr_source/`) is licensed under **GNU GPLv3** (`hz12_libresdr_source/LICENSE`).
- Based on `day0wl/libresdr-fw` and Analog Devices PlutoSDR `v0.38`.
- Firmware builds derived from `hz12opensource/libresdr` releases.
