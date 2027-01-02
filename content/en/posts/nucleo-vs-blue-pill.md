---
title: "Nucleo vs. Blue Pill: How Reliable Are the Measurements?"
date: 2026-12-30
draft: false
translationKey: "nucleo-vs-bluepill"
params:
  # Internal number, matches the local folder with the sources. Not shown on the page.
  nr: "005"
  # Keep the long code block open (the theme folds long blocks).
  code:
    copy: true
    maxShownLines: 60
description: "How the Nucleo-F103RB and the Blue Pill differ, how C6 and C8 differ, how to spot a clone, and why every desk needs one trusted original."
tags: ["STM32F103", "Nucleo", "Blue Pill", "Hardware", "Basics"]
categories: ["Getting Started"]
---

A function takes 13.89 µs on the Nucleo and 14.10 µs on the Blue Pill. Both controllers are supposed to run at 72 MHz. Is the difference caused by the clock, the chip or the measurement?

The Nucleo comes from ST and has a manual. With the Blue Pill, it is often not even clear who built it and which chip is really on it. Both are good enough for learning. Once measurements are involved, a closer look at the hardware is worthwhile.

<!--more-->

{{< admonition warning "Applies to the STM32F103" >}}
This post compares the **NUCLEO-F103RB** with the **Blue Pill** carrying an STM32F103C6 or C8. Blue Pills exist in many variants, so the statements about the board may not apply to every one of them. For the chip, always check the matching **reference manual (RM)** and **datasheet (DS)**.
{{< /admonition >}}

# The Two Boards

## What Is on the Boards?

| | NUCLEO-F103RB | Blue Pill |
| --- | --- | --- |
| Manufacturer | STMicroelectronics | mostly unknown [2] |
| Chip | STM32F103RBT6 [1] | C6 or C8, according to the marking |
| Package and GPIOs of the chip | 64 pins, 51 GPIOs [3] | 48 pins, 37 GPIOs [3][4] |
| Debugger | ST-Link is on the board | external SWD debugger needed |
| 8 MHz clock | from the ST-Link (revision C-02 and later) [1] | usually an 8 MHz crystal [2] |
| LED | PA5, on when high [1] | PC13, on when low [2] |
| Button | PC13 and reset [1] | reset only [2] |
| Serial port to the PC | through the ST-Link, USART2 [1] | usually needs a USB-UART adapter |
| Measuring the chip current | jumper JP6 [1] | not provided for |
| Schematic and manual | from ST | only from the community |

The Blue Pill is small, cheap and fits on a breadboard. The Nucleo is larger, but everything is included: a single USB cable is enough for flashing, debugging and serial output.

{{< admonition warning "PC13 is not always the same PC13" >}}
On the Blue Pill, PC13 drives the **LED**. On the Nucleo, it is connected to the **button**. A blink program for the Blue Pill therefore turns the button pin of the Nucleo into an output. For the LED on the Nucleo it has to use PA5 and invert the logic: high switches it on.
{{< /admonition >}}

## Weak Spots of the Blue Pill

- **USB:** The D+ pin needs a 1.5 kΩ resistor. Some boards have 10 kΩ or 4.7 kΩ there [2]. Some PCs then do not recognize the board.
- **5 V:** The 5 V pins are connected directly to the USB socket, without protection [2]. USB and an external 5 V supply must therefore never be connected at the same time.
- **Reset:** The debug connector has only four pins: 3.3 V, SWDIO, SWCLK and GND [2]. If the debugger is to control the reset as well, NRST has to be connected in addition. If need be, the reset button can be pressed by hand.

Connecting under reset is useful when a running program locks the debugger out. On the Nucleo, the reset line to the ST-Link is already on the board.

# F103C6 vs. F103C8

The STM32F103C6T6A and the STM32F103C8T6 both have 48 pins in an LQFP package. They differ in memory and peripherals:

| | F103C6T6A | F103C8 | F103RB (Nucleo) |
| --- | --- | --- | --- |
| Group | low-density | medium-density | medium-density |
| Flash | 32 KB | 64 KB | 128 KB |
| RAM | 10 KB | 20 KB | 20 KB |
| Timers (general + advanced) | 2 + 1 | 3 + 1 | 3 + 1 |
| USART | 2 | 3 | 3 |
| SPI / I2C | 1 / 1 | 2 / 2 | 2 / 2 |
| Device ID | `0x412` | `0x410` | `0x410` |
| Datasheet | DocID15060 [4] | DS5319 [3] | DS5319 [3] |

*Values from [3], [4] and [5].*

This makes the Nucleo a good match for the C8: same group, same datasheet, same amount of RAM, just more flash and more pins.

## When the Program Does Not Fit

A program for the C6 usually runs on the C8 as well, but the reverse is not guaranteed. The reason is already in the first number the chip loads: the stack pointer. With the usual linker script it points directly behind the last byte of the RAM, and the stack grows downwards from there.

C8: `0x20000000` + 20 × 1024 = `0x20005000`

C6: `0x20000000` + 10 × 1024 = `0x20002800`

If the C8 program runs on the C6, the stack lies in an area that does not exist there. The program then fails at the first access to the stack. That is why the linker script, the startup file and the device macro have to match the chip: `STM32F103x6` for the C6, `STM32F103xB` for the C8 and RB.

{{< admonition tip "Watch the A" >}}
The STM32F103C6T6**A** is the low-density chip, covered by errata sheet ES0348 [12]. According to ST, 32 KB types without the `A` at the end belong to the medium-density group, and so to ES096 [6].
{{< /admonition >}}

# Originals and Clones

## Three Different Things

With the Blue Pill, the board and the chip have to be considered separately. There is hardly such a thing as an "original" board, because no official manufacturer is known. The question of the original is about the **chip**:

| Kind | Characteristic | Example |
| --- | --- | --- |
| **Original** | made by ST | STM32F103C8T6 |
| **Compatible chip** | its own name | GD32F103, APM32F103, CKS32F103 |
| **Counterfeit** | marked STM32F103, but not from ST | relabeled CKS32F103 [7] |

A compatible chip is nothing bad. It has its own manufacturer and its own datasheet. The counterfeit is the problem: there, the datasheet being consulted does not belong to the chip. The marking alone does not tell the two apart.

Counterfeits are documented. For a study, researchers ordered suspiciously cheap chips marked STM32F103C8T6. The debugger warned about a wrong ID, and under strong light a faint CKS marking was still visible [7].

## What Can Be Different

- **Speed:** GigaDevice specifies up to 108 MHz and flash accesses without wait states for the GD32F103 [8]. The same loop can therefore need fewer cycles there, even at the same clock.
- **Peripherals:** In one test, the same I2C code worked on some clones but not on the GD32F103 and HK32F103 [9].
- **Bugs:** A clone does not necessarily have the bugs from ST's errata sheet, but it may have its own. On one counterfeit, for example, extra DMA interrupts were observed [10].

Why wait states matter so much is covered in [Clock Configuration]({{< relref "clock-configuration" >}}).

## What the Chip IDs Reveal

No single feature is enough as proof. Several together form a picture:

| Check | Original STM32F103 | How much it says |
| --- | --- | --- |
| Marking | STM32F103…, clean | little, it can be faked |
| ID at the debug port (SWD) | `0x1BA01477` [5] | a lot, CKS32 reports `0x2BA01477` [7] |
| CPUID | `0x411FC231` (r1p1) [11] | a lot, according to [9] only the original among the tested chips |
| Manufacturer in the ROM table | ST | a lot, but no guarantee [9] |
| Device ID and flash size | match the type | little, it can be copied |
| Bootloader | from ST | little, it has been copied before [7] |

The last line is surprising. The bootloader is the program the manufacturer writes into the chip at the factory. In the study, the one on the APM32F103 and CKS32F103 was more than 97% identical to ST's [7]. A matching bootloader is therefore no evidence of origin.

# Why the Nucleo Is the Reference

## Why a Board of Known Origin Helps

Suppose a measurement on the Blue Pill does not match the datasheet. There are many possible causes: the program itself, the measurement, the board, or a chip that is not an STM32 at all. With only one board, these are hard to separate.

With a Nucleo next to it, the search gets shorter:

```mermaid
flowchart TD
    A["Problem on the<br/>Blue Pill"]
    B{"Does the problem also<br/>occur on the Nucleo?"}
    C["Check program<br/>and measurement"]
    D["Check pins, clock,<br/>board and chip"]

    A --> B
    B -->|"Yes"| C
    B -->|"No"| D

    style A fill:#d97706,color:#ffffff
    style B fill:#334155,color:#ffffff
    style C fill:#2563eb,color:#ffffff
    style D fill:#15803d,color:#ffffff
```

*Fig. 1 – Testing on a second board narrows down the causes. If the problem only occurs on the Blue Pill, the pin assignment, clock source and initialization for that board come first.*

{{< admonition tip "Recommendation" >}}
At least **one board of known origin** should always be available, for example a Nucleo from an established distributor. The Blue Pill can then be a cheap one.
{{< /admonition >}}

In this blog, the rule is therefore: **measurements are taken on the Nucleo first.** The same test then runs on the Blue Pill, and the two values are compared.

## Comparing Fairly

A comparison only means something if everything else is the same:

1. same test code, same compiler, same optimization
2. same core clock and same clock for the peripheral in use
3. same wait states and same prefetch setting
4. same measuring pin, same measuring method, several runs

Two points need special attention:

- **Clock source:** Not every HSE is the same. On the Nucleo, a finished 8 MHz clock comes from the ST-Link, which is what the **HSE bypass** is meant for [1][5]. On the Blue Pill a crystal oscillates, and the bypass stays off. Both ways lead to 72 MHz, but the initialization differs.
- **Measuring pin:** PA5 on one board and PC13 on the other are not a fair comparison. Both have an LED attached, and stricter limits apply to PC13 [3]. A free pin that both boards have is the better choice.

## Cycles and Time Are Two Things

The chip counts cycles itself, for example with `DWT->CYCCNT`. Time is measured by an external device such as a logic analyzer. This makes it possible to look into the example from the beginning. The numbers are calculated, not measured.

Suppose the counter returns 1000 cycles on both boards. At 72 MHz that is:

1000 ÷ 72 MHz = **13.89 µs**

On the Blue Pill, however, the logic analyzer shows 14.10 µs. There are two explanations for the extra 0.21 µs:

- **The clock is slower:** 1000 ÷ 14.10 µs = **70.9 MHz** instead of 72 MHz
- **The measurement covers more:** 0.21 µs × 72 MHz ≈ **15 cycles** extra, for example from switching the measuring pin

This single value does not settle it. The first step is therefore to check whether the counter and the logic analyzer really measure the same section.

{{< admonition tip "Clock or measurement?" >}}
Call the function once, ten times and a hundred times within a single pulse. If the difference stays about the same, the measurement is the more likely cause. If it grows, the clock frequency or the time base of the measuring device is more likely.
{{< /admonition >}}

| Result | Where to look first? |
| --- | --- |
| Same cycles, same time | the boards behave the same here |
| Same cycles, different time | limits of the measurement, then the actual core clock |
| Different cycles | settings, wait states, then the chip |
| Different current | measuring point, LEDs, voltage regulator |

A deviation alone does not prove a clone. It only shows where a closer look is worthwhile. And the Nucleo is not a measuring instrument either: it provides a reference value of known origin.

How cycles are converted to time is covered in [From MHz to Nanoseconds]({{< relref "frequency-and-cycle-time" >}}).

# Try It Out

## Reading the IDs With OpenOCD

This command does not program the flash. It resets the chip, halts it for reading and restarts it with a second reset:

```bash
openocd -f interface/stlink.cfg \
  -f target/stm32f1x.cfg \
  -c "init; reset halt" \
  -c "echo [read_memory 0xE000ED00 32 1]" \
  -c "echo [read_memory 0xE0042000 32 1]" \
  -c "echo [read_memory 0x1FFFF7E0 16 1]" \
  -c "echo [read_memory 0xE00FFFE0 32 3]" \
  -c "reset run; shutdown"
```

Example output for original chips:

| Output | C6T6A | C8 | RB |
| --- | --- | --- | --- |
| CPUID | `0x411fc231` | `0x411fc231` | `0x411fc231` |
| Revision and device ID | `0x10006412` | `0x20036410` | `0x20036410` |
| Flash in KB | `0x20` (32) | `0x40` (64) | `0x80` (128) |
| ROM table, ST | `0x10 0x4 0xa` | `0x10 0x4 0xa` | `0x10 0x4 0xa` |

- **Device ID:** The last three digits count, `412` or `410`. They do not tell a C8 from an RB.
- **Revision:** These are the first four digits. For the C8 and RB, ST lists several valid values [5].
- **ROM table:** The three values contain the manufacturer code `0x20`, which stands for ST.

None of these lines reads the ID of the SWD port. OpenOCD already checks it while connecting. If it reports `UNEXPECTED idcode: 0x2ba01477`, the ID differs from the expected value. First check whether the right target file is selected and the right board is connected: an STM32F411 reports this ID as well. If both are correct, a clone is likely.

## What a Documented Chip Bug Reveals

ST has documented a bug in the original STM32F103: if the **program itself** reads the device ID, it gets `0`. Only a debugger sees the real value [6][12]. On the CS32F103 and on one examined counterfeit, this bug does not occur [10].

On the Blue Pill this can be shown with the LED on PC13. Steps 1 to 3 are taken from [Why Does a Microcontroller Need to Be Initialized?]({{< relref "why-initialize" >}}). This code **replaces step 4**, which would always switch the LED on:

```c
/* Read the device ID from the program itself. */
const uint32_t id = DBGMCU->IDCODE;
/* Alternative: *(volatile uint32_t *)0xE0042000 */

if (id != 0U) {
    /* LED on: not the behavior documented by ST. */
    GPIOC->BSRR = GPIO_BSRR_BR13;
    /* Alternative: GPIOC->BSRR = (1U << 29); */
} else {
    /* LED off: matches the documented behavior. */
    GPIOC->BSRR = GPIO_BSRR_BS13;
    /* Alternative: GPIOC->BSRR = (1U << 13); */
}
```

First use a blink program to check that the LED works at all. Then flash the test, disconnect power and ST-Link, and restart the board without a debugger.

| LED | Meaning |
| --- | --- |
| on | the program has read a value, which does not match the documented behavior |
| off | matches the original, or the program never got as far as the test |

This experiment alone does not prove the origin either.

# Which Board for What?

| Task | Recommendation |
| --- | --- |
| Learning, experiments, breadboard | Blue Pill or Nucleo |
| Measuring and comparing | Nucleo, then Blue Pill |
| Troubleshooting | both side by side |
| Built permanently into a hobby project | Blue Pill |
| Product | chip from an authorized distributor, custom board |

# In Short

- The Nucleo comes from ST, with a debugger and a manual. The origin of a Blue Pill is often unknown.
- C6 and C8 share the same pins but have different amounts of memory and peripherals.
- A compatible chip under its own name is fine. A counterfeit leads to the wrong datasheet.
- No single test proves an original. A matching bootloader is no evidence of origin either.
- Measurements are taken on the Nucleo first and then compared with the Blue Pill.
- Same cycles but different time means: check the measurement first, then the clock.
- Every desk should have one board of known origin.

# Sources

1. ST: [UM1724, Rev 17, STM32 Nucleo-64](https://www.st.com/resource/en/user_manual/um1724-stm32-nucleo64-boards-mb1136-stmicroelectronics.pdf), chip p. 7, LED, button and JP6 p. 24, HSE p. 25 and 28, USART p. 26
2. STM32-base: [Blue Pill](https://stm32-base.org/boards/STM32F103C8T6-Blue-Pill), components, connections and warnings
3. ST: [DS5319, Rev 20, datasheet STM32F103x8/xB](https://www.st.com/resource/en/datasheet/stm32f103c8.pdf), table 2 p. 10, limits of PC13 p. 33
4. ST: [DocID15060, Rev 7, datasheet STM32F103x4/x6](https://www.st.com/resource/en/datasheet/stm32f103c4.pdf), table 2 p. 11, compatibility p. 14
5. ST: [RM0008, Rev 21](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf), HSE bypass p. 95, flash size p. 1076, device ID and revision p. 1087 and 1088, ID at the SWD port p. 1091
6. ST: [ES096, Rev 15, errata sheet STM32F103x8/xB](https://www.st.com/resource/en/errata_sheet/cd00190234-stm32f101x8-b-stm32f102x8-b-and-stm32f103x8-b-medium-density-device-limitations-stmicroelectronics.pdf), affected types p. 1, debug registers p. 7 (section 2.2.2)
7. Obermaier, Schink, Moczek: [One Exploit to Rule them All?](https://www.usenix.org/system/files/woot20-paper-obermaier.pdf), USENIX WOOT 2020, counterfeit and bootloader p. 2 and 3
8. GigaDevice: [GD32F103xx, Rev 3.2, datasheet](https://www.gd32mcu.com/data/documents/datasheet/GD32F103xx%20Datasheet_Rev3.2.pdf), clock and flash access p. 8
9. BlaatSchaap: [Identifying 32F103 clones](https://www.blaatschaap.be/identifying-32f103-clones/), 2022, I2C test and ROM table, also in the comments
10. Keir Fraser: [STM32 Fakes](https://github.com/keirf/greaseweazle/wiki/STM32-Fakes), Greaseweazle wiki
11. ST: [PM0056, Rev 7](https://www.st.com/resource/en/programming_manual/pm0056-stm32f10xxx20xxx21xxxl1xxxx-cortexm3-programming-manual-stmicroelectronics.pdf), CPUID p. 130
12. ST: [ES0348, Rev 10, errata sheet STM32F103x4/x6](https://www.st.com/resource/en/errata_sheet/es0348-stm32f101x46-stm32f102x46-stm32f103x46-device-errata-stmicroelectronics.pdf), debug registers p. 7 (section 2.2.2)
