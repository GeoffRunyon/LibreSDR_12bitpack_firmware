# Optimized Firmware Package for LibreSDR / ZynqSDR Rev.5

This package is optimized specifically for the **LibreSDR Rev.5** (Xilinx Zynq XC7Z020 + 1GB DDR3 RAM + AD9363/AD9361).

---

## 1. Hardware Capabilities of this Unit
* **FPGA / SoC:** AMD/Xilinx Zynq XC7Z020-1CLG400 (Dual ARM Cortex-A9)
* **Memory:** 1 GB (1024 MB) DDR3 SDRAM
* **RF Transceiver:** AD9363 operating in unlocked **AD9361 2R2T** (Dual-Channel MIMO) mode
* **Tuning Range:** 70 MHz to 6.0 GHz
* **Sample Rate:** Up to 56 / 61.44 MHz RF bandwidth
* **Network:** Cadence GEM Gigabit Ethernet (`eth0`) with IEEE 802.3 RGMII PHY
* **Thermal Operating Profile:** ~45.0 °C die temperature at baseline (excellent thermal headroom)
* **Debug Port:** FTDI FT4232H Quad High-Speed USB Serial (Console on Channel C at 115200 8N1)

---

## 2. Optimizations Included in this Package

### A. Automatic Boot Fix
* **Eliminated U-Boot Syntax Error:** Removed the broken conditional check `test -n $uenvcmd` and DOS `\r\n` line endings that previously caused the unit to stall indefinitely at the `LIBRESDR>` prompt.
* **Streamlined Autoboot:** `uEnv.txt` automatically loads kernel, devicetree, and ramdisk from SD and boots Linux without manual serial intervention.

### B. Network & IP Optimization
* **Auto-DHCP:** Configured `ipaddr_eth=auto` so the device automatically obtains an IP from your home/lab router via DHCP.
* **mDNS / Zeroconf:** Accessible as `libre.local` or via assigned DHCP IP.
* **On-board Web UI:** Active on Port 80 (`http://<device-ip>/`).
* **IIO Streaming Server:** Active on Port 30431 (`ip:<device-ip>`).

### C. AD9361 2R2T MIMO Unlocked
* Both RX1/TX1 and RX2/TX2 RF paths are enabled in full FDD mode (`mode=2r2t`, `attr_val=ad9361`).

### D. Overclocking Profiles
The default `BOOT.bin` in `sdcard_root/` runs at the reliable base clock:
* **Base Profile:** CPU **750 MHz**, DDR **525 MHz** (~20 MSPS continuous)

Additional pre-compiled profiles are provided in the `overclock_profiles/` folder:
* **`850MHz_CPU_600MHz_DDR`**: Mild overclock for extra processing margin.
* **`900MHz_CPU_650MHz_DDR`**: Intermediate clocking.
* **`1000MHz_CPU_700MHz_DDR`**: Recommended for high sample rates (~25 MSPS continuous over Gigabit Ethernet).
* **`1100MHz_CPU_750MHz_DDR`**: Maximum overclock (~27.5 MSPS continuous with SDR++ / Ubuntu).

To apply an overclock profile:
Simply copy the `BOOT.bin` from the desired profile subfolder in `overclock_profiles/` and overwrite `BOOT.bin` on your SD card.

---

## 3. Quick Installation onto SD Card
1. Format a micro-SD card as **FAT32** (MBR partition scheme).
2. Copy all files from inside `sdcard_root/` directly to the root of the micro-SD card:
   * `BOOT.bin`
   * `devicetree.dtb`
   * `uImage`
   * `uramdisk.image.gz`
   * `uEnv.txt`
   * `system_top.bit`
   * `fsbl.elf`
   * `u-boot.elf`
   * `boot.bif`
3. Eject the SD card and insert it into the LibreSDR SD card slot.
4. Plug in the Ethernet cable and power up the device via USB.
5. Within 15–20 seconds, the Ethernet LED will light up, the device will obtain an IP via DHCP, and services will be live.

---

## 4. Connecting SDR Applications
* **SDR++:** Select source **PlutoSDR**, set IP Address to `192.168.0.117` (or your device's DHCP IP or `libre.local`). Set buffer block size to 1,000,000 for high sampling rates.
* **GNU Radio:** Use IIO Device Source / PlutoSDR Source with URI `ip:192.168.0.117`.
* **SSH Access:** `ssh root@<device-ip>` (Default password: `analog`).
* **Web UI:** Navigate to `http://<device-ip>/` in your web browser.

