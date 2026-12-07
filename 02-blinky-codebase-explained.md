# Lesson 2: Chasing Shift-Register LEDs — Codebase, Scenarios & Flashing Guide

Unlike a microcontroller (which executes C/C++ instructions one line at a time on a CPU), an **FPGA** contains thousands of configurable logic blocks (LUTs) and memory elements (Flip-Flops) that you wire together into custom digital hardware.

In this lesson, you build a **circular shift register** that lights up the 8 user LEDs (**D18 through D25**) one by one from left to right.

---

## 1. Project File Structure

```text
ledblink/
├── blinky.v      # [Input] Hardware design written in Verilog HDL (Shift Register + Timer)
├── versa.pdc     # [Input] Physical pin mapping & voltage constraints for LFD2NX-40
├── blinky.json   # [Generated] Synthesized logic gate netlist (from Yosys)
├── blinky.fasm   # [Generated] Chip placement & wire routing map (from nextpnr-nexus)
└── blinky.bit    # [Generated] Final binary bitstream uploaded to the FPGA (from prjoxide)
```

---

## 2. Source Code Files

### File 1: `blinky.v` (Hardware Logic Design)

```verilog
module blinky (
    input  wire       clk_12m,   // 12 MHz clock input from the board oscillator
    output wire [7:0] led        // 8 user LEDs: D18 (led[0]) to D25 (led[7])
);

    // 1. Timer to slow down the 12 MHz clock to ~5 shifts per second (0.2s per LED)
    //    12,000,000 Hz * 0.2 sec = 2,400,000 clock ticks
    reg [21:0] timer = 22'd0;

    // 2. 8-bit shift register storing which single LED is currently ON
    //    Starts at 0000_0001 (only led[0] / D18 is active)
    reg [7:0] shift_reg = 8'b0000_0001;

    always @(posedge clk_12m) begin
        if (timer == 22'd2_399_999) begin
            timer <= 22'd0;
            // Circular left-shift: moves bit [6:0] up to [7:1], and wraps bit [7] back to [0]
            shift_reg <= {shift_reg[6:0], shift_reg};
        end else begin
            timer <= timer + 22'd1;
        end
    end

    // 3. Invert (~) because the Versa board LEDs are Active-Low (0 = ON, 1 = OFF)
    assign led = ~shift_reg;

endmodule
```

### File 2: `versa.pdc` (Physical Design Constraints)

```tcl
# 1. Connect clk_12m to Pin G13 (12 MHz oscillator on Certus-NX Versa)
ldc_set_location -site {G13} [get_ports {clk_12m}]
ldc_set_port -iobuf {IO_TYPE=LVCMOS18} [get_ports {clk_12m}]

# 2. Connect the 8 user LEDs (D18 - D25) to their physical FPGA pins (Bank 2)
ldc_set_location -site {B3}  [get_ports {led}]
ldc_set_location -site {A2}  [get_ports {led}]
ldc_set_location -site {H16} [get_ports {led}]
ldc_set_location -site {B2}  [get_ports {led}]
ldc_set_location -site {H15} [get_ports {led}]
ldc_set_location -site {H14} [get_ports {led}]
ldc_set_location -site {H12} [get_ports {led}]
ldc_set_location -site {J15} [get_ports {led}]
```

---

## 3. Code Expansion & Hardware Breakdown

### Part A: `blinky.v` Line-by-Line
1. **`module blinky (...)`**
   * Declares the hardware boundary of your circuit:
     * `input wire clk_12m`: Receives the 12 MHz square-wave clock signal from the board's crystal oscillator.
     * `output wire [7:0] led`: An 8-wire output bus driving LEDs `D18` (`led[0]`) through `D25` (`led[7]`).
2. **`reg [21:0] timer = 22'd0;`**
   * Creates **22 D-Flip-Flops** inside the FPGA to act as a stopwatch counter.
   * Why 22 bits? Because 2²² = 4,194,304, which is the smallest power of 2 large enough to hold `2,399,999`.
3. **`reg [7:0] shift_reg = 8'b0000_0001;`**
   * Creates **8 D-Flip-Flops** wired in a chain.
   * Initialized to `0000_0001` so that as soon as the FPGA finishes configuring, bit `0` is `1` and bits `7:1` are `0`.
4. **`always @(posedge clk_12m) begin ... end`**
   * Synchronous logic triggered strictly on every rising edge (`0` → `1`) of `clk_12m` (every **83.33 nanoseconds**).
   * Uses non-blocking assignments (`<=`) so all flip-flops sample their inputs simultaneously on the clock edge.
5. **`{shift_reg[6:0], shift_reg}` (Bit Concatenation Operator)**
   * Curly braces `{ }` physically re-route wires into a new 8-bit bus without using any logic gates:
     * Wires `shift_reg[6:0]` move one slot to the left into positions `[7:1]`.
     * Wire `shift_reg` wraps all the way around into position ``.
6. **`assign led = ~shift_reg;` (Bitwise Inverter)**
   * On the Certus-NX Versa board, the user LEDs are **Active-Low** (`0` = LED ON, `1` = LED OFF).
   * Using `~` (bitwise NOT) lets us write clean `1 = ON` logic inside `shift_reg` while automatically inverting all 8 signals right before they leave the FPGA pins.

### Part B: `versa.pdc` Pin-to-Silkscreen Table

| Verilog Port | FPGA BGA Ball | Board Silkscreen | I/O Standard |
| :--- | :--- | :--- | :--- |
| `clk_12m` | `G13` | 12 MHz Oscillator (`JP4`) | `LVCMOS18` |
| `led` | `B3` | **D18** | Default Bank 2 |
| `led` | `A2` | **D19** | Default Bank 2 |
| `led` | `H16` | **D20** | Default Bank 2 |
| `led` | `B2` | **D21** | Default Bank 2 |
| `led` | `H15` | **D22** | Default Bank 2 |
| `led` | `H14` | **D23** | Default Bank 2 |
| `led` | `H12` | **D24** | Default Bank 2 |
| `led` | `J15` | **D25** | Default Bank 2 |

---

## 4. In-Depth Execution Scenarios (Clock-by-Clock Walkthrough)

### Scenario 1: Power-Up / Bitstream Load (`t = 0.0 s`)
* **Registers:** `timer = 0`, `shift_reg = 8'b0000_0001`.
* **Output Pins (`led = ~shift_reg`):** `8'b1111_1110`.
* **Physical Board State:** Only `led` is `0` (LOW), so **D18 turns ON**, while **D19–D25 stay OFF**.

### Scenario 2: Waiting Between Shifts (`0 < timer < 2,399,999`)
* **Trigger:** Rising edge of `clk_12m` (happens 12,000,000 times per second).
* **Condition Check:** `timer == 22'd2_399_999` evaluates to **FALSE**.
* **Action:** The `else` branch executes (`timer <= timer + 1`). `shift_reg` is not touched, so it holds its previous state (`0000_0001`).
* **Physical Board State:** **D18** remains steadily lit for 2,400,000 clock cycles (2,400,000 / 12,000,000 Hz = **0.20 seconds**).

### Scenario 3: The Shift Event (`timer == 2,399,999` at `t = 0.2 s`)
* **Condition Check:** `timer == 22'd2_399_999` evaluates to **TRUE**.
* **Action:**
  1. `timer` resets back to `0`.
  2. `shift_reg` shifts left: `{7'b000_0001, 1'b0}` → `8'b0000_0010`.
* **Output Pins (`led = ~shift_reg`):** `8'b1111_1101`.
* **Physical Board State:** **D18 turns OFF** and **D19 turns ON** at the exact same clock edge.

### Scenario 4: Wrap-Around at the End of the Chain (`t = 1.6 s`)
* After 8 shifts (8 × 0.2s = **1.6 seconds**), `shift_reg` holds `8'b1000_0000` (**D25 ON**).
* On the next timer match:
  * `shift_reg[6:0]` (`7'b000_0000`) moves to bits `[7:1]`.
  * `shift_reg` (`1'b1`) wraps around into bit ``.
  * Result: `shift_reg` becomes `8'b0000_0001`, seamlessly restarting the sequence at **D18**.

---

## 5. How to Build and Flash to the Board

### What Each Toolchain Command Does

| Step | Tool | Input -> Output | Purpose |
| :--- | :--- | :--- | :--- |
| **1. Synthesis** | `yosys` | `blinky.v` -> `blinky.json` | Converts Verilog code into LUTs, carry chains (for the 22-bit comparator/adder), and 30 Flip-Flops (22 for `timer` + 8 for `shift_reg`). |
| **2. Place & Route** | `nextpnr-nexus` | `blinky.json` + `versa.pdc` -> `blinky.fasm` | Places those 30 Flip-Flops onto the `LFD2NX-40` silicon and routes wires to pins `G13` and `B3..J15`. |
| **3. Bitstream Pack** | `prjoxide` | `blinky.fasm` -> `blinky.bit` | Packs the routing configuration into a Lattice binary bitstream. |
| **4. Flash / Upload** | `openFPGALoader` | `blinky.bit` -> FPGA | Streams the bitstream over USB JTAG to configure the FPGA. |

### Terminal Commands (Build & Push)

Run these commands inside `~/Desktop/FPGA_Class/ledblink`:

```bash
# 1. Load the OSS CAD Suite compiler environment
source ~/fpga-tools/oss-cad-suite/environment

# 2. Synthesize Verilog -> JSON netlist
yosys -p "synth_nexus -top blinky -json blinky.json" blinky.v

# 3. Place & Route onto LFD2NX-40 -> FASM
nextpnr-nexus --device LFD2NX-40-8BG256C --json blinky.json --pdc versa.pdc --fasm blinky.fasm

# 4. Pack FASM -> Lattice Bitstream (.bit)
prjoxide pack blinky.fasm blinky.bit

# 5. Flash to SRAM (fast testing — clears when board is unplugged)
openFPGALoader -b certusnx_versa_evn blinky.bit
```

> **Persistent SPI Flash Upload:** To write the bitstream into the board's non-volatile SPI Flash so the chasing LEDs start automatically whenever you power on the board, run:
> ```bash
> openFPGALoader -b certusnx_versa_evn -f blinky.bit
> ```
