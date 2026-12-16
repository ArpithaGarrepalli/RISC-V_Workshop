<h1 align="center">RISC-V Workshop</h1>

<h3 align="center">Day 1 · Introduction to RISC-V ISA and GNU Compiler Toolchain</h3>

<p align="center">
  <kbd>RV64I</kbd>
  <kbd>LP64 ABI</kbd>
  <kbd>C Programming</kbd>
  <kbd>GNU Toolchain</kbd>
  <kbd>Spike Debugging</kbd>
</p>

---

| Lab Environment | Target ISA | Native GCC Result | Spike Register Result |
|:---|:---|:---|:---|
| Ubuntu · VirtualBox | RV64I / LP64 | Sum 1–100 = 5050 | Stack pointer −32 bytes |

## Overview

This repository documents my RISC-V workshop learning, including the software-to-hardware flow, instruction set architecture, compilation, assembly-level analysis, Spike simulation and integer representation.

> [!NOTE]
> The practical sessions were performed using Ubuntu Linux in Oracle VirtualBox.

## Tools Used

- Ubuntu Linux
- Oracle VM VirtualBox
- GNU GCC Compiler
- RISC-V GNU Compiler Toolchain
- Spike RISC-V ISA Simulator
- Proxy Kernel (PK)
- RISC-V Objdump
- Leafpad, Nano and Vim Editors

---

## Table of Contents

- [RV-D1SK1 — Introduction to RISC-V Basic Keywords](#rv-d1sk1--introduction-to-risc-v-basic-keywords)
- [RV-D1SK2 — Labwork for RISC-V Software Toolchain](#rv-d1sk2--labwork-for-risc-v-software-toolchain)
- [RV-D1SK3 — Integer Number Representation](#rv-d1sk3--integer-number-representation)
- [Learning Outcomes](#learning-outcomes)
- [Results](#results)
- [Author](#author)

---

# RV-D1SK1 — Introduction to RISC-V Basic Keywords

## RV-D1SK1-L1 — Introduction to RISC-V

RISC-V is an open-standard Instruction Set Architecture (ISA) based on Reduced Instruction Set Computer (RISC) principles.

An ISA acts as an interface between software and hardware. It defines the instructions, registers and operations that a processor supports.

### Key Features

- Open-standard instruction set architecture.
- Simple and modular instruction design.
- Supports 32-bit and 64-bit architectures.
- Extensible instruction set.
- Suitable for embedded systems and general-purpose processors.
- Supports hardware and software development.

### Basic Terminology

| Term | Description |
|---|---|
| ISA | Instruction Set Architecture |
| RISC | Reduced Instruction Set Computer |
| RV32I | 32-bit Base Integer Instruction Set |
| RV64I | 64-bit Base Integer Instruction Set |
| ABI | Application Binary Interface |
| GCC | GNU Compiler Collection |
| RTL | Register Transfer Level |
| Spike | RISC-V ISA Simulator |

---

## RV-D1SK1-L2 — From Applications to Hardware

Applications written in high-level programming languages must be translated into machine instructions before execution by a processor.

### Software-to-Hardware Flow

```mermaid
flowchart TD

    subgraph APP["Application Software / Apps"]
        A["Firefox · Acrobat Reader · VirtualBox<br/>Word · PowerPoint · Excel"]
    end

    subgraph SYS["System Software"]

        OS["Operating System<br/>Windows · Linux · macOS"]

        LANG["High-level Languages<br/>C · C++ · VB · Java"]

        COMP["Compiler"]

        ASM["Assembly Instructions<br/>Instruction 1, Instruction 2, ..."]

        ASSEMBLER["Assembler"]

        BIN["Binary Machine Code<br/>Object File"]

        LINK["Linker"]

        EXE["Executable File"]

        LANG --> COMP
        COMP --> ASM
        ASM --> ASSEMBLER
        ASSEMBLER --> BIN
        BIN --> LINK
        LINK --> EXE

        OS --- SERVICES["Handle I/O Operations<br/>Allocate Memory<br/>Low-level System Functions"]

    end

    subgraph HW["Hardware"]
        CPU["RISC-V Processor / Chip"]
    end

    A --> OS
    A --> LANG
    EXE -->|Loaded by OS| CPU
    OS -->|Manages Hardware| CPU

    style APP fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0c4a6e
    style SYS fill:#e2e8f0,stroke:#475569,stroke-width:2px,color:#0f172a
    style HW fill:#ccfbf1,stroke:#0d9488,stroke-width:2px,color:#134e4a

    classDef software fill:#172554,stroke:#38bdf8,stroke-width:1.5px,color:#f0f9ff
    classDef machine fill:#134e4a,stroke:#2dd4bf,stroke-width:2px,color:#f0fdfa

    class A,OS,LANG,COMP,ASM,ASSEMBLER,LINK,EXE,SERVICES software
    class BIN,CPU machine
```

### Application Software, System Software and Hardware

![Application Software and Hardware](images/theory/01-software-hardware.webp)

### Components of the Flow

- **Application Software:** Programs that perform user-specific tasks.
- **System Software:** Provides services required by applications.
- **Compiler:** Converts high-level source code into assembly instructions.
- **Assembler:** Converts assembly instructions into machine code.
- **Linker:** Combines object files and required libraries into an executable.
- **Operating System:** Manages memory, I/O operations and system resources.
- **Hardware:** Executes machine instructions.

### Example — Stopwatch Application

A stopwatch application written in C can be compiled into RISC-V assembly instructions.

![Stopwatch Application](images/theory/02-stopwatch-example.webp)

### Instruction Set Architecture as an Abstract Interface

The ISA provides a standard interface between software and processor hardware.

![ISA Interface](images/theory/03-isa-interface.webp)

### RTL and Hardware Implementation

RISC-V processors can be implemented using hardware description languages such as Verilog.

The RTL design describes how instructions are decoded and executed. RTL synthesis converts this description into a gate-level netlist, which can subsequently be physically implemented.

![RTL and Synthesized Netlist](images/theory/04-isa-to-rtl.webp)

---

## RV-D1SK1-L3 — Detailed Description of Instruction Sets

### 1. Pseudo Instructions

Pseudo instructions are simplified assembly mnemonics that are translated into actual RISC-V instructions by the assembler.

| Pseudo Instruction | Actual Instruction |
|---|---|
| `mv a0, s0` | `addi a0, s0, 0` |
| `li a0, 10` | `addi a0, x0, 10` |
| `ret` | `jalr x0, 0(ra)` |
| `nop` | `addi x0, x0, 0` |

![Pseudo Instructions](images/theory/05-pseudo-instructions.webp)

### 2. RV64I — Base Integer Instructions

RV64I is the 64-bit base integer instruction set architecture.

It contains 32 general-purpose registers, each having a width of 64 bits.

Register `x0` is permanently hardwired to zero.

| Category | Instructions | Purpose |
|---|---|---|
| Arithmetic | ADD, SUB, ADDI | Integer arithmetic |
| Logical | AND, OR, XOR | Logical operations |
| Shift | SLL, SRL, SRA | Bit shifting |
| Load | LW, LD | Load data from memory |
| Store | SW, SD | Store data into memory |
| Branch | BEQ, BNE | Conditional branching |
| Jump | JAL, JALR | Control transfer |
| Immediate | LUI, AUIPC | Constant and address calculation |

![RV64I Base Integer Instructions](images/theory/06-rv64i.webp)

### 3. RV64M — Multiplication and Division Extension

The M extension provides additional instructions for integer multiplication, division and remainder operations.

| Instruction | Description |
|---|---|
| MUL | Integer multiplication |
| MULH | Signed high-half multiplication |
| MULHU | Unsigned high-half multiplication |
| DIV | Signed division |
| DIVU | Unsigned division |
| REM | Signed remainder |
| REMU | Unsigned remainder |
| MULW | 32-bit word multiplication |
| DIVW | 32-bit signed word division |

![RV64M Extension](images/theory/07-m-extension.webp)

### 4. RV64F and RV64D — Floating-Point Extensions

The F and D extensions support floating-point arithmetic.

| Extension | Description |
|---|---|
| F | Single-precision floating-point operations |
| D | Double-precision floating-point operations |
| C | Compressed 16-bit instruction encodings |

Examples:

- `flw` — Floating-point word load.
- `fld` — Floating-point doubleword load.
- `fadd.s` — Single-precision floating-point addition.
- `fmul.s` — Single-precision floating-point multiplication.
- `fadd.d` — Double-precision floating-point addition.

![Floating Point Extensions](images/theory/08-floating-point.webp)

### 5. Application Binary Interface (ABI)

The Application Binary Interface defines conventions between compiled programs and other binary software components.

It specifies:

- Register usage.
- Function calling conventions.
- Argument passing.
- Return values.
- Stack management.
- Data representation.

### RISC-V Register ABI Names

| Register | ABI Name | Purpose |
|---|---|---|
| x0 | zero | Constant zero |
| x1 | ra | Return address |
| x2 | sp | Stack pointer |
| x3 | gp | Global pointer |
| x4 | tp | Thread pointer |
| x5–x7 | t0–t2 | Temporary registers |
| x8–x9 | s0–s1 | Saved registers |
| x10–x17 | a0–a7 | Argument registers |
| x18–x27 | s2–s11 | Saved registers |
| x28–x31 | t3–t6 | Temporary registers |

![Application Binary Interface](images/theory/09-abi.webp)

### 6. Memory Allocation and Stack Pointer

The stack is a memory region used for storing temporary data during function execution.

The stack pointer is represented by register `sp`, also known as `x2`.

Functions of the stack pointer include:

- Allocating memory for local variables.
- Saving and restoring registers.
- Managing function calls.
- Allocating and releasing stack frames.

Example:

```assembly
addi sp, sp, -32
sd   ra, 24(sp)

# Function body

ld   ra, 24(sp)
addi sp, sp, 32
ret
```

![Memory Allocation and Stack Pointer](images/theory/10-stack-pointer.webp)

---

# RV-D1SK2 — Labwork for RISC-V Software Toolchain

## RV-D1SK2-L1 — C Program to Calculate Sum From 1 to N

### Aim

To write a C program that calculates the sum of natural numbers from 1 to N and execute it using the native GCC compiler.

### Development Environment

Ubuntu Linux was used through Oracle VirtualBox for compilation and simulation.

Initially, I encountered an issue with the Leafpad editor and the Ubuntu repository DNS resolution. After troubleshooting the connectivity issue, I was able to edit and compile the C program.

<details>
<summary>Environment Setup and Troubleshooting</summary>

### Leafpad Installation Error

![Leafpad Error](images/lab/01-leafpad-error.webp)

### DNS Resolution Error

![Ubuntu DNS Error](images/lab/02-dns-error.webp)

</details>

### C Program

File name: `sum1ton.c`

```c
#include <stdio.h>

#ifndef N
#define N 100
#endif

int main(void)
{
    int n = N;
    int sum = 0;

    for (int i = 1; i <= n; ++i)
    {
        sum += i;
    }

    printf("Sum of numbers from 1 to %d is %d\n", n, sum);

    return 0;
}
```

### Experiment 1 — Sum From 1 to 5

Compile and execute:

```bash
gcc -DN=5 code/sum1ton.c -o sum5.out
./sum5.out
```

### C Program Screenshot

![C Program for N=5](images/lab/04-source-sum-5.webp)

### Output

```text
Sum of numbers from 1 to 5 is 15
```

![GCC Output for N=5](images/lab/03-native-sum-5.webp)

### Experiment 2 — Sum From 1 to 100

Compile and execute:

```bash
gcc code/sum1ton.c -o sum100.out
./sum100.out
```

### Output

```text
Sum of numbers from 1 to 100 is 5050
```

![GCC Output for N=100](images/lab/05-native-sum-100.webp)

### Mathematical Verification

The sum of the first N natural numbers is:

$$
S = \frac{N(N+1)}{2}
$$

For N = 100:

$$
S = \frac{100 \times 101}{2} = 5050
$$

| N | Observed Output | Theoretical Output |
|---:|---:|---:|
| 5 | 15 | 15 |
| 100 | 5050 | 5050 |

### Observation

The program successfully calculates the sum of natural numbers. Both outputs match the theoretical values.

---

## RV-D1SK2-L2 — RISC-V GCC Compilation and Disassembly

### Aim

To cross-compile the C program for the RISC-V architecture and analyze the generated assembly instructions.

### RISC-V Compilation Using -O1

```bash
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o sum1ton.o code/sum1ton.c
```

### RISC-V Compilation Using -Ofast

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o sum1ton.o code/sum1ton.c
```

### Compiler Options

| Option | Description |
|---|---|
| riscv64-unknown-elf-gcc | RISC-V Cross Compiler |
| -O1 | Enables basic compiler optimization |
| -Ofast | Enables aggressive optimization |
| -mabi=lp64 | Specifies the 64-bit integer ABI |
| -march=rv64i | Specifies the RV64I base integer ISA |
| -o | Specifies the output file name |

### Checking the Generated File

```bash
ls -ltr sum1ton.o
```

### RISC-V Compilation Screenshot

![RISC-V GCC Compilation](images/lab/06-cross-compile.webp)

> [!IMPORTANT]
> Although the output file has an `.o` extension, it is a linked executable because the compilation command does not use the `-c` option.

### Disassembling the RISC-V Executable

The objdump utility converts machine instructions into human-readable assembly instructions.

```bash
riscv64-unknown-elf-objdump -d sum1ton.o
```

To inspect the main function:

```bash
riscv64-unknown-elf-objdump -d sum1ton.o | sed -n '/<main>:/,/^$/p'
```

### Assembly Output Screenshot

![RISC-V Disassembly](images/lab/07-disassembly.webp)

### Observation

The compiler translates C code into RISC-V machine instructions.

The generated assembly may differ depending on the compiler version, source program, instruction set and optimization options.

The disassembly screenshot contains library routines associated with the executable.

---

## RV-D1SK2-L3 — Spike Simulation and Interactive Debugging

### Aim

To execute a RISC-V program using the Spike simulator and analyze instruction-level register operations.

### Spike Simulator

Spike is a functional RISC-V ISA simulator that allows RISC-V programs to be executed without physical RISC-V hardware.

### Executing the Program

```bash
spike pk sum1ton.o
```

### Expected Output

```text
Sum of numbers from 1 to 100 is 5050
```

### Starting Interactive Debugging

```bash
spike -d pk sum1ton.o
```

### Debugger Commands

| Command | Description |
|---|---|
| `until pc 0 10184` | Run until the specified program counter address |
| `reg 0 sp` | Display stack pointer |
| `reg 0 a2` | Display register a2 |
| `reg 0 a0` | Display register a0 |
| Enter | Execute one instruction |
| `r` | Continue execution |
| `q` | Quit Spike |

### Register-Level Debugging

The following address and register values were observed in my executable.

Run until program counter `0x10184`:

```text
(spike) until pc 0 10184
```

Check the initial stack pointer:

```text
(spike) reg 0 sp

0x0000003ffffffb50
```

Execute the next instruction by pressing Enter:

```assembly
addi sp, sp, -32
```

Check the stack pointer again:

```text
(spike) reg 0 sp

0x0000003ffffffb30
```

### Spike Debugging Screenshot

![Spike Register Debugging](images/lab/08-spike-debug.webp)

### Register Analysis

| Parameter | Observed Value |
|---|---|
| Program Counter | 0x10184 |
| Machine Instruction | 0xfe010113 |
| Assembly Instruction | addi sp, sp, -32 |
| Initial Stack Pointer | 0x0000003ffffffb50 |
| Final Stack Pointer | 0x0000003ffffffb30 |
| Stack Space Allocated | 32 bytes |

### Instruction Encoding

```text
111111100000 | 00010 | 000 | 00010 | 0010011
Immediate      rs1    funct3   rd      opcode
   -32          x2     ADDI    x2
```

The instruction is an I-type instruction.

- Opcode: `0010011`
- Source register: x2
- Destination register: x2
- Immediate value: -32

### Stack Pointer Calculation

$$
SP_{new} = SP_{old} - 32
$$

```text
0x0000003ffffffb50
-               20
------------------
0x0000003ffffffb30
```

### Observation

The instruction `addi sp, sp, -32` successfully allocated 32 bytes of stack space.

The change in the stack pointer verifies the instruction's operation.

> [!TIP]
> Program counter addresses and register values may differ between separately compiled executables. Inspect your executable with objdump before selecting a stop address in Spike.

---

### Additional Register-Level Debugging — Usha's Example

> [!NOTE]
> The following worked example demonstrates additional RISC-V register operations using a separately compiled executable. These addresses and register values are different from my practical debugging output above.

#### 1. Debugging Register a2

Run the simulator until the program counter reaches the address of the instruction to be examined:

```text
(spike) until pc 0 100b0
(spike) reg 0 a2

0x0000000000000000
```

Press Enter to execute the next instruction:

```assembly
lui a2, 0x1
```

Read the updated register value:

```text
(spike) reg 0 a2

0x0000000000001000
```

The LUI (Load Upper Immediate) instruction forms a value by placing the 20-bit immediate in the upper bits of a 32-bit result and setting the lower 12 bits to zero. In RV64I, the 32-bit result is sign-extended to 64 bits.

In this example:

```text
0x1 << 12 = 0x1000 = 4096
```

#### 2. Debugging Register a0

Press Enter to execute the following instruction:

```assembly
lui a0, 0x21
```

Check the updated register:

```text
(spike) reg 0 a0

0x0000000000021000
```

Register a0 is an ABI argument register and can also hold a function return value.

The LUI instruction in this example forms the value `0x21000`.

#### 3. Debugging Stack Pointer (sp)

Check the stack pointer before executing the instruction:

```text
(spike) reg 0 sp

0x0000003ffffffb50
```

Execute the next instruction:

```assembly
addi sp, sp, -16
```

Check the stack pointer after execution:

```text
(spike) reg 0 sp

0x0000003ffffffb40
```

The instruction subtracts 16 bytes (0x10) from the stack pointer and allocates a 16-byte stack frame.

### Register Comparison

| Register | Before Execution | After Execution | Instruction |
|---|---|---|---|
| a2 | 0x0000000000000000 | 0x0000000000001000 | lui a2, 0x1 |
| a0 | Not recorded | 0x0000000000021000 | lui a0, 0x21 |
| sp | 0x0000003ffffffb50 | 0x0000003ffffffb40 | addi sp, sp, -16 |

#### 4. Understanding Compiler Optimization

The example includes two instructions that construct the value 5050 in register a2:

```assembly
lui  a2, 0x1
addi a2, a2, 954
```

The first instruction places 4096 in register a2, and the second instruction adds 954.

```text
0x1000 + 954 = 4096 + 954 = 5050
```

This illustrates how a compiler can precompute a constant expression and load its result into a register rather than execute the original loop.

### Comparison With My Practical Debugging Result

| Parameter | Usha's Worked Example | My Practical Result |
|---|---|---|
| Starting PC | 0x100b0 | 0x10184 |
| First Instruction | lui a2, 0x1 | addi sp, sp, -32 |
| Stack Pointer Instruction | addi sp, sp, -16 | addi sp, sp, -32 |
| Initial Stack Pointer | 0x0000003ffffffb50 | 0x0000003ffffffb50 |
| Final Stack Pointer | 0x0000003ffffffb40 | 0x0000003ffffffb30 |
| Stack Space Allocated | 16 bytes | 32 bytes |

The register changes are consistent with the respective instructions. Differences in compilation options, source code and toolchain versions may produce different instruction addresses and stack frame sizes.

The screenshots in this repository document my own workshop session.

---

# RV-D1SK3 — Integer Number Representation

The following supplementary exercises illustrate signed and unsigned integer representation. The C programs were tested using native GCC.

## RV-D1SK3-L1 — 64-bit Unsigned Number System

Unsigned integers represent zero and positive numbers.

For an N-bit unsigned integer:

$$
Minimum = 0
$$

$$
Maximum = 2^N - 1
$$

### Unsigned Integer Ranges

| Number of Bits | Minimum Value | Maximum Value |
|---:|---:|---:|
| 8 | 0 | 255 |
| 16 | 0 | 65535 |
| 32 | 0 | 4294967295 |
| 64 | 0 | 18446744073709551615 |

The maximum unsigned 64-bit value is:

```text
18446744073709551615
```

Hexadecimal representation:

```text
0xFFFFFFFFFFFFFFFF
```

---

## RV-D1SK3-L2 — 64-bit Signed Number System

Signed integers represent positive and negative numbers.

RISC-V uses two's complement representation for signed integers.

For an N-bit signed integer:

$$
Minimum = -2^{N-1}
$$

$$
Maximum = 2^{N-1}-1
$$

### Signed Integer Ranges

| Number of Bits | Minimum Value | Maximum Value |
|---:|---:|---:|
| 8 | -128 | 127 |
| 16 | -32768 | 32767 |
| 32 | -2147483648 | 2147483647 |
| 64 | -9223372036854775808 | 9223372036854775807 |

### Hexadecimal Representation

| Value | Hexadecimal Representation |
|---|---|
| Maximum Signed Value | 0x7FFFFFFFFFFFFFFF |
| Minimum Signed Value | 0x8000000000000000 |
| Zero | 0x0000000000000000 |
| -1 | 0xFFFFFFFFFFFFFFFF |

### Data Sizes

| Data Type | Size |
|---|---|
| Byte | 8 bits |
| Halfword | 16 bits |
| Word | 32 bits |
| Doubleword | 64 bits |

---

## RV-D1SK3-L3 — Supplementary Lab for Signed and Unsigned Numbers

### Experiment 1 — Unsigned Highest Value

### Aim

To determine the maximum value represented by an unsigned 64-bit integer.

### C Program

File name: `unsignedHighest.c`

```c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>

int main(void)
{
    printf("Lowest unsigned 64-bit integer: %" PRIu64 "\n",
           UINT64_C(0));

    printf("Highest unsigned 64-bit integer: %" PRIu64 "\n",
           UINT64_MAX);

    return 0;
}
```

### Compilation

```bash
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o unsignedHighest.elf code/unsignedHighest.c
```

### Execution

```bash
spike pk unsignedHighest.elf
```

### Expected Output

```text
Lowest unsigned 64-bit integer: 0
Highest unsigned 64-bit integer: 18446744073709551615
```

---

### Experiment 2 — Signed Highest and Lowest Values

### Aim

To determine the maximum and minimum values represented by a signed 64-bit integer.

### C Program

File name: `signedHighest.c`

```c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>

int main(void)
{
    printf("Highest signed 64-bit integer: %" PRId64 "\n",
           INT64_MAX);

    printf("Lowest signed 64-bit integer: %" PRId64 "\n",
           INT64_MIN);

    return 0;
}
```

### Compilation

```bash
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o signedHighest.elf code/signedHighest.c
```

### Execution

```bash
spike pk signedHighest.elf
```

### Expected Output

```text
Highest signed 64-bit integer: 9223372036854775807
Lowest signed 64-bit integer: -9223372036854775808
```

### Comparison of Signed and Unsigned Integers

| Parameter | Signed 64-bit Integer | Unsigned 64-bit Integer |
|---|---:|---:|
| Size | 64 bits | 64 bits |
| Minimum | -9223372036854775808 | 0 |
| Maximum | 9223372036854775807 | 18446744073709551615 |
| Negative Numbers | Supported | Not Supported |
| Maximum Limit Macro | INT64_MAX | UINT64_MAX |

### Error Analysis

The `pow()` function returns a floating-point value, which may not accurately represent every 64-bit integer.

Therefore, standard fixed-width integer limit macros are used to obtain exact integer limits.

> [!NOTE]
> The supplementary integer programs were tested with native GCC. Spike execution screenshots for these two exercises are not included.

---

# Learning Outcomes

After completing Day 1 of the RISC-V workshop, I gained an understanding of:

- RISC-V instruction set architecture.
- Software-to-hardware execution flow.
- Compiler, assembler and linker operations.
- RV64I base integer instructions.
- RV64M multiplication and division extension.
- Floating-point extensions.
- Pseudo instructions.
- Application Binary Interface.
- Memory allocation and stack pointer operations.
- Native GCC compilation.
- RISC-V cross-compilation.
- Assembly instruction analysis.
- Spike simulation and interactive debugging.
- Signed and unsigned integer representation.
- Two's complement number representation.

---

# Results

| Experiment | Result |
|---|---|
| Sum From 1 to 5 | 15 |
| Sum From 1 to 100 | 5050 |
| RISC-V Cross-Compilation | Executable generated |
| RISC-V Disassembly | Assembly instructions examined |
| Spike Debugging | Stack pointer decreased by 32 bytes |
| Integer Representation | Signed and unsigned limits studied |

---

# Conclusion

Day 1 of the RISC-V workshop provided a strong foundation in computer architecture, the RISC-V instruction set and the GNU compiler toolchain.

The practical experiments helped me understand how high-level C programs are compiled into machine instructions and how RISC-V instructions can be examined using Spike.

The interactive debugging session provided practical knowledge of register operations, program counters and stack pointer manipulation.

Theory screenshots are workshop lecture captures credited to their respective instructors. The practical screenshots are from my Ubuntu VirtualBox workshop sessions.

---

# Author

<p align="center">
  <strong>Arpitha Garrepalli</strong>
</p>

<p align="center">
  B.Tech — Electronics and Communication Engineering (ECE)<br/>
  Anurag University, Hyderabad<br/>
  <strong>GitHub:</strong> @ArpithaGarrepalli
</p>
