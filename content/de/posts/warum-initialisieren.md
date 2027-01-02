---
title: "Warum muss ein Mikrocontroller initialisiert werden?"
date: 2026-12-26
draft: false
translationKey: "why-initialize"
params:
  # Internal number, matches the local folder with the sources. Not shown on the page.
  nr: "003"
description: "Was nach dem Reset im STM32F103 eingestellt ist, warum ein Port erst einen Takt braucht, wie ein Pin zum Ausgang wird und was Arduino davon abnimmt."
tags: ["STM32F103", "GPIO", "Takt", "Arduino", "Grundlagen"]
categories: ["Einstieg"]
---

Mit Arduino reichen zwei Zeilen, und die LED leuchtet. Wer am STM32F103 direkt in das passende Register schreibt, sieht dagegen erst einmal nichts:

```c
GPIOC->BSRR = GPIO_BSRR_BR13;
/* Alternative: GPIOC->BSRR = (1U << 29); */
```

Die Zeile ist richtig. Der Chip ist nur noch nicht vorbereitet: Der Port hat keinen Takt, und der Pin ist kein Ausgang.

<!--more-->

{{< admonition warning "Gilt für den STM32F103" >}}
Register, Adressen und Werte beziehen sich auf den **STM32F103**. Das Prinzip ist bei anderen Mikrocontrollern ähnlich, die Details sind verschieden. Deshalb immer im passenden **Reference Manual (RM)** und **Datenblatt (DS)** des eigenen Chips nachsehen.
{{< /admonition >}}

# Grundlagen

## Was heißt initialisieren?

Ein Mikrocontroller ist ein Universalbaustein. Derselbe Pin kann ein Eingang, ein Ausgang oder der Anschluss einer seriellen Schnittstelle sein. Der Hersteller weiß nicht, was außen angeschlossen ist, also startet der Chip in einem vorsichtigen Grundzustand.

Initialisieren heißt, aus diesem Grundzustand den Zustand zu machen, den das Programm braucht. Damit PC13 die LED steuern kann, braucht Port C einen **Takt**, und PC13 muss als **Ausgang** arbeiten. Soll die LED beim Umschalten zunächst aus bleiben, wird vorher noch der **Startpegel** festgelegt.

{{< admonition tip "Merksatz" >}}
Nach dem Reset ist der Chip nicht kaputt und nicht leer. Er ist **vorsichtig eingestellt**: fast alles aus, die meisten Pins als Eingang.
{{< /admonition >}}

## Vom Reset bis zur LED

```mermaid
flowchart TD
    R["Reset"]
    V["Stackpointer und<br/>Startadresse laden"]
    S["Startup-Code<br/>Variablen vorbereiten"]
    M["main() beginnt"]
    C["Takt für Port C<br/>einschalten"]
    P["Ausgang aktivieren<br/>LED bleibt aus"]
    D["PC13 auf High<br/>vorladen"]
    L["LED einschalten"]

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

*Abb. 1 – Der Weg vom Reset bis zur leuchtenden LED. Orange erledigt die Hardware, Grau der Startup-Code, Grün ist die Initialisierung, um die es hier geht.*

Vor `main()` ist also schon etwas passiert. Der Prozessor lädt den Stackpointer von Adresse `0x00000000` und die Startadresse von `0x00000004` [1]. Danach bereitet der Startup-Code die globalen Variablen vor und ruft `main()` auf. Je nach Projekt kann bereits vor `main()` die Systemtaktkonfiguration erfolgen. Die Initialisierung der anwendungsspezifischen Peripherie übernimmt üblicherweise das eigene Programm. Der Startup-Code bekommt einen eigenen Beitrag.

Das Vorladen auf High wirkt nicht sofort. Solange PC13 ein Eingang ist, ändert der Schreibzugriff nur das gespeicherte Ausgangsbit. Erst wenn der Pin zum Ausgang wird, liegt dieser Pegel wirklich an.

# Der Reset-Zustand

Im Reference Manual steht bei jedem Register ein **Reset value**. Das ist der Inhalt direkt nach dem Reset. Für die LED sind diese Werte wichtig:

| Was | Nach dem Reset | Bedeutung |
| --- | --- | --- |
| Systemtakt | HSI | interner Oszillator mit 8 MHz [2] |
| `RCC->APB2ENR` | `0x00000000` | alle Takte an diesem Bus aus, auch für die GPIO-Ports [2] |
| `GPIOC->CRH` | `0x44444444` | PC8 bis PC15 sind Eingänge ohne Pull-up oder Pull-down [2] |
| `GPIOC->ODR` | `0x00000000` | `ODR13` ist 0, als Push-Pull-Ausgang würde PC13 damit Low treiben [2] |

Warum gerade Eingänge? Ein Eingang treibt nichts. Wäre ein Pin sofort ein Ausgang auf High und außen zieht ein anderer Baustein die Leitung auf Low, arbeiten beide gegeneinander. Als Eingang kann das nicht passieren.

Eine Ausnahme gibt es: Die Debug-Pins PA13, PA14, PA15 und PB4 haben nach dem Reset einen Pull-up oder Pull-down [2]. Sie gehören zunächst zur Debug-Schnittstelle, damit ein Debugger wie der ST-Link den Chip ohne Vorbereitung im Programm erreicht.

Ob beim Eintritt in `main()` noch die 8 MHz gelten, hängt vom Startup-Code des Projekts ab. Manche Projekte stellen den Takt schon vorher um. Für eine LED reichen 8 MHz völlig aus. Wie der Chip auf 72 MHz kommt, ist ein Thema für sich. Was Takte und Zykluszeiten bedeuten, steht im Beitrag [Von MHz zu Nanosekunden]({{< relref "frequenz-und-zykluszeit" >}}).

# Clock-Gating

## Warum der Takt aus ist

Digitale Schaltungen brauchen einen Takt, um zu arbeiten. Jeder Takt kostet aber Strom, auch wenn die Schaltung gerade nichts Sinnvolles tut. Deshalb hat fast jede Peripherie im STM32 einen eigenen Schalter für ihren Takt. Das nennt sich **Clock-Gating**. Nach dem Reset sind bis auf SRAM und Flash-Schnittstelle alle diese Schalter aus [2].

```mermaid
flowchart LR
    T["APB2-Takt"]
    G1["IOPAEN = 0<br/>Schalter aus"]
    G2["IOPCEN = 1<br/>Schalter an"]
    A["GPIOA<br/>ohne Takt"]
    C["GPIOC<br/>arbeitet"]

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

*Abb. 2 – Jeder Port hat im Register `RCC->APB2ENR` ein eigenes Bit. Hier ist nur Port C eingeschaltet.*

Wie viel das spart, steht im Datenblatt: Der typische Zusatzstrom für Port C beträgt 6,53 µA pro MHz [3]. Bei 72 MHz APB2-Takt sind das:

6,53 µA/MHz × 72 MHz ≈ 470 µA = 0,47 mA

Der Strom durch die LED kommt noch dazu. Für ein Gerät am Netzteil ist das egal. In einem Gerät mit Batterie zählt es, vor allem wenn viele Einheiten unnötig mitlaufen.

## Was ohne Takt passiert

Es gibt keine Fehlermeldung. Das Programm läuft weiter, nur der Port reagiert nicht. Beim Lesen liefern die Register laut Reference Manual womöglich nicht ihren echten Inhalt, sondern immer `0x0` [2].

{{< admonition warning "Merksatz" >}}
**Erst der Takt, dann die Register.** Reagiert eine Peripherie überhaupt nicht, ist ein vergessenes Takt-Bit der erste Verdacht.
{{< /admonition >}}

# GPIO-Konfiguration

## Vier Bits pro Pin

Der F103 stellt jeden Pin mit vier Bits ein: zwei Bits `MODE` und zwei Bits `CNF`. Für Pin 0 bis 7 stehen sie im Register `CRL`, für Pin 8 bis 15 in `CRH`.

`MODE` legt fest, ob der Pin ein Ausgang ist und wie schnell [2]:

| `MODE` | Bedeutung |
| --- | --- |
| `00` | Eingang (nach dem Reset) |
| `10` | Ausgang, maximal 2 MHz |
| `01` | Ausgang, maximal 10 MHz |
| `11` | Ausgang, maximal 50 MHz |

`CNF` hat je nach Richtung eine andere Bedeutung [2]:

| `CNF` | Als Eingang | Als Ausgang |
| --- | --- | --- |
| `00` | analog | Push-Pull |
| `01` | floating (nach dem Reset) | Open-Drain |
| `10` | mit Pull-up oder Pull-down | Peripherie, Push-Pull |
| `11` | reserviert | Peripherie, Open-Drain |

- **Push-Pull** treibt die Leitung aktiv auf High und auf Low. Das passt für die meisten Ausgänge.
- **Open-Drain** zieht nur auf Low. Für High braucht es einen Widerstand nach oben, so wie bei I2C.
- **Pull-up und Pull-down** geben einem Eingang einen festen Pegel, solange außen nichts anliegt, zum Beispiel bei einem offenen Taster. Welcher von beiden aktiv ist, wählt beim F103 das passende Bit in `ODR`: 1 für Pull-up, 0 für Pull-down.

## Was bedeuten 2, 10 und 50 MHz?

Die Angabe ist nicht die Frequenz, mit der der Pin schaltet. Sie sagt, für welche Frequenz die Ausgangsstufe ausgelegt ist, und damit, wie **steil die Flanken** sind [3]:

| Einstellung | Flanke dauert höchstens |
| --- | --- |
| 2 MHz | 125 ns |
| 10 MHz | 25 ns |
| 50 MHz | 5 ns |

*Die Werte gelten bei 50 pF Last, bei 50 MHz für 30 pF und mindestens 2,7 V.*

Wie sich die drei Einstellungen in der Praxis verhalten, zeigt eine eigene Messreihe am STM32F103C6 [5]. Gemessen wurde an PB1, bei Taktfrequenzen von 8 bis 72 MHz. Oszilloskopdaten, Firmware und Auswertung sind frei verfügbar.

Steile Flanken braucht nur, wer schnelle Signale ausgibt. Sonst bringen sie eher Störungen. Eine sinnvolle Regel ist: so langsam wie möglich, so schnell wie nötig. Für eine LED reichen 2 MHz.

{{< admonition warning "PC13 ist ein besonderer Pin" >}}
Für PC13, PC14 und PC15 erlaubt das Datenblatt höchstens **2 MHz**, **30 pF** Last und **3 mA**. Die 50 pF aus der Tabelle oben sind hier also schon zu viel. Als Stromquelle für eine LED dürfen diese Pins nicht dienen [3].

Die LED der Bluepill passt dazu: Der Strom fließt von 3,3 V über Vorwiderstand und LED in den Pin hinein, wenn PC13 auf Low liegt. Ob er unter 3 mA bleibt, hängt vom Vorwiderstand und der LED ab.
{{< /admonition >}}

## PC13 Schritt für Schritt

Pin 13 steht in `CRH`. Dieses Register beginnt bei Pin 8, und jeder Pin belegt vier Bits:

(13 − 8) × 4 = 20

Die Einstellung für PC13 liegt also in den Bits 20 bis 23. Gesucht ist Ausgang, Push-Pull, 2 MHz: `CNF = 00` und `MODE = 10`, zusammen `0010` oder `0x2`.

| | `CRH` | PC13 |
| --- | --- | --- |
| Nach dem Reset | `0x44444444` | `0100`: Eingang, floating |
| Nach der Einstellung | `0x44244444` | `0010`: Ausgang, Push-Pull, 2 MHz |

Nur eine Stelle ändert sich. Die anderen sieben Pins bleiben, wie sie sind.

# Arduino vs. Bare Metal

Streng genommen heißt Bare Metal nur: ohne Betriebssystem. Auch ein Arduino-Sketch kann so laufen. Gemeint ist hier der Vergleich zwischen dem Arduino-Framework und dem direkten Registerzugriff.

## Dieselbe Aufgabe

Mit Arduino:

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

Direkt auf den Registern:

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

Am Ende leuchtet in beiden Fällen dieselbe LED. Die Schritte 1 und 3 sind bei Arduino nicht verschwunden, sie stecken in `pinMode()`.

Einen Unterschied gibt es beim Startpegel. Der Sketch legt vor `pinMode()` keinen fest, und der Core lässt `ODR` bei `OUTPUT` unverändert [4]. Nach einem Reset steht dort 0, also geht die LED schon bei `pinMode()` an und nicht erst bei `digitalWrite()`.

{{< admonition tip "Zum Ausprobieren" >}}
1. Im Registerbeispiel die Zeile aus Schritt 4 auskommentieren. Nach einem Reset bleibt die LED aus, denn der Ausgang startet auf High.
2. Zusätzlich die Zeile aus Schritt 2 auskommentieren. Jetzt leuchtet die LED, obwohl keine Zeile sie einschaltet.
{{< /admonition >}}

## Was Arduino abnimmt

Im Arduino-Core für STM32 lässt sich nachlesen, was im Hintergrund passiert [4]:

| Aufgabe | Arduino | Direkt im Register |
| --- | --- | --- |
| Systemtakt | vor `setup()` eingestellt, auf der Bluepill 72 MHz | 8 MHz, bis ihn der eigene Code ändert |
| Takt für den Port | in `pinMode()` | `RCC->APB2ENR` |
| Eingang oder Ausgang | `INPUT`, `OUTPUT` | `MODE` |
| Push-Pull, Open-Drain | `OUTPUT` bedeutet Push-Pull | `CNF` |
| Pull-up, Pull-down | `INPUT_PULLUP`, `INPUT_PULLDOWN` | `CNF` und `ODR` |
| Geschwindigkeit | nicht wählbar, der Core landet bei 10 MHz | 2, 10 oder 50 MHz über `MODE` |

Die letzte Zeile zeigt den Haken: `pinMode()` hat keinen Parameter für die Geschwindigkeit. Was am Ende im Register steht, zeigt der Quellcode von Version 2.12.0 [4]. Für PC13 laufen dort diese Aufrufe nacheinander:

| Aufruf in `pinMode()` | Feld von PC13 | Bedeutung |
| --- | --- | --- |
| nach dem Reset | `0100` | Eingang, floating |
| `LL_GPIO_SetPinSpeed()` | `0111` | 50 MHz, noch Open-Drain |
| `LL_GPIO_SetPinMode()` | `0001` | 10 MHz, Push-Pull |

Der Core setzt also zuerst 50 MHz und überschreibt sie gleich wieder, weil beim F103 Richtung und Geschwindigkeit in denselben Bits stehen. Übrig bleiben 10 MHz. Für PC13 sieht das Datenblatt höchstens 2 MHz vor. Langsames Blinken ändert daran nichts, denn die Stufe bestimmt die Flanken und nicht die Blinkfrequenz.

{{< admonition tip "Das heißt" >}}
Arduino spart die Initialisierung nicht ein, es **übernimmt sie mit Standardwerten**. Das ist bequem und oft völlig in Ordnung. Wer direkt auf die Register zugreift, wählt diese Werte selbst und muss wissen, warum.
{{< /admonition >}}

Mehr zu diesem Tausch steht im Beitrag [Was ist Low-Level?]({{< relref "was-ist-low-level" >}}).

# Reihenfolge und typische Fehler

Für einen GPIO-Ausgang hat sich diese Reihenfolge bewährt:

1. **Takt** einschalten
2. **Startwert** festlegen
3. **Betriebsart** einstellen
4. **Benutzen**

Bei anderer Peripherie kommt der Takt ebenfalls zuerst. Die weiteren Schritte gibt dort das Reference Manual vor.

Schritt 2 wird gern vergessen. `ODR` steht nach dem Reset auf 0. Wird PC13 ohne Startwert zum Ausgang, liegt er sofort auf Low, und die LED geht schon beim Einstellen an. Bei einer LED ist das harmlos, bei einem Relais oder Motor nicht.

| Fehler | Was man sieht |
| --- | --- |
| Takt vergessen | nichts passiert, keine Fehlermeldung |
| Takt für den falschen Port | nichts passiert, obwohl eine Takt-Zeile da ist |
| `CRL` statt `CRH` | ein anderer Pin wird eingestellt, bei PC13 wäre es PC5 |
| Bits nur gesetzt, vorher nicht gelöscht | alte Einstellung mischt sich ein, aus `0100` und `0010` wird `0110`: Open-Drain |
| Low-aktive LED übersehen | die LED leuchtet genau verkehrt herum |

# Kurz zusammengefasst

- Nach dem Reset läuft der F103 zunächst mit 8 MHz, fast alle Peripherietakte sind aus, die meisten Pins sind Eingänge.
- Ohne Takt reagiert ein Port nicht, und es gibt keine Fehlermeldung.
- Vier Bits pro Pin legen Richtung, Art und Geschwindigkeit fest.
- Der Startpegel gehört vor das Umschalten auf Ausgang.
- Arduino macht Takt und Pin-Einstellung ebenfalls, nur unsichtbar und mit Standardwerten.

# Quellen

1. ST: [PM0056, Rev 7](https://www.st.com/resource/en/programming_manual/pm0056-stm32f10xxx20xxx21xxxl1xxxx-cortexm3-programming-manual-stmicroelectronics.pdf), Stackpointer und Program Counter nach dem Reset S. 15
2. ST: [RM0008, Rev 21](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf), Takte nach dem Reset S. 49, Clock-Gating S. 73, HSI als Systemtakt S. 97, Lesen ohne Takt und RCC_APB2ENR S. 112 bis 114, GPIO nach dem Reset und Tabellen 20 und 21 S. 161, GPIOx_CRL und GPIOx_CRH S. 171 und 172, GPIOx_ODR und GPIOx_BSRR S. 173, Debug-Schnittstelle nach dem Reset S. 184
3. ST: [DS5319, Rev 20, Datenblatt STM32F103x8/xB](https://www.st.com/resource/en/datasheet/stm32f103c8.pdf), Grenzen von PC13 bis PC15 S. 33 und 64, Stromaufnahme der Peripherie S. 49 und 50 (Tabelle 19), Flankenzeiten S. 65 (Tabelle 38)
4. STM32duino: [Arduino Core STM32, Version 2.12.0](https://github.com/stm32duino/Arduino_Core_STM32/tree/2.12.0), [`pinMode()`](https://github.com/stm32duino/Arduino_Core_STM32/blob/2.12.0/cores/arduino/wiring_digital.c), [`pin_function()`](https://github.com/stm32duino/Arduino_Core_STM32/blob/2.12.0/libraries/SrcWrapper/src/stm32/pinmap.c), [LL-Funktionen](https://github.com/stm32duino/Arduino_Core_STM32/blob/2.12.0/system/Drivers/STM32F1xx_HAL_Driver/Inc/stm32f1xx_ll_gpio.h), [Takt der Bluepill](https://github.com/stm32duino/Arduino_Core_STM32/blob/2.12.0/variants/STM32F1xx/F103C8T_F103CB%28T-U%29/variant_PILL_F103Cx.cpp)
5. Pavel Pys: [Experimental Characterization of GPIO Switching](https://doi.org/10.5281/zenodo.22958959), Zenodo 2026, Datensatz und Bericht, CC BY 4.0
