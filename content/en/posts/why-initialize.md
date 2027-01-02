---
title: "Why Does a Microcontroller Need to Be Initialized?"
date: 2026-12-26
draft: false
translationKey: "why-initialize"
params:
  # Internal number, matches the local folder with the sources. Not shown on the page.
  nr: "003"
description: "What is configured in the STM32F103 after reset, why a port needs a clock first, how a pin becomes an output and what Arduino takes care of."
tags: ["STM32F103", "GPIO", "Clock", "Arduino", "Basics"]
categories: ["Getting Started"]
---

With Arduino, two lines are enough and the LED lights up. Writing directly to the matching register of the STM32F103, on the other hand, shows nothing at first:

```c
GPIOC->BSRR = GPIO_BSRR_BR13;
/* Alternative: GPIOC->BSRR = (1U << 29); */
```

The line is correct. The chip is just not prepared yet: the port has no clock, and the pin is not an output.

<!--more-->

{{< admonition warning "Applies to the STM32F103" >}}
Registers, addresses and values refer to the **STM32F103**. The principle is similar on other microcontrollers, the details differ. Always check the matching **reference manual (RM)** and **datasheet (DS)** of the chip in use.
{{< /admonition >}}

# Basics

## What does initializing mean?

A microcontroller is a general-purpose part. The same pin can be an input, an output or the connection of a serial interface. The manufacturer does not know what is connected on the outside, so the chip starts in a cautious default state.

Initializing means turning this default state into the state the program needs. For PC13 to control the LED, port C needs a **clock**, and PC13 has to work as an **output**. If the LED should stay off during the switch, the **initial level** is set before that.

{{< admonition tip "Remember" >}}
After reset, the chip is neither broken nor empty. It is **configured cautiously**: almost everything off, most pins as inputs.
{{< /admonition >}}

## From reset to the LED

```mermaid
flowchart TD
    R["Reset"]
    V["Load stack pointer<br/>and start address"]
    S["Startup code<br/>prepares variables"]
    M["main() begins"]
    C["Switch on the<br/>clock for port C"]
    P["Enable the output<br/>LED stays off"]
    D["Preload PC13<br/>with high"]
    L["Switch on the LED"]

    R --> V
    V --> S
    S --> M
    M --> C
    C --> D
    D --> P
    P --> L

    style R fill:#d97706,color:#ffffff
    style V fill:#d97706,color:#ffffff
    style S fill:#334155,color:#ffffff
    style M fill:#334155,color:#ffffff
    style C fill:#15803d,color:#ffffff
    style D fill:#15803d,color:#ffffff
    style P fill:#15803d,color:#ffffff
    style L fill:#2563eb,color:#ffffff
```

*Fig. 1 – The way from reset to the lit LED. Orange is done by the hardware, gray by the startup code, green is the initialization this post is about.*

So something has already happened before `main()`. The processor loads the stack pointer from address `0x00000000` and the start address from `0x00000004` [1]. Then the startup code prepares the global variables and calls `main()`. Depending on the project, the system clock may already be configured before `main()`. Initializing the application-specific peripherals is usually up to your own program. The startup code will get a post of its own.

Preloading a high level has no immediate effect. As long as PC13 is an input, the write access only changes the stored output bit. The level only appears on the pin once it becomes an output.

# The reset state

The reference manual lists a **reset value** for every register. That is its content right after reset. For the LED, these values matter:

| What | After reset | Meaning |
| --- | --- | --- |
| System clock | HSI | internal oscillator with 8 MHz [2] |
| `RCC->APB2ENR` | `0x00000000` | all clocks on this bus off, including the GPIO ports [2] |
| `GPIOC->CRH` | `0x44444444` | PC8 to PC15 are inputs without pull-up or pull-down [2] |
| `GPIOC->ODR` | `0x00000000` | `ODR13` is 0, so as a push-pull output PC13 would drive low [2] |

Why inputs? An input does not drive anything. If a pin were an output at high level right away and another part pulled the line low on the outside, the two would work against each other. As an input, this cannot happen.

There is one exception: the debug pins PA13, PA14, PA15 and PB4 have a pull-up or pull-down after reset [2]. At first they belong to the debug interface, so that a debugger like the ST-Link can reach the chip without any preparation in the program.

Whether the 8 MHz still apply on entry to `main()` depends on the startup code of the project. Some projects change the clock before that. For an LED, 8 MHz are more than enough. How the chip gets to 72 MHz is a topic of its own. What clocks and cycle times mean is explained in the post [From MHz to Nanoseconds]({{< relref "frequency-and-cycle-time" >}}).

# Clock gating

## Why the clock is off

Digital circuits need a clock to work. But every clock cycle costs power, even if the circuit is not doing anything useful. That is why almost every peripheral in the STM32 has its own switch for its clock. This is called **clock gating**. After reset, all of these switches are off, except for the SRAM and the flash interface [2].

```mermaid
flowchart LR
    T["APB2 clock"]
    G1["IOPAEN = 0<br/>switch off"]
    G2["IOPCEN = 1<br/>switch on"]
    A["GPIOA<br/>no clock"]
    C["GPIOC<br/>working"]

    T --> G1
    T --> G2
    G1 --x A
    G2 --> C

    style T fill:#334155,color:#ffffff
    style G1 fill:#64748b,color:#ffffff
    style G2 fill:#15803d,color:#ffffff
    style A fill:#64748b,color:#ffffff
    style C fill:#15803d,color:#ffffff
```

*Fig. 2 – Every port has its own bit in the register `RCC->APB2ENR`. Here only port C is switched on.*

The datasheet shows how much this saves: the typical additional current for port C is 6.53 µA per MHz [3]. With a 72 MHz APB2 clock that is:

6.53 µA/MHz × 72 MHz ≈ 470 µA = 0.47 mA

The current through the LED comes on top. For a device with a power supply this does not matter. In a battery-powered device it does, especially when many units are running for no reason.

## What happens without a clock

There is no error message. The program keeps running, only the port does not react. According to the reference manual, reading the registers may not return their real content but always `0x0` [2].

{{< admonition warning "Remember" >}}
**Clock first, then the registers.** If a peripheral does not react at all, a forgotten clock bit is the first suspect.
{{< /admonition >}}

# GPIO configuration

## Four bits per pin

The F103 configures every pin with four bits: two `MODE` bits and two `CNF` bits. For pins 0 to 7 they are in the register `CRL`, for pins 8 to 15 in `CRH`.

`MODE` defines whether the pin is an output and how fast [2]:

| `MODE` | Meaning |
| --- | --- |
| `00` | input (after reset) |
| `10` | output, max. 2 MHz |
| `01` | output, max. 10 MHz |
| `11` | output, max. 50 MHz |

The meaning of `CNF` depends on the direction [2]:

| `CNF` | As input | As output |
| --- | --- | --- |
| `00` | analog | push-pull |
| `01` | floating (after reset) | open-drain |
| `10` | with pull-up or pull-down | peripheral, push-pull |
| `11` | reserved | peripheral, open-drain |

- **Push-pull** actively drives the line high and low. This suits most outputs.
- **Open-drain** only pulls low. For a high level it needs a resistor to the supply, as with I2C.
- **Pull-up and pull-down** give an input a defined level as long as nothing is driving it from the outside, for example with an open push button. On the F103, the matching bit in `ODR` selects which one is active: 1 for pull-up, 0 for pull-down.

## What do 2, 10 and 50 MHz mean?

This is not the frequency at which the pin switches. It says which frequency the output stage is designed for, and therefore how **steep the edges** are [3]:

| Setting | Maximum edge duration |
| --- | --- |
| 2 MHz | 125 ns |
| 10 MHz | 25 ns |
| 50 MHz | 5 ns |

*The values apply to a load of 50 pF, for 50 MHz to 30 pF and at least 2.7 V.*

How the three settings behave in practice is shown by a separate series of measurements on the STM32F103C6, made by the author of this blog [5]. The measurements were taken on PB1, at clock frequencies from 8 to 72 MHz. Oscilloscope data, firmware and analysis are freely available.

Steep edges are only needed for fast signals. Otherwise they are more likely to cause interference. A sensible rule is: as slow as possible, as fast as necessary. For an LED, 2 MHz is enough.

{{< admonition warning "PC13 is a special pin" >}}
For PC13, PC14 and PC15, the datasheet allows no more than **2 MHz**, a load of **30 pF** and **3 mA**. So the 50 pF from the table above are already too much here. These pins must not be used as a current source for an LED [3].

The LED on the Blue Pill fits this: the current flows from 3.3 V through the resistor and the LED into the pin when PC13 is low. Whether it stays below 3 mA depends on the resistor and the LED.
{{< /admonition >}}

## PC13 step by step

Pin 13 is in `CRH`. This register starts at pin 8, and every pin takes four bits:

(13 − 8) × 4 = 20

So the configuration of PC13 is in bits 20 to 23. The goal is output, push-pull, 2 MHz: `CNF = 00` and `MODE = 10`, together `0010` or `0x2`.

| | `CRH` | PC13 |
| --- | --- | --- |
| After reset | `0x44444444` | `0100`: input, floating |
| After configuration | `0x44244444` | `0010`: output, push-pull, 2 MHz |

Only one digit changes. The other seven pins stay as they are.

# Arduino vs. bare metal

Strictly speaking, bare metal only means: without an operating system. An Arduino sketch can run that way too. What is compared here is the Arduino framework and direct register access.

## The same task

With Arduino:

```cpp
void setup()
{
    pinMode(PC13, OUTPUT);
    digitalWrite(PC13, LOW);   /* low-active: LED on */
}

void loop()
{
}
```

Directly on the registers:

```c
#include "stm32f1xx.h"

int main(void)
{
    /* 1. Switch on the clock of port C. */
    RCC->APB2ENR |= RCC_APB2ENR_IOPCEN;
    /* Alternative: RCC->APB2ENR |= (1U << 4); */

    /* 2. Choose the level first: high means LED off. */
    GPIOC->BSRR = GPIO_BSRR_BS13;
    /* Alternative: GPIOC->BSRR = (1U << 13); */

    /* 3. PC13 as output: push-pull, 2 MHz. */
    uint32_t crh = GPIOC->CRH;
    crh &= ~(GPIO_CRH_MODE13 | GPIO_CRH_CNF13);
    /* Alternative: crh &= ~(0xFU << 20); */
    crh |= GPIO_CRH_MODE13_1;
    /* Alternative: crh |= (0x2U << 20); */
    GPIOC->CRH = crh;

    /* 4. LED on (low-active). */
    GPIOC->BSRR = GPIO_BSRR_BR13;
    /* Alternative: GPIOC->BSRR = (1U << 29); */

    for (;;) {
    }
}
```

In the end, the same LED is on in both cases. Steps 1 and 3 have not disappeared with Arduino, they are inside `pinMode()`.

There is a difference in the initial level. The sketch does not set one before `pinMode()`, and the core leaves `ODR` unchanged for `OUTPUT` [4]. After a reset it is 0, so the LED already lights up at `pinMode()` and not only at `digitalWrite()`.

{{< admonition tip "Try it yourself" >}}
1. In the register example, comment out the line of step 4. After a reset the LED stays off, because the output starts high.
2. Comment out the line of step 2 as well. Now the LED is on, although no line switches it on.
{{< /admonition >}}

## What Arduino takes care of

The source code of the Arduino core for STM32 shows what happens in the background [4]:

| Task | Arduino | Directly in the register |
| --- | --- | --- |
| System clock | configured before `setup()`, 72 MHz on the Blue Pill | 8 MHz until your own code changes it |
| Clock for the port | in `pinMode()` | `RCC->APB2ENR` |
| Input or output | `INPUT`, `OUTPUT` | `MODE` |
| Push-pull, open-drain | `OUTPUT` means push-pull | `CNF` |
| Pull-up, pull-down | `INPUT_PULLUP`, `INPUT_PULLDOWN` | `CNF` and `ODR` |
| Speed | not selectable, the core ends up at 10 MHz | 2, 10 or 50 MHz via `MODE` |

The last row shows the catch: `pinMode()` has no parameter for the speed. The source code of version 2.12.0 shows what ends up in the register [4]. For PC13, these calls run one after the other:

| Call in `pinMode()` | PC13 field | Meaning |
| --- | --- | --- |
| after reset | `0100` | input, floating |
| `LL_GPIO_SetPinSpeed()` | `0111` | 50 MHz, still open-drain |
| `LL_GPIO_SetPinMode()` | `0001` | 10 MHz, push-pull |

So the core first sets 50 MHz and then overwrites it right away, because on the F103 direction and speed share the same bits. What remains is 10 MHz. For PC13, the datasheet allows no more than 2 MHz. Blinking slowly does not change this, because the setting determines the edges and not the blink frequency.

{{< admonition tip "In other words" >}}
Arduino does not remove the initialization, it **does it with default values**. That is convenient and often perfectly fine. Direct register access means choosing these values yourself and knowing why.
{{< /admonition >}}

More about this trade can be found in the post [What Is Low-Level?]({{< relref "what-is-low-level" >}}).

# Order and typical mistakes

For a GPIO output, this order has proven itself:

1. Switch on the **clock**
2. Set the **initial value**
3. Configure the **mode**
4. **Use it**

Other peripherals need the clock first as well. The remaining steps are given by the reference manual.

Step 2 is easily forgotten. `ODR` is 0 after reset. If PC13 becomes an output without an initial value, it goes low at once, and the LED lights up during configuration already. With an LED this is harmless, with a relay or a motor it is not.

| Mistake | What you see |
| --- | --- |
| Clock forgotten | nothing happens, no error message |
| Clock for the wrong port | nothing happens, although there is a clock line |
| `CRL` instead of `CRH` | a different pin is configured, PC5 instead of PC13 |
| Bits only set, not cleared first | the old setting mixes in, `0100` and `0010` become `0110`: open-drain |
| Low-active LED overlooked | the LED behaves exactly the wrong way round |

# In short

- After reset, the F103 initially runs at 8 MHz, almost all peripheral clocks are off, and most pins are inputs.
- Without a clock, a port does not react, and there is no error message.
- Four bits per pin define direction, type and speed.
- The initial level belongs before the switch to output.
- Arduino takes care of clock and pin configuration as well, just invisibly and with default values.

# Sources

1. ST: [PM0056, Rev 7](https://www.st.com/resource/en/programming_manual/pm0056-stm32f10xxx20xxx21xxxl1xxxx-cortexm3-programming-manual-stmicroelectronics.pdf), stack pointer and program counter after reset p. 15
2. ST: [RM0008, Rev 21](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf), clocks after reset p. 49, clock gating p. 73, HSI as system clock p. 97, reading without a clock and RCC_APB2ENR p. 112 to 114, GPIO after reset and tables 20 and 21 p. 161, GPIOx_CRL and GPIOx_CRH p. 171 and 172, GPIOx_ODR and GPIOx_BSRR p. 173, debug interface after reset p. 184
3. ST: [DS5319, Rev 20, datasheet STM32F103x8/xB](https://www.st.com/resource/en/datasheet/stm32f103c8.pdf), limits of PC13 to PC15 p. 33 and 64, peripheral current consumption p. 49 and 50 (table 19), edge times p. 65 (table 38)
4. STM32duino: [Arduino Core STM32, version 2.12.0](https://github.com/stm32duino/Arduino_Core_STM32/tree/2.12.0), [`pinMode()`](https://github.com/stm32duino/Arduino_Core_STM32/blob/2.12.0/cores/arduino/wiring_digital.c), [`pin_function()`](https://github.com/stm32duino/Arduino_Core_STM32/blob/2.12.0/libraries/SrcWrapper/src/stm32/pinmap.c), [LL functions](https://github.com/stm32duino/Arduino_Core_STM32/blob/2.12.0/system/Drivers/STM32F1xx_HAL_Driver/Inc/stm32f1xx_ll_gpio.h), [clock of the Blue Pill](https://github.com/stm32duino/Arduino_Core_STM32/blob/2.12.0/variants/STM32F1xx/F103C8T_F103CB%28T-U%29/variant_PILL_F103Cx.cpp)
5. Pavel Pys: [Experimental Characterization of GPIO Switching](https://doi.org/10.5281/zenodo.22958959), Zenodo 2026, dataset and report, CC BY 4.0
