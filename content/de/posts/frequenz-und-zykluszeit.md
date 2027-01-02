---
title: "Von MHz zu Nanosekunden: Frequenz und Zykluszeit"
date: 2026-12-17
draft: false
translationKey: "frequency-cycle-time"
params:
  # Internal number, matches the local folder with the sources. Not shown on the page.
  nr: "001"
description: "Frequenzen in Zykluszeiten umrechnen, mit Beispielen für den STM32F103: Flash, SysTick, Timer, UART und Zeitmessung."
tags: ["STM32F103", "Takt", "Grundlagen"]
categories: ["Takt und Zeit"]
math:
  enable: true
---

Der STM32F103 läuft mit bis zu 72 MHz. Wie lange dauert dann ein Takt, und wie viele Takte passen in 10 µs? Diese Umrechnung braucht man bei Timern, UART, Interrupts und jeder Laufzeitmessung.

<!--more-->

{{< admonition warning "Gilt für den STM32F103" >}}
Alle Werte und Register in diesem Beitrag beziehen sich auf den **STM32F103**. Die Formeln gelten überall, aber Taktgrenzen, Wartezyklen und Timer-Takte sind je nach Chip verschieden. Deshalb immer im passenden **Reference Manual (RM)** und **Datenblatt (DS)** des eigenen Chips nachsehen.
{{< /admonition >}}

# Grundlagen

## Einheiten und Zehnerpotenzen

Zwei Einheiten reichen: die Sekunde (s) für die Zeit und das Hertz (Hz) für die Frequenz. Ein Hertz ist ein Vorgang pro Sekunde, also 1 Hz = 1 s⁻¹ [1].

| Vorsatz | Zeichen | Faktor | Frequenz | Zeit |
| --- | --- | --- | --- | --- |
| Giga | G | 10⁹ | 1 GHz = 1 000 000 000 Hz | |
| Mega | M | 10⁶ | 1 MHz = 1 000 000 Hz | |
| Kilo | k | 10³ | 1 kHz = 1 000 Hz | |
| (keiner) | | 10⁰ | 1 Hz | 1 s |
| Milli | m | 10⁻³ | | 1 ms = 0,001 s |
| Mikro | µ | 10⁻⁶ | | 1 µs = 0,000 001 s |
| Nano | n | 10⁻⁹ | | 1 ns = 0,000 000 001 s |
| Piko | p | 10⁻¹² | | 1 ps = 0,000 000 000 001 s |

Groß- und Kleinschreibung zählt: `M` ist Mega, `m` ist Milli. Dazwischen liegt der Faktor 10⁹.

## Formeln

Die Zykluszeit T ist der Kehrwert der Frequenz f:

$$T = \frac{1}{f} \qquad f = \frac{1}{T}$$

Eine Dauer t und eine Anzahl Takte N hängen so zusammen:

$$t = \frac{N}{f} \qquad N = t \cdot f$$

Für 72 MHz:

$$T = \frac{1}{72 \cdot 10^{6} \text{ Hz}} \approx 13{,}89 \cdot 10^{-9} \text{ s} = 13{,}89 \text{ ns}$$

## Kopfrechnen und Takttabelle

Fürs Kopfrechnen heben sich die Zehnerpotenzen passend auf:

- **MHz und ns:** T in ns = 1000 / f in MHz
- **MHz und µs:** Takte = Zeit in µs × f in MHz

{{< admonition tip "Merksatz" >}}
Die Zahl vor MHz ist die Anzahl der Takte pro Mikrosekunde: Bei **72 MHz** sind **1 µs genau 72 Takte**.
{{< /admonition >}}

| Takt | Zykluszeit | Takte pro µs | Takte pro ms |
| --- | --- | --- | --- |
| 8 MHz | 125 ns | 8 | 8 000 |
| 16 MHz | 62,5 ns | 16 | 16 000 |
| 24 MHz | 41,67 ns | 24 | 24 000 |
| 48 MHz | 20,83 ns | 48 | 48 000 |
| 64 MHz | 15,63 ns | 64 | 64 000 |
| 72 MHz | 13,89 ns | 72 | 72 000 |

# Beispiele am STM32F103

Für die folgenden 72-MHz-Beispiele gilt SYSCLK = HCLK = PCLK2 = 72 MHz und PCLK1 = 36 MHz. Der APB1-Teiler steht auf 2, SysTick verwendet HCLK. Wie die Takte zusammenhängen, zeigt der Taktbaum im Datenblatt [5].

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

*Abb. 1 – Vereinfachter Taktbaum des STM32F103 für die folgenden Rechenbeispiele. Trotz eines APB1-Bustaktes von 36 MHz werden die zugehörigen Timer mit 72 MHz betrieben.*

## 10 µs in Takten

$$N = 10 \cdot 10^{-6} \text{ s} \cdot 72 \cdot 10^{6} \text{ Hz} = 720$$

Wie viele Maschinenbefehle in diese 720 Takte passen, hängt unter anderem von den Befehlen und den Speicherzugriffen ab.

Bei 8 MHz sind es nur 80 Takte. Der Rechenweg über die Takttabelle: 8 MHz sind 8 Takte pro µs, und 8 × 10 µs ergibt 80. Die Gegenprobe über die Zykluszeit von 125 ns:

$$N = \frac{10 \text{ µs}}{125 \text{ ns}} = \frac{10000 \text{ ns}}{125 \text{ ns}} = 80$$

## Taktbudget eines Interrupts

Kommt alle 10 µs ein Interrupt, muss seine gesamte Bearbeitung in diese 10 µs passen. Sonst steht der nächste schon an, bevor der erste fertig ist. Die Takte in dieser Zeit sind also das Budget. Einsprung und Rücksprung kosten laut Arm je 12 Takte, bei Speicher ohne Wartezyklen [4]:

| | 8 MHz | 72 MHz |
| --- | --- | --- |
| Takte in 10 µs | 80 | 720 |
| Einsprung in die ISR | −12 | −12 |
| Rücksprung | −12 | −12 |
| Rest für den eigenen Code | **56** | **696** |

Bei 72 MHz ist der Rest wegen der Flash-Wartezyklen in der Praxis etwas kleiner. Außerdem bleibt für das Hauptprogramm nur übrig, was die ISR nicht verbraucht: Braucht sie bei 8 MHz alle 56 Takte, steht das Hauptprogramm still.

## Flash-Wartezyklen

Bis einschließlich 24 MHz kommt der Flash ohne Wartezyklus (WS) aus. Über 24 MHz bis einschließlich 48 MHz ist ein Wartezyklus erforderlich, darüber bis 72 MHz sind es zwei [2]. Gerechnet wird mit einem Takt plus Wartezyklen:

| Takt | WS | 1 + WS | Rechenwert für (1 + WS) Takte |
| --- | --- | --- | --- |
| 24 MHz | 0 | 1 | 41,67 ns |
| 36 MHz | 1 | 2 | 55,56 ns |
| 48 MHz | 1 | 2 | 41,67 ns |
| 72 MHz | 2 | 3 | 41,67 ns |

An den drei oberen Grenzen 24, 48 und 72 MHz kommt dieselbe Zeit heraus. Eine Konstante sind die 41,67 ns aber nicht, das zeigt die Zeile mit 36 MHz. Der Flash wird mit höherem Takt nicht schneller, ein Zugriff kostet nur mehr Takte.

Wie lange die CPU bei einem einzelnen Befehl wartet, sagt die Tabelle nicht. Ein vorab geladener Befehl kann schon im Prefetch-Puffer liegen.

{{< admonition tip "Merksatz" >}}
**Dreifacher Takt heißt nicht automatisch dreifache Geschwindigkeit.**
{{< /admonition >}}

## SysTick mit 1 ms

Für eine Periode von N Takten gehört N − 1 in das Reload-Register [3]:

$$\text{LOAD} = 72 \cdot 10^{6} \text{ Hz} \cdot 10^{-3} \text{ s} - 1 = 71999$$

Das Register hat 24 Bit. Die längste Periode bei 72 MHz ist damit:

$$t_{max} = \frac{2^{24}}{72 \cdot 10^{6} \text{ Hz}} \approx 233 \text{ ms}$$

Bei 8 MHz sind es rund 2,1 s.

Das gilt mit `CLKSOURCE = 1`. Mit `CLKSOURCE = 0` zählt SysTick beim F103 nur mit HCLK/8, bei 72 MHz also mit 9 MHz [3]. Für 1 ms gehört dann `8999` in das Reload-Register, und die längste Periode beträgt rund 1,864 s.

## Timer mit Prescaler

Der Prescaler teilt den Timer-Takt durch PSC + 1 [2]. Ein intern getakteter, frei aufwärtszählender Timer läuft von 0 bis ARR, das sind ARR + 1 Schritte:

$$t = \frac{(PSC + 1) \cdot (ARR + 1)}{f_{TIM}}$$

Mit PSC = 71 zählt ein Timer bei 72 MHz im Takt von 1 µs. Mit ARR = 999 läuft er jede Millisekunde über:

$$t = \frac{72 \cdot 1000}{72 \cdot 10^{6} \text{ Hz}} = 1 \text{ ms}$$

{{< admonition warning "Falle: Timer-Takt an APB1" >}}
APB1 darf beim F103 höchstens 36 MHz haben. Steht der APB1-Teiler auf 2, bekommen TIM2 bis TIM4 trotzdem **72 MHz**, weil die Hardware den Timer-Takt dann verdoppelt [2].

Verdoppelt wird der jeweilige Bustakt: Bei APB-Teiler 1 gilt f_TIM = PCLK, sonst f_TIM = 2 × PCLK. Mit HCLK = 72 MHz und APB1-Teiler 4 bekommt TIM2 daher nur 36 MHz.
{{< /admonition >}}

## UART mit 115200 Baud

Ein Bit dauert:

$$t_{Bit} = \frac{1}{115200 \text{ s}^{-1}} \approx 8{,}68 \text{ µs}$$

Für USART1 zählt PCLK2. Bei 72 MHz sind das 72 000 000 / 115 200 = 625 Takte pro Bit.

Das Referenzhandbuch rechnet mit USARTDIV = 625 / 16 = 39,0625 [2], also 39 + 1/16. Die Mantisse 39 steht in BRR[15:4], der Bruchteil 1 in BRR[3:0]. Daraus folgt `(39 << 4) + 1` = 625 = `0x0271`. Ins Register kommt also genau die Anzahl der Takte pro Bit.

Im Format 8N1 hat ein Byte mit Start- und Stoppbit 10 Bit und dauert 86,8 µs. Bei HCLK = 72 MHz macht die CPU in dieser Zeit 6 250 Takte.

## Interrupt-Latenz

Für einen sofort bedienbaren Interrupt nennt Arm bei Zugriffen ohne Wartezyklen maximal 12 Kerntakte. Gezählt wird vom Anliegen der Interruptanforderung am Kern bis zum Beginn des ersten ISR-Befehls [4]:

| Takt | 12 Takte |
| --- | --- |
| 8 MHz | 1,5 µs |
| 72 MHz | 166,7 ns |

Bei 72 MHz hat der Flash zwei Wartezyklen, die 166,7 ns sind dort also ein Idealwert. Pauschal zwei Takte aufschlagen lässt sich aber nicht. Eine Maskierung oder eine laufende ISR höherer Priorität kann die Bedienung weiter verzögern.

Eine Messung mit dem Oszilloskop, von einer externen Flanke bis zum Umschalten eines GPIO in der ISR, ergibt mehr. Sie erfasst zusätzlich den Eingangspfad, die Befehle bis zum Schreibzugriff und die Ausgabe am Pin.

```mermaid
sequenceDiagram
    participant IN as Eingangspin
    participant EX as EXTI / NVIC
    participant CPU as Cortex-M3
    participant ISR as ISR-Code
    participant OUT as Ausgangspin

    IN->>EX: Externe Flanke
    EX->>CPU: Interrupt-<br/>anforderung
    rect rgba(37, 99, 235, 0.2)
        Note over CPU: Exception Entry
        CPU->>ISR: Erster ISR-Befehl
    end
    ISR->>ISR: Maschinen-<br/>befehle
    ISR->>OUT: GPIO-<br/>Schreibzugriff
    Note over IN,OUT: Gesamte mit dem Oszilloskop gemessene Zeit
```

*Abb. 2 – Die Interrupt-Latenz des Prozessorkerns ist nur ein Teil der mit dem Oszilloskop gemessenen Reaktionszeit. Die Darstellung ist nicht maßstäblich.*

# Umsetzung in C

## Zeiten umrechnen

`1000000000 / 72000000` ergibt in C 13, nicht 13,89. Wer mit den auf 13 ns abgeschnittenen Werten weiterrechnet, liegt 6,4 % daneben.

{{< admonition tip "Merksatz" >}}
**Erst multiplizieren, dann teilen**, und zwar mit 64 Bit.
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

`cycles_to_ns(720)` liefert 10000, also 10 µs. Den Vorteil der späten Division zeigen kleinere Werte: `cycles_to_ns(1)` ergibt 13, `cycles_to_ns(72)` aber genau 1000. Wer 72 Einzelwerte addiert, erhält nur 936 ns.

## Takte messen

Der Cortex-M3 im F103 hat einen Taktzähler, `DWT->CYCCNT`:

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

Das Ergebnis enthält auch den Funktionsaufruf und das Auslesen des Zählers. Eine leere Funktion, über denselben Aufrufweg gemessen, liefert eine Schätzung für diesen Aufwand. Bei kurzen Funktionen gehört dazu:

- **Disassembly prüfen:** Durch Inlining oder Link-Time-Optimierung kann ein leerer Aufruf ganz verschwinden.
- **Messung wiederholen:** Ein einzelner Wert sagt wenig.
- **Interrupts angeben:** Während einer ISR zählt der Zähler weiter.

Der Zähler hat 32 Bit und läuft bei 72 MHz nach 2³² / 72 000 000 ≈ 59,7 s über. Die Differenz stimmt trotzdem, solange zwischen beiden Ablesungen weniger als 2³² Takte liegen. Nach genau 2³² Takten steht der Zähler wieder auf dem Startwert, und die Differenz ergibt null.

Takte zählen mit `NOP` ist übrigens keine gute Idee: Der Prozessor darf ein `NOP` aus der Pipeline werfen, bevor es ausgeführt wird [3].

# Genauigkeit

Alle Rechnungen setzen voraus, dass die Frequenz stimmt.

## Interner Oszillator (HSI)

Der interne Oszillator (HSI) mit 8 MHz weicht laut Datenblatt bei 25 °C und 3,3 V um −1,1 % bis +1,8 % ab [5]. Bei +1,8 % geht eine Uhr nach einem Tag so viel vor:

$$86400 \text{ s} \cdot 0{,}018 \approx 1555 \text{ s} \approx 26 \text{ min}$$

Für eine blinkende LED ist das egal, für eine Uhr nicht.

## Messung am Nucleo-F103RB

Auf einem Nucleo-F103RB mit eingestellten 72 MHz wurde `CYCCNT` über den Debugger zweimal im Abstand von rund 0,6 s gelesen und mit der PC-Uhr verglichen. Der Kern lief dabei weiter. Fünf Messungen ergaben 71,93 bis 72,03 MHz, also höchstens 0,1 % Abweichung.

Das ist mit einem Kerntakt von etwa 72 MHz vereinbar. Die PC-Uhr wurde nur auf 1 ms genau abgelesen, das allein macht bei 0,6 s schon rund 0,17 % aus. Welcher Anteil der Abweichung auf die Taktquelle entfällt, bleibt daher offen. Je nach Bestückung des Boards ist das ein Quarz oder der 8-MHz-Ausgang (MCO) des ST-LINK [6].

# Quellen

1. BIPM: [The International System of Units (SI), 9. Auflage, V4.01](https://www.bipm.org/documents/20126/41483022/SI-Brochure-9-EN.pdf), Einheit Hertz und Tabelle der Vorsätze
2. ST: [RM0008, Rev 21](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf), Flash-Wartezyklen S. 58 und 60, Timer-Takt S. 94, Prescaler S. 419, Baudrate S. 798 und 799, USART_BRR S. 820
3. ST: [PM0056, Rev 7](https://www.st.com/resource/en/programming_manual/pm0056-stm32f10xxx20xxx21xxxl1xxxx-cortexm3-programming-manual-stmicroelectronics.pdf), NOP S. 102, SysTick S. 151 und 152
4. Arm: [Cortex-M3 Technical Reference Manual, DDI 0337H](https://documentation-service.arm.com/static/5e8e107f88295d1e18d34714), Abschnitt 3.9.1. Das Dokument beschreibt Revision r2p0, im F103 steckt r1p1.
5. ST: [DS5319, Rev 20, Datenblatt STM32F103x8/xB](https://www.st.com/resource/en/datasheet/stm32f103c8.pdf), Taktbaum S. 12, APB1-Grenze S. 38, HSI-Genauigkeit S. 54 (Tabelle 24)
6. ST: [UM1724, Rev 17, STM32 Nucleo-64 boards (MB1136)](https://www.st.com/resource/en/user_manual/um1724-stm32-nucleo64-boards-mb1136-stmicroelectronics.pdf), HSE-Taktquellen S. 25
