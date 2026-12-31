# BIGTREETECH CB1 + BTT-HDMI7 (`7.3.11-custom` Kernel) — Build, Setup & Troubleshooting Guide

A reproducible runbook for building a lean mainline **`7.3.11-custom`** Linux kernel on a **BIGTREETECH CB1** and running **Klipper, Moonraker, Mainsail, and KlipperScreen** with a **BIQU BTT-HDMI7** (`04d9:8030`, USB HID touch + HDMI) display.

## 1. Target Stack & Baseline Verification

* **Board / DT:** BIGTREETECH CB1 (`sun50i-h616-bigtreetech-cb1-sd.dtb`), `overlays=hdmi` in `/boot/armbianEnv.txt`.
* **Kernel:** `7.3.11-custom` (Debian/Armbian-based Klipper image; `sun4i-drm` + `panfrost`).
* **Display / Touch:** BIQU BTT-HDMI7 (`04d9:8030`, USB HID touch over USB/OHCI + HDMI video).
* **Services:** `klipper`, `moonraker`, `KlipperScreen`, reverse proxy/web UI (`mainsail` / `nginx`).

```bash
uname -r
grep -E '^(overlays|fdtfile)=' /boot/armbianEnv.txt 2>/dev/null || true
systemctl is-active klipper moonraker KlipperScreen nginx
df -h / /boot
```

## 2. Pre-Build Backup & Rollback

Before replacing `/boot` artifacts or installing a custom kernel `.deb`, back up the known-good boot state so you can recover if a kernel or DTB fails to boot:

```bash
mkdir -p ~/cb1-boot-backup
sudo tar -czf ~/cb1-boot-backup/boot-$(uname -r).tar.gz -C /boot .
ls -lh ~/cb1-boot-backup/
```

## 3. Lean Kernel Build & `.deb` Packaging (Native on CB1)

### Why the Initial Build Produced a ~435 MB Package

When running `make bindeb-pkg` with `CONFIG_DEBUG_INFO=y` enabled, `dpkg` builds a separate debug-symbol package (`linux-image-*-dbg_*.deb`) alongside the runtime packages:

* `linux-image-7.3.11-custom_7.3.11-4_arm64.deb`: **29 MB** (required)
* `linux-headers-7.3.11-custom_7.3.11-4_arm64.deb`: **9.0 MB** (optional)
* `linux-libc-dev_7.3.11-4_arm64.deb`: **1.5 MB** (optional)
* `linux-image-7.3.11-custom-dbg_7.3.11-4_arm64.deb`: **435 MB** (debug symbols only — do **not** install or upload as a standard release)

In addition to package size, runtime debug/tracing flags (`CONFIG_SLUB_DEBUG`, `CONFIG_DEBUG_FS`, `CONFIG_FTRACE`, `CONFIG_DEBUG_KERNEL`) can add overhead or expand attack surface on a target system.

### Disabling Debug & Tracing Overhead in `.config`

From the kernel source root (`~/src/linux-7.3.11`):

```bash
cd ~/src/linux-7.3.11
cp .config .config.bak

./scripts/config --disable DEBUG_INFO \
  --disable DEBUG_INFO_DWARF_TOOLCHAIN_DEFAULT \
  --disable DEBUG_INFO_DWARF4 \
  --disable DEBUG_INFO_DWARF5 \
  --disable DEBUG_INFO_BTF \
  --disable DEBUG_INFO_BTF_MODULES \
  --disable GDB_SCRIPTS \
  --disable DEBUG_FS \
  --disable SLUB_DEBUG \
  --disable FTRACE \
  --disable KGDB \
  --disable DYNAMIC_DEBUG \
  --enable DEBUG_INFO_NONE

make olddefconfig
grep -E '^CONFIG_DEBUG_INFO' .config
# Expected: CONFIG_DEBUG_INFO_NONE=y
```

### Pre-Build Resource Check, Freeing RAM & Temporary 4 GB Swap

Check free disk space and active swap first. Native CB1 builds with limited RAM and `zram0` (~487 MB) are safest with `-j1` (or `-j2` if headroom permits).

```bash
df -h . .. /boot
swapon --show
free -h
```

To free up RAM during the native build, temporarily stop non-essential services (`klipper`, `moonraker`, `KlipperScreen`, `nginx`) and only re-enable them after compilation finishes:

```bash
sudo systemctl stop KlipperScreen klipper moonraker nginx
free -h
```

*(Note: stop `KlipperScreen` too only if you are building over SSH, since stopping it will close the local display UI.)*

If you need extra headroom during compilation, create a temporary 4 GB swapfile (ensure at least ~5–6 GB free space on `/`, and remove it after the build to save flash wear and disk space):

```bash
sudo fallocate -l 4G /swapfile-build || sudo dd if=/dev/zero of=/swapfile-build bs=1M count=4096 status=progress
sudo chmod 600 /swapfile-build
sudo mkswap /swapfile-build
sudo swapon /swapfile-build
swapon --show
```

### Build & Package (`.deb`)

Use `time` and `tee` to track total build duration and keep a searchable log file:

```bash
time INSTALL_MOD_STRIP=1 make -j1 bindeb-pkg LOCALVERSION=-custom KDEB_PKGVERSION="$(make kernelversion)-5" 2>&1 | tee ~/cb1-build-$(date +%F).log
```

*(Omit `LOCALVERSION=-custom` if `CONFIG_LOCALVERSION` already contains `-custom`. Increment `KDEB_PKGVERSION` so `dpkg`/`apt` treats it as an upgrade.)*

### Cleanup Temporary 4 GB Swap & Restart Services After Build

Disable and delete `/swapfile-build` once compilation finishes, then start the services back up (or reboot after installing the new `.deb`):

```bash
sudo swapoff /swapfile-build
swapon --show
sudo rm -i /swapfile-build
df -h / /boot

sudo systemctl start nginx moonraker klipper KlipperScreen
systemctl is-active klipper moonraker KlipperScreen nginx
```

### Install Only Required Packages

Do **not** install `linux-image-*-dbg_*.deb`.

```bash
ls -lh ../linux-*-7.3.11-5*.deb
sudo dpkg -i ../linux-image-7.3.11-custom_7.3.11-5_arm64.deb \
             ../linux-headers-7.3.11-custom_7.3.11-5_arm64.deb
```

## 4. Display Power Management, DPMS & Blanking

HDMI displays on this stack typically lack `/sys/class/backlight/` sysfs control. Prevent blanking at both KlipperScreen and X11 levels:

1. `/home/biqu/printer_data/config/KlipperScreen.conf`:

   ```ini
   [main]
   screen_blanking: 0
   screen_blanking_printing: 0
   use_dpms: False
   ```

2. `/etc/X11/xorg.conf.d/10-no-dpms.conf`:

   ```text
   Section "Monitor"
       Identifier "HDMI-1"
       Option "DPMS" "false"
   EndSection

   Section "ServerFlags"
       Option "BlankTime" "0"
       Option "StandbyTime" "0"
       Option "SuspendTime" "0"
       Option "OffTime" "0"
   EndSection
   ```

3. Apply immediately without rebooting:

   ```bash
   DISPLAY=:0 xset s off -dpms
   sudo systemctl restart KlipperScreen
   DISPLAY=:0 xset q | grep -E 'timeout:|DPMS is'
   ```

## 5. BTT-HDMI7 Touch Diagnostics

* **Enumeration:** BTT-HDMI7 touch enumerates as a USB HID device (`04d9:8030`), not an I2C/SPI DT touch node. Do not force SPI TFT overlays (`tft35_spi`, `tft43_spi`) onto HDMI setups.
* **Checks:**

  ```bash
  lsusb | grep -i 04d9
  ls -la /dev/input/by-id/ 2>/dev/null || true
  DISPLAY=:0 xinput list
  ```

* **Recovery:** If `04d9:8030` fails to enumerate after boot, physically replug the USB touch connection and check `dmesg -T | grep -iE 'ohci|usb|04d9|hdmi|reset'`. Ensure `Device Enabled` is `1`, and map to `HDMI-1` if needed (`DISPLAY=:0 xinput --map-to-output <DEVICE_ID> HDMI-1`).

## 6. Network, Wi-Fi & Klipper/Moonraker Notes

* **Wi-Fi drop after reboot:** Before blaming `nginx` or `moonraker`, verify link state and routing:

  ```bash
  ip -br a && ip route
  dmesg -T | grep -iE 'wlan|wifi|brcm|firmware|cfg80211'
  ```

* **Service & socket check:**

  ```bash
  systemctl is-active klipper moonraker KlipperScreen nginx
  ss -tlpn | grep -E ':(80|7125)\b'
  curl -i http://127.0.0.1:7125/server/info
  ```

* **Bench testing:** `Option 'serial' in section 'mcu' must be specified` / `Printer is halted` is expected without a connected MCU.

## 7. Post-Reboot Smoke Test

```bash
sudo reboot
```

After reboot:

```bash
uname -r
swapon --show || true
ip -br a && ip route
lsusb | grep -i 04d9
DISPLAY=:0 xinput list | grep -i HDMI7 || true
DISPLAY=:0 xset q | grep -E 'timeout:|DPMS is'
systemctl is-active klipper moonraker KlipperScreen nginx
```

## 8. Repository Files

* **`scripts/check-cb1-stack.sh`** — standalone helper script for quick kernel, swap, service, network, USB, and X11/DPMS diagnostics.
* **`.gitignore`** — ignores build artifacts (`*.deb`, `*.ko`, `*.dtb`, `*.dtbo`), logs, backups, `/swapfile-build`, and local `printer.cfg` files.
