---
title: "From MHz to Nanoseconds: Frequency and Cycle Time"
date: 2026-12-17
draft: false
translationKey: "frequency-cycle-time"
params:
  # Internal number, matches the local folder with the sources. Not shown on the page.
  nr: "001"
description: "Converting frequencies to cycle times, with examples for the STM32F103: flash, SysTick, timers, UART and measuring time."
tags: ["STM32F103", "Clock", "Basics"]
categories: ["Clock and Time"]
math:
  enable: true
---

The STM32F103 runs at up to 72 MHz. So how long is one clock cycle, and how many cycles fit into 10 µs? This conversion is needed for timers, UART, interrupts and every runtime measurement.

<!--more-->

{{< admonition warning "Applies to the STM32F103" >}}
All values and registers in this post refer to the **STM32F103**. The formulas are valid everywhere, but clock limits, wait states and timer clocks differ from chip to chip. Always check the matching **reference manual (RM)** and **datasheet (DS)** of the chip in use.
{{< /admonition >}}

# Basics

## Units and powers of ten

Two units are enough: the second (s) for time and the hertz (Hz) for frequency. One hertz is one event per second, so 1 Hz = 1 s⁻¹ [1].

| Prefix | Symbol | Factor | Frequency | Time |
| --- | --- | --- | --- | --- |
| giga | G | 10⁹ | 1 GHz = 1 000 000 000 Hz | |
| mega | M | 10⁶ | 1 MHz = 1 000 000 Hz | |
| kilo | k | 10³ | 1 kHz = 1 000 Hz | |
| (none) | | 10⁰ | 1 Hz | 1 s |
| milli | m | 10⁻³ | | 1 ms = 0.001 s |
| micro | µ | 10⁻⁶ | | 1 µs = 0.000 001 s |
| nano | n | 10⁻⁹ | | 1 ns = 0.000 000 001 s |
| pico | p | 10⁻¹² | | 1 ps = 0.000 000 000 001 s |

Upper and lower case matter: `M` is mega, `m` is milli. They are a factor of 10⁹ apart.

## Formulas

The cycle time T is the reciprocal of the frequency f:

$$T = \frac{1}{f} \qquad f = \frac{1}{T}$$

A duration t and a number of cycles N are related like this:

$$t = \frac{N}{f} \qquad N = t \cdot f$$

For 72 MHz:

$$T = \frac{1}{72 \cdot 10^{6} \text{ Hz}} \approx 13.89 \cdot 10^{-9} \text{ s} = 13.89 \text{ ns}$$

## Mental arithmetic and clock table

For mental arithmetic, the powers of ten cancel out nicely:

- **MHz and ns:** T in ns = 1000 / f in MHz
- **MHz and µs:** cycles = time in µs × f in MHz

{{< admonition tip "Remember" >}}
The number in front of MHz is the number of cycles per microsecond: at **72 MHz**, **1 µs is exactly 72 cycles**.
{{< /admonition >}}

| Clock | Cycle time | Cycles per µs | Cycles per ms |
| --- | --- | --- | --- |
| 8 MHz | 125 ns | 8 | 8 000 |
| 16 MHz | 62.5 ns | 16 | 16 000 |
| 24 MHz | 41.67 ns | 24 | 24 000 |
| 48 MHz | 20.83 ns | 48 | 48 000 |
| 64 MHz | 15.63 ns | 64 | 64 000 |
| 72 MHz | 13.89 ns | 72 | 72 000 |

# Examples on the STM32F103

The following 72 MHz examples assume SYSCLK = HCLK = PCLK2 = 72 MHz and PCLK1 = 36 MHz. The APB1 prescaler is set to 2, SysTick uses HCLK. The clock tree in the datasheet shows how these clocks are related [5].

```mermaid
flowchart TD
    SYS["SYSCLK<br/>72 MHz"]
    AHB["HCLK<br/>72 MHz"]
    CPU["Cortex-M3<br/>72 MHz"]
    ST["SysTick<br/>72 MHz"]
    APB1["PCLK1<br/>36 MHz"]
    APB2["PCLK2<br/>72 MHz"]
    TIM["TIM2 – TIM4<br/>72 MHz"]
    UART["USART1<br/>72 MHz"]
    UART2["USART2<br/>36 MHz"]

    SYS -->|"÷ 1"| AHB
    AHB --> CPU
    AHB -->|"CLKSOURCE = 1"| ST
    AHB -->|"÷ 2"| APB1
    AHB -->|"÷ 1"| APB2
    APB1 -->|"× 2"| TIM
    APB1 --> UART2
    APB2 --> UART

    style SYS fill:#334155,color:#fff
    style AHB fill:#2563eb,color:#fff
    style APB1 fill:#d97706,color:#fff
    style APB2 fill:#2563eb,color:#fff
    style TIM fill:#15803d,color:#fff
```

*Fig. 1 – Simplified clock tree of the STM32F103 for the following examples. Although the APB1 bus clock is 36 MHz, the timers connected to it run at 72 MHz.*

## 10 µs in cycles

$$N = 10 \cdot 10^{-6} \text{ s} \cdot 72 \cdot 10^{6} \text{ Hz} = 720$$

How many machine instructions fit into these 720 cycles depends on the instructions and the memory accesses, among other things.

At 8 MHz it is only 80 cycles. Using the clock table: 8 MHz means 8 cycles per µs, and 8 × 10 µs gives 80. The cross-check with the cycle time of 125 ns:

$$N = \frac{10 \text{ µs}}{125 \text{ ns}} = \frac{10000 \text{ ns}}{125 \text{ ns}} = 80$$

## Cycle budget of an interrupt

If an interrupt occurs every 10 µs, all of its processing has to fit into those 10 µs. Otherwise the next one is already pending before the first one is done. The cycles in that time are the budget. According to Arm, entry and return take 12 cycles each, with memory that has no wait states [4]:

| | 8 MHz | 72 MHz |
| --- | --- | --- |
| Cycles in 10 µs | 80 | 720 |
| ISR entry | −12 | −12 |
| ISR return | −12 | −12 |
| Left for the actual code | **56** | **696** |

At 72 MHz the remainder is somewhat smaller in practice because of the flash wait states. In addition, the main program only gets what the ISR does not use: if the ISR needs all 56 cycles at 8 MHz, the main program stands still.

## Flash wait states

Up to and including 24 MHz the flash needs no wait state (WS). Above 24 MHz and up to 48 MHz it needs one, above that and up to 72 MHz it needs two [2]. The calculation uses one cycle plus the wait states:

| Clock | WS | 1 + WS | Calculated time for (1 + WS) cycles |
| --- | --- | --- | --- |
| 24 MHz | 0 | 1 | 41.67 ns |
| 36 MHz | 1 | 2 | 55.56 ns |
| 48 MHz | 1 | 2 | 41.67 ns |
| 72 MHz | 2 | 3 | 41.67 ns |

At the three upper limits of 24, 48 and 72 MHz the time is the same. The 41.67 ns are not a constant, though, as the row with 36 MHz shows. A higher clock does not make the flash faster, an access just costs more cycles.

The table does not tell how long the CPU waits for a single instruction. An instruction fetched ahead of time may already be in the prefetch buffer.

{{< admonition tip "Remember" >}}
**Three times the clock does not automatically mean three times the speed.**
{{< /admonition >}}

## SysTick with 1 ms

For a period of N cycles, the reload register gets N − 1 [3]:

$$\text{LOAD} = 72 \cdot 10^{6} \text{ Hz} \cdot 10^{-3} \text{ s} - 1 = 71999$$

The register has 24 bits. That makes the longest period at 72 MHz:

$$t_{max} = \frac{2^{24}}{72 \cdot 10^{6} \text{ Hz}} \approx 233 \text{ ms}$$

At 8 MHz it is about 2.1 s.

This applies with `CLKSOURCE = 1`. With `CLKSOURCE = 0`, SysTick on the F103 only counts at HCLK/8, which is 9 MHz at 72 MHz [3]. The reload register then gets `8999` for 1 ms, and the longest period is about 1.864 s.

## Timer with prescaler

The prescaler divides the timer clock by PSC + 1 [2]. An internally clocked, free-running upcounter goes from 0 to ARR, which is ARR + 1 steps:

$$t = \frac{(PSC + 1) \cdot (ARR + 1)}{f_{TIM}}$$

With PSC = 71, a timer at 72 MHz counts once per µs. With ARR = 999 it overflows every millisecond:

$$t = \frac{72 \cdot 1000}{72 \cdot 10^{6} \text{ Hz}} = 1 \text{ ms}$$

{{< admonition warning "Trap: timer clock on APB1" >}}
On the F103, APB1 is limited to 36 MHz. With the APB1 prescaler set to 2, TIM2 to TIM4 still get **72 MHz**, because the hardware then doubles the timer clock [2].

What gets doubled is the clock of the respective bus: with an APB prescaler of 1, f_TIM = PCLK, otherwise f_TIM = 2 × PCLK. With HCLK = 72 MHz and an APB1 prescaler of 4, TIM2 therefore only gets 36 MHz.
{{< /admonition >}}

## UART at 115200 baud

One bit takes:

$$t_{bit} = \frac{1}{115200 \text{ s}^{-1}} \approx 8.68 \text{ µs}$$

USART1 is clocked by PCLK2. At 72 MHz that is 72 000 000 / 115 200 = 625 cycles per bit.

The reference manual uses USARTDIV = 625 / 16 = 39.0625 [2], which is 39 + 1/16. The mantissa 39 goes into BRR[15:4], the fraction 1 into BRR[3:0]. The result is `(39 << 4) + 1` = 625 = `0x0271`. So the register holds exactly the number of cycles per bit.

In 8N1 format, a byte with start and stop bit has 10 bits and takes 86.8 µs. At HCLK = 72 MHz the CPU runs through 6 250 cycles in that time.

## Interrupt latency

For an interrupt that can be served immediately, Arm states a maximum of 12 core cycles, with memory accesses that have no wait states. This is counted from the interrupt request being asserted at the core to the start of the first ISR instruction [4]:

| Clock | 12 cycles |
| --- | --- |
| 8 MHz | 1.5 µs |
| 72 MHz | 166.7 ns |

At 72 MHz the flash has two wait states, so 166.7 ns is an ideal value there. Simply adding two cycles is not correct either. Masking or a running ISR with higher priority can delay the interrupt further.

An oscilloscope measurement from an external edge to a GPIO toggling in the ISR gives a larger value. It also includes the input path, the instructions up to the write access and the output at the pin.

```mermaid
sequenceDiagram
    participant IN as Input pin
    participant EX as EXTI / NVIC
    participant CPU as Cortex-M3
    participant ISR as ISR code
    participant OUT as Output pin

    IN->>EX: External edge
    EX->>CPU: Interrupt request
    rect rgba(37, 99, 235, 0.2)
        Note over CPU: Exception Entry
        CPU->>ISR: First ISR instruction
    end
    ISR->>ISR: Machine instructions
    ISR->>OUT: GPIO write access
    Note over IN,OUT: Total time measured with the oscilloscope
```

*Fig. 2 – The interrupt latency of the processor core is only part of the response time measured with the oscilloscope. The diagram is not to scale.*

# Implementation in C

## Converting times

In C, `1000000000 / 72000000` is 13, not 13.89. Continuing with the truncated 13 ns gives an error of 6.4 %.

{{< admonition tip "Remember" >}}
**Multiply first, then divide**, and use 64 bits.
{{< /admonition >}}

```c
#include <stdint.h>

/* Must match the clock that is really configured. */
#define F_CPU_HZ 72000000ULL

/* The 64-bit constant keeps the multiplication from overflowing. */
static inline uint64_t cycles_to_ns(uint32_t cycles)
{
    return ((uint64_t)cycles * 1000000000ULL) / F_CPU_HZ;
}

static inline uint64_t us_to_cycles(uint32_t us)
{
    return ((uint64_t)us * F_CPU_HZ) / 1000000ULL;
}
```

`cycles_to_ns(720)` returns 10000, which is 10 µs. Smaller values show the benefit of dividing late: `cycles_to_ns(1)` gives 13, but `cycles_to_ns(72)` gives exactly 1000. Adding up 72 single values only gives 936 ns.

## Measuring cycles

The Cortex-M3 in the F103 has a cycle counter, `DWT->CYCCNT`:

```c
#include "stm32f1xx.h"

void cycle_counter_init(void)
{
    /* Switch on the trace unit, the counter is part of it. */
    CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;  /* Alternative: |= (1U << 24) */

    /* Start counting from zero. */
    DWT->CYCCNT = 0U;
    DWT->CTRL |= DWT_CTRL_CYCCNTENA_Msk;             /* Alternative: |= (1U << 0) */
}

uint32_t measure_cycles(void (*function)(void))
{
    uint32_t start = DWT->CYCCNT;
    function();
    uint32_t end = DWT->CYCCNT;

    /* Valid for elapsed counts < 2^32, even if CYCCNT wraps. */
    return end - start;
}
```

The result includes the function call and reading the counter. An empty function, measured through the same call path, gives an estimate of this overhead. For short functions, this also matters:

- **Check the disassembly:** with inlining or link-time optimization, an empty call can disappear completely.
- **Repeat the measurement:** a single value says little.
- **State whether interrupts were active:** the counter keeps counting during an ISR.

The counter has 32 bits and overflows after 2³² / 72 000 000 ≈ 59.7 s at 72 MHz. The difference is still correct as long as fewer than 2³² cycles pass between the two readings. After exactly 2³² cycles the counter is back at its start value and the difference is zero.

Counting time with `NOP` is not a good idea, by the way: the processor may remove a `NOP` from the pipeline before it is executed [3].

# Accuracy

All of these calculations assume that the frequency is right.

## Internal oscillator (HSI)

According to the datasheet, the internal 8 MHz oscillator (HSI) is off by −1.1 % to +1.8 % at 25 °C and 3.3 V [5]. At +1.8 %, this is how far ahead a clock is after one day:

$$86400 \text{ s} \cdot 0.018 \approx 1555 \text{ s} \approx 26 \text{ min}$$

That does not matter for a blinking LED, but it does for a clock.

## Measurement on the Nucleo-F103RB

On a Nucleo-F103RB configured for 72 MHz, `CYCCNT` was read twice through the debugger, about 0.6 s apart, and compared with the PC clock. The core kept running. Five measurements gave 71.93 to 72.03 MHz, a deviation of at most 0.1 %.

This is consistent with a core clock of about 72 MHz. The PC clock was only read with a resolution of 1 ms, which alone accounts for about 0.17 % over 0.6 s. How much of the deviation comes from the clock source therefore remains open. Depending on how the board is fitted, that source is a crystal or the 8 MHz output (MCO) of the ST-LINK [6].

# Sources

1. BIPM: [The International System of Units (SI), 9th edition, V4.01](https://www.bipm.org/documents/20126/41483022/SI-Brochure-9-EN.pdf), the hertz and the table of prefixes
2. ST: [RM0008, Rev 21](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf), flash wait states p. 58 and 60, timer clock p. 94, prescaler p. 419, baud rate p. 798 and 799, USART_BRR p. 820
3. ST: [PM0056, Rev 7](https://www.st.com/resource/en/programming_manual/pm0056-stm32f10xxx20xxx21xxxl1xxxx-cortexm3-programming-manual-stmicroelectronics.pdf), NOP p. 102, SysTick p. 151 and 152
4. Arm: [Cortex-M3 Technical Reference Manual, DDI 0337H](https://documentation-service.arm.com/static/5e8e107f88295d1e18d34714), section 3.9.1. The document describes revision r2p0, the F103 contains r1p1.
5. ST: [DS5319, Rev 20, datasheet STM32F103x8/xB](https://www.st.com/resource/en/datasheet/stm32f103c8.pdf), clock tree p. 12, APB1 limit p. 38, HSI accuracy p. 54 (table 24)
6. ST: [UM1724, Rev 17, STM32 Nucleo-64 boards (MB1136)](https://www.st.com/resource/en/user_manual/um1724-stm32-nucleo64-boards-mb1136-stmicroelectronics.pdf), HSE clock sources p. 25
