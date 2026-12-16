<h1 align="center">⚡ RISC-V Workshop</h1>

<h3 align="center">Day 1 — Introduction to RISC-V ISA and GNU Compiler Toolchain</h3>

<p align="center">
  <kbd>RV64I</kbd>
  <kbd>LP64 ABI</kbd>
  <kbd>C Programming</kbd>
  <kbd>GNU Toolchain</kbd>
  <kbd>Spike Debugging</kbd>
</p>

---

| Environment | Architecture | GCC Result | Stack Allocation |
|:---:|:---:|:---:|:---:|
| Ubuntu VirtualBox | RV64I | 5050 | 32 Bytes |

## 📌 Overview

This repository documents my learning and practical implementation during the RISC-V Workshop.

The objective is to understand how high-level programming languages are translated into machine instructions, how RISC-V processors execute these instructions and how simulation tools are used to analyze processor-level operations.

> [!NOTE]
> The practical sessions were performed using Ubuntu Linux in Oracle VirtualBox.

## 🛠️ Tools Used

- Ubuntu Linux
- Oracle VM VirtualBox
- GNU GCC Compiler
- RISC-V GNU Compiler Toolchain
- Spike RISC-V ISA Simulator
- Proxy Kernel (PK)
- RISC-V Objdump
- Leafpad, Nano and Vim Editors

---

## 📑 Table of Contents

- RV-D1SK1 — Introduction to RISC-V Basic Keywords
- RV-D1SK2 — Labwork for RISC-V Software Toolchain
- RV-D1SK3 — Integer Number Representation
- Learning Outcomes
- Results
- Conclusion
- Author

---

# 🔷 RV-D1SK1 — Introduction to RISC-V Basic Keywords

## RV-D1SK1-L1 — Introduction to RISC-V

RISC-V is an open-standard Instruction Set Architecture (ISA) based on Reduced Instruction Set Computer (RISC) design principles.

An ISA acts as an interface between software and hardware. It defines the instructions, registers and operations supported by a processor.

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

        LANG["High-Level Languages<br/>C · C++ · VB · Java"]

        COMP["Compiler"]

        ASM["Assembly Instructions<br/>Instruction 1, Instruction 2, ..."]

        ASSEMBLER["Assembler"]

        BIN["Binary Machine Code<br/>101000110101"]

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

    classDef software fill:#172554,stroke:#38bdf8,stroke-width:2px,color:#ffffff
    classDef machine fill:#134e4a,stroke:#2dd4bf,stroke-width:2px,color:#ffffff

    class A,OS,LANG,COMP,ASM,ASSEMBLER,LINK,EXE,SERVICES software
    class BIN,CPU machine
```

### Application Software, System Software and Hardware

<img width="1917" height="1055" alt="Screenshot 2026-12-16 170646" src="https://github.com/user-attachments/assets/08570bf7-5aae-4be2-9354-febfa612b532" />


### Components of the Flow

| Component | Function |
|---|---|
| Application Software | Performs user-specific tasks |
| System Software | Provides services required by applications |
| Compiler | Converts high-level source code into assembly |
| Assembler | Converts assembly into machine code |
| Linker | Combines object files and libraries |
| Operating System | Manages memory, I/O and system resources |
| Hardware | Executes machine instructions |

### Example — Stopwatch Application

A stopwatch application written in C can be compiled into RISC-V assembly instructions.

The compiler translates the source program into assembly instructions, which are subsequently converted into machine code.

<img width="1917" height="1078" alt="Screenshot 2026-12-16 170748" src="https://github.com/user-attachments/assets/0dbd3e1a-278f-498f-8695-bf560977afc6" />



### Instruction Set Architecture as an Abstract Interface

The ISA provides a standard interface between software and processor hardware.

It allows software developers to write programs without requiring knowledge of the internal hardware implementation.

<img width="1613" height="902" alt="Screenshot 2026-12-16 170853" src="https://github.com/user-attachments/assets/7086d5e9-612d-4e50-b63b-33a939fbdb8f" />



### RTL and Hardware Implementation

RISC-V processors can be implemented using hardware description languages such as Verilog.

The RTL design describes how instructions are decoded and executed.

RTL synthesis converts this description into a gate-level netlist, which can subsequently be physically implemented.

```mermaid
flowchart LR
    A["RISC-V ISA"] --> B["Verilog RTL"]
    B --> C["Synthesis"]
    C --> D["Gate-Level Netlist"]
    D --> E["Physical Design"]
    E --> F["Chip Layout"]

    style A fill:#172554,color:#ffffff
    style B fill:#1e3a8a,color:#ffffff
    style C fill:#0369a1,color:#ffffff
    style D fill:#0e7490,color:#ffffff
    style E fill:#0f766e,color:#ffffff
    style F fill:#065f46,color:#ffffff
```

<img width="1916" height="1078" alt="Screenshot 2026-12-16 170951" src="https://github.com/user-attachments/assets/34b81bef-207d-48dc-b570-2fd95331f978" />


---

## RV-D1SK1-L3 — Detailed Description of Instruction Sets

### 1. Pseudo Instructions

Pseudo instructions are simplified assembly mnemonics translated into actual RISC-V instructions by the assembler.

They improve code readability and simplify assembly programming.

| Pseudo Instruction | Actual Instruction |
|---|---|
| `mv a0, s0` | `addi a0, s0, 0` |
| `li a0, 10` | `addi a0, x0, 10` |
| `ret` | `jalr x0, 0(ra)` |
| `nop` | `addi x0, x0, 0` |

<img width="1691" height="1070" alt="Screenshot 2026-12-16 171116" src="https://github.com/user-attachments/assets/bb2c3078-0712-43b9-9586-de03b519a6d5" />

### 2. RV64I — Base Integer Instructions

RV64I is the 64-bit base integer instruction set architecture.

It contains 32 general-purpose registers, each having a width of 64 bits.

> [!IMPORTANT]
> Register x0 is permanently hardwired to zero.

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

<img width="1316" height="922" alt="Screenshot 2026-12-16 171138" src="https://github.com/user-attachments/assets/1c64867e-3431-4aef-a9b4-3585f62e0240" />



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

<img width="1090" height="325" alt="Screenshot 2026-12-16 171234" src="https://github.com/user-attachments/assets/8bf7f19f-d8bc-4c43-8a12-e4beb9dfa6b7" />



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
- `fadd.s` — Single-precision addition.
- `fmul.s` — Single-precision multiplication.
- `fadd.d` — Double-precision addition.

<img width="1830" height="1078" alt="Screenshot 2026-12-16 171953" src="https://github.com/user-attachments/assets/85d95dc3-7d37-4368-9354-71aac78e6026" />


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
<img width="1032" height="523" alt="Screenshot 2026-12-16 172301" src="https://github.com/user-attachments/assets/3d1dbbe8-a47f-4886-86a4-75a49be11e87" />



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

<img width="872" height="436" alt="Screenshot 2026-12-16 173438" src="https://github.com/user-attachments/assets/4c002d93-6661-4ef1-9564-a5b6fc9c5098" />



---

# 🔷 RV-D1SK2 — Labwork for RISC-V Software Toolchain

## RV-D1SK2-L1 — C Program to Calculate Sum From 1 to N

### Aim

To write a C program that calculates the sum of natural numbers from 1 to N and execute it using the native GCC compiler.

### Development Environment

Ubuntu Linux was used through Oracle VirtualBox for compilation and simulation.

### C Program

**File name:** `sum1ton.c`

```c
#include <stdio.h>

int main()
{
    int i, sum = 0, n = 100;

    for(i = 1; i <= n; ++i)
    {
        sum += i;
    }

    printf("Sum of numbers from 1 to %d is %d\n", n, sum);

    return 0;
}
```

### Experiment 1 — Sum From 1 to 5

Set the value of n to 5.

#### C Program Screenshot

<img width="640" height="385" alt="Screenshot 2026-12-16 190725" src="https://github.com/user-attachments/assets/9ad7ad2e-5e62-40f4-a0df-2d520460ac50" />



#### Compilation and Execution

```bash
gcc sum1ton.c
./a.out
```

#### Output

```text
Sum of numbers from 1 to 5 is 15
```

<img width="742" height="483" alt="Screenshot 2026-12-16 180422" src="https://github.com/user-attachments/assets/f97781e4-5b50-42bd-b52d-bcc8104dfb8a" />



### Experiment 2 — Sum From 1 to 100

Modify the value of n to 100 and recompile the program.

#### Compilation and Execution

```bash
gcc sum1ton.c
./a.out
```

#### Output

```text
Sum of numbers from 1 to 100 is 5050
```

<img width="770" height="501" alt="Screenshot 2026-12-16 190907" src="https://github.com/user-attachments/assets/bd93e0be-6b3a-4b4d-9d2d-02a1c178bcf1" />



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

> [!TIP]
> Both experimental outputs match the theoretical calculations.

---

## RV-D1SK2-L2 — RISC-V GCC Compilation and Disassembly

### Aim

To cross-compile the C program for the RISC-V architecture and analyze the generated assembly instructions.

### RISC-V Compilation Using -O1

```bash
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
```

### RISC-V Compilation Using -Ofast

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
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

<img width="770" height="342" alt="Screenshot 2026-12-16 191346" src="https://github.com/user-attachments/assets/a141bc7f-c702-45bf-b296-106d66ce3c64" />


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

<img width="746" height="507" alt="Screenshot 2026-12-16 191654" src="https://github.com/user-attachments/assets/1b351262-0ac6-4ceb-b6b9-232b697ad1e8" />



### Observation

The compiler translates C code into RISC-V machine instructions.

The generated assembly may differ depending on the compiler version, source program, instruction set and optimization options.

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
| `until pc 0 10184` | Run until specified PC address |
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

<img width="765" height="411" alt="Screenshot 2026-12-16 194908" src="https://github.com/user-attachments/assets/a4073c4d-1084-4d60-ae01-e14a9d371ec4" />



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
-             0x20
------------------
0x0000003ffffffb30
```

### Observation

The instruction `addi sp, sp, -32` successfully allocated 32 bytes of stack space.

The change in the stack pointer verifies the instruction's operation.

> [!TIP]
> Program counter addresses and register values may differ between separately compiled executables. Inspect the executable using objdump before selecting a stop address in Spike.

---

### Additional Register-Level Debugging — Usha's Example

> [!NOTE]
> The following worked example demonstrates additional RISC-V register operations using a separately compiled executable.

#### 1. Debugging Register a2

Run the simulator until the specified program counter address:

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

The LUI (Load Upper Immediate) instruction places the immediate value into the upper bits of a 32-bit result and sets the lower 12 bits to zero.

```text
0x1 << 12 = 0x1000 = 4096
```

#### 2. Debugging Register a0

Execute the following instruction:

```assembly
lui a0, 0x21
```

Check the updated register:

```text
(spike) reg 0 a0

0x0000000000021000
```

Register a0 is an ABI argument register that can also hold function return values.

#### 3. Debugging Stack Pointer

Check the initial stack pointer:

```text
(spike) reg 0 sp

0x0000003ffffffb50
```

Execute the next instruction:

```assembly
addi sp, sp, -16
```

Check the updated stack pointer:

```text
(spike) reg 0 sp

0x0000003ffffffb40
```

The instruction subtracts 16 bytes from the stack pointer and allocates a 16-byte stack frame.

### Register Comparison

| Register | Before Execution | After Execution |
|---|---|---|
| a2 | 0x0000000000000000 | 0x0000000000001000 |
| a0 | Not recorded | 0x0000000000021000 |
| sp | 0x0000003ffffffb50 | 0x0000003ffffffb40 |

#### 4. Understanding Compiler Optimization

The following instructions construct the value 5050 in register a2:

```assembly
lui  a2, 0x1
addi a2, a2, 954
```

The first instruction places 4096 in register a2, and the second instruction adds 954.

```text
0x1000 + 954 = 4096 + 954 = 5050
```

This illustrates how a compiler can precompute a constant expression and load its result into a register instead of executing the original loop.

### Comparison With My Practical Debugging Result

| Parameter | Usha's Example | My Practical Result |
|---|---|---|
| Starting PC | 0x100b0 | 0x10184 |
| First Instruction | lui a2, 0x1 | addi sp, sp, -32 |
| Stack Instruction | addi sp, sp, -16 | addi sp, sp, -32 |
| Initial SP | 0x0000003ffffffb50 | 0x0000003ffffffb50 |
| Final SP | 0x0000003ffffffb40 | 0x0000003ffffffb30 |
| Stack Allocation | 16 bytes | 32 bytes |

Differences in compilation options, source code and toolchain versions may produce different instruction addresses and stack frame sizes.

---

# 🔷 RV-D1SK3 — Integer Number Representation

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

| Bits | Minimum | Maximum |
|---:|---:|---:|
| 8 | 0 | 255 |
| 16 | 0 | 65535 |
| 32 | 0 | 4294967295 |
| 64 | 0 | 18446744073709551615 |

Hexadecimal representation of the maximum unsigned 64-bit integer:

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

| Bits | Minimum | Maximum |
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

## RV-D1SK3-L3 — Lab for Signed and Unsigned Numbers

### Experiment 1 — Unsigned Highest Value

**File name:** `unsignedHighest.c`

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
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o unsignedHighest.elf unsignedHighest.c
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
<img width="768" height="508" alt="Screenshot 2026-12-16 200656" src="https://github.com/user-attachments/assets/3ec68531-aac0-4fa7-9ac5-5b53a12046c6" />

---

### Experiment 2 — Signed Highest and Lowest Values

**File name:** `signedHighest.c`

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
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o signedHighest.elf signedHighest.c
```

### Execution

```bash
spike pk signedHighest.elf
```

### Expected Output

```text
Highest signed 64-bit integer: 2147483647
Lowest signed 64-bit integer: -2147483648
```
<img width="987" height="100" alt="image" src="https://github.com/user-attachments/assets/a488c4df-0018-4c7c-80f0-e7360dbb38b6" />

### Comparison of Signed and Unsigned Integers

| Parameter | Signed Integer | Unsigned Integer |
|---|---:|---:|
| Size | 64 bits | 64 bits |
| Minimum | -2147483648 | 0 |
| Maximum | 2147483647 | 18446744073709551615 |
| Negative Numbers | Supported | Not Supported |
| Maximum Limit Macro | INT64_MAX | UINT64_MAX |

### Integer Precision

The `pow()` function returns a floating-point value, which may not accurately represent every 64-bit integer.

Therefore, standard fixed-width integer limit macros are used to obtain exact integer limits.

> [!NOTE]
> The supplementary integer programs were tested using native GCC. The Spike commands are provided for reproducing these exercises.

---

# 🎯 Learning Outcomes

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

# 📊 Results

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

# 👩‍💻 Author

<h3 align="center">Arpitha Garrepalli</h3>

<p align="center">
  <strong>B.Tech — Electronics and Communication Engineering</strong><br/>
  Anurag University, Hyderabad<br/>
  <strong>GitHub:</strong> @ArpithaGarrepalli
</p>

---
