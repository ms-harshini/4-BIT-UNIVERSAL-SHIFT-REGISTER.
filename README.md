# 4-Bit Universal Shift Register using Verilog

## 📌 Project Overview

This project implements a **4-Bit Universal Shift Register** using Verilog HDL.

A universal shift register is capable of performing multiple operations:

* Hold
* Shift right
* Shift left
* Parallel load

The operation is selected using a 2-bit control signal called `mode`.

---

## 🎯 Objective

The objective of this project is to design and verify a 4-bit universal shift register using Verilog HDL.

The project demonstrates:

* Shift-register operation
* Serial data transfer
* Parallel data loading
* Bidirectional shifting
* Multiplexer-based control
* Sequential logic
* Reset operation
* Waveform generation
* Functional verification

---

## 🛠️ Technologies Used

* Verilog HDL
* VS Code
* Icarus Verilog
* GTKWave
* ModelSim / QuestaSim
* GitHub

---

## 📂 Project Structure

```text
4-Bit-Universal-Shift-Register/
│
├── README.md
├── src/
│   └── universal_shift_register.v
├── testbench/
│   └── tb_universal_shift_register.v
├── simulation/
│   └── simulation_results.txt
└── waveform/
    └── waveform.vcd
```

---

## 🔢 Inputs and Outputs

| Signal       | Width | Description                  |
| ------------ | ----: | ---------------------------- |
| CLK          | 1-bit | Clock                        |
| RESET        | 1-bit | Asynchronous reset           |
| MODE         | 2-bit | Operation selection          |
| SERIAL_LEFT  | 1-bit | Serial input for left shift  |
| SERIAL_RIGHT | 1-bit | Serial input for right shift |
| PARALLEL_IN  | 4-bit | Parallel input               |
| Q            | 4-bit | Register output              |

---

## 🎛️ Mode Selection

The `mode` input determines the operation.

| MODE | Operation     |
| ---- | ------------- |
| `00` | Hold          |
| `01` | Shift Right   |
| `10` | Shift Left    |
| `11` | Parallel Load |

---

## ⚙️ Working Principle

### MODE = 00 — HOLD

The current value is maintained.

```text
1010 → 1010
```

---

### MODE = 01 — SHIFT RIGHT

The register shifts toward the right.

The `serial_right` input enters the MSB.

Example:

```text
1010
 ↓
1101
```

If another `1` is shifted in:

```text
1101 → 1110
```

---

### MODE = 10 — SHIFT LEFT

The register shifts toward the left.

The `serial_left` input enters the LSB.

Example:

```text
1110
 ↓
1100
```

With another zero:

```text
1100 → 1000
```

---

### MODE = 11 — PARALLEL LOAD

All four bits are loaded simultaneously.

Example:

```text
PARALLEL_IN = 1010
```

After the clock:

```text
Q = 1010
```

---

## 🔄 Operation Table

```text
MODE = 00
Q ← Q

MODE = 01
Q ← {SERIAL_RIGHT, Q[3:1]}

MODE = 10
Q ← {Q[2:0], SERIAL_LEFT}

MODE = 11
Q ← PARALLEL_IN
```

---

## 🔌 Reset Operation

When:

```text
RESET = 1
```

the register is cleared:

```text
Q = 0000
```

The reset is asynchronous.

---

## 📈 Waveform Generation

The testbench automatically creates:

```text
waveform/waveform.vcd
```

The waveform contains:

```text
clk
reset
mode
serial_left
serial_right
parallel_in
q
```

The waveform demonstrates all four operating modes.

---

## ▶️ Simulation Using Icarus Verilog

Open the VS Code terminal inside the project directory.

### Compile

```bash
iverilog -o usr_sim src/universal_shift_register.v testbench/tb_universal_shift_register.v
```

### Run

```bash
vvp usr_sim
```

This generates:

```text
waveform/waveform.vcd
```

---

## 📊 Open the Waveform

Use GTKWave:

```bash
gtkwave waveform/waveform.vcd
```

Add these signals:

```text
clk
reset
mode
serial_left
serial_right
parallel_in
q
```

Observe the changes in `q` for each mode.

---

## 🖼️ Waveform Screenshot

After opening the waveform in GTKWave, save a screenshot as:

```text
waveform/waveform.png
```

Then add:

```markdown
## 📊 Simulation Waveform

![4-Bit Universal Shift Register Waveform](waveform/waveform.png)
```

---

## 🧪 Testbench Verification

The testbench verifies:

* Reset
* Hold operation
* Shift-right operation
* Shift-left operation
* Parallel loading
* Serial inputs
* Waveform generation

---

## 📚 Concepts Demonstrated

* Shift registers
* Universal shift registers
* Serial data transfer
* Parallel data transfer
* Bidirectional shifting
* Sequential logic
* Multiplexer control
* Asynchronous reset
* Testbench development
* VCD waveform generation
* Functional verification

---

## 🚀 Applications

Universal shift registers are used in:

* Data communication
* Serial-to-parallel conversion
* Parallel-to-serial conversion
* Temporary data storage
* Digital signal processing
* Microprocessor interfaces
* FPGA designs
* Data transfer systems

---

## 🔗 Block Diagram

```text
                         ┌──────────────┐
                         │    MODE      │
                         │   CONTROL    │
                         └──────┬───────┘
                                │
                                ▼
                    ┌─────────────────────┐
SERIAL RIGHT ──────►│                     │
SERIAL LEFT  ──────►│  4-BIT UNIVERSAL    │
PARALLEL IN ───────►│  SHIFT REGISTER     │
                    │                     │
                    └──────────┬──────────┘
                               │
                               ▼
                             Q[3:0]
```

---

## 🚀 Future Improvements

This project can be extended to:

* 8-bit universal shift register
* 16-bit universal shift register
* Serial-to-parallel converter
* Parallel-to-serial converter
* FPGA implementation
* UART data-shift module
* Programmable shift register

---

## 👩‍💻 Author

**Harshu**

B.Tech - Electronics and Communication Engineering

---

## 📄 License

This project is created for educational and academic purposes.
```verilog id="u9v3x1"
`timescale 1ns/1ps

module universal_shift_register (
    input  wire       clk,
    input  wire       reset,
    input  wire [1:0] mode,
    input  wire       serial_left,
    input  wire       serial_right,
    input  wire [3:0] parallel_in,
    output reg  [3:0] q
);

    always @(posedge clk or posedge reset) begin

        if (reset) begin
            q <= 4'b0000;
        end

        else begin

            case (mode)

                // 00 - Hold
                2'b00: begin
                    q <= q;
                end

                // 01 - Shift Right
                2'b01: begin
                    q <= {serial_right, q[3:1]};
                end

                // 10 - Shift Left
                2'b10: begin
                    q <= {q[2:0], serial_left};
                end

                // 11 - Parallel Load
                2'b11: begin
                    q <= parallel_in;
                end

                default: begin
                    q <= q;
                end

            endcase

        end

    end

endmodule
```
```verilog id="h2p8c4"
`timescale 1ns/1ps

module tb_universal_shift_register;

    reg clk;
    reg reset;
    reg [1:0] mode;
    reg serial_left;
    reg serial_right;
    reg [3:0] parallel_in;

    wire [3:0] q;

    universal_shift_register DUT (
        .clk(clk),
        .reset(reset),
        .mode(mode),
        .serial_left(serial_left),
        .serial_right(serial_right),
        .parallel_in(parallel_in),
        .q(q)
    );

    // Clock generation
    always #5 clk = ~clk;

    // Waveform generation
    initial begin
        $dumpfile("waveform/waveform.vcd");
        $dumpvars(0, tb_universal_shift_register);
    end

    initial begin

        clk          = 1'b0;
        reset        = 1'b1;
        mode         = 2'b00;
        serial_left  = 1'b0;
        serial_right = 1'b0;
        parallel_in  = 4'b0000;

        $display("==============================================================");
        $display("             4-BIT UNIVERSAL SHIFT REGISTER TEST");
        $display("==============================================================");
        $display("TIME | RESET | MODE | SL | SR | PIN  | Q");
        $display("--------------------------------------------------------------");

        // Reset
        #10;

        reset = 1'b0;

        // ----------------------------------------------------
        // Parallel Load
        // MODE = 11
        // ----------------------------------------------------

        mode = 2'b11;
        parallel_in = 4'b1010;

        @(posedge clk);
        #1;

        $display(
            "%0t |   %b   | %b | %b  | %b  | %b | %b",
            $time, reset, mode,
            serial_left, serial_right,
            parallel_in, q
        );

        // ----------------------------------------------------
        // Hold
        // MODE = 00
        // ----------------------------------------------------

        mode = 2'b00;

        @(posedge clk);
        #1;

        $display(
            "%0t |   %b   | %b | %b  | %b  | %b | %b <- HOLD",
            $time, reset, mode,
            serial_left, serial_right,
            parallel_in, q
        );

        // ----------------------------------------------------
        // Shift Right
        // MODE = 01
        // ----------------------------------------------------

        mode = 2'b01;
        serial_right = 1'b1;

        repeat (2) begin

            @(posedge clk);
            #1;

            $display(
                "%0t |   %b   | %b | %b  | %b  | %b | %b <- SHIFT RIGHT",
                $time, reset, mode,
                serial_left, serial_right,
                parallel_in, q
            );

        end

        // ----------------------------------------------------
        // Shift Left
        // MODE = 10
        // ----------------------------------------------------

        mode = 2'b10;
        serial_left = 1'b0;

        repeat (2) begin

            @(posedge clk);
            #1;

            $display(
                "%0t |   %b   | %b | %b  | %b  | %b | %b <- SHIFT LEFT",
                $time, reset, mode,
                serial_left, serial_right,
                parallel_in, q
            );

        end

        // ----------------------------------------------------
        // Parallel Load Again
        // ----------------------------------------------------

        mode = 2'b11;
        parallel_in = 4'b1100;

        @(posedge clk);
        #1;

        $display(
            "%0t |   %b   | %b | %b  | %b  | %b | %b <- LOAD",
            $time, reset, mode,
            serial_left, serial_right,
            parallel_in, q
        );

        $display("==============================================================");
        $display("Simulation completed successfully.");
        $display("==============================================================");

        $finish;

    end

endmodule
```
# 4-BIT UNIVERSAL SHIFT REGISTER SIMULATION RESULTS

RESET:
Q = 0000

PARALLEL LOAD:
Parallel Input = 1010
Q = 1010

HOLD:
Q = 1010

SHIFT RIGHT:
Serial Input = 1

1010 → 1101 → 1110

SHIFT LEFT:
Serial Input = 0

1110 → 1100 → 1000

PARALLEL LOAD:
Parallel Input = 1100
Q = 1100

==============================================================
Simulation completed successfully.
==================================
