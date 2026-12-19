
# RISC-V Day 1 – RISC-V ISA and GNU Compiler Toolchain

## Course Overview

This course explains the fundamentals of the RISC-V Instruction Set Architecture (ISA), the GNU compiler toolchain, binary representation of integers, and the tools used to develop and test RISC-V programs.

### Topics Covered

- Fundamentals of the RISC-V ISA
- GNU compiler toolchain
- Common RISC-V terminology
- The path from an application program to hardware execution
- RISC-V base instruction sets and extensions
- ABI conventions and register naming
- Memory organization and the stack pointer
- Signed and unsigned integer formats
- Compiling and disassembling programs with RISC-V GCC
- Running and debugging programs with Spike

---

# RISC-V: Basic Terms and Concepts

## Introduction

RISC-V is an open-standard Instruction Set Architecture. It follows the design principles of a Reduced Instruction Set Computer (RISC), where a processor uses a defined set of instructions to perform operations.

### Important Terms

| Term | Meaning |
|---|---|
| ISA | Instruction Set Architecture |
| ABI | Application Binary Interface |
| RISC | Reduced Instruction Set Computer |
| RV32I | 32-bit base integer instruction set |
| RV64I | 64-bit base integer instruction set |
| M Extension | Extension for multiplication and division |
| F Extension | Extension for single-precision floating-point operations |
| D Extension | Extension for double-precision floating-point operations |
| MSB | Most Significant Bit |
| LSB | Least Significant Bit |

## How an Application Reaches the Hardware

Programs are commonly written in high-level languages such as C. A processor, however, does not directly understand C source code. The code must first be translated into instructions that the processor can execute.

### Compilation Process

```text
C Program → Compiler → Assembly Code → Assembler → Machine Code → Processor
```

### C Programs Used in the Course

**Integer calculations:**
- Addition
- Multiplication
- Division

**Floating-point calculations:**
- Floating-point addition
- Floating-point multiplication
- Floating-point division

The compiler converts the C source program into RISC-V assembly. The assembler then translates the assembly instructions into machine code, which can be executed by the processor.

## Main Areas Covered in the Course

The course includes these concepts:

1. Assembly pseudo instructions.
2. RV32I and RV64I base integer instruction sets.
3. RV64M multiplication and division extension.
4. RV64F single-precision floating-point extension.
5. RV64D double-precision floating-point extension.
6. ABI rules and register names.
7. Memory allocation and use of the stack pointer.
8. Signed and unsigned integer formats.
9. RISC-V instruction formats and execution.

## Pseudo Instructions

Pseudo instructions are convenient assembly commands supported by the assembler. They make assembly programming easier, although they are not necessarily individual instructions in the actual RISC-V instruction set. The assembler translates them into real instructions.

### Examples

| Instruction | Purpose |
|---|---|
| `LI` | Load an immediate value |
| `LA` | Load an address |
| `MV` | Copy a value from one register to another |
| `NOP` | Perform no operation |

Example:

```asm
li a0, 10
mv a1, a0
nop
```

**Remember:**
- `LI`, `LA`, `MV` and `NOP` are pseudo instructions.
- `ADD` and `ADDI` are actual RISC-V instructions.

## RV32I and RV64I

### RV32I
- It is the 32-bit base integer instruction set.
- Its register width is 32 bits.

### RV64I
- It is the 64-bit base integer instruction set.
- Its register width is 64 bits.
- It supports operations on 64-bit integer values.

## M Extension

The M extension adds instructions for multiplication and division to the RISC-V base instruction set.

| Instruction | Operation |
|---|---|
| `MUL` | Multiplication |
| `MULH` | Signed multiplication; returns the high half of the result |
| `DIV` | Signed division |
| `DIVU` | Unsigned division |
| `REM` | Signed remainder |
| `REMU` | Unsigned remainder |

## F and D Extensions

**F Extension**
- Adds support for single-precision floating-point calculations.

**D Extension**
- Adds support for double-precision floating-point calculations.

The name `RV64IMFD` refers to the RV64I base instruction set together with the M, F and D extensions.

## ABI – Application Binary Interface

The Application Binary Interface (ABI) describes the rules that allow separately compiled software components to work together at the binary level.

It defines matters such as:
- How registers are used.
- The rules for calling functions.
- How arguments are passed to functions.
- Where function return values are placed.
- How the stack is arranged.

### Common ABI Register Names

| ABI Name | Register | Use |
|---|---|---|
| `zero` | x0 | Always reads as zero |
| `ra` | x1 | Holds the return address |
| `sp` | x2 | Stack pointer |
| `gp` | x3 | Global pointer |
| `tp` | x4 | Thread pointer |
| `t0` | x5 | Temporary register |
| `s0/fp` | x8 | Saved register / frame pointer |
| `a0` | x10 | Function argument / return value |
| `a1` | x11 | Function argument / return value |

Example:

```asm
add a0, a1, a2
```

This instruction adds the contents of registers `a1` and `a2`, then places the result in `a0`.

## Memory Allocation and the Stack Pointer

A processor uses memory to hold both program instructions and data. Load and store instructions move data between memory locations and registers.

The stack is a section of memory used while functions execute. It can hold temporary information and register values that need to be saved.

The stack pointer is called `sp` and refers to register `x2`.

### Load and Store Instructions

| Instruction | Meaning |
|---|---|
| `LW` | Load a word |
| `SW` | Store a word |
| `LD` | Load a doubleword |
| `SD` | Store a doubleword |

Example:

```asm
ld a0, 0(sp)
sd a0, 8(sp)
```

---

# Lab Work: RISC-V Software Toolchain

This part introduces practical activities using the RISC-V software development tools.

## C Program to Find the Sum of Numbers from 1 to N

### Objective

To create a C program that adds all integer values starting from 1 and ending at the number entered by the user.

### Formula

The sum is calculated as:

```text
Sum = 1 + 2 + 3 + ... + N
```

It can also be found directly using:

\[
Sum = \frac{N \times (N+1)}{2}
\]

### C Program

```c
#include <stdio.h>

int main()
{
    int n, sum = 0;

    printf("Enter a number: ");
    scanf("%d", &n);

    for (int i = 1; i <= n; i++)
    {
        sum = sum + i;
    }

    printf("Sum from 1 to %d = %d\n", n, sum);

    return 0;
}
```

### Sample Input

```text
Enter a number: 5
```

### Expected Output

```text
Sum from 1 to 5 = 15
```

### Explanation

When the input is `N = 5`, the program adds the numbers one after another:

```text
Sum = 1 + 2 + 3 + 4 + 5
Sum = 15
```

The `for` loop repeats the addition for every integer from 1 through N.

## Compiling and Disassembling with RISC-V GCC

### Objective

To learn how to compile a C program for the RISC-V architecture and inspect the assembly instructions produced by the compiler.

### Key Concepts

**RISC-V GCC compiler**

This is a cross-compiler that translates C source code into instructions for a RISC-V target.

**Compilation**

Compilation is the process of translating source code into a lower-level form that can be used by the target system.

**Disassembly**

Disassembly displays machine-code instructions in a readable assembly-language format.

### General Compilation Flow

```text
C Source Code → RISC-V GCC → RISC-V Object / Executable → Disassembly
```

### Tools Used

- `riscv64-unknown-elf-gcc` – A RISC-V GCC cross-compiler commonly included in bare-metal development toolchains.
- `riscv64-unknown-elf-objdump` – A utility that displays assembly instructions from object files or executables.

### Commands

The compiler options and exact commands should be selected according to the installed toolchain and the instructions provided for the lab.

## Spike Simulation and Debugging

### Objective

To become familiar with simulating RISC-V programs and examining their execution with Spike.

### What is Spike?

Spike is a simulator for the RISC-V Instruction Set Architecture. It models the execution of RISC-V instructions and can be used to study how a program behaves.

### Meaning of Debugging

Debugging means checking a program's execution to locate errors and understand how its instructions are being carried out.

### Basic Execution Flow

```text
RISC-V Program → Spike Simulator → Instruction Execution → Program Output
```

### Tools and Their Uses

- **Spike:** A RISC-V ISA simulator used to execute RISC-V programs in a simulated environment.
- **Debugging:** The process of examining program execution to find errors and understand instruction behaviour.

---

# Integer Number Representation

Integer representation describes how digital systems store whole numbers using binary bits.

## L1 – 64-Bit Number System for Unsigned Values

### 1. Introduction to Number Systems

People generally write numbers in decimal form, whereas computers use binary values to represent information.

**Decimal number system**
- Uses the digits 0 through 9.
- Has a base of 10.

**Binary number system**
- Uses only the digits 0 and 1.
- Has a base of 2.
- Is used by computers to store data and instructions.

Example:

```text
Decimal 5 = Binary 101
```

### 2. Representation Using 64 Bits

In a 64-bit system, a value is stored using 64 binary positions.

These positions can be viewed as two groups:
- Lower 32 bits.
- Upper 32 bits.

The bit positions are numbered from 0 to 63.

- Position 0 is the Least Significant Bit (LSB).
- Position 63 is the Most Significant Bit (MSB).

| Section | Bit Positions |
|---|---|
| Lower 32 bits | 0–31 |
| Upper 32 bits | 32–63 |

### 3. Bit, Byte, Word and Doubleword

- **Bit:** The smallest piece of digital data. Its value can be either 0 or 1.
- **Byte:** A collection of 8 bits.
- **Word:** In the RISC-V context used in this course, a word is 32 bits.
- **Doubleword:** A group of 64 bits.

| Unit | Size |
|---|---|
| Bit | 1 binary digit |
| Byte | 8 bits |
| Word | 32 bits |
| Doubleword | 64 bits |

### 4. Number of Possible Binary Patterns

A binary bit has two possible states: 0 and 1.

For a group of `n` bits, the total number of possible combinations is:

\[
\text{Number of patterns} = 2^n
\]

Examples:

| Number of Bits | Possible Patterns |
|---|---|
| 1 | 2 |
| 2 | 4 |
| 3 | 8 |
| 4 | 16 |
| 8 | 256 |
| 64 | \(2^{64}\) |

For three bits, all possible combinations are:

```text
000
001
010
011
100
101
110
111
```

There are eight combinations in total. When these patterns are interpreted as unsigned numbers, they represent values from 0 to 7.

### 5. Converting Binary into Decimal

Every binary position has a weight determined by a power of 2. To convert a binary value into decimal, multiply each bit by the weight of its position and add the results.

**Formula:**

\[
\text{Decimal value} = \sum(\text{Bit} \times 2^{\text{Position}})
\]

Example: Convert binary `1011` into decimal.

| Bit | Position | Calculation |
|---|---:|---|
| 1 | 3 | \(1 \times 2^3 = 8\) |
| 0 | 2 | \(0 \times 2^2 = 0\) |
| 1 | 1 | \(1 \times 2^1 = 2\) |
| 1 | 0 | \(1 \times 2^0 = 1\) |

Adding the values:

```text
8 + 0 + 2 + 1 = 11
```

Therefore:

\[
(1011)_2 = (11)_{10}
\]

### 6. Unsigned Integer Format

An unsigned integer can represent zero and positive numbers, but it cannot represent negative values.

For an unsigned value made up of `n` bits:

- Minimum value = 0
- Maximum value = \(2^n - 1\)

### Range of an Unsigned 64-Bit Integer

- Minimum value = 0
- Maximum value = \(2^{64} - 1\)

Hence, the range is:

**0 to \(2^{64} - 1\)**

In unsigned representation, all 64 bits are used to indicate the magnitude of the value.

---

## L2 – 64-Bit Number System for Signed Values

### 1. Introduction to Signed Integers

Signed integers can represent values on both sides of zero, including positive and negative numbers.

A common method used by computers to store negative integers is called **Two's Complement**.

### 2. Two's Complement Method

The negative binary form of a positive number can be obtained by following these steps:

1. First, write the positive number in binary using the required number of bits.
2. Reverse every bit: change each 0 into 1 and each 1 into 0.
3. Add 1 to the resulting binary value.

### 3. Example: Represent -2 Using 8 Bits

**Step 1 – Write positive 2:**

```text
00000010
```

**Step 2 – Invert all bits:**

```text
11111101
```

**Step 3 – Add 1:**

```text
11111110
```

Therefore, the 8-bit two's complement form of -2 is:

```text
11111110
```

### 4. Example: Represent -1 Using 8 Bits

**Step 1 – Write positive 1:**

```text
00000001
```

**Step 2 – Invert the bits:**

```text
11111110
```

**Step 3 – Add 1:**

```text
11111111
```

Thus, the 8-bit two's complement representation of -1 is:

```text
11111111
```

### 5. Role of the MSB in Signed Values

MSB means Most Significant Bit. When a binary pattern is interpreted as a signed two's complement value:

- An MSB of 0 represents a non-negative value.
- An MSB of 1 represents a negative value.

The MSB therefore indicates the sign when the pattern is interpreted using two's complement.

For an unsigned value, the MSB is simply another bit contributing to the number's magnitude.

### 6. Range of a Signed 64-Bit Integer

For an `n`-bit signed integer using two's complement:

- Minimum value = \(-2^{n-1}\)
- Maximum value = \(2^{n-1} - 1\)

For a 64-bit signed integer:

- Minimum value = \(-2^{63}\)
- Maximum value = \(2^{63} - 1\)

Therefore, the signed 64-bit range is:

**\(-2^{63}\) to \(2^{63} - 1\)**

### 7. Important Observation

The signed range has one more negative value than positive values. This happens because zero is included among the non-negative values.

---

# Comparison: Signed and Unsigned Integer Representation

| Feature | Unsigned Integer | Signed Integer |
|---|---|---|
| Values represented | Zero and positive values | Positive, zero and negative values |
| Can store negative values? | No | Yes |
| Representation | Binary value / magnitude | Two's complement |
| Meaning of MSB | Contributes to magnitude | Indicates the sign |
| Minimum 64-bit value | 0 | \(-2^{63}\) |
| Maximum 64-bit value | \(2^{64} - 1\) | \(2^{63} - 1\) |

---

# Important Formulas

### 1. Number of Binary Patterns

\[
2^n
\]

### 2. Range of an Unsigned n-Bit Number

\[
0 \text{ to } 2^n - 1
\]

### 3. Range of a Signed n-Bit Two's Complement Number

\[
-2^{n-1} \text{ to } 2^{n-1} - 1
\]

### 4. Binary-to-Decimal Conversion

\[
\text{Decimal value} = \sum(\text{Bit} \times 2^{\text{Position}})
\]

### 5. Memory Unit Conversions

- 1 Byte = 8 Bits
- 1 Word = 32 Bits
- 1 Doubleword = 64 Bits

---

# Key Takeaways

- RISC-V is an open-standard Instruction Set Architecture based on RISC principles.
- A C program is translated into assembly instructions and then into machine code before processor execution.
- RV64I is the 64-bit base integer instruction set.
- The M, F and D extensions add multiplication/division and floating-point capabilities.
- ABI rules describe register usage, function calls, argument passing and return values.
- The stack pointer is known as `sp` and uses register `x2`.
- Computers use binary digits to represent information.
- A byte consists of 8 bits.
- A word is 32 bits in the RISC-V context covered here.
- A doubleword consists of 64 bits.
- A group of `n` bits can form \(2^n\) different patterns.
- Unsigned integers represent only non-negative values.
- Signed integers use the two's complement method to represent negative values.
- RISC-V GCC compiles source programs for a RISC-V target.
- Disassembly presents machine instructions in a readable assembly format.
- Spike is used to simulate the execution of RISC-V instructions.
