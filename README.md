# Exp-4--Mux-Demux
## Design and Verification of 2:1 Multiplexer and 1:2 Demultiplexer

### Aim
To design and verify a 2:1 Multiplexer and a 1:2 Demultiplexer using Verilog HDL.

### Theory / Synopsis
A 2:1 Multiplexer (MUX) selects one of two data inputs, A or B, and routes it to a single output Y based on the value of the select line S. A 1:2 Demultiplexer (DEMUX) performs the reverse operation: it routes a single data input D to one of two outputs, Y0 or Y1, based on the select line S.

**Boolean Functions**

2:1 Multiplexer:
- `Y = S'.A + S.B`

1:2 Demultiplexer:
- `Y0 = S'.D`
- `Y1 = S.D`

### Files to be Created
| File name | Purpose |
| :--- | :--- |
| `mux_demux.v` | 2:1 MUX and 1:2 DEMUX RTL |
| `mux_demux_tb.v` | Stimulus and VCD generation |
| `mux_demux.vcd` | VCD waveform dump generated during simulation |

### Design / RTL Program
```verilog
module mux2to1 (
    input  wire A,   // input line 0
    input  wire B,   // input line 1
    input  wire S,   // select line
    output wire Y    // output
);
    assign Y = (~S & A) | (S & B);
endmodule

module demux1to2 (
    input  wire D,   // data input
    input  wire S,   // select line
    output wire Y0,  // output line 0
    output wire Y1   // output line 1
);
    assign Y0 = (~S) & D;
    assign Y1 = S & D;
endmodule
```

### Testbench Program
```verilog
module tb4;
    reg A, B, S, D;
    wire Y;
    wire Y0, Y1;

    // Instantiate the 2:1 Multiplexer
    mux2to1 mux_uut (
        .A(A),
        .B(B),
        .S(S),
        .Y(Y)
    );

    // Instantiate the 1:2 Demultiplexer
    demux1to2 demux_uut (
        .D(D),
        .S(S),
        .Y0(Y0),
        .Y1(Y1)
    );

    initial begin
        // ---- VCD dump setup ----
        $dumpfile("mux_demux.vcd");   // name of the VCD file to be generated
        $dumpvars(0, tb4);            // dump all signals in this testbench hierarchy

        // ---- Apply all input combinations ----
        $monitor("Time=%0t S=%b A=%b B=%b Y=%b | D=%b Y0=%b Y1=%b",
                  $time, S, A, B, Y, D, Y0, Y1);

        // MUX select = 0 -> Y should follow A
        S = 0; A = 0; B = 0; D = 0; #10;
        S = 0; A = 0; B = 1; D = 1; #10;
        S = 0; A = 1; B = 0; D = 1; #10;
        S = 0; A = 1; B = 1; D = 0; #10;

        // MUX select = 1 -> Y should follow B
        S = 1; A = 0; B = 0; D = 0; #10;
        S = 1; A = 0; B = 1; D = 1; #10;
        S = 1; A = 1; B = 0; D = 1; #10;
        S = 1; A = 1; B = 1; D = 0; #10;

        #10 $finish;
    end
endmodule
```

### Truth Table

#### 2:1 Multiplexer
<img width="573" height="154" alt="image" src="https://github.com/user-attachments/assets/96dd3fa2-7747-402d-b88f-17c11e28fcbb" />

#### 1:2 Demultiplexer
<img width="583" height="90" alt="image" src="https://github.com/user-attachments/assets/4bc21b52-1db5-4302-afab-ebb0b9d5a74b" />

### Simulation Procedure

**STEP 1 – Open Terminal**  
Open a terminal in the experiment folder.

**STEP 2 – Load Synopsys Environment**
```bash
source /synopsys/start.sh
```

**STEP 3 – Compile Using VCS**
```bash
vcs mux_demux.v mux_demux_tb.v -full64
```
If compilation is successful, VCS generates the simulation executable: `simv`

**STEP 4 – Run Simulation**
```bash
./simv
```
The terminal displays the input combinations and corresponding outputs `Y`, `Y0`, and `Y1`.  
A VCD waveform file is also generated: `mux_demux.vcd`

**STEP 5 – Open DVE**
```bash
dve -full64
```
Other option:
```bash
dve -full64 &
```
A DVE environment will open.

### DVE Waveform Verification
In DVE:
- Open the testbench hierarchy.
- Locate the signals:
  - `A`
  - `B`
  - `S`
  - `Y`
  - `D`
  - `Y0`
  - `Y1`
- Add the signals to the waveform window.
- Run/inspect the waveform.
- Verify that `Y = A` whenever `S = 0`, and `Y = B` whenever `S = 1`.
- Verify that `Y0 = D` and `Y1 = 0` whenever `S = 0`, and `Y1 = D` and `Y0 = 0` whenever `S = 1`.
- Confirm that `Y0` and `Y1` are never both high at the same time, since only one output is active per select value.

The waveform should agree with the truth table.

### Expected Result
The 2:1 Multiplexer and 1:2 Demultiplexer were realized using Verilog HDL:
- `Y = S'.A + S.B`
- `Y0 = S'.D`, `Y1 = S.D`

The design was compiled and simulated, and the functionality was verified using waveform analysis, matching the expected truth table.

### Output
![2:1 MUX and 1:2 DEMUX Waveform](output_waveform.png)

**Simulation Terminal Output:**
```text
Time=0 S=0 A=0 B=0 Y=0 | D=0 Y0=0 Y1=0
Time=10 S=0 A=0 B=1 Y=0 | D=1 Y0=1 Y1=0
Time=20 S=0 A=1 B=0 Y=1 | D=1 Y0=1 Y1=0
Time=30 S=0 A=1 B=1 Y=1 | D=0 Y0=0 Y1=0
Time=40 S=1 A=0 B=0 Y=0 | D=0 Y0=0 Y1=0
Time=50 S=1 A=0 B=1 Y=1 | D=1 Y0=0 Y1=1
Time=60 S=1 A=1 B=0 Y=0 | D=1 Y0=0 Y1=1
Time=70 S=1 A=1 B=1 Y=1 | D=0 Y0=0 Y1=0
```

### Viva-Voce Questions
- What is a Multiplexer, and why is it called a 'data selector'?
- What is a Demultiplexer, and how does it differ functionally from a Multiplexer?
- How many select lines are required for an 8:1 MUX and a 1:8 DEMUX?
- Write the Boolean expression for a 4:1 Multiplexer.
- What is the purpose of a Verilog testbench?
- Why is a VCD file generated, and what does `$dumpvars(0, tb)` do?
- What is the purpose of `./simv`?
- What is the difference between simulation and synthesis?
- How would you extend the 2:1 MUX design to a 4:1 MUX using two 2:1 MUXes?

### Result
Thus, the 2:1 Multiplexer and 1:2 Demultiplexer were designed, implemented using Verilog HDL, successfully simulated, and verified using waveform analysis.
