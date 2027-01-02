---
title: "Reading Disassembly: Why Is There an LDR When the Code Only Writes?"
date: 2027-01-09
draft: false
translationKey: "disassembly"
params:
  # Internal number, matches the local folder with the sources. Not shown on the page.
  nr: "008"
  code:
    copy: true
    maxShownLines: 60
description: "What does the compiler turn one line of C into for the STM32F103? Reading a GPIO access with objdump and GDB, and finding out why a wait loop gets stuck."
tags: ["STM32F103", "Disassembly", "Assembly", "GDB", "Basics"]
categories: ["Debugging"]
---

The LED on the Blue Pill should light up. The pin is already configured as an output. Only one line is missing.

```c
GPIOC->BSRR = (1U << 29);
```

In this example, the compiler turns it into three instructions.

```asm
mov.w  r2, #536870912
ldr    r3, [pc, #4]
str    r2, [r3, #16]
```

`str` stands for *store*, so it writes. That was to be expected. But `ldr` stands for *load*, so it reads.

**What is the STM32 actually reading here?** It does not need the old state of the LED at all.

<!--more-->

{{< admonition warning "Applies to the STM32F103" >}}
The examples are compiled for the Cortex-M3 in the STM32F103. The Arm GNU Toolchain and the file `disassembly.c` are enough to follow along. The Blue Pill can stay in the drawer.
{{< /admonition >}}

# Where Do These Three Lines Come From?

The compiler translates the C code into assembly language. The assembler turns the assembly instructions into machine code. The linker puts the individual parts of the program together and decides where they are placed in memory.

A disassembler displays the machine code as readable instructions again. This representation is called **disassembly**.

The disassembly of a complete firmware quickly fills a few thousand lines. Fortunately, a single function can be displayed as well.

## One Function Is Enough

For the experiment, the line from above sits in a function of its own. So that the file compiles without an STM32 project, the address of `GPIOC->BSRR` is given directly here [1].

```c
#include <stdint.h>

#define GPIOC_BSRR (*(volatile uint32_t *)0x40011010U)

void led_on_bsrr(void)
{
    GPIOC_BSRR = (1U << 29);
}
```

In the directory with the file `disassembly.c`, two commands are enough.

```bash
arm-none-eabi-gcc -mcpu=cortex-m3 -mthumb -std=c11 -ffreestanding \
    -O2 -g3 -Wall -Wextra -c disassembly.c -o disassembly.o

arm-none-eabi-objdump --disassemble=led_on_bsrr disassembly.o
```

With `-c`, the first command stops at the object file. That is why neither a `main()` nor startup code or a linker script is needed. `-O2` turns on optimization, `-g3` adds information for the debugger. Both work at the same time. The complete file also contains the three functions for the other experiments.

This is what the excerpt looks like with GCC 15.3.1 and GNU objdump 2.45.1 [2]. With another version, the registers and addresses may look different.

```asm
00000000 <led_on_bsrr>:
   0:  f04f 5200   mov.w  r2, #536870912    @ 0x20000000
   4:  4b01        ldr    r3, [pc, #4]    @ (c <led_on_bsrr+0xc>)
   6:  611a        str    r2, [r3, #16]
   8:  4770        bx     lr
   a:  bf00        nop
   c:  40011000    .word  0x40011000
```

Suddenly there are six lines. Which of them switch the LED on?

# How to Read a Line

The easiest place to start is the instruction that was to be expected. Somewhere, the value has to be written to the register.

```asm
6:   611a    str    r2, [r3, #16]
```

| Part | Meaning |
| --- | --- |
| `6:` | The instruction starts here at offset `0x06` in the code section `.text`. |
| `611a` | This is the machine instruction in hexadecimal notation. |
| `str` | Write a 32-bit word to memory. |
| `r2` | This CPU register holds the value to be written. |
| `[r3, #16]` | The target address is the content of `r3` plus 16 bytes. |

On the STM32, the word *register* appears in two places. `r2` and `r3` are registers **in the processor core**. `BSRR` is a register **in the GPIO port**. The core reaches it through a memory address.

The square brackets are a good guide here. What stands between them describes the address. The `#` before the 16 means that the number is encoded directly in the instruction [3].

The whole line can already be read now. **Write the content of `r2` to the address `r3 + 16`.** Only the two contents are still missing.

## What Is in r2?

```asm
0:   f04f 5200   mov.w   r2, #536870912    @ 0x20000000
```

The number looks a bit unwieldy in decimal. After the `@`, `objdump` has already converted it. `0x20000000` is exactly the mask `1U << 29` from the line of C.

The LED of the usual Blue Pill is connected to **PC13** and lights up at low level. In the bit set/reset register, the lower 16 bits set the respective output high. The upper 16 set it low. For PC13, that is bit 13 + 16 = **29** [1].

Where did the shift instruction for `<< 29` go? Both numbers are known at compile time. The compiler has already calculated the mask.

## What Is in r3?

```asm
4:   4b01       ldr    r3, [pc, #4]    @ (c <led_on_bsrr+0xc>)
```

The abbreviation `pc` stands for *program counter*. Here it is worth looking all the way to the right. The small `c` in the comment is a hexadecimal number. At position `0x0C` is the last line of the output.

```asm
c:   40011000   .word  0x40011000
```

A constant is stored there. The compiler likes to place such constants close to the code. This area is called a *literal pool*.

`ldr` fetches the value **from position `0x0C`**. After that, `r3` holds **the value `0x40011000`**. This is the base address of port C. Up to this point, the processor has not accessed the port itself at all.

{{< admonition tip "Why 0x0C? 4 + 4 is 8, after all." >}}
For this Thumb instruction, the Cortex-M3 uses the instruction address plus four bytes, rounded down to an address divisible by four [3]. The instruction is at `0x04`. The base is therefore `0x08`. Only now is the offset `#4` from the brackets added. The result is `0x0C`.
{{< /admonition >}}

## Where Does the Value End Up?

Now back to the `str`.

| What is known? | Value |
| --- | --- |
| Content of `r2` | `0x20000000` |
| Content of `r3` | `0x40011000` |
| Offset `#16` in hexadecimal notation | `0x10` |
| Target address | `0x40011010` |

The reference manual gives the offset `0x10` for `GPIOx_BSRR` [1]. Added to the base address of port C, it yields exactly the address from the C file.

This answers the question from the beginning. **The STM32 reads the address of port C from the literal pool and then writes the mask to the BSRR.** The `BSRR` itself is not read a single time.

## And the Other Three Lines?

With `bx lr`, the function returns to its caller. The link register (`lr`) holds the return address for this. The `nop` after it fills two bytes here so that the constant sits at an address divisible by four. The line with `.word` contains the constant itself.

In a normal call, the core therefore executes **three instructions for the GPIO access and one for the return**. It never reaches the `nop`.

Something else stands out. From the first to the second instruction, the address jumps from `0` to `4`, then from `4` to `6`. The Cortex-M3 has Thumb instructions that are 16 and 32 bits long. The suffix `.w` marks the wide encoding, `.n` the narrow one. The `str` at `0x06` is only two bytes long and still writes four bytes.

# What Would a Real Read Access to the Port Look Like?

The LED can also be switched on through the output data register `ODR`. For this, bit 13 is cleared and the other bits stay as they are.

```c
GPIOC->ODR &= ~(1U << 13);
```

This time, the disassembly of the second function contains **two** load instructions.

```bash
arm-none-eabi-objdump --disassemble=led_on_odr disassembly.o
```

```asm
00000010 <led_on_odr>:
  10:  4a02        ldr    r2, [pc, #8]    @ (1c <led_on_odr+0xc>)
  12:  68d3        ldr    r3, [r2, #12]
  14:  f423 5300   bic.w  r3, r3, #8192    @ 0x2000
  18:  60d3        str    r3, [r2, #12]
  1a:  4770        bx     lr
  1c:  40011000    .word  0x40011000
```

The first `ldr` again fetches the base address of port C, this time into `r2`. In the second one, the brackets now contain `r2` instead of `pc`.

`0x40011000 + 12 = 0x4001100C`

This is the address of `GPIOC->ODR`. The second `ldr` reads the content of the output data register. `bic` (*bit clear*) clears bit 13 in the copy in `r3`. Only the `str` writes the copy back.

A thought experiment: PC14 is another output and is low. (On the Blue Pill, this pin is usually connected to the 32 kHz crystal [1].) What happens if an interrupt routine sets the output PC14 high right after the second `ldr`? The copy still holds the old state of PC14. The `str` writes it back as well. A line in which only the 13 appears can therefore also change **PC14**.

When writing to the `BSRR`, this old copy does not exist. That is exactly why comparing the two functions is worthwhile. How such a lost write happens and what helps against it is covered in [Race Conditions]({{< relref "race-conditions" >}}).

# Try It Out

## Does the STM32 Read the Value Again?

A function waits until a value is not equal to zero. The pointer to this value is passed as the first argument in `r0` [4].

```c
void wait_flag(volatile const uint32_t *flag)
{
    while (*flag == 0U) {
    }
}
```

`const` means here that the function may only read the value through this pointer. `volatile` tells the compiler that the value can also change outside the program flow visible to it [5].

In `wait_plain()`, only the `volatile` is missing. The pointer itself stays the same in both variants. This command shows both functions.

```bash
arm-none-eabi-objdump -d disassembly.o
```

```asm
00000020 <wait_flag>:
  20:  6803        ldr    r3, [r0, #0]
  22:  2b00        cmp    r3, #0
  24:  d0fc        beq.n  20 <wait_flag>
  26:  4770        bx     lr

00000028 <wait_plain>:
  28:  6803        ldr    r3, [r0, #0]
  2a:  b103        cbz    r3, 2e <wait_plain+0x6>
  2c:  4770        bx     lr
  2e:  e7fe        b.n    2e <wait_plain+0x6>
```

Both functions have four instructions. Both contain exactly one `ldr`. Suppose memory holds a zero at the first read. **Which of the two functions passes the `ldr` a second time?**

A reading tip: the number directly after `beq.n` or `b.n` is the branch target in hexadecimal notation. For `cbz`, it comes after the comma.

### With volatile

`cmp` compares the loaded value with zero. If they are equal, `beq` (*branch if equal*) jumps to address `0x20`. The `ldr` is located there. The CPU reads the value again. As soon as it is not equal to zero, the function returns via `bx lr`.

### Without volatile

`cbz` (*compare and branch if zero*) jumps to address `0x2E` if the value is zero. This line is located there.

```asm
2e:   e7fe   b.n   2e <wait_plain+0x6>
```

The instruction at address `0x2E` jumps to address **`0x2E`**. Again and again. Even if the value in memory changes now, the CPU no longer notices it in this loop.

```mermaid
flowchart TD
    V["wait_flag · read at 0x20"] --> C{"Value equals 0?"}
    C -->|Yes| V
    C -->|No| R["Return"]
    P["wait_plain · read at 0x28"] --> Z{"Value equals 0?"}
    Z -->|No| R
    Z -->|Yes| B["0x2E · branch to itself"]
    B --> B
```

*Fig. 1 – In the first function, the read access is inside the loop. In the second one, it is before the loop. Both sequences come from the build with `-O2` shown here.*

{{< admonition warning "For compiling only" >}}
Both loops can wait forever. In an application, it must be clear what happens if the expected event never occurs. A timeout with error handling is one option. `volatile` alone does not make several accesses atomic. Synchronization between threads needs further measures.
{{< /admonition >}}

## Why Did This Still Work Yesterday?

The same file can also be compiled without optimization.

```bash
arm-none-eabi-gcc -mcpu=cortex-m3 -mthumb -std=c11 -ffreestanding \
    -O0 -g3 -Wall -Wextra -c disassembly.c -o disassembly_O0.o

arm-none-eabi-objdump --disassemble=wait_plain disassembly_O0.o
```

With GCC 15.3.1, `beq.n` now jumps from `0x62` back to `0x5C`. At `0x5C`, the processor fetches the pointer from the stack, at `0x5E` it reads the value through this pointer. Without `volatile`, and still on every pass.

This does not only apply to `-O0`. With `-Og`, which many projects use for the debug build, `wait_plain()` also reads the value again on every pass here.

| Optimization | `wait_plain()` in this example |
| --- | --- |
| `-O0`, `-Og` | Reads the value again on every pass. |
| `-O1`, `-O2`, `-O3`, `-Os` | Reads the value once. If it is zero, the loop never ends. |

Anyone who only tries the debug build may not notice the missing `volatile` at all. The bug only shows up in the optimized build. The fact that the compiler reloads the value here with `-O0` or `-Og` is no guarantee for the next build.

# Which Instructions Are Enough to Start With?

| Instruction | What matters |
| --- | --- |
| `mov`, `movs` | Which value ends up in which CPU register? |
| `ldr`, `str` | Which address is read from, which one is written to? |
| `ldrb`, `ldrh`, `strb`, `strh` | Does the access cover a byte or a halfword with 16 bits? |
| `orr`, `bic`, `eor` | Which bits are set, cleared or toggled? |
| `and`, `tst` | Which bits are of interest here? `tst` updates the status flags without storing the result. |
| `lsl`, `lsr` | By how many positions is the value shifted left or logically right? |
| `cmp`, `beq`, `bne` | What is compared? Where does it go if equal or not equal? |
| `cbz`, `cbnz` | Where does it go for zero or non-zero? |
| `b`, `bl`, `bx lr` | A branch, a call with a return address or, as here, the return to the caller? |
| `push`, `pop` | Which registers are saved on the stack or loaded from it? |

The table is meant for looking things up. For the question from the beginning, `mov`, `ldr` and `str` were enough.

# Checking a Real Project

For real firmware, what counts is the **ELF file of exactly the build that runs on the controller**. Addresses can change during linking. With link-time optimization, even the code itself can still change.

```bash
arm-none-eabi-objdump -d -S firmware.elf > firmware.lst
```

`-d` shows the machine code as assembly instructions. `-S` mixes in the C source code, provided that the debug information and the source files are available [2]. If a small function is missing, a look at its caller helps. With *inlining*, its content can sit directly there.

## Why Does GDB Suddenly Show Two More Instructions?

This can even be tried without a board. The command `arm-none-eabi-gdb disassembly.o` opens the object file from the first experiment. The address `0x0C` only applies to the object file shown above. That is where the base address of port C was located.

```text
(gdb) x/wx 0xc
0xc <led_on_bsrr+12>:  0x40011000

(gdb) x/2i 0xc
0xc <led_on_bsrr+12>:  asrs  r0, r0, #32
0xe <led_on_bsrr+14>:  ands  r1, r0
```

The same four bytes, interpreted once as a 32-bit word in hexadecimal notation and once as two instructions. GDB can display both. Which path the processor takes is already known. At `0x08`, it returned to the caller with `bx lr`.

## With GDB on the Controller

If GDB is already connected to the halted controller and the matching ELF file is loaded, these commands are enough to get started [6].

| GDB command | What does it do? |
| --- | --- |
| `disassemble /s main` | C source code and machine instructions of `main()` |
| `x/5i $pc` | Five consecutive instructions from the program counter on, without executing them |
| `info registers r2 r3 pc lr` | The current contents of these four CPU registers |
| `stepi` or `si` | Executes one machine instruction, also into a call |
| `nexti` or `ni` | For a function call, usually continues until after the call |

Stopping in a project directly before the `str r2, [r3, #16]` shown above makes it possible to check the calculation directly.

```gdb
x/i $pc
p/x $r2
p/x $r3 + 16
```

The expected results are `0x20000000` as the value and `0x40011010` as the target address. Conveniently, only the two CPU registers are queried. On the F103, the `BSRR` itself is write-only [1].

{{< admonition tip "Four instructions, so four cycles?" >}}
The instruction sequence shows what work has to be done. How long it takes depends, among other things, on memory accesses, wait states and interruptions. For measuring the run time on the F103, the DWT cycle counter or a GPIO and an oscilloscope are suitable, for example. Single-stepping in the debugger is not. A measurement with the DWT cycle counter is shown in [CPU Cycle Budget]({{< relref "cpu-cycle-budget" >}}).
{{< /admonition >}}

# In Short

For the LED, the question was **where the `ldr` reads from**. For the wait loop, it was **where the branch goes**. In both cases, it was enough to connect two places in the disassembly.

This works just as well with a line from any other project: pick a write access, calculate the address in the square brackets and look it up in the reference manual. If three lines are enough for that, the file may be closed again after three lines.

# Sources

1. STMicroelectronics, [RM0008](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-reference-manual-stmicroelectronics.pdf#page=173), Rev. 21, memory map of port C p. 51, sections 9.2.4 and 9.2.5 on `GPIOx_ODR` and `GPIOx_BSRR` p. 173, PC14 as a pin for the 32 kHz crystal section 9.3.1 (p. 175)
2. GNU Binutils, [objdump](https://sourceware.org/binutils/docs/binutils/objdump.html), `--disassemble` and `--source`
3. STMicroelectronics, [PM0056, Cortex-M3 Programming Manual](https://www.st.com/resource/en/programming_manual/cd00228163-stm32f10xxx20xxx21xxxl1xxxx-cortexm3-programming-manual-stmicroelectronics.pdf), Rev 7, chapter 3, in particular sections 3.3.6 (p. 56) and 3.4.5 (p. 65) on PC-relative addressing
4. Arm, [Procedure Call Standard for the Arm Architecture](https://github.com/ARM-software/abi-aa/blob/main/aapcs32/aapcs32.rst), Core Registers and Parameter Passing
5. GCC, [When is a Volatile Object Accessed?](https://gcc.gnu.org/onlinedocs/gcc/Volatiles.html)
6. GNU GDB, [Source and Machine Code](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Machine-Code.html), [Examining Memory](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Memory.html) and [Continuing and Stepping](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Continuing-and-Stepping.html)
