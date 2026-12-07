# Blinky LED Project — Codebase & FPGA Concepts Explained

Unlike a microcontroller (which executes C/C++ instructions one line at a time on a CPU), an **FPGA** contains thousands of configurable logic blocks (LUTs) and memory elements (Flip-Flops) that you wire together into custom digital hardware.

---

## 1. Project File Structure

```text
ledblink/
├── blinky.v      # [Input] Hardware design written in Verilog HDL
├── versa.pdc     # [Input] Physical pin mapping & voltage constraints
├── blinky.json   # [Generated] Synthesized logic gate netlist (from Yosys)
├── blinky.fasm   # [Generated] Chip placement & wire routing map (from nextpnr-nexus)
└── blinky.bit    # [Generated] Final binary bitstream uploaded to the FPGA (from prjoxide)
```

---

## 2. File 1: `blinky.v` (Hardware Logic Design)

```verilog
module blinky (
    input  wire       clk_12m,   // 12 MHz clock input from the board oscillator
    output wire [7:0] led        // 8 green user LEDs on the Versa board
);

    // 1. Create a 24-bit hardware register (counter)
    reg [23:0] counter = 24'd0;

    // 2. On every rising edge of the 12 MHz clock, add 1 to the counter
    always @(posedge clk_12m) begin
        counter <= counter + 24'd1;
    end

    // 3. Connect counter bits to LEDs (Note: LEDs on this board are Active-Low!)
    assign led[0] = counter[23]; // Blinks at ~0.71 Hz (slowest)
    assign led[1] = counter[22]; // Blinks at ~1.43 Hz (2x faster)
    assign led[2] = counter[21]; // Blinks at ~2.86 Hz (4x faster)

    // 4. Turn OFF unused LEDs by driving them HIGH (1'b1)
    assign led[7:3] = 5'b11111;

endmodule
```

### Line-by-Line Breakdown

1. **`module blinky (...)`**
   * Defines a hardware block named `blinky` and declares its external physical pins.
   * `input wire clk_12m`: A single 1-bit wire bringing the 12 MHz square-wave clock into the FPGA.
   * `output wire [7:0] led`: An 8-bit bus (`led[7]` down to `led[0]`) driving the 8 user LEDs.

2. **`reg [23:0] counter = 24'd0;`**
   * Allocates **24 physical D-Flip-Flops** inside the FPGA fabric to store a 24-bit unsigned integer (ranging from `0` to `16,777,215`).
   * `24'd0` means a 24-bit decimal value initialized to `0`.

3. **`always @(posedge clk_12m) begin ... end`**
   * Describes **synchronous sequential logic**.
   * `posedge clk_12m` means this hardware updates strictly at the exact instant the clock signal transitions from `0` to `1` (12,000,000 times per second).
   * `counter <= counter + 24'd1;` uses a **non-blocking assignment (`<=`)**, which builds a 24-bit hardware adder circuit feeding back into the 24 flip-flops. When `counter` reaches its maximum (`16,777,215`), adding `1` naturally wraps it back to `0`.

4. **`assign led[0] = counter[23];` (Continuous Wiring)**
   * `assign` creates a direct, permanent copper-like connection inside the FPGA routing fabric—no CPU instructions are executed.
   * **Why does bit 23 blink at ~0.71 Hz?**
     * Bit `0` toggles every 1 clock cycle (12 MHz).
     * Bit `23` toggles every 2²³ = 8,388,608 clock cycles.
     * Toggle time = 8,388,608 / 12,000,000 Hz ≈ **0.699 seconds** per half-cycle (a full ON+OFF blink every **1.40 seconds**, or **~0.71 Hz**).
   * **Why do only 3 LEDs blink in a binary counting pattern?**
     * `led[0]`, `led[1]`, and `led[2]` are connected to `counter[23]`, `counter[22]`, and `counter[21]`.
     * Each lower bit toggles twice as fast as the bit above it, visually displaying a 3-bit **binary ripple counter** (`000` through `111`).

5. **`assign led[7:3] = 5'b11111;` (Active-Low Logic)**
   * On the Certus-NX Versa board, the LEDs are wired between 1.8V/3.3V and the FPGA pin (**Active-Low**):
     * Driving a pin to **`0` (LOW)** sinks current and turns the LED **ON**.
     * Driving a pin to **`1` (HIGH)** blocks current and turns the LED **OFF**.
   * `5'b11111` sets bits `7, 6, 5, 4, 3` to `1`, keeping those 5 LEDs turned off.

---

## 3. File 2: `versa.pdc` (Physical Design Constraints)

```tcl
# 1. Connect clk_12m to Pin G13 (12 MHz oscillator on Certus-NX Versa)
ldc_set_location -site {G13} [get_ports {clk_12m}]
ldc_set_port -iobuf {IO_TYPE=LVCMOS18} [get_ports {clk_12m}]

# 2. Connect the 8 user LEDs to their physical FPGA pins (Bank 2)
ldc_set_location -site {B3}  [get_ports {led[0]}]
ldc_set_location -site {A2}  [get_ports {led[1]}]
ldc_set_location -site {H16} [get_ports {led[2]}]
ldc_set_location -site {B2}  [get_ports {led[3]}]
ldc_set_location -site {H15} [get_ports {led[4]}]
ldc_set_location -site {H14} [get_ports {led[5]}]
ldc_set_location -site {H12} [get_ports {led[6]}]
ldc_set_location -site {J15} [get_ports {led[7]}]
```

### How `.pdc` Maps Code to Silicon
* **`ldc_set_location -site {G13} [get_ports {clk_12m}]`:** Binds the Verilog port `clk_12m` to physical ball `G13` on the 256-ball `LFD2NX-40` BGA package, which is traced on the PCB to the 12 MHz crystal oscillator (via jumper `JP4`).
* **`IO_TYPE=LVCMOS18`:** Configures the electrical I/O buffer on pin `G13` to 1.8V CMOS logic levels to match the hardware voltage bank.
* **LED Pin Sites (`B3` through `J15`):** Connects your `led[0..7]` Verilog signals to the exact physical pins wired to user LEDs `D2` through `D9` on the board.

---

## 4. What Each Build Tool Does Under the Hood

| Step | Tool | Input -> Output | Purpose |
| :--- | :--- | :--- | :--- |
| **1. Synthesis** | `yosys` | `blinky.v` -> `blinky.json` | Translates behavioral Verilog (`always`, `+`) into concrete logic primitives (LUT4s, CCU2 carry chains, and Flip-Flops). |
| **2. Place & Route** | `nextpnr-nexus` | `blinky.json` + `versa.pdc` -> `blinky.fasm` | Assigns each logic cell to a specific physical coordinate on the `LFD2NX-40` die and routes wires between them while checking clock timing. |
| **3. Bitstream Pack** | `prjoxide` | `blinky.fasm` -> `blinky.bit` | Converts human-readable switch/routing configuration (`FASM`) into the binary configuration bitstream format Lattice chips expect. |
| **4. Push / Upload** | `openFPGALoader` | `blinky.bit` -> FPGA SRAM/Flash | Streams the binary bitstream over USB (FT2232H JTAG) into the FPGA's configuration memory. |

---

## 5. How to Build and Push to the Board

Whenever you edit `blinky.v` or `versa.pdc`, run these commands inside your project directory (`~/Desktop/FPGA_Class/ledblink`):

```bash
# 1. Load the OSS CAD Suite compiler tools into your terminal session
source ~/fpga-tools/oss-cad-suite/environment

# 2. Synthesize Verilog -> JSON netlist
yosys -p "synth_nexus -top blinky -json blinky.json" blinky.v

# 3. Place & Route onto the LFD2NX-40 chip -> FASM
nextpnr-nexus --device LFD2NX-40-8BG256C --json blinky.json --pdc versa.pdc --fasm blinky.fasm

# 4. Pack FASM -> Lattice Bitstream (.bit)
prjoxide pack blinky.fasm blinky.bit

# 5. Push to the Certus-NX Versa board (SRAM — fast, volatile)
openFPGALoader -b certusnx_versa_evn blinky.bit
```

> **Optional — Persistent Flash:** To save your design so it boots automatically even after unplugging power, add `-f`:
> ```bash
> openFPGALoader -b certusnx_versa_evn -f blinky.bit
> ```
