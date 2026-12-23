---
title: "STM32 Lab"
---

A site about STM32 and ARM microcontrollers with a focus on low-level development: registers instead of HAL, datasheet and reference manual instead of example code, a self-built toolchain instead of a ready-made IDE. It describes what happens under the surface, how I find it out – and which mistakes I make along the way. In addition there are general news and topics around STM32 and ARM.

**What will you find here?**

- Drivers and experiments built step by step on register level
- The toolchain in detail: compiler, linker, startup code, CMake, OpenOCD and GDB
- Measurements on the real chip, even when the result differs from the expectation
- News and context from the STM32 and ARM world: new chips, tools, ecosystem

This is what it looks like to blink an LED without HAL, using only the CMSIS register names (Bluepill, LED on PC13). The bitshift version is given as a comment:

```c
#include "stm32f1xx.h"

static void wait(void)
{
    /* The CPU is not bored. It just has no hobbies. */
    for (volatile uint32_t i = 0; i < 400000U; i++) {
        __NOP();
    }
}

int main(void)
{
    /* Wake up the GPIOC clock. A sleeping port ignores every register write. */
    RCC->APB2ENR |= RCC_APB2ENR_IOPCEN;                 /* Alternative: |= (1U << 4) */

    /* PC13 as output: push-pull, 2 MHz (MODE13 = 0b10, CNF13 = 0b00). */
    GPIOC->CRH &= ~(GPIO_CRH_MODE13 | GPIO_CRH_CNF13);  /* Alternative: &= ~(0xFU << 20) */
    GPIOC->CRH |= GPIO_CRH_MODE13_1;                    /* Alternative: |= (0x2U << 20) */

    for (;;) {
        /* LED on. It is low-active: 0 V means light. Yes, really. */
        GPIOC->BRR = GPIO_BRR_BR13;                     /* Alternative: = (1U << 13) */
        wait();

        /* LED off. */
        GPIOC->BSRR = GPIO_BSRR_BS13;                   /* Alternative: = (1U << 13) */
        wait();
    }
}
```
