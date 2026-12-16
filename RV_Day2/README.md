# 🚀 RISC-V Workshop

# 📗 Day 2 – Introduction to ABI and Basic Verification Flow

## 📌 Overview

Day 2 focuses on understanding the Application Binary Interface
(ABI), RISC-V register conventions, memory organisation, assembly
programming and hardware verification using the PicoRV32 processor.

The practical exercises demonstrate communication between C and
assembly programs and the process of executing firmware on a
RISC-V processor using RTL simulation.

## 🛠️ Tools Used

- Ubuntu Linux
- Oracle VM VirtualBox
- RISC-V GNU Compiler Toolchain
- Spike ISA Simulator
- Proxy Kernel (PK)
- RISC-V Objdump
- PicoRV32 Processor
- Icarus Verilog
- Vim Editor
- Python 3

## 📚 Table of Contents

- [SK1 – Application Binary Interface](#sk1)
- [SK2 – Lab Work Using ABI Function Calls](#sk2)
- [SK3 – Basic Verification Flow](#sk3)
- [Results and Observations](#results)
- [Author](#author)

<a id="sk1"></a>

# 🔷 RV-D2SK1 – Application Binary Interface

## RV-D2SK1-L1 – Introduction to ABI

An Application Binary Interface (ABI) defines the conventions
that allow independently compiled software components to
communicate at the binary level.

It specifies how arguments are passed, return values are
received, registers are preserved and memory is organised.

### Functions of ABI

- Register allocation conventions
- Function calling conventions
- Argument passing
- Return value handling
- Stack management
- Data representation
- Memory alignment

### Software-to-Hardware Flow

```mermaid
flowchart TD
    A[Application Program] --> B[C Language]
    B --> C[Compiler]
    C --> D[Assembly Language]
    D --> E[Assembler]
    E --> F[Machine Code]
    F --> G[RISC-V Processor]
    H[Application Binary Interface] -.-> C
    H -.-> D
    I[Instruction Set Architecture] -.-> F
    I -.-> G

    style A fill:#0F172A,color:#FFFFFF
    style B fill:#1E3A8A,color:#FFFFFF
    style C fill:#0369A1,color:#FFFFFF
    style D fill:#0F766E,color:#FFFFFF
    style E fill:#0369A1,color:#FFFFFF
    style F fill:#0F766E,color:#FFFFFF
    style G fill:#14532D,color:#FFFFFF
    style H fill:#7C3AED,color:#FFFFFF
    style I fill:#B45309,color:#FFFFFF
```

### Difference Between ISA and ABI

| Parameter | ISA | ABI |
|---|---|---|
| Full Form | Instruction Set Architecture | Application Binary Interface |
| Purpose | Defines processor instructions | Defines binary-level software conventions |
| Focus | Instruction execution | Software compatibility |
| Includes | Opcodes, registers and instruction formats | Calling conventions and data layout |
| Examples | RV32I, RV64I | ILP32, LP64 |

## RV-D2SK1-L2 – Memory Allocation for Double Words

RISC-V uses byte-addressable memory, where each memory
address identifies a single byte.

### Data Size Representation

| Data Type | Size in Bits | Size in Bytes |
|---|---:|---:|
| Byte | 8 | 1 |
| Half Word | 16 | 2 |
| Word | 32 | 4 |
| Double Word | 64 | 8 |

### Memory Allocation

A double word occupies eight consecutive memory locations.

| Memory Address | Data |
|---|---|
| 0x1000 | Byte 0 |
| 0x1001 | Byte 1 |
| 0x1002 | Byte 2 |
| 0x1003 | Byte 3 |
| 0x1004 | Byte 4 |
| 0x1005 | Byte 5 |
| 0x1006 | Byte 6 |
| 0x1007 | Byte 7 |

### Little-Endian Representation

Consider the 32-bit hexadecimal value `0x12345678`.

| Address | Stored Value |
|---|---|
| 0x1000 | 0x78 |
| 0x1001 | 0x56 |
| 0x1002 | 0x34 |
| 0x1003 | 0x12 |

In little-endian representation, the least significant
byte is stored at the lowest memory address.

## RV-D2SK1-L3 – Load, Add and Store Instructions

RISC-V follows a load-store architecture in which arithmetic
operations are performed using registers.

### Load Instructions

| Instruction | Description |
|---|---|
| LB | Load Byte |
| LH | Load Half Word |
| LW | Load Word |
| LD | Load Double Word on RV64 |
| LBU | Load Byte Unsigned |
| LHU | Load Half Word Unsigned |
| LWU | Load Word Unsigned on RV64 |

### Store Instructions

| Instruction | Description |
|---|---|
| SB | Store Byte |
| SH | Store Half Word |
| SW | Store Word |
| SD | Store Double Word on RV64 |

### Example – Addition of Two Numbers

```asm
ld x5, 0(x10)
ld x6, 8(x10)
add x7, x5, x6
sd x7, 16(x10)
```

### Explanation

| Instruction | Operation |
|---|---|
| `ld x5, 0(x10)` | Loads the first double word |
| `ld x6, 8(x10)` | Loads the second double word |
| `add x7, x5, x6` | Adds both register values |
| `sd x7, 16(x10)` | Stores the result in memory |

### Load-Add-Store Flow

```mermaid
flowchart TD
    A[Memory] --> B[Load First Operand]
    A --> C[Load Second Operand]
    B --> D[Register x5]
    C --> E[Register x6]
    D --> F[ALU Addition]
    E --> F
    F --> G[Register x7]
    G --> H[Store Result]
    H --> I[Memory]

    style A fill:#0F172A,color:#FFFFFF
    style B fill:#0369A1,color:#FFFFFF
    style C fill:#0369A1,color:#FFFFFF
    style D fill:#0F766E,color:#FFFFFF
    style E fill:#0F766E,color:#FFFFFF
    style F fill:#7C3AED,color:#FFFFFF
    style G fill:#0F766E,color:#FFFFFF
    style H fill:#0369A1,color:#FFFFFF
    style I fill:#14532D,color:#FFFFFF
```

## RV-D2SK1-L4 – RISC-V Registers and ABI Names

The standard RV32I and RV64I architectures contain 32
general-purpose integer registers.

Each register has an architectural name and an ABI name.

### RISC-V Register Table

| Register | ABI Name | Description |
|---|---|---|
| x0 | zero | Hardwired Zero |
| x1 | ra | Return Address |
| x2 | sp | Stack Pointer |
| x3 | gp | Global Pointer |
| x4 | tp | Thread Pointer |
| x5 | t0 | Temporary Register |
| x6 | t1 | Temporary Register |
| x7 | t2 | Temporary Register |
| x8 | s0/fp | Saved Register / Frame Pointer |
| x9 | s1 | Saved Register |
| x10 | a0 | Argument / Return Value |
| x11 | a1 | Argument / Return Value |
| x12 | a2 | Argument Register |
| x13 | a3 | Argument Register |
| x14 | a4 | Argument Register |
| x15 | a5 | Argument Register |
| x16 | a6 | Argument Register |
| x17 | a7 | Argument Register |
| x18 | s2 | Saved Register |
| x19 | s3 | Saved Register |
| x20 | s4 | Saved Register |
| x21 | s5 | Saved Register |
| x22 | s6 | Saved Register |
| x23 | s7 | Saved Register |
| x24 | s8 | Saved Register |
| x25 | s9 | Saved Register |
| x26 | s10 | Saved Register |
| x27 | s11 | Saved Register |
| x28 | t3 | Temporary Register |
| x29 | t4 | Temporary Register |
| x30 | t5 | Temporary Register |
| x31 | t6 | Temporary Register |

### Caller-Saved Registers

- ra
- t0–t6
- a0–a7

The calling function must preserve any values in these
registers that it needs after a function call.

### Callee-Saved Registers

- s0–s11
- sp

A called function must restore these registers before returning
if it modifies them.

<a id="sk2"></a>

# 🔷 RV-D2SK2 – Lab Work Using ABI Function Calls

## RV-D2SK2-L1 – Study of a New Algorithm for Sum 1 to N

### 🎯 Objective

To calculate the sum of integers from 1 to 9 using a C program
and a custom RISC-V assembly function.

### Mathematical Verification

$$
Sum = \frac{N(N+1)}{2}
$$

For N = 9,

$$
Sum = \frac{9(9+1)}{2}
$$

$$
Sum = 45
$$

### File 1 – `1to9_custom.c`

```c
#include <stdio.h>

extern int load(int x, int y);

int main()
{
    int result = 0;
    int count = 9;

    result = load(0x0, count + 1);

    printf("Sum of number from 1 to %d is %d\n",
           count, result);

    return 0;
}
```

### Explanation

- `extern` declares an externally defined assembly function.
- `count` stores the upper limit of the summation.
- `load()` calls the assembly function.
- `a0` receives the first argument.
- `a1` receives the second argument.
- The calculated result is returned through `a0`.

## RV-D2SK2-L2 – Assembly Language Program

### File 2 – `load.S`

```asm
.section .text
.global load

load:
    add a4, a0, zero
    add a2, a0, a1
    add a3, a0, zero

loop:
    add a4, a3, a4
    addi a3, a3, 1
    blt a3, a2, loop

    add a0, a4, zero
    ret
```

### Explanation of Assembly Instructions

| Instruction | Description |
|---|---|
| `add a4, a0, zero` | Initialises the accumulator |
| `add a2, a0, a1` | Determines the loop limit |
| `add a3, a0, zero` | Initialises the counter |
| `add a4, a3, a4` | Adds the counter to the accumulator |
| `addi a3, a3, 1` | Increments the counter |
| `blt a3, a2, loop` | Repeats while the counter is below the limit |
| `add a0, a4, zero` | Transfers the result to a0 |
| `ret` | Returns control to the calling function |

### Algorithm Flowchart

```mermaid
flowchart TD
    A([Start]) --> B[Initialise Count = 9]
    B --> C["Call load with 0 and 10"]
    C --> D[Initialise Sum = 0]
    D --> E[Initialise Counter = 0]
    E --> F[Sum = Sum + Counter]
    F --> G[Counter = Counter + 1]
    G --> H{Counter less than 10?}
    H -->|Yes| F
    H -->|No| I[Return Sum through a0]
    I --> J[Display Result = 45]
    J --> K([End])

    style A fill:#14532D,color:#FFFFFF
    style B fill:#1E3A8A,color:#FFFFFF
    style C fill:#0369A1,color:#FFFFFF
    style D fill:#0F766E,color:#FFFFFF
    style E fill:#0F766E,color:#FFFFFF
    style F fill:#7C3AED,color:#FFFFFF
    style G fill:#0369A1,color:#FFFFFF
    style H fill:#B45309,color:#FFFFFF
    style I fill:#0F766E,color:#FFFFFF
    style J fill:#14532D,color:#FFFFFF
    style K fill:#14532D,color:#FFFFFF
```

### Iteration Table

| Iteration | Counter | Accumulated Sum |
|---:|---:|---:|
| 1 | 0 | 0 |
| 2 | 1 | 1 |
| 3 | 2 | 3 |
| 4 | 3 | 6 |
| 5 | 4 | 10 |
| 6 | 5 | 15 |
| 7 | 6 | 21 |
| 8 | 7 | 28 |
| 9 | 8 | 36 |
| 10 | 9 | 45 |

## RV-D2SK2-L3 – Review of Assembly Function Calls

The C program communicates with the assembly function using
RISC-V ABI conventions.

```c
result = load(0x0, count + 1);
```

### Register Allocation

| Register | Initial Value | Purpose |
|---|---:|---|
| a0 | 0 | First argument |
| a1 | 10 | Second argument |
| a2 | 10 | Loop limit after initialisation |
| a3 | 0 | Loop counter |
| a4 | 0 | Accumulator |

### Function Calling Flow

```mermaid
flowchart TD
    A[C Main Function] --> B[Pass Arguments]
    B --> C[a0 = 0]
    B --> D[a1 = 10]
    C --> E[Assembly Function load]
    D --> E
    E --> F[Execute Addition Loop]
    F --> G[a0 = 45]
    G --> H[Return to Main]
    H --> I[Print Result]

    style A fill:#0F172A,color:#FFFFFF
    style B fill:#0369A1,color:#FFFFFF
    style C fill:#0F766E,color:#FFFFFF
    style D fill:#0F766E,color:#FFFFFF
    style E fill:#7C3AED,color:#FFFFFF
    style F fill:#0369A1,color:#FFFFFF
    style G fill:#14532D,color:#FFFFFF
    style H fill:#1E3A8A,color:#FFFFFF
    style I fill:#14532D,color:#FFFFFF
```

## RV-D2SK2-L4 – Compilation Using RISC-V GCC

### Compilation Command

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o 1to9_custom.o 1to9_custom.c load.S
```

### Compiler Options

| Option | Description |
|---|---|
| `-Ofast` | Enables aggressive compiler optimisation |
| `-mabi=lp64` | Specifies the 64-bit ABI |
| `-march=rv64i` | Selects the RV64I architecture |
| `-o` | Specifies the output filename |
| `1to9_custom.c` | C source file |
| `load.S` | Assembly source file |

### Checking Generated Files

```bash
ls -ltr
```

## RV-D2SK2-L5 – Execution Using Spike

Spike is a RISC-V Instruction Set Simulator used to execute
and debug RISC-V programs.

### Execution Command

```bash
spike pk 1to9_custom.o
```

### Expected Output

```text
Sum of number from 1 to 9 is 45
```

## RV-D2SK2-L6 – Disassembly Using Objdump

### Command

```bash
riscv64-unknown-elf-objdump -d 1to9_custom.o | less
```

### Disassembly of Main Function

```asm
00000000000100b0 <main>:

100b0: addi sp,sp,-16
100b4: li   a1,10
100b8: li   a0,0
100bc: sd   ra,8(sp)
100c0: jal  ra,101bc <load>
100c4: mv   a2,a0
100c8: lui  a0,0x21
100cc: li   a1,9
100d0: addi a0,a0,416
100d4: jal  ra,10434 <printf>
100d8: ld   ra,8(sp)
100dc: li   a0,0
100e0: addi sp,sp,16
100e4: ret
```

### 📸 Figure 1 – Disassembly of the Main Function

<img width="1366" height="655" alt="WhatsApp Image 2026-12-16 at 10 29 13 PM (3)" src="https://github.com/user-attachments/assets/574b25a9-9f03-4d9b-8cdf-6cc7341e60da" />
<img width="1366" height="655" alt="WhatsApp Image 2026-12-16 at 10 29 14 PM (3)" src="https://github.com/user-attachments/assets/fcd75331-67da-4cb1-98b5-afdbac21bdeb" />

### Instructions Observed

| Instruction | Operation |
|---|---|
| ADDI | Add Immediate |
| LI | Load Immediate |
| SD | Store Double Word |
| JAL | Jump and Link |
| MV | Move Register Value |
| LUI | Load Upper Immediate |
| LD | Load Double Word |
| RET | Return from Function |

### Observation

The disassembled program demonstrates argument passing,
stack allocation, function calls and return value handling.

The instruction `jal ra,101bc <load>` transfers control
to the custom assembly function.

After the function returns, `mv a2,a0` transfers the
calculated sum into the argument register used by printf.

## RV-D2SK2-L7 – Register-Level Debugging

### Starting Debug Mode

```bash
spike -d pk 1to9_custom.o
```

### Debugging Commands

```text
until pc 0 0x100c0
reg 0 a0
reg 0 a1
until pc 0 0x100c4
reg 0 a0
```

### Expected Register Values

| Register | Decimal | Hexadecimal |
|---|---:|---|
| a0 before function call | 0 | 0x00 |
| a1 before function call | 10 | 0x0A |
| a0 after function return | 45 | 0x2D |

The instruction addresses correspond to the executable
shown in the disassembly screenshot.

<a id="sk3"></a>

# 🔷 RV-D2SK3 – Basic Verification Flow

## RV-D2SK3-L1 – Introduction to Hardware Verification

Hardware verification ensures that a processor implementation
behaves according to its intended functionality.

In this lab, the PicoRV32 processor is used to study the
execution of a RISC-V program through RTL simulation.

### Verification Flowchart

```mermaid
flowchart TD
    A[C Program] --> C[RISC-V GCC Compiler]
    B[Assembly Program] --> C
    C --> D[Object Files]
    D --> E[Linker]
    F[Linker Script] --> E
    E --> G[ELF Executable]
    G --> H[Verilog HEX Conversion]
    H --> I[32-bit Firmware]
    I --> J[Memory Initialisation]
    K[PicoRV32 RTL] --> L[Icarus Verilog]
    M[Verilog Testbench] --> L
    J --> N[VVP Simulation]
    L --> N
    N --> O[Output Verification]

    style A fill:#1E3A8A,color:#FFFFFF
    style B fill:#1E3A8A,color:#FFFFFF
    style C fill:#0369A1,color:#FFFFFF
    style D fill:#0F766E,color:#FFFFFF
    style E fill:#7C3AED,color:#FFFFFF
    style F fill:#7C3AED,color:#FFFFFF
    style G fill:#0369A1,color:#FFFFFF
    style H fill:#0F766E,color:#FFFFFF
    style I fill:#0F766E,color:#FFFFFF
    style J fill:#B45309,color:#FFFFFF
    style K fill:#1E3A8A,color:#FFFFFF
    style L fill:#0369A1,color:#FFFFFF
    style M fill:#1E3A8A,color:#FFFFFF
    style N fill:#7C3AED,color:#FFFFFF
    style O fill:#14532D,color:#FFFFFF
```

## RV-D2SK3-L2 – Exploring the Lab Directory

### Commands

```bash
cd ~/riscv_workshop_collaterals/labs
ls -ltr
```

### Files Used

| File Name | Description |
|---|---|
| `1to9_custom.c` | Main C program |
| `load.S` | Custom assembly function |
| `picorv32.v` | RISC-V processor RTL |
| `testbench.v` | Verilog testbench |
| `rv32im.sh` | Compilation and simulation script |
| `syscalls.c` | System call implementations |
| `start.S` | Startup assembly code |
| `riscv.ld` | Firmware linker script |
| `start.ld` | Startup linker script |
| `hex8tohex32.py` | Hexadecimal conversion script |
| `firmware.hex` | Byte-oriented firmware |
| `firmware32.hex` | Word-oriented firmware |

## RV-D2SK3-L3 – Understanding the PicoRV32 Processor

PicoRV32 is a compact and configurable RISC-V processor
core implemented in Verilog.

It supports different processor configurations and is
suitable for embedded systems and hardware implementation
experiments.

### Features

- 32-bit RISC-V architecture
- Configurable processor parameters
- Optional compressed instruction support
- Optional multiplication and division support
- Configurable interrupt handling
- Native memory interface

### Opening the Processor RTL

```bash
vim picorv32.v
```

### 📸 Figure 2 – PicoRV32 Processor Source Code

<img width="1366" height="655" alt="WhatsApp Image 2026-12-16 at 10 29 14 PM (2)" src="https://github.com/user-attachments/assets/0bf2f224-c96c-4e42-9e2f-9679f8d8ffeb" />


### Processor Configuration Parameters

```verilog
parameter [0:0] ENABLE_FAST_MUL = 0,
parameter [0:0] ENABLE_DIV = 0,
parameter [0:0] ENABLE_IRQ = 0,
parameter [0:0] ENABLE_IRQ_QREGS = 1,
parameter [0:0] ENABLE_IRQ_TIMER = 1,
parameter [0:0] ENABLE_TRACE = 0,
parameter [0:0] REGS_INIT_ZERO = 0,
parameter [31:0] MASKED_IRQ = 32'h0000_0000,
parameter [31:0] LATCHED_IRQ = 32'hffff_ffff,
parameter [31:0] PROGADDR_RESET = 32'h0000_0000,
parameter [31:0] PROGADDR_IRQ = 32'h0000_0010,
parameter [31:0] STACKADDR = 32'hffff_ffff
```

### Parameter Description

| Parameter | Function |
|---|---|
| ENABLE_FAST_MUL | Enables fast multiplication |
| ENABLE_DIV | Enables division support |
| ENABLE_IRQ | Enables interrupt handling |
| ENABLE_TRACE | Enables execution tracing |
| REGS_INIT_ZERO | Controls register initialisation |
| PROGADDR_RESET | Specifies the reset address |
| PROGADDR_IRQ | Specifies the interrupt handler address |
| STACKADDR | Configures stack pointer initialisation |

### 📸 Figure 3 – PicoRV32 Configuration Parameters

<img width="1366" height="655" alt="WhatsApp Image 2026-12-16 at 10 29 14 PM (1)" src="https://github.com/user-attachments/assets/6e1032ff-a966-4819-b967-8081e3546489" />

## RV-D2SK3-L4 – Register-Level Analysis of PicoRV32

The internal register file stores operands, intermediate
results and function return values during program execution.

The following RTL statements expose internal registers
for debugging.

```verilog
wire [31:0] dbg_reg_x8  = cpuregs[8];
wire [31:0] dbg_reg_x9  = cpuregs[9];
wire [31:0] dbg_reg_x10 = cpuregs[10];
wire [31:0] dbg_reg_x11 = cpuregs[11];
wire [31:0] dbg_reg_x12 = cpuregs[12];
wire [31:0] dbg_reg_x13 = cpuregs[13];
wire [31:0] dbg_reg_x14 = cpuregs[14];
wire [31:0] dbg_reg_x15 = cpuregs[15];
wire [31:0] dbg_reg_x16 = cpuregs[16];
wire [31:0] dbg_reg_x17 = cpuregs[17];
```

### 📸 Figure 4 – Internal Debug Registers

<img width="1366" height="655" alt="WhatsApp Image 2026-12-16 at 10 29 14 PM" src="https://github.com/user-attachments/assets/3d3032c2-2e29-4005-aa12-13a519336e0c" />

### Registers Used in the Summation Program

| Debug Signal | ABI Name | Purpose |
|---|---|---|
| dbg_reg_x10 | a0 | First argument and return value |
| dbg_reg_x11 | a1 | Second argument |
| dbg_reg_x12 | a2 | Loop limit |
| dbg_reg_x13 | a3 | Loop counter |
| dbg_reg_x14 | a4 | Accumulator |

### Observation

Monitoring these registers during simulation helps in
understanding the relationship between assembly instructions
and the internal hardware implementation.

## RV-D2SK3-L5 – Understanding the Verilog Testbench

A testbench provides a simulation environment for verifying
the processor by generating clock and reset signals and
modelling memory interactions.

### Opening the Testbench

```bash
vim testbench.v
```

### Clock and Reset Generation

```verilog
`timescale 1 ns / 1 ps
`undef VERBOSE_MEM
`undef WRITE_VCD
`undef MEM8BIT

module testbench;

    reg clk = 1;
    reg resetn = 0;
    wire trap;

    always #5 clk = ~clk;

    initial begin
        repeat (100) @(posedge clk);
        resetn <= 1;
    end
```

### 📸 Figure 5 – Testbench Clock and Reset Generation

<img width="1366" height="655" alt="WhatsApp Image 2026-12-16 at 10 29 13 PM (4)" src="https://github.com/user-attachments/assets/299b13c4-7a47-433e-856b-487bc64d2d92" />


### Clock Frequency Calculation

The clock toggles every 5 ns.

$$
T = 5ns + 5ns = 10ns
$$

$$
f = \frac{1}{T}
$$

$$
f = \frac{1}{10 \times 10^{-9}}
$$

$$
f = 100MHz
$$

The processor remains in reset for 100 rising clock edges.

### Memory Interface Signals

```verilog
wire mem_valid;
wire mem_instr;
reg mem_ready;

wire [31:0] mem_addr;
wire [31:0] mem_wdata;
wire [3:0] mem_wstrb;
reg [31:0] mem_rdata;
```

### Processor Instantiation

```verilog
picorv32 #(
    .COMPRESSED_ISA(1)
) uut (
    .clk(clk),
    .resetn(resetn),
    .trap(trap),
    .mem_valid(mem_valid),
    .mem_instr(mem_instr),
    .mem_ready(mem_ready),
    .mem_addr(mem_addr),
    .mem_wdata(mem_wdata),
    .mem_wstrb(mem_wstrb),
    .mem_rdata(mem_rdata)
);
```

### 📸 Figure 6 – PicoRV32 Testbench and Processor Instantiation

<img width="1366" height="655" alt="WhatsApp Image 2026-12-16 at 10 29 13 PM" src="https://github.com/user-attachments/assets/a5d84aeb-d4ae-46e1-b63f-75030d741d03" />

### Signal Description

| Signal | Description |
|---|---|
| clk | Clock signal |
| resetn | Active-low reset |
| trap | Processor trap indication |
| mem_valid | Valid memory request |
| mem_ready | Memory transaction acknowledgement |
| mem_instr | Instruction fetch indication |
| mem_addr | Memory address |
| mem_wdata | Write data |
| mem_rdata | Read data |
| mem_wstrb | Write byte enable signals |

## RV-D2SK3-L6 – RV32IM Compilation and Simulation

The RV32IM build script automates compilation, linking,
firmware generation and RTL simulation.

### Opening the Script

```bash
vim rv32im.sh
```

### Step 1 – Compile the C Program

```bash
riscv64-unknown-elf-gcc -c -mabi=ilp32 -march=rv32im -o 1to9_custom.o 1to9_custom.c
```

### Step 2 – Compile the Assembly Program

```bash
riscv64-unknown-elf-gcc -c -mabi=ilp32 -march=rv32im -o load.o load.S
```

### Step 3 – Compile System Calls

```bash
riscv64-unknown-elf-gcc -c -mabi=ilp32 -march=rv32im -o syscalls.o syscalls.c
```

### Step 4 – Generate Firmware ELF

```bash
riscv64-unknown-elf-gcc -mabi=ilp32 -march=rv32im -Wl,--gc-sections -o firmware.elf load.o 1to9_custom.o syscalls.o -T riscv.ld -lstdc++
```

### Step 5 – Generate Startup ELF

```bash
riscv64-unknown-elf-gcc -mabi=ilp32 -march=rv32im -nostdlib -o start.elf start.S -T start.ld -lstdc++
```

### Step 6 – Convert ELF Files into Verilog HEX Format

```bash
riscv64-unknown-elf-objcopy -O verilog start.elf start.tmp

riscv64-unknown-elf-objcopy -O verilog firmware.elf firmware.tmp
```

### Step 7 – Combine Firmware Files

```bash
cat start.tmp firmware.tmp > firmware.hex
```

### Step 8 – Convert 8-bit HEX into 32-bit HEX

```bash
python3 hex8tohex32.py firmware.hex > firmware32.hex
```

### Step 9 – Compile the Verilog Design

```bash
iverilog -o testbench.vvp testbench.v picorv32.v
```

### Step 10 – Execute the Simulation

```bash
vvp -N testbench.vvp
```



### Execute the Complete Script

```bash
chmod +x rv32im.sh
./rv32im.sh
```

### Compiler Flag Description

| Flag | Description |
|---|---|
| `-c` | Compiles without linking |
| `-mabi=ilp32` | Uses the 32-bit ABI |
| `-march=rv32im` | Targets the RV32I architecture with the M extension |
| `-nostdlib` | Disables standard startup files and libraries |
| `-T` | Specifies the linker script |
| `-O verilog` | Generates Verilog-compatible hexadecimal data |
| `-Wl,--gc-sections` | Removes unused eligible sections during linking |

## RV-D2SK3-L7 – Understanding Firmware HEX Files

### 8-bit Firmware File

The `firmware.hex` file contains machine instructions and
data represented as hexadecimal bytes.

### Command

```bash
vim firmware.hex
```

### Sample Firmware Data

```text
@00000000
93 00 00 00 13 01 00 00 93 01 00 00 13 02 00 00
93 02 00 00 13 03 00 00 93 03 00 00 13 04 00 00
93 04 00 00 13 05 00 00 93 05 00 00 13 06 00 00
93 06 00 00 13 07 00 00 93 07 00 00 13 08 00 00
```

### 📸 Figure 7 – 8-bit Firmware HEX File

<img width="1366" height="655" alt="WhatsApp Image 2026-12-16 at 10 29 13 PM (1)" src="https://github.com/user-attachments/assets/2e9f7dd2-fa12-4cd3-ae69-48006eef02d2" />



### 32-bit Firmware File

The `firmware32.hex` file groups four consecutive bytes
into a single 32-bit word.

### Command

```bash
vim firmware32.hex
```

### Sample Firmware Data

```text
@00000000
00000093
00000113
00000193
00000213
00000293
00000313
00000393
00000413
00000493
00000513
00000593
00000613
00000693
00000713
00000793
00000813
```

### 📸 Figure 8 – 32-bit Firmware HEX File

<img width="1366" height="655" alt="WhatsApp Image 2026-12-16 at 10 29 13 PM (2)" src="https://github.com/user-attachments/assets/72240e0c-e788-4b26-bbb0-4eacec05a2a2" />


### Comparison Between Firmware Files

| Feature | firmware.hex | firmware32.hex |
|---|---|---|
| Data Width | 8 bits | 32 bits |
| Hexadecimal Digits per Value | 2 | 8 |
| Representation | Byte-oriented | Word-oriented |
| Generation | ObJcopy and concatenation | Python conversion script |
| Purpose | Initial firmware image | 32-bit memory initialisation |

### Instruction Conversion

| 8-bit Representation | 32-bit Representation | Assembly Instruction |
|---|---|---|
| 93 00 00 00 | 00000093 | addi x1, x0, 0 |
| 13 01 00 00 | 00000113 | addi x2, x0, 0 |
| 93 01 00 00 | 00000193 | addi x3, x0, 0 |
| 13 02 00 00 | 00000213 | addi x4, x0, 0 |

### Observation

The conversion demonstrates how individual bytes are
combined into 32-bit instruction words using little-endian
byte ordering.

The initial instructions shown above initialise processor
registers to zero.

<a id="results"></a>

# 📊 Results and Observations

| Experiment | Result |
|---|---|
| Mathematical Summation | 45 |
| Assembly Algorithm | Expected result of 45 |
| Disassembly | Function calls and argument passing identified |
| ABI Register Mapping | Register conventions analysed |
| PicoRV32 RTL | Processor parameters examined |
| Testbench Analysis | Clock and reset logic examined |
| Clock Frequency | 100 MHz |
| Firmware Generation | 8-bit and 32-bit HEX files examined |
| Spike Simulation | Expected output is 45 |
| RTL Simulation | Expected output is 45 |

# 🎓 Key Learnings

- Understanding the Application Binary Interface.
- Identifying RISC-V register names and their functions.
- Understanding memory allocation and byte ordering.
- Implementing assembly functions within C programs.
- Analysing function calls using disassembly.
- Understanding register-level debugging.
- Exploring the PicoRV32 processor architecture.
- Understanding Verilog testbench design.
- Generating firmware for hardware simulation.
- Understanding the complete software-to-hardware verification flow.

# 📝 Conclusion

Day 2 provided practical exposure to the interaction between
software and hardware through the RISC-V architecture.

The custom assembly program demonstrated how C functions
communicate with assembly routines through ABI conventions.

The analysis of PicoRV32 RTL, testbench signals and firmware
generation provided a deeper understanding of processor
implementation and hardware verification.

These experiments established a foundation for further
exploration of RISC-V processor design, RTL implementation
and VLSI verification.

<a id="author"></a>

# 👩‍💻 Author

**Arpitha Garrepalli**

B.Tech – Electronics and Communication Engineering  
Anurag University, Hyderabad  

**GitHub:** @ArpithaGarrepalli
