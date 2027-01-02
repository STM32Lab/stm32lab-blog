---
title: "UART, SPI, I2C and CAN: Which Interface Fits Which Job?"
date: 2026-12-29
draft: false
translationKey: "kommunikationsprotokolle"
params:
  # Internal number, matches the local folder with the sources. Not shown on the page.
  nr: "009"
  # Keep the long code block open (the theme folds long blocks).
  code:
    copy: true
    maxShownLines: 60
description: "Four interfaces of the STM32F103 compared: wires, frames, speed and typical mistakes. With the same byte on UART, SPI, I2C and CAN."
tags: ["STM32F103", "UART", "SPI", "I2C", "CAN", "Basics"]
categories: ["Interfaces"]
---

A temperature sensor, a display, a PC and a motor controller at the far end of the machine should all talk to the same STM32. In the end, it is always about bytes. Still, each of these four partners usually sits on a different interface.

**Why is one not enough for all of them?**

<!--more-->

This is the first of three parts. It compares the four interfaces. Part 2 covers UART and SPI at register level, part 3 covers I2C and CAN.

{{< admonition warning "Applies to the STM32F103" >}}
Registers, pins and speeds apply to the **STM32F103**. The structure of the transfers is the same on other controllers. CAN here always means classic CAN with an 11-bit ID and at most eight data bytes, not the newer CAN FD.
{{< /admonition >}}

# Four Ways to Connect Devices

![Four circuit diagrams. UART connects two partners with crossed wires. SPI shares three lines and has a separate select line for every device. With I2C, all devices sit on two lines with pull-ups. With CAN, several nodes are connected through transceivers to a pair of wires that has a 120 ohm resistor at both ends.](wiring.svg)

*Fig. 1 – The same job, four kinds of wiring. The setups shown use a common ground (GND), which is not drawn here.*

Each picture shows a common setup: UART between two partners, SPI in both directions with a separate select line per device, I2C with 7-bit addresses and high-speed CAN with 11-bit IDs. The wiring alone already says a lot:

- **UART** connects two partners. The transmitter of one goes to the receiver of the other, which is why the wires are crossed.
- **SPI** shares three lines. Every additional device adds a select line of its own.
- **I2C** gets by with two lines. An address says who is meant.
- **CAN** has no boss. Every node may send as soon as the line is free.

| | UART | SPI | I2C | CAN |
| --- | --- | --- | --- | --- |
| Signal lines | 2 | 3 + 1 per device | 2 | 2 |
| Separate clock line | no | yes | yes | no |
| Participants | 2 | 1 master, several slaves | several, by address | several, no master |
| Both directions at once | yes | yes | no | no |
| Top speed on the F103 | 4.5 Mbit/s [2] | 18 Mbit/s [2] | 400 kbit/s [2] | 1 Mbit/s [2] |
| Acknowledge | none | none | ACK or NACK after every byte | shared per message, one node is enough |
| Error check | parity, optional | CRC, only by agreement | PEC, only by agreement | CRC, always included |

*Only USART1 reaches 4.5 Mbit/s, the others get to 2.25 Mbit/s [2]. SPI and I2C have no checksum of their own. The F103 can calculate one, for I2C it is called PEC. This only helps if the other side uses the same method [1].*

{{< admonition tip "Master and slave or controller and target?" >}}
Both mean the same thing. The reference manual of the F103 says master and slave, the current I2C specification says controller and target. This post uses the terms from the reference manual. With SPI, they are also part of the signal names: MOSI stands for *Master Out / Slave In* [1].
{{< /admonition >}}

# One Byte, Four Frames

What does the same byte look like on the four interfaces? The example is `0x53`, the letter `S` in ASCII. Written in bits, that is `0101 0011`.

A **frame** groups the bits of one transfer. It consists of the payload and the overhead, for example the bits for start, address and end. With UART, it holds one character, with CAN one message. With SPI, the device defines how many bytes belong to one access.

## UART: No Shared Clock

![Timing diagram of the UART line. It idles high. Then come the start bit 0, the data bits 1 1 0 0 1 0 1 0 and the stop bit 1.](uart.svg)

*Fig. 2 – The byte 0x53 over UART. The least significant bit comes first, so the bit pattern appears in reverse.*

The line idles high. The start bit pulls it low, and from this edge on the receiver counts along. It reads every bit roughly in the middle. The stop bit brings the line back to high.

UART does not transmit a clock. Both sides must know the speed beforehand and keep to it closely enough. As a receiver, the F103 tolerates a deviation of about 3%, both sides added together [1]. The usual setting is **115200 8N1**: 115200 baud, 8 data bits, no parity, 1 stop bit.

{{< admonition warning "UART is not RS-232" >}}
UART defines the order of the bits. RS-232 defines the voltages. An RS-232 transmitter drives between 5 V and 15 V, sometimes positive and sometimes negative. A logic 1 is the negative voltage there [8]. A pin of the STM32 tolerates no more than 0.3 V below ground [2]. A real RS-232 port therefore needs a level shifter. To connect to a PC, use a USB-UART adapter with **3.3 V levels**.
{{< /admonition >}}

## SPI: Trading Bits with Every Clock

![Timing diagram of SPI. CS goes low, followed by eight clock pulses. MOSI carries 0 1 0 1 0 0 1 1 while MISO carries 0 0 1 0 1 1 0 0.](spi.svg)

*Fig. 3 – The byte 0x53 over SPI. While the master sends, a different byte comes back from the slave at the same time.*

Here, the master sets the clock. Fig. 3 shows full-duplex operation, which means both directions at the same time: with every clock pulse, one bit goes out on MOSI and one comes in on MISO. **For every byte sent, one comes back**, even if it means nothing. The other way round, the master also has to send something in order to read in this mode, because otherwise the clock does not run. Often this is a dummy byte without any meaning. The data sheet of the device says which of the received bytes are valid. The F103 also has a receive-only mode in which it generates the clock by itself [1].

SPI needs no start and stop bits. The select line CS marks the beginning and the end. The STM32 has the NSS pin for this, but an ordinary GPIO works just as well.

The edge at which data is read can be configured. CPOL defines whether the clock idles low or high. CPHA selects whether data is read at the first or at the second edge of every clock period. Together, this gives four modes [1]. The data sheet of the connected device says which one fits.

## I2C: First the Address, Then the Data

![Timing diagram of I2C with the lines SDA and SCL. The start condition is followed by the address 0x48, a write bit, an ACK, the data byte 0x53, a second ACK and the stop condition.](i2c.svg)

*Fig. 4 – The byte 0x53 to the device with the address 0x48. The two yellow bits come from the receiver.*

All devices are listening. That is why the master first sends seven address bits and one bit for the direction, 0 for writing and 1 for reading. The device that recognizes the address as its own pulls SDA low at the ninth clock pulse. This is the acknowledge, **ACK** for short. After the data byte, the device acknowledges once more [4].

When reading, the roles change. The device only acknowledges its address, then it sends the data and the master acknowledges. After the last byte, the master lets go of SDA at the ninth clock pulse. This **NACK** is not an error. It is how the master says that it has enough data [4].

In the setup shown, nobody actively drives a line high. The devices only pull the lines low or let go of them. The external **pull-up resistors** take care of the high level. That is why SDA and SCL are set to open-drain on the F103 [1].

{{< admonition tip "0x48 or 0x90?" >}}
In Fig. 4, the bits before the first ACK are `1001 0000`. That is `0x90`, the address `0x48` shifted left by one position, with the write bit 0 at the end. Some data sheets give one number, some the other. If a device does not answer, check this first.
{{< /admonition >}}

## CAN: Messages Instead of Addresses

![Structure of a CAN frame with the number of bits per field: SOF 1, ID 11, RTR and control field 7, data 8, CRC 16, ACK 2 and end 7. A gap of 3 bit times follows.](can.svg)

*Fig. 5 – A CAN frame with an 11-bit ID and the data byte 0x53. It takes 52 bits up to the end of the frame, or 55 bit times with the gap before the next frame. The stuff bits are left out.*

With CAN, the content is called a **message**. It includes the ID and the data. The frame carries it across the line and is much longer: a single data byte takes 52 bits, and a gap of three bit times has to follow. In return, CAN does more:

- **ID:** It names the message and not the receiver, for example "engine speed" or "oil temperature". All nodes listen, and each one decides for itself what it needs.
- **Priority:** If two nodes start at the same time, the **lower ID** wins. At the first bit that differs, the 0 beats the 1. The other node backs off and tries again later. The message with priority is not damaged by this [5].
- **CRC and ACK:** The receivers check every message with a checksum and acknowledge it. For the transmitter, **a single** node that acknowledges is enough. It does not learn whether the intended device has taken over the data [5]. The hardware of the F103 can repeat a failed transmission on its own [1].

In addition, the transmitter inserts stuff bits, so that the receivers stay in sync. From the start bit to the last bit of the checksum, five equal bits are always followed by one with the opposite value. The rule does not apply to the rest, which is why the end of the frame may hold seven ones in a row [5]. In Fig. 5, at least one stuff bit is added, no matter which ID the frame has: with a single data byte, the field between ID and data starts with six zeros.

On the cable, what counts is the **difference** between the two lines CANH and CANL. With the high-speed CAN shown here, both typically sit at about 2.5 V when idle. For a 0, CANH rises to about 3.5 V and CANL drops to about 1.5 V [6]. Interference usually hits both lines equally and changes little about the difference. The STM32 cannot generate these voltages itself, it needs a **CAN transceiver**.

# What the Speed Really Means

How long do eight data bytes take? What counts is the payload and the overhead, and for CAN also the gap after the frame:

| | Speed | Bit times or clock pulses | of which payload |
| --- | --- | ---: | ---: |
| UART | 115200 baud | 8 × 10 = 80 | 80% |
| CAN | 500 kbit/s | 108 + 3 = 111 | 58% |
| I2C | 400 kbit/s | 9 × 9 = 81 | 79% |
| SPI | 9 Mbit/s | 8 × 8 = 64 | 100% |

UART adds a start and a stop bit to every byte. I2C needs nine clock pulses per byte, and the address byte comes before the eight data bytes. CAN needs 47 additional bit times, 44 in the frame and 3 for the gap, no matter how many data bytes the message holds. For SPI, only one direction is counted.

![Bar chart of the time for eight data bytes: UART 694 µs, CAN 222 µs, I2C 203 µs and SPI 7 µs.](comparison.svg)

*Fig. 6 – Calculated, not measured. The stuff bits are missing for CAN, the short start and stop conditions and possible waiting times for I2C.*

It is worth looking at CAN and I2C: CAN runs at the higher speed and still takes a little longer, because its frame is larger. With the theoretical limit of 24 stuff bits, 222 µs even turn into 270 µs. If the node has to wait or repeat the message, it takes longer still.

In practice, there is more to add. A flash device expects a command before the data, a sensor expects the number of the register. For small amounts of data, this often matters more than the clock. Reading from an I2C sensor, for example, adds the register number and a second address. This turns 203 µs into about 248 µs, and CAN is ahead again.

And what does the CPU do during those 694 µs? At 72 MHz, that is about **50,000 cycles**. Code that only waits during this time wastes them. Interrupts and DMA spare the CPU the waiting. How to convert between cycles and time is explained in the post [From MHz to Nanoseconds]({{< relref "frequency-and-cycle-time" >}}).

# Which Interface for What?

```mermaid
flowchart TD
    A{"Several devices on<br/>a long cable?"}
    B{"PC or radio module<br/>as the partner?"}
    C{"Lots of data or<br/>high speed?"}
    CAN["CAN"]
    UART["UART"]
    SPI["SPI"]
    I2C["I2C"]

    A -->|"Yes"| CAN
    A -->|"No"| B
    B -->|"Yes"| UART
    B -->|"No"| C
    C -->|"Yes"| SPI
    C -->|"No"| I2C

    style A fill:#334155,color:#ffffff
    style B fill:#334155,color:#ffffff
    style C fill:#334155,color:#ffffff
    style CAN fill:#2563eb,color:#ffffff
    style UART fill:#2563eb,color:#ffffff
    style SPI fill:#2563eb,color:#ffffff
    style I2C fill:#2563eb,color:#ffffff
```

*Fig. 7 – A rule of thumb. Often the question is already settled, because the desired device has only one interface.*

| Partner | Usual interface | Reason |
| --- | --- | --- |
| PC, GPS or radio module | UART, for the PC through a USB-UART adapter or ST-Link | two partners, easy to connect |
| Display, SD card, flash | SPI | lots of data |
| Temperature sensor, clock, EEPROM | I2C | little data, many devices on two pins |
| Motor controller, vehicle, machine | CAN | long cable, interference, several control units |

The interfaces also differ clearly in the possible cable length. As a guide value, CAN reaches about 40 m at 1 Mbit/s and about 200 m at 250 kbit/s [7]. SPI and I2C are meant for short distances, ideally on the same board. For I2C, the limit lies in the capacitance of the line: up to 400 kbit/s, the specification allows at most 400 pF for each of the two lines. At 400 kbit/s, the change from low to high must also take no longer than 300 ns [4].

# What the STM32 Makes of It

## Always the Same Five Steps

As different as the lines look, the sequence in the program repeats itself:

```mermaid
flowchart LR
    A["1. Enable<br/>the clock"] --> B["2. Set up<br/>the pins"]
    B --> C["3. Set<br/>the speed"]
    C --> D["4. Enable<br/>the interface"]
    D --> E["5. Transfer<br/>data"]

    style A fill:#334155,color:#ffffff
    style B fill:#334155,color:#ffffff
    style C fill:#334155,color:#ffffff
    style D fill:#334155,color:#ffffff
    style E fill:#15803d,color:#ffffff
```

*Fig. 8 – The common sequence. CAN adds an initialization mode, and at least one filter for receiving.*

In each case, the peripheral drives the outputs. On the F103, this setting is called *alternate function*. TX, CAN_TX and, on the master, SCK and MOSI work as push-pull, SDA and SCL as open-drain. RX, MISO and CAN_RX are configured as **inputs** instead [1].

In all four cases, the speed is made by dividing the bus clock. With SPI and I2C, the master sets it and the slave follows. With I2C, a slow device may also pause the clock for a short time [4]. With UART and CAN, every participant sets its own speed, and all of them have to match. In this example, APB2 runs at 72 MHz and APB1 at 36 MHz:

| | Register | Calculation | Result |
| --- | --- | --- | --- |
| USART1 | `USART_BRR` = `0x0271`, which is 625 | 72 MHz ÷ 625 | 115200 baud |
| SPI1 | `BR` = `010` in `SPI_CR1` | 72 MHz ÷ 8 | 9 MHz, which is 9 Mbit/s per direction |
| I2C1 | `I2C_CCR` = `0x801E`, which is fast mode and `CCR` = 30 | 36 MHz ÷ (3 × 30) | nominal 400 kHz [2] |
| CAN | `BRP` = 3 in `CAN_BTR`, which is divider 4, and 18 time quanta per bit | 36 MHz ÷ (4 × 18) | 500 kbit/s |

The register does not always hold the number from the calculation. For the divider 4, CAN gets a 3 [1]. For I2C, the 30 alone is not enough, because then the bit for fast mode is missing.

If the bus clock is wrong, the speed is wrong as well. When the baud rate is off, check the [clock configuration]({{< relref "clock-configuration" >}}) first.

## How Many Are There?

| | F103C6 | F103C8 | F103RB (Nucleo) |
| --- | ---: | ---: | ---: |
| USART | 2 | 3 | 3 |
| SPI | 1 | 2 | 2 |
| I2C | 1 | 2 | 2 |
| CAN | 1 | 1 | 1 |

*Values from [2] and [3].*

{{< admonition warning "CAN or USB, but not both at once" >}}
On the STM32F103, CAN and USB share a memory of 512 bytes. A program may contain both, but it must not use them at the same time [1]. Choosing other pins for CAN does not help.
{{< /admonition >}}

With other STM32 parts, a look at the data sheet pays off, too. The STM32F411 has no CAN at all [9]. The STM32C562 already comes with the successor, FDCAN [10].

# When Nothing Arrives

| | What you see | Common cause |
| --- | --- | --- |
| UART | nothing at all | TX connected to TX, GND missing |
| UART | wrong characters | wrong baud rate or bus clock |
| SPI | values shifted by one bit | wrong mode (CPOL, CPHA) |
| SPI | always `0x00` or `0xFF` | active-low CS stays high, MISO not connected |
| I2C | no ACK for the address, flag `AF` set | wrong address, `0x48` and `0x90` mixed up |
| I2C | lines do not go high | pull-ups missing |
| CAN | transmitter repeats forever | no second node to acknowledge |
| CAN | nothing but errors | transceiver or 120 Ω missing, different bit rates |

The second to last case surprises many people on their first attempt with CAN. A node alone on the bus never gets an ACK. It considers its own message faulty and, by default, sends it again and again. For practice, the F103 has a loop back mode in which it receives its own messages and ignores the missing ACK. Even there, it needs a matching filter to receive them [1].

# Try It Out

The bit pattern from Fig. 2 can be produced with a few lines. The code keeps sending an `S` over USART2 on pin PA2. It assumes that the F103 still runs at the 8 MHz it has after reset, so without a clock configuration of its own.

```c
#include "stm32f1xx.h"

int main(void)
{
    /* 1. Clocks for port A and USART2. */
    RCC->APB2ENR |= RCC_APB2ENR_IOPAEN;
    /* Alternative: RCC->APB2ENR |= (1U << 2); */
    RCC->APB1ENR |= RCC_APB1ENR_USART2EN;
    /* Alternative: RCC->APB1ENR |= (1U << 17); */

    /* 2. PA2 (TX): alternate function push-pull, 2 MHz. */
    uint32_t crl = GPIOA->CRL;
    crl &= ~(GPIO_CRL_CNF2 | GPIO_CRL_MODE2);
    /* Alternative: crl &= ~(0xFU << 8); */
    crl |= GPIO_CRL_CNF2_1 | GPIO_CRL_MODE2_1;
    /* Alternative: crl |= (0xAU << 8); */
    GPIOA->CRL = crl;

    /* 3. Speed: 8 MHz / 115200 = 69.4, rounded to 69. */
    USART2->BRR = 69U;

    /* 4. Switch on the USART and its transmitter. */
    USART2->CR1 = USART_CR1_UE | USART_CR1_TE;
    /* Alternative: USART2->CR1 = (1U << 13) | (1U << 3); */

    while (1) {
        /* 5. Wait for an empty data register, then send 0x53. */
        while ((USART2->SR & USART_SR_TXE) == 0U) {
            /* Alternative: (USART2->SR & (1U << 7)) == 0U */
        }
        USART2->DR = 'S';

        /* Short gap: separates the characters and helps
         * a late receiver to find the right start bit. */
        for (volatile uint32_t i = 0U; i < 10000U; i++) {
        }
    }
}
```

There is a reason for the short gap between the characters. If the `S` characters come without a gap and the receiver joins in the middle, it can mistake a data bit for the start bit. It then keeps reading a wrong character and notices no error.

On the NUCLEO-F103RB, PA2 is connected to the virtual COM port of the ST-Link by default [11]. A USB cable and a terminal program set to 115200 8N1 are enough. The Blue Pill also needs a USB-UART adapter: PA2 to RX, GND to GND.

The terminal should show a row of `S` characters. A logic analyzer on PA2 shows the pattern from Fig. 2. At exactly 8 MHz, the divider 69 gives about 115942 baud, which is 0.64% too fast. One bit takes 8.625 µs on paper. The measurement will differ a little, because the internal RC oscillator does not run at exactly 8 MHz either [2]. How much deviation is allowed depends on the receiver, which here is the adapter or the ST-Link.

{{< admonition tip "One more experiment" >}}
Change the `'S'` to a `'U'` and remove the loop with the gap. The `U` is `0x55`, or `0101 0101` in bits. Together with the start and stop bit, the line then changes with every bit. Two rising edges are two bit times apart, 17.25 µs on paper. This makes it easy to measure the baud rate. The missing gap does no harm here, because with the `U`, every falling edge works as a start bit.
{{< /admonition >}}

# In Short

- **UART** connects two partners without a shared clock. Both must be set to the same speed.
- **SPI** is the fastest and can transfer in both directions at the same time. In return, every device needs its own select line.
- **I2C** reaches many devices over two lines. Nothing works without pull-ups.
- **CAN** connects nodes with equal rights over long cables. The hardware takes care of checksum, acknowledge and repetition.
- The speed alone says little. The size of the frame counts as well.
- Inside the STM32, the sequence is always similar: clock, pins, speed, enable, transfer.

Part 2 is about UART and SPI at register level.

# Sources

1. ST: [RM0008, Rev 21](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf), pins pp. 166 to 168, CAN and USB p. 622, CAN loop back p. 659, CAN filters p. 662, CAN repetition p. 675, CAN divider p. 684, SPI lines p. 702, SPI modes pp. 704 and 705, SPI receive-only p. 708, SPI CRC p. 715, I2C PEC p. 770, UART frame pp. 790 and 791, baud rate deviation p. 800
2. ST: [DS5319, Rev 20, STM32F103x8/xB data sheet](https://www.st.com/resource/en/datasheet/stm32f103c8.pdf), number of interfaces p. 10, speeds p. 19, pin limits p. 37, internal oscillator p. 54, I2C at 400 kHz pp. 68 and 69
3. ST: [DocID15060, Rev 7, STM32F103x4/x6 data sheet](https://www.st.com/resource/en/datasheet/stm32f103c4.pdf), number of interfaces p. 11
4. NXP: [UM10204, Rev 7.0, I2C specification](https://www.pololu.com/file/0J435/UM10204.pdf) (copy hosted by Pololu), pull-ups p. 8, start and stop p. 9, ACK and NACK p. 10, address and paused clock p. 12, capacitance and rise time p. 44
5. Bosch: [CAN Specification 2.0](http://esd.cs.ucr.edu/webres/can20.pdf), priority and repetition pp. 9 and 10, frame pp. 12 to 16, ACK p. 16, gap p. 21, stuff bits p. 24 (pages of the PDF)
6. Texas Instruments: [SLOA101B, Introduction to the Controller Area Network](https://www.ti.com/lit/pdf/sloa101), voltages and termination p. 7
7. Texas Instruments: [SLLA270, CAN Physical Layer Requirements](https://www.ti.com/lit/pdf/slla270), cable lengths p. 5
8. Texas Instruments: [SLLA037A, Interface Circuits for TIA/EIA-232-F](https://www.ti.com/lit/pdf/slla037), voltages p. 8 of the PDF
9. ST: [STM32F411xC/xE data sheet](https://www.st.com/resource/en/datasheet/stm32f411ce.pdf), features p. 13
10. ST: [DS14927, Rev 2, STM32C562 data sheet](https://www.st.com/resource/en/datasheet/stm32c562ce.pdf), features p. 2
11. ST: [UM1724, Rev 17, STM32 Nucleo-64](https://www.st.com/resource/en/user_manual/um1724-stm32-nucleo64-boards-mb1136-stmicroelectronics.pdf), USART2 on the ST-Link p. 26
