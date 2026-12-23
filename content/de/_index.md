---
title: "STM32 Lab"
---

Eine Seite zu STM32 und ARM-Mikrocontrollern mit Schwerpunkt auf Low-Level-Entwicklung: Register statt HAL, Datenblatt und Referenzhandbuch statt Beispielcode, eine selbst aufgebaute Werkzeugkette statt einer fertigen IDE. Beschrieben wird, was unter der Oberfläche passiert, wie ich es ermittle – und welche Fehler mir dabei unterlaufen. Dazu kommen allgemeine Neuigkeiten und Themen rund um STM32 und ARM.

**Was findest du hier?**

- Schrittweise aufgebaute Treiber und Experimente auf Registerebene
- Die Werkzeugkette im Detail: Compiler, Linker, Startup-Code, CMake, OpenOCD und GDB
- Messungen am realen Chip, auch wenn das Ergebnis von der Erwartung abweicht
- Neuigkeiten und Einordnungen aus der STM32- und ARM-Welt: neue Chips, Werkzeuge, Ökosystem

So sieht das aus, wenn man eine LED ohne HAL zum Blinken bringt, nur mit den Registernamen aus CMSIS (Bluepill, LED an PC13). Dazu steht die Bitshift-Variante als Kommentar:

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
