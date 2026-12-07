# Lattice Certus-NX CLI Programmer Setup (Ubuntu 20.04)

This guide documents how `openFPGALoader` is built from source and used to program Lattice Certus-NX / CertusPro-NX development boards from the command line on Ubuntu 20.04.

---

## 1. Install Build & USB Dependencies

```bash
sudo apt update
sudo apt install -y git cmake build-essential libftdi1-dev libhidapi-dev libudev-dev zlib1g-dev pkg-config
```

---

## 2. Clone, Compile, and Install `openFPGALoader`

```bash
mkdir -p ~/fpga-tools && cd ~/fpga-tools
git clone https://github.com
cd openFPGALoader
mkdir build && cd build
cmake ..
make -j\$(nproc)
sudo make install
```

Verify the installation:

```bash
openFPGALoader --Version
```

---

## 3. Configure USB Permissions (No `sudo` Required)

Install the udev rules so standard users can access the onboard FTDI JTAG/SPI interface:

```bash
sudo cp ~/fpga-tools/openFPGALoader/99-openfpgaloader.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
sudo udevadm trigger
```

> **Note:** Unplug and replug the USB cable on the development board after reloading udev rules.

---

## 4. Basic Usage Commands

### Detect Connected FPGA Board
```bash
openFPGALoader --detect
```

### List Supported Lattice Boards
```bash
openFPGALoader --list-boards | grep -i certus
```

### Program SRAM (Volatile — Lost on Power Cycle)
```bash
openFPGALoader -b certusnx_versa_evn design.bit
```

### Program External SPI Flash (Persistent — Retained on Boot)
```bash
openFPGALoader -b certusnx_versa_evn -f design.bit
```

> **Board Flag Reference:**
> - Certus-NX Versa Evaluation Board: `-b certusnx_versa_evn`
> - CertusPro-NX Evaluation Board: `-b certuspronx_evn`
> - CertusPro-NX Versa Evaluation Board: `-b certuspronx_versa_evn`

---

## 5. Updating `openFPGALoader` Later

```bash
cd ~/fpga-tools/openFPGALoader
git pull
cd build
cmake ..
make -j\$(nproc)
sudo make install
```
