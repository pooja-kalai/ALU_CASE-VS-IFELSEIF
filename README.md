# Comparative Study of 32-Bit ALU Implementations Using Case and If-Else Constructs

## Aim: 
Write a Verilog code for 32 32-bit ALU supporting four logical and four arithmetic operations, use case statement and if statement for ALU behavioral modeling. 

To verify the Functionality using Test Bench 

Synthesize and compare the results using if and case statements 

Identify Critical Path and constraints

## Tool Required: 
 Functional Simulation: Incisive Simulator (ncvlog, ncelab, ncsim) 

 Synthesis: Genus 

## Design Information and Block Diagram: 
The ALU will take in two 32-bit values and a control line. An Arithmetic unit does the following tasks like addition, subtraction, multiplication and logical operations. As the input is given in 32-bit, we get a 32-bit output. The arithmetic will show only one output at a time, so a selector is necessary to select one of the operators. 

 <img width="668" height="344" alt="image" src="https://github.com/user-attachments/assets/b5f95c0d-1fd6-4c3c-9a35-11eb9c86cba3" />

#### Figure No 1: Block Diagram of 32 Bit ALU 

## Creating a Workspace:
Create a folder in your name (Note: Give the folder name without any spaces) and create a new sub-directory named Exp4 or alu_bl_model for the design. Then, open a terminal from the Sub-Directory.

## Creating Source Codes
In the Terminal window, type:
```
gedit <filename>.v
```
example:
```
gedit alu_case.v
```

A Blank Document opens up into which the following source code can be typed.

(Note: File name should be with HDL Extension)

# To verify the Functionality using the Test Bench

#### Source Code – Using Case Statement :
```
module alu_case (
    output reg [31:0] y,
    input  [31:0] a,
    input  [31:0] b,
    input  [2:0]  f
);

always @(*) begin
    case (f)
        3'b000: y = a & b;        // AND Operation
        3'b001: y = a | b;        // OR Operation
        3'b010: y = ~(a & b);     // NAND Operation
        3'b011: y = ~(a | b);     // NOR Operation
        3'b100: y = a ^ b;        // XOR Operation
        3'b101: y = a + b;        // Addition
        3'b110: y = a - b;        // Subtraction
        3'b111: y = a * b;        // Multiplication
        default: y = 32'bx;
    endcase
end

endmodule
```

Use the Save option or Ctrl+S to save the code, or click on the save option from the top-right corner and close the text file.

#### Creating a Test Bench:
Similarly, create your test bench using
```
gedit <filename_tb>.v
```
 to open a new blank document (alu_case_tb.v).

#### Test Bench :
```
module alu_case_tb;

    reg  [31:0] a;
    reg  [31:0] b;
    reg  [2:0]  f;
    wire [31:0] y;

    alu_case dut (
        .y(y),
        .a(a),
        .b(b),
        .f(f)
    );

    initial begin
        a = 32'h00000000;
        b = 32'h00110001;

        #10 f = 3'b000;
        #10 f = 3'b001;
        #10 f = 3'b010;
        #10 f = 3'b011;
        #10 f = 3'b100;
        #10 f = 3'b101;
        #10 f = 3'b110;
        #10 f = 3'b111;
    end

    initial begin
        #100 $finish;
    end

endmodule
```

Use the Save option or Ctrl+S to save the code, or click on the save option from the top-right corner and close the text file.

#### Source Code - Using If Statement :
```
module alu_ifelseif (
    output reg [31:0] y,
    input  [31:0] a,
    input  [31:0] b,
    input  [2:0]  f
);

always @(*) begin
    if (f == 3'b000)
        y = a & b;          // AND Operation

    else if (f == 3'b001)
        y = a | b;          // OR Operation

    else if (f == 3'b010)
        y = ~(a & b);       // NAND Operation

    else if (f == 3'b011)
        y = ~(a | b);       // NOR Operation

    else if (f == 3'b100)
        y = a ^ b;          // XOR Operation

    else if (f == 3'b101)
        y = a + b;          // Addition

    else if (f == 3'b110)
        y = a - b;          // Subtraction

    else if (f == 3'b111)
        y = a * b;          // Multiplication

    else
        y = 32'bx;

end

endmodule
```

#### Test Bench :
```
module alu_ifelseif_tb;

    reg  [31:0] a;
    reg  [31:0] b;
    reg  [2:0]  f;
    wire [31:0] y;

    alu_ifelseif dut (
        .y(y),
        .a(a),
        .b(b),
        .f(f)
    );

    initial begin
        a = 32'h00000000;
        b = 32'h00110001;

        #10 f = 3'b000;
        #10 f = 3'b001;
        #10 f = 3'b010;
        #10 f = 3'b011;
        #10 f = 3'b100;
        #10 f = 3'b101;
        #10 f = 3'b110;
        #10 f = 3'b111;
    end

    initial begin
        #100 $finish;
    end

endmodule
```

## Functional Simulation for each design

Invoke the cadence environment by typing the commands below

tcsh (Invokes C-Shell)

source /cadence/install/cshrc (mention the path of the tools)

(The path of cshrc could vary depending on the installation destination)

After this, you can see the window like below
<img width="1920" height="1200" alt="Screenshot 2026-10-31 155054" src="https://github.com/user-attachments/assets/68308d27-da0d-4d6d-bbb6-c5e8d05c06c2" />


## To Launch the Simulation tool

•linux:/> nclaunch -new& // “-new” option is used for invoking NCVERILOG for the first time for any design

or

•linux:/> nclaunch& // On subsequent calls to NCVERILOG

It will invoke the nclaunch window for functional simulation. We can compile, elaborate and simulate it using Multiple Steps.
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/270c5e19-5bee-42c1-a3c4-32a4bb6bdb0a" />


## Setting Multi-step simulation
<img width="1920" height="1200" alt="Screenshot 2026-10-31 155026" src="https://github.com/user-attachments/assets/2845c324-b5eb-4de8-9a5e-4edfa5b6a0cf" />


Select Multiple Step and then select “Create cds.lib File” as shown in the figure below

Click the .cds.lib file and save the file by clicking on the Save option

Fcds.lib file Creation

Save .lib file and select the correct option for cds.lib file format based on the HDL Language and Libraries used.

Select “Don’t include any libraries (verilog design)” from “New cds.lib file” and click on “OK” as in the figure below.

We are simulating a verilog design without using any libraries

Click “OK” in the “nclaunch: Open Design Directory” window, as shown in the figure below
<img width="1920" height="1200" alt="Screenshot 2026-10-31 155129" src="https://github.com/user-attachments/assets/bc4ce54d-6279-4d7f-80b1-9ae74483904f" />


#### Fig 2: Selection of Don’t include any libraries
An ‘NCLaunch window’ appears as shown in the figure below

Left side, you can see the HDL files. The right side of the window has Worklib and snapshots directories listed.

Worklib is the directory where all the compiled codes are stored, while Snapshot will have the output of elaboration, which in turn goes for simulation.

To perform the function simulation, the following three steps are involved: Compilation, Elaboration and Simulation.

#### Fig 3: Nclaunch Window

<img width="1920" height="1200" alt="Screenshot 2026-10-31 155155" src="https://github.com/user-attachments/assets/50974810-9342-4a18-9bb9-5050a3e64e31" />



#### Step 1: Compilation:
– Process to check the correct Verilog language syntax and usage

Inputs: Supplied are Verilog design and test bench codes

Outputs: Compiled database created in mapped library if successful, generates report else error reported in log file

#####  Steps for compilation:
	Create work/library directory (most of the latest simulation tools creates automatically)
 
	Map the work to library created (most of the latest simulation tools creates automatically)
 
 Run the compile command with compile options
 
i.e Cadence IES command for compile: ncverilog +access+rwc -compile filename.v

Left side select the file and in Tools: launch verilog compiler with current selection will get enable. Click it to compile the code

Worklib is the directory where all the compiled codes are stored while Snapshot will have output of elaboration which in turn goes for simulation

<img width="1920" height="1200" alt="Screenshot 2026-10-31 155310" src="https://github.com/user-attachments/assets/4b582561-3cef-4a91-9a16-6d01e5118778" />

#### Fig 4: Compiled database in WorkLib
After compilation, it will come under worklib. You can see on the right side window

select the test bench and compile it. It will come under Worklib. Under Worklib, you can see the module and test bench.

The cds.lib file is an ASCII text file. It defines which libraries are accessible and where they are located. It contains statements that map logical library names to their physical directory paths. For this Design, you will define a library called “worklib”

#### Step 2: Elaboration:
To check the port connections in a hierarchical design

Inputs: Top-level design/test bench Verilog codes

Outputs: Elaborate database updated in the mapped library if successful, generates a report, else error reported in the log file

#####  Steps for elaboration

– Run the elaboration command with elaborate options

1.It builds the module hierarchy

2. Binds modules to module instances
   
3.Computes parameter values

4. Checks for hierarchical name conflicts
   
5.It also establishes net connectivity and prepares all of this for simulation

After elaboration, the file will come under snapshot. Select the test bench and simulate it.

#### Fig 5: Elaboration Launch Option

#### Step 3: Simulation:
– Simulate with the given test vectors over a period of time to observe the output behaviour.

Inputs: Compiled and Elaborated top-level module name

Outputs: Simulation log file, waveforms for debugging

Simulations allow dumping design and test bench signals into a waveform

Steps for simulation – Run the simulation command with simulator options

#### Fig 6: Design Browser window for simulation
## case:
<img width="1920" height="1200" alt="Screenshot 2026-10-31 155418" src="https://github.com/user-attachments/assets/69051c88-5651-442d-b989-17c3d3c9b91f" />

## ifelse:
<img width="1600" height="1000" alt="image" src="https://github.com/user-attachments/assets/9dea8784-b66a-4e5b-8d6a-1052d57bd15d" />


#### Fig 7: Simulation Waveform Window
<img width="1920" height="1200" alt="Screenshot 2026-10-31 161032" src="https://github.com/user-attachments/assets/e11b13ed-5c1e-48a0-9b38-6284b63f8be8" />

## ifelse:
<img width="1600" height="999" alt="image" src="https://github.com/user-attachments/assets/8cb8a9d4-3b31-42b6-895a-01744a479a8a" />



Synthesis requires three files as follows,

◦ Liberty Files (.lib)

◦ Verilog/VHDL Files (.v or .vhdl or .vhd)

##### Performing Synthesis

##### Synthesize Design

Run the synthesis Process one time for each code and make sure the output File names are changed accordingly

The Liberty files are present in the library path,

• The Available technology nodes are 180nm,90nm and 45nm.

• The tool used for Synthesis is “Genus”. Hence, type “genus -gui” to open the tool.

• Genus Script file with .tcl file Extension commands are executed one by one to synthesize the netlist. Or use source run.tcl command in the terminal window to view the netlist, and a log file will be created in the working folder.

#### Fig 8: Synthesis RTL Schematic using case and ifelseif construct
## case:
<img width="1920" height="1200" alt="Screenshot 2026-12-10 090415" src="https://github.com/user-attachments/assets/19ad2500-e0ef-452c-88c9-4555c44a1524" />

## ifelse:
<img width="1920" height="1200" alt="Screenshot 2026-12-10 092234" src="https://github.com/user-attachments/assets/456d2e95-f18c-49df-a7e1-091cc3a7eea2" />

#### Fig 9: Area report of case and ifelseif construct
## case:
<img width="1920" height="1200" alt="Screenshot 2026-10-31 162157" src="https://github.com/user-attachments/assets/114fa1e7-12c5-4322-a3b2-36a6a8a0cd8d" />

## ifelse:
<img width="1920" height="1200" alt="Screenshot 2026-12-10 092329" src="https://github.com/user-attachments/assets/c4e2d826-5d68-425f-9d9b-9a76eb6f77bc" />

#### Fig 10: Power Report of case and ifelseif construct
## case:
<img width="1920" height="1200" alt="Screenshot 2026-12-10 090523" src="https://github.com/user-attachments/assets/40a21a32-e3ad-4afd-801c-5dafa1428995" />

## ifelse:
<img width="1920" height="1200" alt="Screenshot 2026-12-10 092305" src="https://github.com/user-attachments/assets/9a194908-18bb-49b4-9a5b-ece28c89ad74" />

#### Fig 11: Timing Report of case and ifelseif construct
## case:
<img width="1920" height="1200" alt="Screenshot 2026-12-10 090952" src="https://github.com/user-attachments/assets/b076baaa-85ba-4299-9aae-f3c99dc377e1" />

## ifelse:
<img width="1920" height="1200" alt="Screenshot 2026-12-10 092458" src="https://github.com/user-attachments/assets/d7e45de1-73b9-4486-bfd8-c660623c30f9" />


## Result
The 32-bit ALU implemented using behavioural case statements and if–elseif constructs was successfully verified under Incisive (ncvlog/ncsim) for all tested vectors. Both implementations were functionally correct and synthesizable. Synthesis using Cadence Genus generated gate-level netlists along with area, timing, and power reports. A comparative analysis revealed that the case-statement-based ALU resulted in slightly higher area than the if–elseif-based ALU, while both implementations exhibited identical timing and power performance. The if–elseif-based ALU demonstrated lower area utilization, whereas the case-statement-based ALU required slightly more hardware resources. Both designs, however, produced identical functional outputs.
