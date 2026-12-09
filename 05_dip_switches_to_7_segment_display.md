# Lesson 5: Reading DIP Switches (`SW10`) onto the 7-Segment Display (`D36`)

**Board:** Lattice Certus-NX Versa Evaluation Board (`LFD2NX-40-8BG256C`)  
**Toolchain:** OSS CAD Suite (`yosys`, `nextpnr-nexus`, `prjoxide`, `openFPGALoader`)  
**Directory:** `~/Desktop/FPGA_Class/lesson5_sw10_7seg`

---

## 1. Overview & Hardware Signal Flow

In Lesson 4, your FPGA drove the 7-segment display (`D36`) internally. In **Lesson 5**, you connect physical inputs—the 4-position DIP switch (`SW10`)—through your FPGA fabric so flipping switches immediately displays hexadecimal digits `0` through `F`.

```text
[DIP Switch SW10] ──► [FPGA Input Pins] ──► [Bitwise NOT (~)] ──► [hex7seg Decoder] ──► [Display D36]
  (Physical 0/1)        sw[3:0] (4-bit)      Fixes Active-Low      4-bit → 8-bit LED      7 LEDs + DP
```

---

## 2. Create the Project Files

Run the following block in your terminal to create the project directory and generate `top.v`, `hex7seg.v`, and `versa.pdc`:

```bash
mkdir -p ~/Desktop/FPGA_Class/lesson5_sw10_7seg
cd ~/Desktop/FPGA_Class/lesson5_sw10_7seg

cat <<'EOF' > top.v
module top (
    input  wire [3:0] sw,
    output wire [7:0] seg
);

    hex7seg u_d36 (
        .hex (~sw),
        .seg (seg)
    );

endmodule
EOF

cat <<'EOF' > hex7seg.v
module hex7seg (
    input  wire [3:0] hex,
    output reg  [7:0] seg   // {DP, G, F, E, D, C, B, A} - active-low (0 = ON)
);

    always @(*) begin
        case (hex)
            //                    DP_GFEDCBA
            4'h0: seg = 8'b1_1000000; // 0
            4'h1: seg = 8'b1_1111001; // 1
            4'h2: seg = 8'b1_0100100; // 2
            4'h3: seg = 8'b1_0110000; // 3
            4'h4: seg = 8'b1_0011001; // 4
            4'h5: seg = 8'b1_0010010; // 5
            4'h6: seg = 8'b1_0000010; // 6
            4'h7: seg = 8'b1_1111000; // 7
            4'h8: seg = 8'b1_0000000; // 8
            4'h9: seg = 8'b1_0010000; // 9
            4'hA: seg = 8'b1_0001000; // A
            4'hB: seg = 8'b1_0000011; // b
            4'hC: seg = 8'b1_1000110; // C
            4'hD: seg = 8'b1_0100001; // d
            4'hE: seg = 8'b1_0000110; // E
            4'hF: seg = 8'b1_0001110; // F
            default: seg = 8'b1_1111111;
        endcase
    end

endmodule
EOF

cat <<'EOF' > versa.pdc
ldc_set_location -site {L10} [get_ports {sw[0]}]
ldc_set_location -site {E16} [get_ports {sw[1]}]
ldc_set_location -site {L11} [get_ports {sw[2]}]
ldc_set_location -site {R3}  [get_ports {sw[3]}]

ldc_set_port -iobuf {IO_TYPE=LVCMOS15H} [get_ports {sw[0]}]
ldc_set_port -iobuf {IO_TYPE=LVCMOS18}  [get_ports {sw[1]}]
ldc_set_port -iobuf {IO_TYPE=LVCMOS15H} [get_ports {sw[2]}]
ldc_set_port -iobuf {IO_TYPE=LVCMOS15H} [get_ports {sw[3]}]

ldc_set_location -site {G16} [get_ports {seg[0]}]
ldc_set_location -site {G14} [get_ports {seg[1]}]
ldc_set_location -site {G12} [get_ports {seg[2]}]
ldc_set_location -site {G11} [get_ports {seg[3]}]
ldc_set_location -site {E12} [get_ports {seg[4]}]
ldc_set_location -site {E10} [get_ports {seg[5]}]
ldc_set_location -site {E9}  [get_ports {seg[6]}]
ldc_set_location -site {F9}  [get_ports {seg[7]}]

ldc_set_port -iobuf {IO_TYPE=LVCMOS33} [get_ports {seg[0]}]
ldc_set_port -iobuf {IO_TYPE=LVCMOS33} [get_ports {seg[1]}]
ldc_set_port -iobuf {IO_TYPE=LVCMOS33} [get_ports {seg[2]}]
ldc_set_port -iobuf {IO_TYPE=LVCMOS33} [get_ports {seg[3]}]
ldc_set_port -iobuf {IO_TYPE=LVCMOS33} [get_ports {seg[4]}]
ldc_set_port -iobuf {IO_TYPE=LVCMOS33} [get_ports {seg[5]}]
ldc_set_port -iobuf {IO_TYPE=LVCMOS33} [get_ports {seg[6]}]
ldc_set_port -iobuf {IO_TYPE=LVCMOS33} [get_ports {seg[7]}]
EOF
```

---

## 3. Code-by-Code Explanation

### A. `top.v` (Top-Level Wiring)
`top.v` acts like a schematic: it declares external pins and wires them into your decoder module.

* **`input wire [3:0] sw`**: A 4-bit input bus (`sw[3]` down to `sw[0]`) wired to DIP switch `SW10`.
* **`output wire [7:0] seg`**: An 8-bit output bus (`seg[7]` down to `seg[0]`) wired to display `D36`.
* **`hex7seg u_d36 (...)`**: Instantiates the `hex7seg` module and names this instance `u_d36`.
* **`.hex (~sw)` (Bitwise NOT)**: On the Certus-NX Versa board, `SW10` has pull-up resistors to VCC:
  * Switch **OFF** = pin reads `1` (High)
  * Switch **ON** (shorted to GND) = pin reads `0` (Low)
  * Using `~sw` inverts every bit (`1 -> 0`, `0 -> 1`) so **ON = `1`** and **OFF = `0`**, matching standard binary numbers.

### B. `hex7seg.v` (Combinational Decoder)
`hex7seg.v` converts a 4-bit hexadecimal value (`0x0`–`0xF`) into an 8-bit LED segment pattern.

* **`always @(*)`**: Tells the synthesizer to create pure combinational logic (no clock or flip-flops). Whenever `hex` changes, `seg` updates immediately.
* **`output reg [7:0] seg`**: In Verilog, any signal assigned inside an `always` block must be declared as `reg`, even when it synthesizes to combinational gates.
* **Segment Mapping (`DP_GFEDCBA`)**:
  * `seg[0]` = **A** (top)
  * `seg[1]` = **B** (top-right)
  * `seg[2]` = **C** (bottom-right)
  * `seg[3]` = **D** (bottom)
  * `seg[4]` = **E** (bottom-left)
  * `seg[5]` = **F** (top-left)
  * `seg[6]` = **G** (middle)
  * `seg[7]` = **DP** (decimal point)
* **Active-Low LEDs (`0` = ON, `1` = OFF)**: Display `D36` is **Common Anode** (all LED anodes connect to `3.3V`). Driving an FPGA pin to `0` (`0V`) turns that segment ON; driving `1` (`3.3V`) turns it OFF. `DP` (`seg[7]`) stays `1` so the decimal point remains off.

### C. `versa.pdc` (Physical Pin & Voltage Constraints)
Maps Verilog port names to physical BGA balls and voltage banks on the `LFD2NX-40` chip:

* **`ldc_set_location`**: Assigns each signal to its PCB-routed FPGA pin (`L10`, `E16`, `L11`, `R3` for `SW10`; `G16`–`F9` for `D36`).
* **`ldc_set_port -iobuf`**: Configures the I/O bank voltage standard (`LVCMOS15H`/`LVCMOS18` for `SW10` banks, `LVCMOS33` for the `3.3V` display bank).

---

## 4. Compilation & Flashing Workflow

### Step-by-Step Pipeline

1. **Enter Project Folder & Load OSS CAD Suite:**
   ```bash
   cd ~/Desktop/FPGA_Class/lesson5_sw10_7seg
   source ~/fpga-tools/oss-cad-suite/environment
   ```
2. **Synthesize (`yosys`):** Converts `top.v` and `hex7seg.v` into Certus-NX Lookup Tables (LUTs) and writes `top.json`.
   ```bash
   yosys -p "synth_nexus -top top -json top.json" top.v hex7seg.v
   ```
3. **Place & Route (`nextpnr-nexus`):** Places LUTs onto the `LFD2NX-40-8BG256C` fabric using `versa.pdc` pin locations and routes wires, outputting `top.fasm`.
   ```bash
   nextpnr-nexus --device LFD2NX-40-8BG256C --json top.json --pdc versa.pdc --fasm top.fasm
   ```
4. **Pack Bitstream (`prjoxide`):** Converts `.fasm` configuration fuses into the binary `top.bit` bitstream.
   ```bash
   prjoxide pack top.fasm top.bit
   ```
5. **Program FPGA (`openFPGALoader`):** Uploads `top.bit` to the board over USB-JTAG.
   ```bash
   openFPGALoader -b certusnx_versa_evn top.bit
   ```

### One-Line Build & Flash Command

```bash
cd ~/Desktop/FPGA_Class/lesson5_sw10_7seg && \
source ~/fpga-tools/oss-cad-suite/environment && \
yosys -p "synth_nexus -top top -json top.json" top.v hex7seg.v && \
nextpnr-nexus --device LFD2NX-40-8BG256C --json top.json --pdc versa.pdc --fasm top.fasm && \
prjoxide pack top.fasm top.bit && \
openFPGALoader -b certusnx_versa_evn top.bit
```

---

## 5. Hardware Verification (`SW10` → `D36`)

| `sw[3]` | `sw[2]` | `sw[1]` | `sw[0]` | Binary | Display `D36` |
| :---: | :---: | :---: | :---: | :---: | :---: |
| OFF | OFF | OFF | OFF | `0000` | **`0`** |
| OFF | OFF | OFF | ON | `0001` | **`1`** |
| OFF | ON | OFF | ON | `0101` | **`5`** |
| ON | OFF | ON | OFF | `1010` | **`A`** |
| ON | ON | ON | ON | `1111` | **`F`** |
