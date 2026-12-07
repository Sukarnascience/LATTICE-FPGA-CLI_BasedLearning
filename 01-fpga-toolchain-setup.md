# Lattice Certus-NX Open-Source CLI Toolchain Setup (Ubuntu 20.04)

This guide covers installing the complete command-line FPGA toolchain for **Lattice Certus-NX (`LFD2NX-40`)** development boards on Ubuntu 20.04:
1. **`openFPGALoader`** — USB JTAG/SPI programmer (uploads `.bit` files to the board).
2. **OSS CAD Suite (`yosys` + `nextpnr-nexus` + `prjoxide`)** — Compiler toolchain (converts `.v` Verilog + `.pdc` pin constraints into `.bit` bitstreams).

---

## 1. Install System Build & USB Dependencies

```bash
sudo apt update
sudo apt install -y git cmake build-essential libftdi1-dev libhidapi-dev libudev-dev zlib1g-dev pkg-config wget
```

---

## 2. Build & Install `openFPGALoader` (The Programmer)

```bash
mkdir -p ~/fpga-tools && cd ~/fpga-tools
git clone https://github.com
cd openFPGALoader
mkdir build && cd build
cmake ..
make -j$(nproc)
sudo make install
```

### Configure Non-Root USB Permissions (`udev`)
```bash
sudo cp ~/fpga-tools/openFPGALoader/99-openfpgaloader.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
sudo udevadm trigger
```
> **Note:** Unplug and replug the dev board's USB cable after reloading `udev` rules.

### Verify Board Detection
```bash
openFPGALoader --Version
openFPGALoader --detect
```
Expected output for the Certus-NX Versa board:
```text
index 0:
	idcode 0x310f1043
	manufacturer lattice
	family CertusNX
	model  LFD2NX-40
	irlength 8
```

---

## 3. Install OSS CAD Suite (The Compiler)

Download and extract the prebuilt Linux x64 release into `~/fpga-tools`:

```bash
cd ~/fpga-tools
wget https://github.com
tar -xzf oss-cad-suite-linux-x64-20261204.tgz
rm -f oss-cad-suite-linux-x64-20261204.tgz
```

### Activate the Compiler Environment
Run this in any new terminal before compiling (or add it to `~/.bashrc`):
```bash
source ~/fpga-tools/oss-cad-suite/environment
yosys --version
```

---

## 4. Compile & Flash Workflow

From your project directory containing `blinky.v` and `versa.pdc`:

```bash
source ~/fpga-tools/oss-cad-suite/environment

# Step 1: Synthesize Verilog into a JSON netlist
yosys -p "synth_nexus -top blinky -json blinky.json" blinky.v

# Step 2: Place & Route onto the LFD2NX-40 chip using physical pin constraints
nextpnr-nexus --device LFD2NX-40-8BG256C --json blinky.json --pdc versa.pdc --fasm blinky.fasm

# Step 3: Pack FASM routing data into a Lattice Bitstream (.bit)
prjoxide pack blinky.fasm blinky.bit

# Step 4A: Upload to SRAM (fast testing — clears on power cycle)
openFPGALoader -b certusnx_versa_evn blinky.bit

# Step 4B: Upload to SPI Flash (persistent — survives power cycle)
openFPGALoader -b certusnx_versa_evn -f blinky.bit
```
