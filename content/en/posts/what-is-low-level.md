---
title: "What Is Low-Level? Layers and the Price of Abstraction"
date: 2026-12-24
draft: false
translationKey: "what-is-low-level"
params:
  # Internal number, matches the local folder with the sources. Not shown on the page.
  nr: "002"
description: "From the register to the application: which layers exist, what abstraction costs on the STM32F103 and how automotive software is structured."
tags: ["STM32F103", "Low-Level", "HAL", "AUTOSAR", "Basics"]
categories: ["Getting Started"]
---

In the test program for this post, the STM32F103 switches on an LED with three machine instructions. Through ST's HAL library, the same task takes eight. In both cases the pin is already configured as an output. Where do the five extra instructions come from, and when do they matter?

<!--more-->

{{< admonition warning "Applies to the STM32F103" >}}
Registers, addresses and measured values refer to the **STM32F103**. The layers exist everywhere, the details differ from chip to chip. Always check the matching **reference manual (RM)**, **datasheet (DS)** and **errata sheet (ES)** of the chip in use.
{{< /admonition >}}

# Basics

## What does low-level mean?

Low-level means close to the hardware. The code works with registers, addresses, bits and clock cycles. High-level means close to the task. There it says "LED on" or "send temperature", and how that happens electrically does not matter.

There is no fixed border. For someone who builds websites, C is already low-level. For someone who writes assembly, C is comfortable. In this post, low-level is everything that accesses registers directly, plus startup code and linker script.

{{< admonition tip "Remember" >}}
Low-level is not a language but a **point of view**: how much of the chip do you need to know to understand the line?
{{< /admonition >}}

## The layers

```mermaid
flowchart TD
    APP["Application<br/>blink LED, send reading"]
    MW["Middleware and RTOS<br/>FreeRTOS, USB, file system"]
    DRV["Drivers<br/>HAL, LL or own driver"]
    REG["Register access in C<br/>CMSIS names"]
    ASM["Machine instructions<br/>ldr, orr, str"]
    HW["Hardware<br/>registers, bus, pin"]

    APP --> MW
    APP --> DRV
    MW --> DRV
    DRV --> REG
    REG -->|"compiler generates"| ASM
    ASM --> HW

    style APP fill:#334155,color:#ffffff
    style MW fill:#334155,color:#ffffff
    style DRV fill:#2563eb,color:#ffffff
    style REG fill:#15803d,color:#ffffff
    style ASM fill:#15803d,color:#ffffff
    style HW fill:#d97706,color:#ffffff
```

*Fig. 1 – Simplified layers of microcontroller firmware. Green is low-level, blue is the transition: a driver is low-level on the inside and offers a simpler interface to the outside.*

The application is at the very top, the hardware at the very bottom. The lowest layer that software can still reach is machine instructions that read and write registers.

| Layer | Example | What you need to know |
| --- | --- | --- |
| Application | `led_on()` | the task |
| Middleware, RTOS | `vTaskDelay()` | tasks, priorities, protocols |
| HAL | `HAL_GPIO_WritePin()` | the library and the peripheral in broad terms |
| LL | `LL_GPIO_ResetOutputPin()` | the peripheral in detail |
| Register | `GPIOC->BSRR = ...` | the reference manual |
| Machine instruction | `str r2, [r3, #16]` | instruction set and memory map |

Three names keep coming up:

- **CMSIS** comes from Arm. CMSIS-Core gives access to the processor core and the peripherals, for example through standardized definitions for SysTick and NVIC [1]. Names like `GPIOC->BSRR` are in the chip vendor's device header.
- **HAL** comes from ST and aims to be as portable as possible. It hides the details of microcontroller and peripheral [2].
- **LL** also comes from ST and is closer to the hardware. Many functions are short inline register accesses. LL is less portable and only available for some of the peripherals [2].

# One LED, three ways

The task is always the same: the LED of the Blue Pill is connected to PC13 and lights up when the pin is low. All three variants switch the same pin. They only differ in how much of the chip the code shows.

```mermaid
flowchart TD
    Z["Goal: switch on<br/>the LED on PC13"]
    H["HAL<br/>HAL_GPIO_WritePin()"]
    L["LL<br/>LL_GPIO_ResetOutputPin()"]
    R["Registers<br/>GPIOC->BSRR = ..."]
    HF["Checks requested state<br/>and shifts the mask"]
    W["One write access to<br/>a register of port C"]
    P["PC13 goes low<br/>LED lights up"]

    Z --> H
    Z --> L
    Z --> R
    H --> HF
    HF -->|"8 instructions"| W
    L -->|"3 instructions"| W
    R -->|"3 instructions"| W
    W --> P

    style Z fill:#334155,color:#ffffff
    style H fill:#2563eb,color:#ffffff
    style HF fill:#2563eb,color:#ffffff
    style L fill:#2563eb,color:#ffffff
    style R fill:#15803d,color:#ffffff
    style W fill:#15803d,color:#ffffff
    style P fill:#d97706,color:#ffffff
```

*Fig. 2 – Three ways to the same LED in the test program with `-O2`. Register access and LL need three instructions each. The HAL needs eight, including call and return.*

## With the HAL

```c
HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_RESET);
```

Port, pin, state. Which register is behind it stays hidden.

## With LL

```c
LL_GPIO_ResetOutputPin(GPIOC, LL_GPIO_PIN_13);
```

The structure is almost the same, only the state is already part of the function name. LL writes to `BRR` here, the register that only resets pins [3]. The effect is the same as with `BSRR`.

HAL and LL can be mixed here: configure PC13 with `HAL_GPIO_Init()` and then switch it with LL. This works because the GPIO driver does not use a HAL handle [2].

## With registers

```c
/* Bits 31:16 of BSRR reset a pin, bits 15:0 set it. */
GPIOC->BSRR = GPIO_BSRR_BR13;
/* Alternative: GPIOC->BSRR = (1U << 29); */
```

Here you need to know that the upper half of `BSRR` resets pins: 13 + 16 = 29 [3].

## What the compiler makes of it

The compiler (GCC 15.3, `-O2`) turns the register line into this:

```asm
mov.w  r2, #536870912     @ 0x20000000 = 1 << 29
ldr    r3, [pc, #4]       @ GPIOC base address 0x40011000
str    r2, [r3, #16]      @ offset 0x10 = BSRR
```

Three instructions: load the value, load the address, write. The address is stored as a constant in flash behind the code, in the literal pool, and `ldr` fetches it from there. The address `0x40011000` and the offset `0x10` are listed exactly like this in the reference manual [3]. Software cannot go any deeper, from here on the hardware takes over.

The HAL call executes these eight instructions, including call and return:

```asm
@ caller
movs   r2, #0             @ GPIO_PIN_RESET
mov.w  r1, #8192          @ GPIO_PIN_13 = 1 << 13
ldr    r0, [pc, #4]       @ GPIOC base address
bl     HAL_GPIO_WritePin

@ HAL_GPIO_WritePin, path for GPIO_PIN_RESET
cbnz   r2, ...            @ not taken, r2 is 0
lsls   r1, r1, #16        @ 1 << 13 becomes 1 << 29
str    r1, [r0, #16]      @ write BSRR
bx     lr                 @ return
```

It ends with the same write to `BSRR`. The five extra instructions come from parameters, call, check, shift and return.

# The price of abstraction

## Measured: flash

The flash table answers a different question than the instructions above, because here the initialization counts too. The same small program was built three times: enable the clock for port C, configure PC13 as output, LED on. The table shows how much flash is added compared to an empty `main()`.

| Variant | `-O2` | `-Os` |
| --- | --- | --- |
| Registers | 56 bytes | 56 bytes |
| LL | 168 bytes | 152 bytes |
| HAL | 640 bytes | 524 bytes |

Most of the HAL figure is `HAL_GPIO_Init()` with 540 bytes at `-O2`. The function can configure all pins and all modes, even if only a single output is needed.

But this price is only paid once. Next, PA5 was configured as a second output, again with `-O2`:

| Variant | Additional flash for PA5, including the clock for port A |
| --- | --- |
| Registers | 28 bytes |
| LL | 132 bytes |
| HAL | 32 bytes |

LL grows the most with the second pin. The clock for port A has little to do with it, as a control experiment shows. When PA6 is added to PA5, so the same port and the same configuration register, the result with `-O2` is:

| Variant | Additional flash for PA6 |
| --- | --- |
| Registers | 16 bytes |
| LL | 120 bytes |
| HAL | 12 bytes |

The main cause is the bit position. LL calculates it from the pin mask with the instructions `rbit` and `clz`. In the CMSIS header used here, `rbit` is inline assembly, so the compiler cannot work out the result in advance. The code for it ends up in flash again for every pin. When the calculation is replaced, as a test, by one the compiler can resolve, the 132 bytes for PA5 drop to 48 bytes. The HAL, in contrast, only calls its existing function one more time.

{{< admonition tip "In other words" >}}
The HAL is expensive for the **first** pin. For the second one it needs only **4 bytes** more than registers. With 64 KiB of flash, 640 bytes are about **1 %**. That often does not matter, but it should be a conscious decision.
{{< /admonition >}}

Only GPIO was compared, with GCC 15.3 and HAL driver v1.1.9 [7]. `assert_param` and LTO were off, `HAL_Init()` and the clock configuration are not included. Each variant was built with `-O2` or `-Os` and these options:

```text
-mcpu=cortex-m3 -mthumb -mfloat-abi=soft -DSTM32F103xB -DNDEBUG
-ffunction-sections -fdata-sections
--specs=nano.specs --specs=nosys.specs -Wl,--gc-sections
```

The tables show the increase in the `text` column of `arm-none-eabi-size` compared to the empty program. `text` contains code and read-only data [8]. These programs have no initialized variables (`data`). With LL, the pin is configured by `LL_GPIO_SetPinMode()`, `LL_GPIO_SetPinSpeed()` and `LL_GPIO_SetPinOutputType()`. Other peripherals, versions and settings give other numbers.

## Why is a CubeMX blink much larger?

A blink project generated with CubeMX ends up at several KB. That is not a contradiction: the tables above only show the GPIO part, a CubeMX project brings much more along. For comparison, a blink with the typical CubeMX structure was rebuilt, with `HAL_Init()`, 72 MHz from HSE and PLL, and `HAL_Delay()`. Here the total flash counts, including vector table and startup code. That is `text + data`, because the initial values of initialized variables are stored in flash as well. For the CubeMX structure these are 12 bytes (`-Os`: 2912 + 12). The sum matches the size of the `.bin` file:

| Program | Optimization | Total flash |
| --- | --- | --- |
| Empty `main()` | `-Os` | 592 bytes |
| GPIO test with HAL | `-Os` | 1116 bytes |
| CubeMX structure without clock configuration | `-Os` | 1588 bytes |
| CubeMX structure, complete | `-Os` | 2924 bytes |
| CubeMX structure, complete | `-O0` | 4616 bytes |

The largest item is not the LED but the clock: at `-O0`, `HAL_RCC_OscConfig()` alone takes 1284 bytes, `HAL_GPIO_Init()` 732 bytes. Real projects differ, depending on modules, version and options.

There are three reasons why the GPIO part can still be measured on its own:

1. **The functions are self-contained.** `HAL_GPIO_Init()` and `HAL_GPIO_WritePin()` need neither `HAL_Init()` nor the HAL time base. It is enough to compile the file `stm32f1xx_hal_gpio.c`. For LL, the headers are sufficient.
2. **The linker discards what is not used.** With `-ffunction-sections`, every function gets its own section, and `--gc-sections` removes sections that nothing refers to [9].
3. **The empty program is subtracted.** Vector table and startup code are part of every variant. What remains is the cost of the LED task itself: 1116 − 592 = 524 bytes.

{{< admonition tip "Conclusion" >}}
The HAL is not a fixed block. With a separate section for each function, the linker can **remove many unused functions**, and that is why a part like GPIO can be measured on its own. A complete project is large because it uses many parts, not because switching an LED is so expensive.
{{< /admonition >}}

But "only pay for what you call" is not entirely accurate:

- What stays in flash also depends on referenced data, the vector table and the linker script. In the CubeMX structure, for example, `SysTick_Handler` is kept because the vector table refers to it. Nobody calls it in the C code.
- A linked function can contain code for modes that the program never uses. `HAL_GPIO_Init()` is the best example.

## Counted: instructions

How many clock cycles the three or eight instructions take depends on the flash wait states, among other things, and was not measured here.

For an LED, five extra instructions do not matter. In an interrupt routine that runs 100,000 times per second, they already add up to 500,000 extra instructions per second, provided the compiler generates the same code there.

ST itself writes that the HAL may cause overhead because of its high abstraction level [2].

## Abstraction at no extra cost

Abstraction does not have to cost anything at runtime. A small driver of one's own:

```c
#include <stdint.h>
#include "stm32f1xx.h"

typedef enum {
    GPIO_OK = 0,
    GPIO_ERR_INVALID_PIN
} gpio_status_t;

static inline gpio_status_t gpio_clear(GPIO_TypeDef *port,
                                       uint32_t pin_index)
{
    /* Pin number 0..15, not a mask like GPIO_PIN_13. */
    if (pin_index > 15U) {
        return GPIO_ERR_INVALID_PIN;
    }

    port->BSRR = (1U << (pin_index + 16U));
    /* Alternative for pin 13: port->BSRR = GPIO_BSRR_BR13; */
    return GPIO_OK;
}
```

At `-O2` and `-Os`, the call `gpio_clear(GPIOC, 13U)` produces exactly the same machine instructions as the register line. Port and pin are known at compile time, so the compiler works everything out in advance and also drops the check.

The check still matters: `GPIO_PIN_13` from the HAL is a mask with the value 8192, not a pin number. Without the check, the helper would shift by 8208 positions, which is undefined in C. With the check, it returns `GPIO_ERR_INVALID_PIN` and no register changes.

{{< admonition warning "Small masks slip through" >}}
`GPIO_PIN_0` to `GPIO_PIN_3` have the values 1, 2, 4 and 8, so they look like valid pin numbers. Passing `GPIO_PIN_3` as `pin_index` resets **pin 8** by mistake. The check cannot detect this.
{{< /admonition >}}

## When the abstraction leaks

The second price is not listed in any table. Joel Spolsky put it this way in 2002 [4]:

> All non-trivial abstractions, to some degree, are leaky.

Sooner or later, a detail from below comes through to the top.

An example from the STM32F103x8/xB: SDA and SCL are high on the outside, but the internal analog filter of the I2C still reports low. This can happen after power-on or because of electrostatic discharge. The `BUSY` flag is then set. A reset only clears it while the reset is active, afterwards it is set again at once. As a workaround, ST describes 15 steps: level changes on the GPIO pins update the filter outputs, then the I2C peripheral is reset [5].

If `BUSY` stays set, `HAL_I2C_Master_Transmit()` can return `HAL_BUSY`. For this first check the driver has a timeout of 25 ms, which needs a running HAL time base [7]. But the same value is also returned when the handle is still busy with another transfer. So the return value alone does not reveal the cause. For that, the state of the hardware has to be understood.

{{< admonition warning "Remember" >}}
Abstraction saves work as long as everything runs. For **debugging**, you still need to know the layer below.
{{< /admonition >}}

# Pros and cons

## Low-level

| Pros | Cons |
| --- | --- |
| Small code, direct influence on the instruction sequence | More time until the first result |
| Every line can be checked against the reference manual | A wrong bit often only shows up on the chip |
| All features of the peripheral can be used | Hardly portable, even the STM32F4 has different GPIO registers |
| No third-party library needed | Error handling and tests have to be built from scratch |

## High-level

| Pros | Cons |
| --- | --- |
| Quick results, many examples | Additional flash and runtime, depending on the implementation |
| Easier to move to other chips | Timing is harder to predict |
| Readable without knowing the registers | Bugs are sometimes in a layer you do not know |
| USB or networking are hardly feasible without a ready-made stack | Depends on maintenance and bugs of the library |

## What fits when?

- **Registers or LL:** short interrupt routines, tight timing, little flash, bootloaders, debugging
- **HAL:** prototypes, complex peripherals like USB, projects for several STM32 families
- **Both:** ST explicitly supports mixing them. With GPIO this is no problem. Drivers with a handle, such as I2C, need care: after direct register changes, the state stored in the handle may no longer match the hardware [2].

# A look at cars

## Layers in AUTOSAR

In electronic control units (ECUs), the split into layers is standardized. At the highest level, AUTOSAR Classic distinguishes three software layers: application, runtime environment (RTE) and basic software. The basic software is divided further [6].

```mermaid
flowchart TD
    A["Application Layer"]
    R["Runtime Environment (RTE)"]
    S["Services Layer"]
    E["ECU Abstraction Layer"]
    M["Microcontroller<br/>Abstraction Layer (MCAL)"]
    C["Complex Drivers"]
    U["Microcontroller"]

    A --> R
    R --> S
    S --> E
    E --> M
    M --> U
    R --> C
    C --> U

    style A fill:#334155,color:#ffffff
    style R fill:#334155,color:#ffffff
    style S fill:#2563eb,color:#ffffff
    style E fill:#2563eb,color:#ffffff
    style M fill:#15803d,color:#ffffff
    style C fill:#15803d,color:#ffffff
    style U fill:#d97706,color:#ffffff
```

*Fig. 3 – Layers of the AUTOSAR Classic Platform, simplified from [6]. Green marks the parts with direct hardware access. The arrows show selected access paths. Complex Drivers are part of the basic software as well.*

## Compared with an STM32 project

The mapping is only a rough comparison to give an idea of what the layers do:

| AUTOSAR Classic | Purpose according to AUTOSAR [6] | Rough match in a small STM32 project |
| --- | --- | --- |
| Application Layer | runs the application logic | function that controls the LED |
| RTE | communication between software components, access to services | no separate layer, functions are called directly |
| Services Layer | operating system, network, memory, diagnostics | FreeRTOS, file system |
| ECU Abstraction Layer | makes software independent of the ECU hardware layout | `board.h`: LED on PC13 or PA5 |
| MCAL | makes software independent of the microcontroller | HAL or own driver |

Two things stand out:

- **The lowest layer is low-level.** The MCAL contains drivers with direct access to the microcontroller. On the inside it depends on the chip, towards the top its interface is standardized [6].
- **There is an official way around the layers.** Complex Drivers span from the hardware to the RTE. Among other things, they are meant for functions with very high timing constraints [6].

{{< admonition tip "In other words" >}}
Even in a strictly layered architecture, low-level does not disappear. Hardware accesses are bundled in **dedicated modules**, so that the rest does not need to know about them.
{{< /admonition >}}

# Why low-level in this blog?

Beneath every HAL driver there are register accesses in the end. Anyone who has written them once also reads the HAL differently.

- **Finding bugs:** if the LED on PC13 stays dark, `RCC->APB2ENR` is the first place to look. If the `IOPCEN` bit (bit 4) is not set there, port C has no clock. In GDB, `x/wx 0x40021018` shows it.
- **Reading documentation:** reference manual, datasheet and errata sheet describe registers, not HAL functions.
- **Being able to decide:** whether 640 bytes or five instructions matter can only be judged by knowing both sides.
- **Transferable:** enable the clock, configure the pin, poll the flag. The register names change from chip to chip, the way of thinking stays.

This is not an argument against the HAL. For a product with a deadline it is often the sensible choice. This blog is about understanding, and for that the longer way is the better one.

# Sources

1. Arm: [CMSIS-Core (Cortex-M), Overview](https://arm-software.github.io/CMSIS_6/main/Core/index.html)
2. ST: [UM1850, Rev 3, Description of STM32F1 HAL and low-layer drivers](https://www.st.com/resource/en/user_manual/um1850-description-of-stm32f1-hal-and-lowlayer-drivers-stmicroelectronics.pdf), HAL and LL compared p. 1 and 40, combined use p. 46 (section 5.2), overhead p. 1182
3. ST: [RM0008, Rev 21](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf), address of port C p. 51, RCC_APB2ENR p. 112 to 114, GPIOx_BSRR p. 173, GPIOx_BRR p. 174
4. Joel Spolsky: [The Law of Leaky Abstractions](https://www.joelonsoftware.com/2002/11/11/the-law-of-leaky-abstractions/), 11 November 2002
5. ST: [ES096, Rev 15, errata sheet STM32F103x8/xB](https://www.st.com/resource/en/errata_sheet/cd00190234-stm32f101x8-b-stm32f102x8-b-and-stm32f103x8-b-medium-density-device-limitations-stmicroelectronics.pdf), section 2.8.7, p. 20
6. AUTOSAR: [Layered Software Architecture, Classic Platform R24-11, Document ID 53](https://www.autosar.org/fileadmin/standards/R24-11/CP/AUTOSAR_CP_EXP_LayeredSoftwareArchitecture.pdf), pages 22 to 29
7. ST: [STM32F1 HAL driver v1.1.9](https://github.com/STMicroelectronics/stm32f1xx-hal-driver/tree/v1.1.9), source code for the comparison, I2C behaviour in [stm32f1xx_hal_i2c.c](https://github.com/STMicroelectronics/stm32f1xx-hal-driver/blob/v1.1.9/Src/stm32f1xx_hal_i2c.c)
8. GNU Binutils: [size](https://sourceware.org/binutils/docs/binutils/size.html), meaning of the columns in Berkeley format
9. GNU ld: [Options](https://sourceware.org/binutils/docs/ld/Options.html), description of `--gc-sections`
