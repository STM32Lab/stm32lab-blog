---
title: "Clock Configuration: Why the Wait States Come First"
date: 2026-12-28
draft: false
translationKey: "clock-configuration"
params:
  # Internal number, matches the local folder with the sources. Not shown on the page.
  nr: "004"
  # Keep the long code block open (the theme folds long blocks).
  code:
    copy: true
    maxShownLines: 150
description: "HSI, HSE, PLL, ready flags, wait states and prefetch on the STM32F103: the reason behind the order, and what stays the same on the F411 and C562."
tags: ["STM32F103", "Clock", "RCC", "Flash", "Basics"]
categories: ["Clock and Time"]
---

After reset, the STM32F103 runs at 8 MHz. It is allowed to run at 72 MHz. Only a few register accesses lie in between, but their order matters. The first important step does not even seem to be about the clock:

```c
FLASH->ACR |= FLASH_ACR_LATENCY_1;
/* Alternative: FLASH->ACR |= (0x2U << 0); */
```

This line does not make the chip faster. It makes sure that the chip still reads the correct instructions at 72 MHz.

The suffix `_1` refers to bit number 1. That bit has the value 2, which means **two** wait states.

<!--more-->

{{< admonition warning "Applies to the STM32F103" >}}
Registers, limits and code refer to the **STM32F103**. The principle also applies to other microcontrollers, the numbers do not. Always check the matching **reference manual (RM)** and **datasheet (DS)** of the chip in use.
{{< /admonition >}}

# Where the Clock Comes From

## HSI, HSE and PLL

The system clock of an STM32 is called **SYSCLK**. On the F103 it can come from three sources:

| Source | What is it? | Strength | Weakness |
| --- | --- | --- | --- |
| **HSI** | internal RC oscillator, 8 MHz | available at once, no extra part | less accurate |
| **HSE** | external clock, usually a 4 to 16 MHz crystal | very accurate | needs parts and time to start |
| **PLL** | multiplies HSI/2 or HSE | high frequency | needs a source and time to lock |

The PLL does not create a clock out of nothing. It turns a slow clock into a fast one, and it inherits its accuracy from the source.

```mermaid
flowchart TD
    HSI["HSI<br/>8 MHz internal"]
    HSE["HSE<br/>8 MHz crystal"]
    PLL["PLL<br/>x2 to x16"]
    SW{"Switch<br/>SW"}
    SYS["SYSCLK<br/>max. 72 MHz"]
    CPU["CPU and flash"]
    BUS["Buses and<br/>peripherals"]

    HSI -->|"divided by 2"| PLL
    HSE --> PLL
    HSI --> SW
    HSE --> SW
    PLL --> SW
    SW --> SYS
    SYS --> CPU
    SYS --> BUS

    style HSI fill:#d97706,color:#ffffff
    style HSE fill:#d97706,color:#ffffff
    style PLL fill:#2563eb,color:#ffffff
    style SW fill:#334155,color:#ffffff
    style SYS fill:#15803d,color:#ffffff
    style CPU fill:#64748b,color:#ffffff
    style BUS fill:#64748b,color:#ffffff
```

*Fig. 1 – The three clock sources of the F103, simplified. The prescalers in front of the CPU and the buses are left out.*

## Which Frequency Comes Out

With an 8 MHz crystal:

8 MHz × 9 = **72 MHz**

The HSI cannot reach that, because it is halved before the PLL and the largest factor is 16:

8 MHz ÷ 2 × 16 = **64 MHz**

The full 72 MHz therefore require the HSE [1].

{{< admonition tip "HSE without a crystal" >}}
The HSE does not have to be a crystal. Another chip can also feed a finished clock into `OSC_IN`. On many Nucleo boards the ST-Link does this.

In that case the **bypass** is needed: first set `HSEBYP` while the HSE is off, then `HSEON` [1].
{{< /admonition >}}

## Which Source for What?

For the factory-calibrated HSI, the datasheet gives a deviation of −1.1% to +1.8% at 25 °C, and −1.5% to +2.2% between −10 and 85 °C [2]. At 8 MHz, 2.2% is already 176 kHz.

- For a blinking LED this does not matter.
- For a serial interface it uses up part of the tolerance.
- USB on the F103 needs exactly 48 MHz. That comes from 72 MHz ÷ 1.5, and so from the HSE.
- For CAN, the required accuracy also depends on the bit timing. A crystal is the usual choice.

# Ready Flags

## Switched On Does Not Mean Ready

An oscillator needs time until it runs stably. The enable bit is set at once, the clock is not there at once. That is why each source has two bits: one to switch it on, and one the hardware uses to report "ready".

| Source | Switch on | Ready | Time per datasheet [2] |
| --- | --- | --- | --- |
| HSI | `HSION` | `HSIRDY` | 1 to 2 µs |
| HSE | `HSEON` | `HSERDY` | typically 2 ms |
| PLL | `PLLON` | `PLLRDY` | 200 µs at most |

A short calculation at 8 MHz shows how long that is for the CPU:

2 ms × 8 MHz = **16,000 cycles**

This is how long the program has to wait for the crystal. The 2 ms are a typical value and depend heavily on the crystal.

## The Switch Has Its Own Feedback

The `SW` bits **request** a source. The `SWS` bits show which one is **really running**. The F103 only switches once the requested source is ready [1].

So why wait for the ready flags at all? Because otherwise the program does not know where it stands. If the crystal is missing, the chip simply keeps running at 8 MHz. Everything that depends on the system clock and was calculated for 72 MHz is then nine times too slow, and no error shows up anywhere. Units with their own clock are not affected, for example the independent watchdog.

{{< admonition tip "Rule of thumb" >}}
Every wait needs a **limit**. A broken crystal should report an error, not stop the program forever.

A loop that only counts polls prevents endless waiting. It does not measure a fixed time, though, because its duration depends on the clock and the compiler.
{{< /admonition >}}

# Flash Wait States

## The Flash Is Slower Than the CPU

The program is stored in flash, and the CPU fetches its instructions from there. The flash needs a fixed time for each read. It does not get faster just because the CPU runs faster.

**Wait states** are cycles spent waiting for the flash. The F103 requires [1]:

| SYSCLK | Wait states | Cycles per read | Time at the upper limit |
| --- | --- | --- | --- |
| up to 24 MHz | 0 | 1 | 1 ÷ 24 MHz = 41.7 ns |
| above 24 to 48 MHz | 1 | 2 | 2 ÷ 48 MHz = 41.7 ns |
| above 48 to 72 MHz | 2 | 3 | 3 ÷ 72 MHz = 41.7 ns |

The last column is calculated, not measured. It shows the pattern behind the table: the result is the same time at every limit. Following the table therefore always gives the flash **at least about 42 ns**. How clock and time relate is covered in [From MHz to Nanoseconds]({{< relref "frequency-and-cycle-time" >}}).

## Why They Come First

Suppose the clock jumps to 72 MHz while the wait states are still 0. The flash then has only one cycle:

1 ÷ 72 MHz = **13.9 ns** instead of about 42 ns

The CPU takes the data before it is safely valid. It may then execute wrong instructions. That can end in a HardFault, cause sporadic errors, or even work by chance on the desk.

It cannot be reliably fixed afterwards, because the instruction that sets the wait states normally comes from flash as well.

The other way round is harmless. Two wait states at 8 MHz only cost a little time.

{{< admonition warning "The rule" >}}
**Going faster:** first set the wait states for the target clock, then raise the clock.

**Going slower:** lower the clock first, then the wait states.

This way the flash has enough time at every moment.
{{< /admonition >}}

The same reasoning applies to the buses. APB1 may run at 36 MHz at most, and the ADC at 14 MHz at most [1]. These prescalers also belong **before** the switch.

# Prefetch

## What Prefetch Does

The flash of the F103 is slow, but each access delivers 64 bits, which is 8 bytes. That is four 16-bit instructions or two 32-bit ones.

**Prefetch** reads the next block while the CPU is still working through the current one. The F103 has a buffer for two such blocks [1].

A simple model for 72 MHz with 2 wait states shows how much this helps. In it, each instruction is 16 bits long and takes one cycle, the code runs without jumps, and nothing else reads from the flash:

| | Calculation | Cycles for 4 instructions |
| --- | --- | --- |
| Without prefetch | 4 cycles of work + 2 cycles waiting | 6 |
| With prefetch | 4 cycles of work, the read (3 cycles) runs alongside | 4 |

This is calculated, not measured. The wait states are not gone. They are **hidden**, as long as the next block arrives in time.

With 32-bit instructions the model no longer works out completely: a block then holds only two instructions, which is work for two cycles, while the read takes three. In real code, some instructions also take more than one cycle.

## When It Helps and When It Does Not

| Situation | Does prefetch help? | Reason |
| --- | --- | --- |
| Straight code, at least 1 wait state | yes | the next block is really needed |
| 0 wait states | hardly | there is no waiting time to hide |
| Many jumps, short loops | less | the block read ahead is often the wrong one |
| Constants from flash | no | on the F103 it only works for instructions [1] |
| Code in RAM | no | the flash is not read for it |

## On or Off?

On the F103, prefetch is **already on** after reset [1]. The simple answer is: leave it on. The reference manual adds two rules [1]:

- It may only be switched while SYSCLK is **below 24 MHz** and the AHB clock is not divided. So this belongs at the beginning too.
- If the AHB prescaler is not 1, prefetch **must** be on.

{{< admonition tip "Do not mix them up" >}}
**Wait states** are about correctness. Without them, the CPU may read garbage.

**Prefetch** is about speed. It hides waiting time but does not replace wait states. With an AHB prescaler other than 1, it is still mandatory on the F103.
{{< /admonition >}}

# Putting It Together: 72 MHz

## The Order

```mermaid
flowchart TD
    A["Start: HSI, 8 MHz"]
    B["Wait states<br/>and prefetch"]
    C["Bus prescalers<br/>APB1 and ADC"]
    D["Switch on HSE<br/>wait for HSERDY"]
    E["Set up PLL: x9<br/>wait for PLLRDY"]
    F["Switch SYSCLK<br/>wait for SWS"]
    G["72 MHz"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G

    style A fill:#d97706,color:#ffffff
    style B fill:#15803d,color:#ffffff
    style C fill:#15803d,color:#ffffff
    style D fill:#334155,color:#ffffff
    style E fill:#334155,color:#ffffff
    style F fill:#2563eb,color:#ffffff
    style G fill:#2563eb,color:#ffffff
```

*Fig. 2 – Green gets the chip ready for the high speed, grey prepares the source. It only becomes faster at the switch in blue.*

Only part of this is strictly required: flash and prescalers must be right before the switch, and the PLL can only be configured while it is off [1]. Whether the wait states are set before or after starting the crystal does not matter. At the very beginning, however, they cannot be forgotten.

## The Code

The example assumes the state right after reset and an 8 MHz crystal. It is meant to be called once:

```c
#include "stm32f1xx.h"

#define CLOCK_POLL_LIMIT 100000U

typedef enum {
    CLOCK_OK = 0,
    CLOCK_ERR_HSE,
    CLOCK_ERR_PLL,
    CLOCK_ERR_SWITCH
} clock_status_t;

/* Poll until the bits have the expected value. 1 = ok. */
static int wait_for(volatile uint32_t *reg,
                    uint32_t mask, uint32_t value)
{
    for (uint32_t i = 0U; i < CLOCK_POLL_LIMIT; i++) {
        if ((*reg & mask) == value) {
            return 1;
        }
    }
    return 0;
}

clock_status_t clock_init_72mhz(void)
{
    /* 1. Flash first: prefetch on, 2 wait states. */
    uint32_t acr = FLASH->ACR;
    acr &= ~FLASH_ACR_LATENCY;
    /* Alternative: acr &= ~(0x7U << 0); */
    acr |= FLASH_ACR_PRFTBE | FLASH_ACR_LATENCY_1;
    /* Alternative: acr |= (1U << 4) | (0x2U << 0); */
    FLASH->ACR = acr;

    /* 2. APB1 = 72 / 2 = 36 MHz, ADC = 72 / 6 = 12 MHz. */
    RCC->CFGR &= ~(RCC_CFGR_PPRE1 | RCC_CFGR_ADCPRE);
    /* Alternative: &= ~((0x7U << 8) | (0x3U << 14)); */
    RCC->CFGR |= RCC_CFGR_PPRE1_DIV2 | RCC_CFGR_ADCPRE_DIV6;
    /* Alternative: |= (0x4U << 8) | (0x2U << 14); */

    /* 3. Start the crystal and wait until it is stable. */
    RCC->CR |= RCC_CR_HSEON;
    /* Alternative: RCC->CR |= (1U << 16); */
    if (!wait_for(&RCC->CR, RCC_CR_HSERDY, RCC_CR_HSERDY)) {
        return CLOCK_ERR_HSE;
    }

    /* 4. PLL: input = HSE, factor 9. Only while it is off. */
    RCC->CFGR &= ~(RCC_CFGR_PLLSRC | RCC_CFGR_PLLXTPRE
                   | RCC_CFGR_PLLMULL);
    /* Alternative: RCC->CFGR &= ~(0x3FU << 16); */
    RCC->CFGR |= RCC_CFGR_PLLSRC | RCC_CFGR_PLLMULL9;
    /* Alternative: |= (1U << 16) | (0x7U << 18); */
    RCC->CR |= RCC_CR_PLLON;
    /* Alternative: RCC->CR |= (1U << 24); */
    if (!wait_for(&RCC->CR, RCC_CR_PLLRDY, RCC_CR_PLLRDY)) {
        return CLOCK_ERR_PLL;
    }

    /* 5. Switch SYSCLK to the PLL and wait for the answer. */
    RCC->CFGR &= ~RCC_CFGR_SW;
    /* Alternative: RCC->CFGR &= ~(0x3U << 0); */
    RCC->CFGR |= RCC_CFGR_SW_PLL;
    /* Alternative: RCC->CFGR |= (0x2U << 0); */
    if (!wait_for(&RCC->CFGR, RCC_CFGR_SWS,
                  RCC_CFGR_SWS_PLL)) {
        return CLOCK_ERR_SWITCH;
    }

    /* 6. Update the CMSIS variable SystemCoreClock. */
    SystemCoreClockUpdate();
    return CLOCK_OK;
}
```

The last step is about software: `SystemCoreClock` is a variable from the CMSIS system file, and it does not notice by itself that the clock has changed [6]. If it stays at 8 MHz, `SysTick_Config(SystemCoreClock / 1000U)` sets only 8,000 cycles per millisecond. At 72 MHz that is:

8,000 ÷ 72 MHz ≈ **111 µs** instead of 1 ms

The function does not measure the clock. It calculates it from the registers and the value `HSE_VALUE`, which has to match the crystal.

## When Something Goes Wrong

| Return value | Which clock is running? |
| --- | --- |
| `CLOCK_ERR_HSE` | HSI at 8 MHz |
| `CLOCK_ERR_PLL` | HSI at 8 MHz, the PLL may still lock later |
| `CLOCK_ERR_SWITCH` | **unknown**, the switch was requested but not confirmed |

In all three cases the prescalers stay set. On the HSI, APB1 then runs at only 4 MHz. This matters, for example, if the error is to be reported over USART2.

For a safe fallback, the program has to select the HSI explicitly and wait for `SWS`. The wait states stay as they are. If this confirmation does not arrive either, nothing that needs a certain clock should be started.

## Try It Out

After a successful switch, the registers can be checked with GDB. The mask hides the bits that do not matter here:

| Register | Expected | Meaning |
| --- | --- | --- |
| `FLASH_ACR` | `0x32` | prefetch on, 2 wait states |
| `RCC_CR` | `0x3030003` | HSI, HSE and PLL on and ready |
| `RCC_CFGR` | `0x1d840a` | HSE × 9, APB1 ÷ 2, ADC ÷ 6, PLL active |
| `SystemCoreClock` | 72000000 | calculated clock in Hz |

```gdb
p/x (*(unsigned int *)0x40022000 & 0x37)
p/x (*(unsigned int *)0x40021000 & 0x03030003)
p/x (*(unsigned int *)0x40021004 & 0x003fffff)
p/d SystemCoreClock
```

The values confirm the configuration. They do not measure the real frequency.

# The Bridge to Other STM32 Chips

## Same Principle, Different Numbers

On the F411 and the C562, the wait states depend on the clock as well:

| | F103 | F411 | C562 |
| --- | --- | --- | --- |
| Core | Cortex-M3 | Cortex-M4 | Cortex-M33 |
| Maximum clock | 72 MHz | 100 MHz | 144 MHz |
| Clock after reset | 8 MHz | 16 MHz | 48 MHz (HSI ÷ 3) |
| 0 wait states up to | 24 MHz | 30 MHz* | 34 MHz |
| Wait states at maximum clock | 2 | 3* | 4 |
| Wait states after reset | 0 | 0 | 7 |
| Against the waiting | prefetch | prefetch and cache | prefetch and cache |
| Active after reset | prefetch | none | none |
| Fast clock from | PLL | PLL | HSI or PSI |

*With an asterisk: at 2.7 to 3.6 V. Values from [1], [3], [4] and [5].*

## STM32F4: The Voltage Counts Too

On the F411, the number of wait states also depends on the **supply voltage**. For 100 MHz, three are enough at 3.3 V, below 2.1 V it takes six [3]. Below 2.1 V, prefetch must also be off.

The internal voltage matters as well. Above 84 MHz, the `VOS` field in the `PWR_CR` register must be `11`, and after reset it is one step lower. It can only be changed while the PLL is off [3].

Three things differ from the F103:

- Prefetch is **off** after reset and is switched on with `PRFTEN`.
- One access delivers 128 bits. That is enough for four 32-bit instructions, and with 3 wait states it takes four cycles. For straight code this works out exactly.
- There is also a small **cache** for instructions and one for data. It remembers lines that were already read and so helps where prefetch is weak: with loops and jumps.

The reference manual also recommends reading `FLASH_ACR` back after writing it, and only then switching the clock [3].

## STM32C5: Fast Without a Classic PLL

On the C562, the internal HSI runs at 144 MHz. After reset the chip uses a third of that, which is 48 MHz. The full clock can therefore be reached without a crystal and without a PLL.

The **PSI** takes the place of the PLL. It is an oscillator with a selectable frequency, and it can use the HSE as its reference, for example [5].

The flash needs its time here too. Two fields in the `FLASH_ACR` register belong together for this. `WRHIGHFREQ` matters when programming the flash [5]:

| C562 | `LATENCY` | `WRHIGHFREQ` |
| --- | --- | --- |
| After reset, 48 MHz | 7 | `10` |
| Recommended for 48 MHz | 1 | `00` |
| Recommended for 144 MHz | 4 | `10` |

The chip therefore starts with a very cautious value. On the way from 48 to 144 MHz the wait states may even **go down**, from 7 to 4. What counts is not that the number rises, but that it is **sufficient for the target clock before the switch**.

To counter the waiting, the chip has an 8 KB instruction cache [4]. Cache and prefetch are both off after reset. Prefetch refills the cache faster here, and it may only be on if there is at least one wait state [5].

{{< admonition tip "Five questions for every new chip" >}}
1. Which clock does it start with?
2. Which flash settings does the target clock need, and does the voltage count?
3. Are prefetch and cache on or off after reset?
4. What are the limits of the buses?
5. Which ready flags exist, and how can the switch be confirmed?
{{< /admonition >}}

# Typical Mistakes

| Mistake | What it looks like |
| --- | --- |
| Wait states forgotten or set too late | HardFault or sporadic errors after the switch |
| APB1 prescaler forgotten | APB1 runs at 72 instead of 36 MHz, outside its specification |
| Waiting without a limit | the program hangs if the crystal is missing |
| PLL changed while it is running | the new values are not applied |
| `SystemCoreClock` not updated | baud rate and delays are wrong |
| Wait states lowered first when slowing down | too little time for the flash for a moment |

# In Short

- The HSI is there at once, the HSE is accurate, the PLL makes it fast.
- Switching on and switching over are requests. Only `HSERDY`, `PLLRDY` and `SWS` confirm them.
- Wait states give the flash enough time, on the F103 a calculated minimum of about 42 ns per access.
- Before speeding up, they must be sufficient for the target clock. When slowing down, they come last.
- Prefetch hides waiting time for straight code. It does not replace wait states.
- Other STM32 chips have different numbers and extra caches. The questions stay the same.

Why a chip has to be set up at all is covered in [Why Does a Microcontroller Need to Be Initialized?]({{< relref "why-initialize" >}}).

# Sources

1. ST: [RM0008, Rev 21](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf), wait states and prefetch p. 58 to 60, clock tree and bus limits p. 93, HSE, bypass, HSI and PLL p. 95 and 96, switching the system clock p. 97, RCC_CR and RCC_CFGR p. 99 to 103, watchdog clock p. 494
2. ST: [DS5319, Rev 20, datasheet STM32F103x8/xB](https://www.st.com/resource/en/datasheet/stm32f103c8.pdf), HSE startup time p. 52, HSI accuracy and startup time p. 54, PLL p. 56 (table 27)
3. ST: [RM0383, Rev 4, STM32F411](https://www.st.com/resource/en/reference_manual/rm0383-stm32f411xce-advanced-armbased-32bit-mcus-stmicroelectronics.pdf), wait states p. 45 (table 5), switching order and prefetch p. 45 to 47, cache p. 48, FLASH_ACR p. 59, VOS p. 45, 72 and 86
4. ST: [DS14927, Rev 2, datasheet STM32C562](https://www.st.com/resource/en/datasheet/stm32c562ce.pdf), instruction cache p. 1 and 8, clock sources p. 13
5. ST: [RM0522, Rev 1, STM32C5](https://www.st.com/resource/en/reference_manual/rm0522-stm32c5-series-armbased-32bit-mcus-stmicroelectronics.pdf), prefetch p. 131, wait states and `WRHIGHFREQ` p. 132 (table 20) and p. 135, FLASH_ACR p. 174, cache after reset p. 209, system clock after reset p. 254, HSE as PSI reference p. 256
6. ST: [CMSIS system file for the STM32F1, version 4.3.5](https://github.com/STMicroelectronics/cmsis-device-f1/blob/v4.3.5/Source/Templates/system_stm32f1xx.c), `SystemCoreClockUpdate()`
