# Lesson 2: Blinking a Single LED (1s ON, 1s OFF) — Bit-by-Bit Beginner Guide

Welcome to your first real FPGA hardware design! Before writing code, remember the golden rule of FPGAs:
> **In C/Python (Microcontrollers), you write instructions for a CPU to execute one after another.**
> **In Verilog (FPGAs), you describe physical wires, logic gates, and memory circuits that run simultaneously.**

In this lesson, we will make **LED D18** turn **ON for exactly 1.0 second** and **OFF for exactly 1.0 second**, while keeping the other 7 LEDs (**D19–D25**) turned OFF.

---

## 1. Project Folder & Files

Create a clean folder for Lesson 2:
```bash
mkdir -p ~/Desktop/FPGA_Class/lesson2_single_blink
cd ~/Desktop/FPGA_Class/lesson2_single_blink
```

You will create **2 files** inside this folder:
1. `blinky.v` — Your Verilog hardware circuit description.
2. `versa.pdc` — Your Physical Design Constraints (the wiring map to the physical board).

---

## 2. The Complete Code Files

### File 1: `blinky.v`

```verilog
module blinky (
    input  wire       clk_12m,   // 12 MHz clock coming from the board's crystal oscillator
    output wire [7:0] led        // 8 physical wires going out to LEDs D18 through D25
);

    // 1. A 24-bit hardware counter to count clock ticks up to 12,000,000
    reg [23:0] counter = 24'd0;

    // 2. A 1-bit memory flip-flop to remember whether LED D18 should be ON (1) or OFF (0)
    reg led_state = 1'b0;

    // 3. Hardware circuit that runs on every rising edge of the 12 MHz clock
    always @(posedge clk_12m) begin
        if (counter == 24'd11_999_999) begin
            counter   <= 24'd0;          // Reset stopwatch back to 0
            led_state <= ~led_state;     // Flip LED state (0 -> 1 or 1 -> 0)
        end else begin
            counter   <= counter + 24'd1; // Add 1 every clock tick
        end
    end

    // 4. Drive LED D18 (led[0]) with inverted led_state (because board LEDs are Active-Low)
    assign led[0] = ~led_state;

    // 5. Keep the remaining 7 LEDs (D19 to D25) permanently OFF (1 = OFF)
    assign led[7:1] = 7'b1111111;

endmodule
```

### File 2: `versa.pdc`

```tcl
# 1. Connect clk_12m to Pin G13 (12 MHz oscillator on Certus-NX Versa)
ldc_set_location -site {G13} [get_ports {clk_12m}]
ldc_set_port -iobuf {IO_TYPE=LVCMOS18} [get_ports {clk_12m}]

# 2. Connect the 8 user LEDs (D18 to D25) to their physical FPGA pins
ldc_set_location -site {B3}  [get_ports {led[0]}]
ldc_set_location -site {A2}  [get_ports {led[1]}]
ldc_set_location -site {H16} [get_ports {led[2]}]
ldc_set_location -site {B2}  [get_ports {led[3]}]
ldc_set_location -site {H15} [get_ports {led[4]}]
ldc_set_location -site {H14} [get_ports {led[5]}]
ldc_set_location -site {H12} [get_ports {led[6]}]
ldc_set_location -site {J15} [get_ports {led[7]}]
```

---

## 3. Beginner FAQ: Answering Every Doubt Bit-by-Bit

### Q1: Where did `clk_12m` come from? Is it a keyword?
* **No, `clk_12m` is just a variable name we chose.** You could name it `my_clock` or `osc_in` as long as you use the exact same name in both `blinky.v` and `versa.pdc`.
* **Where does the actual signal come from?** On your Certus-NX Versa circuit board, there is a physical quartz crystal oscillator chip (connected via jumper `JP4`) that generates a square wave toggling **12,000,000 times per second (12 MHz)**. That crystal trace is physically soldered to ball **`G13`** of the FPGA chip.

---

### Q2: Why `[7:0] led`? What do the square brackets mean?
* In hardware, a single `wire` carries only **1 bit** (`0` or `1`).
* When you want a bundle (bus) of multiple wires grouped under one name, you specify `[Most_Significant_Bit : Least_Significant_Bit]`.
* **`[7:0] led`** creates **8 separate physical wires**:
  * `led[0]` → Wire 0 (goes to **D18**)
  * `led[1]` → Wire 1 (goes to **D19**)
  * ...
  * `led[7]` → Wire 7 (goes to **D25**)
* Counting from `0` to `7` gives **8 wires total**. Even though we only blink `led[0]` (D18) in this lesson, we declare all `[7:0]` so the other 7 pins (`led[7:1]`) are cleanly driven OFF instead of floating randomly.

---

### Q3: What is `reg [23:0] counter = 24'd0;` and why `[23:0]`?
Let's break every piece of this line apart:
* **`reg` (Register):** Tells the FPGA compiler to allocate **D-Flip-Flops** (hardware memory cells that hold their value between clock ticks).
* **`[23:0]` (24 bits wide):** Creates 24 Flip-Flops grouped together as a 24-bit binary number.
  * **Why 24 bits instead of 8 or 16?**
    * An 8-bit counter (`[7:0]`) can only count up to 2⁸ - 1 = **255**.
    * A 16-bit counter (`[15:0]`) can only count up to 2¹⁶ - 1 = **65,535**.
    * We need to count up to **12,000,000** (1 second at 12 MHz).
    * 2²³ = 8,388,608 (too small), whereas **2²⁴ = 16,777,216** (large enough to hold `11,999,999`). Therefore, `[23:0]` (24 bits) is the exact minimum width needed!
* **`24'd0` (Number Format):** Verilog constants follow `<width>'<base><value>`:
  * `24` = 24 bits wide
  * `'d` = Decimal format (`'b` = binary, `'h` = hex)
  * `0` = Initial value of zero

---

### Q4: Why count to `11_999_999` instead of `12_000_000`?
* Because counting starts at **`0`**, not `1`!
* Counting from `0` through `11,999,999` takes **12,000,000 clock ticks**:
  $$\frac{12,000,000 \text{ ticks}}{12,000,000 \text{ ticks/second}} = 1.000000 \text{ second}$$
* *(Note: Underscores `_` in `11_999_999` are ignored by Verilog—they are just for human readability.)*

---

### Q5: What does `always @(posedge clk_12m)` and `<=` mean?
* **`posedge clk_12m`:** Stands for **Positive Edge** (rising edge: the exact instant `clk_12m` jumps from `0V` to `1.8V`). The circuit inside `begin ... end` wakes up 12 million times per second on that edge.
* **`<=` (Non-Blocking Assignment):** In Verilog hardware registers, `<=` means *"calculate all right-hand sides first, then update all Flip-Flops simultaneously on the clock edge."* Always use `<=` inside `always @(posedge ...)` blocks.

---

### Q6: Why `assign led[0] = ~led_state;` and `7'b1111111`? (Active-Low Explained)
* On the Certus-NX Versa board, the LEDs are wired in **Active-Low** configuration:
  * **`0` (LOW / 0V)** → Current flows through the LED → **LED is ON**.
  * **`1` (HIGH / 3.3V)** → No voltage difference → **LED is OFF**.
* Inside our Verilog logic, it is easier to think of `led_state = 1` as ON and `0` as OFF. The **`~` (Bitwise NOT)** operator inverts `led_state` right at the output pin so `led_state = 1` outputs `0V` (turning D18 ON).
* **`assign led[7:1] = 7'b1111111;`** wires the other 7 LEDs (`D19` to `D25`) permanently to `1` (`HIGH`), keeping them completely OFF.

---

### Q7: Where did `G13`, `B3`, and `IO_TYPE=LVCMOS18` in `versa.pdc` come from?
You do **not** guess these values—they come directly from the **Lattice Certus-NX Versa Evaluation Board User Guide (Schematic & Pinout Table)**:
1. **`ldc_set_location -site {G13} [get_ports {clk_12m}]`**
   * The FPGA chip (`LFD2NX-40-8BG256C`) has **256 tiny solder balls** arranged in a grid (rows `A`–`T`, columns `1`–`16`).
   * Lattice's board schematic shows the 12 MHz oscillator trace is physically connected to ball **`G13`**. This command links your Verilog port `clk_12m` to ball `G13`.
2. **`ldc_set_port -iobuf {IO_TYPE=LVCMOS18} [get_ports {clk_12m}]`**
   * An FPGA's pins are divided into **I/O Banks**, and different banks run at different voltages (1.2V, 1.8V, 2.5V, or 3.3V).
   * Pin `G13` sits in a **1.8V bank**, so `IO_TYPE=LVCMOS18` tells the FPGA's input buffer to expect **1.8V Low-Voltage CMOS** signaling.
3. **`ldc_set_location -site {B3} [get_ports {led[0]}]`**
   * According to the board schematic, User LED **D18** is wired to FPGA ball **`B3`**, **D19** to **`A2`**, and so on down to **D25** at **`J15`**.

---

## 4. In-Depth Execution Scenarios (Timeline Walkthrough)

### Scenario 1: Bitstream Loaded (`t = 0.000 s`)
* `counter` starts at `0`, `led_state` starts at `0`.
* `led[0] = ~led_state` outputs **`1` (HIGH)** → **D18 is OFF**.
* `led[7:1]` outputs **`1111111` (HIGH)** → **D19–D25 are OFF**.

### Scenario 2: Counting Up to 1 Second (`t = 0.000 s` → `0.9999999 s`)
* Every `83.33 ns` (12 MHz clock edge), `counter` increments: `0` → `1` → `2` → ... → `11,999,998`.
* Because `counter` has not reached `11_999_999` yet, `led_state` stays `0`.
* **D18 remains OFF** for the entire 1.0 second.

### Scenario 3: Exactly 1.0 Second Reached (`t = 1.000 s`)
* On the 12,000,000th clock tick (`counter == 11_999_999`):
  * `counter` resets to `0`.
  * `led_state` flips from `0` → `1`.
* `led[0] = ~led_state` now outputs **`0` (LOW)** → **D18 turns ON**.

### Scenario 4: Next 1.0 Second (`t = 1.000 s` → `2.000 s`)
* `counter` counts from `0` up to `11,999,999` again while `led_state` stays `1` (**D18 stays ON** for 1.0 second).
* At `t = 2.000 s`, `counter` hits `11_999_999`, resets to `0`, and flips `led_state` back to `0` (**D18 turns OFF**).
* This 1s ON / 1s OFF cycle repeats forever as long as the board has power.

---

## 5. How to Build and Flash to the Board

Run these commands inside your Lesson 2 folder (`~/Desktop/FPGA_Class/lesson2_single_blink`):

```bash
# 1. Activate the OSS CAD Suite compiler tools
source ~/fpga-tools/oss-cad-suite/environment

# 2. Synthesize Verilog -> JSON logic netlist
yosys -p "synth_nexus -top blinky -json blinky.json" blinky.v

# 3. Place & Route onto the LFD2NX-40 chip -> FASM routing map
nextpnr-nexus --device LFD2NX-40-8BG256C --json blinky.json --pdc versa.pdc --fasm blinky.fasm

# 4. Pack FASM -> Lattice Bitstream (.bit)
prjoxide pack blinky.fasm blinky.bit

# 5. Flash to SRAM (fast testing — clears when power is unplugged)
openFPGALoader -b certusnx_versa_evn blinky.bit
```
