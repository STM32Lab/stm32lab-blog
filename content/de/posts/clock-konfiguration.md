---
title: "Clock-Konfiguration: Warum die Wait States zuerst kommen"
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
description: "HSI, HSE, PLL, Ready-Flags, Wait States und Prefetch am STM32F103: was hinter der Reihenfolge steckt und was davon beim F411 und C562 gleich bleibt."
tags: ["STM32F103", "Takt", "RCC", "Flash", "Grundlagen"]
categories: ["Takt und Zeit"]
---

Nach dem Reset läuft der STM32F103 mit 8 MHz. Erlaubt sind 72 MHz. Dazwischen liegen nur wenige Registerzugriffe, aber ihre Reihenfolge ist nicht beliebig. Ausgerechnet der erste wichtige Schritt hat mit dem Takt scheinbar nichts zu tun:

```c
FLASH->ACR |= FLASH_ACR_LATENCY_1;
/* Alternative: FLASH->ACR |= (0x2U << 0); */
```

Diese Zeile macht den Chip nicht schneller. Sie sorgt dafür, dass er bei 72 MHz noch die richtigen Befehle liest.

Die Endung `_1` meint dabei das Bit mit der Nummer 1. Es hat den Wert 2, also **zwei** Wait States.

<!--more-->

{{< admonition warning "Gilt für den STM32F103" >}}
Register, Grenzwerte und Code beziehen sich auf den **STM32F103**. Das Prinzip gilt auch für andere Mikrocontroller, die Zahlen nicht. Deshalb immer im passenden **Reference Manual (RM)** und **Datenblatt (DS)** des eigenen Chips nachsehen.
{{< /admonition >}}

# Woher der Takt kommt

## HSI, HSE und PLL

Der Systemtakt heißt beim STM32 **SYSCLK**. Beim F103 kann er aus drei Quellen kommen:

| Quelle | Was ist das? | Stärke | Schwäche |
| --- | --- | --- | --- |
| **HSI** | interner RC-Oszillator, 8 MHz | sofort da, kein Bauteil nötig | weniger genau |
| **HSE** | externer Takt, meist ein Quarz mit 4 bis 16 MHz | sehr genau | braucht Bauteile und Anlaufzeit |
| **PLL** | vervielfacht HSI/2 oder HSE | hohe Frequenz | braucht eine Quelle und Zeit zum Einrasten |

Die PLL erzeugt also keinen Takt aus dem Nichts. Sie macht aus einem langsamen Takt einen schnellen, und ihre Genauigkeit übernimmt sie von der Quelle.

```mermaid
flowchart TD
    HSI["HSI<br/>8 MHz intern"]
    HSE["HSE<br/>8 MHz Quarz"]
    PLL["PLL<br/>x2 bis x16"]
    SW{"Umschalter<br/>SW"}
    SYS["SYSCLK<br/>max. 72 MHz"]
    CPU["CPU und Flash"]
    BUS["Busse und<br/>Peripherie"]

    HSI -->|"geteilt durch 2"| PLL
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

*Abb. 1 – Die drei Taktquellen des F103, vereinfacht. Die Vorteiler vor CPU und Bussen fehlen hier.*

## Welche Frequenz herauskommt

Mit einem 8-MHz-Quarz:

8 MHz × 9 = **72 MHz**

Mit dem HSI geht das nicht, denn er wird vor der PLL halbiert, und der größte Faktor ist 16:

8 MHz ÷ 2 × 16 = **64 MHz**

Wer die vollen 72 MHz braucht, kommt am HSE nicht vorbei [1].

{{< admonition tip "HSE ohne Quarz" >}}
Am HSE muss kein Quarz hängen. Auch ein anderer Baustein kann einen fertigen Takt an `OSC_IN` liefern. Auf vielen Nucleo-Boards übernimmt das der ST-Link.

Dann wird der **Bypass** gebraucht: erst `HSEBYP` setzen, solange der HSE aus ist, danach `HSEON` [1].
{{< /admonition >}}

## Welche Quelle wofür?

Das Datenblatt gibt für den ab Werk abgeglichenen HSI bei 25 °C eine Abweichung von −1,1 % bis +1,8 % an, zwischen −10 und 85 °C sind es −1,5 % bis +2,2 % [2]. Bei 8 MHz sind 2,2 % schon 176 kHz.

- Für eine blinkende LED ist das egal.
- Bei einer seriellen Schnittstelle zehrt es an der Toleranz.
- USB braucht beim F103 genau 48 MHz. Die entstehen aus 72 MHz ÷ 1,5, also über den HSE.
- Bei CAN hängt die nötige Genauigkeit auch vom Bit-Timing ab. Meist wird ein Quarz verwendet.

# Ready-Flags

## Einschalten heißt nicht bereit

Ein Oszillator braucht Zeit, bis er stabil schwingt. Das Einschalt-Bit ist sofort gesetzt, der Takt ist es nicht. Deshalb gibt es zu jeder Quelle zwei Bits: eines zum Einschalten und eines, mit dem die Hardware „bereit“ meldet.

| Quelle | Einschalten | Bereit | Dauer laut Datenblatt [2] |
| --- | --- | --- | --- |
| HSI | `HSION` | `HSIRDY` | 1 bis 2 µs |
| HSE | `HSEON` | `HSERDY` | typisch 2 ms |
| PLL | `PLLON` | `PLLRDY` | höchstens 200 µs |

Wie lang das für die CPU ist, zeigt eine kurze Rechnung bei 8 MHz:

2 ms × 8 MHz = **16 000 Takte**

So lange muss das Programm auf den Quarz warten. Die 2 ms sind ein typischer Wert und hängen stark vom Quarz ab.

## Der Umschalter hat eine eigene Rückmeldung

Mit den Bits `SW` wird eine Quelle **gewünscht**. Die Bits `SWS` zeigen, welche **wirklich läuft**. Der F103 schaltet erst um, wenn die gewünschte Quelle bereit ist [1].

Warum dann überhaupt auf die Ready-Flags warten? Weil das Programm sonst nicht weiß, woran es ist. Fehlt der Quarz, läuft der Chip einfach mit 8 MHz weiter. Alles, was am Systemtakt hängt und mit 72 MHz gerechnet wurde, ist dann neunmal zu langsam, und nirgends steht ein Fehler. Nicht betroffen sind Einheiten mit eigenem Takt, zum Beispiel der unabhängige Watchdog.

{{< admonition tip "Merksatz" >}}
Jedes Warten braucht eine **Grenze**. Ein defekter Quarz soll einen Fehler melden und nicht das Programm für immer anhalten.

Eine Schleife, die nur Abfragen zählt, verhindert das endlose Warten. Sie misst aber keine feste Zeit, denn ihre Dauer hängt vom Takt und vom Compiler ab.
{{< /admonition >}}

# Flash Wait States

## Der Flash ist langsamer als die CPU

Das Programm liegt im Flash, und die CPU holt sich dort ihre Befehle. Der Flash braucht für jeden Lesezugriff eine feste Zeit. Er wird nicht schneller, nur weil die CPU schneller läuft.

**Wait States** sind Takte, in denen auf den Flash gewartet wird. Der F103 verlangt [1]:

| SYSCLK | Wait States | Takte pro Lesezugriff | Zeit an der oberen Grenze |
| --- | --- | --- | --- |
| bis 24 MHz | 0 | 1 | 1 ÷ 24 MHz = 41,7 ns |
| über 24 bis 48 MHz | 1 | 2 | 2 ÷ 48 MHz = 41,7 ns |
| über 48 bis 72 MHz | 2 | 3 | 3 ÷ 72 MHz = 41,7 ns |

Die letzte Spalte ist ausgerechnet, nicht gemessen. Sie zeigt das Muster hinter der Tabelle: An jeder Grenze kommt dieselbe Zeit heraus. Wer die Tabelle einhält, gibt dem Flash also immer **mindestens rund 42 ns**. Wie Takt und Zeit zusammenhängen, steht im Beitrag [Von MHz zu Nanosekunden]({{< relref "frequenz-und-zykluszeit" >}}).

## Warum sie zuerst kommen

Angenommen, der Takt springt auf 72 MHz, und die Wait States stehen noch auf 0. Dann hat der Flash nur einen Takt Zeit:

1 ÷ 72 MHz = **13,9 ns** statt rund 42 ns

Die CPU übernimmt die Daten, bevor sie sicher gültig sind. Sie kann dann falsche Befehle ausführen. Das kann im HardFault enden, sporadische Fehler erzeugen oder auf dem Schreibtisch sogar zufällig funktionieren.

Nachträglich korrigieren lässt sich das nicht zuverlässig, denn auch der Befehl, der die Wait States setzt, kommt normalerweise aus dem Flash.

Umgekehrt ist es harmlos. Zwei Wait States bei 8 MHz kosten nur etwas Zeit.

{{< admonition warning "Die Regel" >}}
**Schneller werden:** erst die Wait States für den Zieltakt einstellen, dann den Takt erhöhen.

**Langsamer werden:** erst den Takt senken, dann die Wait States.

So hat der Flash zu jedem Zeitpunkt genug Zeit.
{{< /admonition >}}

Dieselbe Überlegung gilt für die Busse. APB1 darf höchstens 36 MHz bekommen und der ADC höchstens 14 MHz [1]. Auch diese Teiler gehören **vor** das Umschalten.

# Prefetch

## Was der Prefetch macht

Der Flash des F103 ist zwar langsam, liefert aber bei jedem Zugriff gleich 64 Bit, also 8 Byte. Das sind vier Befehle zu 16 Bit oder zwei zu 32 Bit.

Der **Prefetch** liest den nächsten Block schon, während die CPU noch den aktuellen abarbeitet. Dafür hat der F103 einen Puffer mit zwei solchen Blöcken [1].

Wie viel das bringt, zeigt ein einfaches Modell für 72 MHz mit 2 Wait States. Darin ist jeder Befehl 16 Bit groß und braucht einen Takt, der Code läuft ohne Sprünge, und niemand sonst liest aus dem Flash:

| | Rechnung | Takte für 4 Befehle |
| --- | --- | --- |
| Ohne Prefetch | 4 Takte Arbeit + 2 Takte warten | 6 |
| Mit Prefetch | 4 Takte Arbeit, das Lesen (3 Takte) läuft nebenher | 4 |

Das ist gerechnet und nicht gemessen. Die Wait States sind also nicht weg. Sie werden **versteckt**, solange der nächste Block rechtzeitig da ist.

Mit 32-Bit-Befehlen geht das Modell nicht mehr ganz auf: Ein Block enthält dann nur zwei Befehle, also Arbeit für zwei Takte, das Lesen dauert aber drei. In echtem Code brauchen manche Befehle auch mehr als einen Takt.

## Wann er hilft und wann nicht

| Situation | Hilft der Prefetch? | Grund |
| --- | --- | --- |
| Gerader Code, mindestens 1 Wait State | ja | der nächste Block wird wirklich gebraucht |
| 0 Wait States | kaum | es gibt keine Wartezeit zu verstecken |
| Viele Sprünge, kurze Schleifen | weniger | der vorausgelesene Block ist oft der falsche |
| Konstanten aus dem Flash | nein | er arbeitet beim F103 nur für Befehle [1] |
| Code im RAM | nein | der Flash wird dafür nicht gelesen |

## An oder aus?

Beim F103 ist der Prefetch nach dem Reset **schon an** [1]. Die einfache Antwort lautet: anlassen. Zwei Regeln stehen dazu im Reference Manual [1]:

- Umgeschaltet werden darf er nur, solange SYSCLK **unter 24 MHz** liegt und der AHB-Takt nicht geteilt wird. Auch das gehört also an den Anfang.
- Ist der AHB-Teiler nicht 1, **muss** er an sein.

{{< admonition tip "Nicht verwechseln" >}}
**Wait States** sind für die Richtigkeit da. Fehlen sie, liest die CPU möglicherweise Unsinn.

**Prefetch** ist für die Geschwindigkeit da. Er überdeckt Wartezeit, ersetzt aber keine Wait States. Mit einem AHB-Teiler ungleich 1 ist er beim F103 trotzdem Pflicht.
{{< /admonition >}}

# Alles zusammen: 72 MHz

## Die Reihenfolge

```mermaid
flowchart TD
    A["Start: HSI, 8 MHz"]
    B["Wait States<br/>und Prefetch"]
    C["Bus-Teiler<br/>APB1 und ADC"]
    D["HSE einschalten<br/>auf HSERDY warten"]
    E["PLL einstellen: x9<br/>auf PLLRDY warten"]
    F["SYSCLK umschalten<br/>auf SWS warten"]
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

*Abb. 2 – Grün macht den Chip bereit für das hohe Tempo, Grau bereitet die Quelle vor. Schneller wird er erst beim Umschalten in Blau.*

Streng vorgeschrieben ist nur ein Teil davon: Flash und Teiler müssen vor dem Umschalten stimmen, und die PLL lässt sich nur einstellen, solange sie aus ist [1]. Ob die Wait States vor oder nach dem Start des Quarzes gesetzt werden, ist egal. Ganz am Anfang können sie aber nicht vergessen werden.

## Der Code

Das Beispiel gilt für den Zustand direkt nach dem Reset und einen 8-MHz-Quarz. Es ist für einen einmaligen Aufruf gedacht:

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

Der letzte Schritt gehört zur Software: `SystemCoreClock` ist eine Variable aus der CMSIS-Systemdatei und merkt nicht von selbst, dass sich der Takt geändert hat [6]. Bleibt sie auf 8 MHz, stellt `SysTick_Config(SystemCoreClock / 1000U)` nur 8 000 Takte pro Millisekunde ein. Bei 72 MHz sind das:

8 000 ÷ 72 MHz ≈ **111 µs** statt 1 ms

Die Funktion misst den Takt nicht. Sie rechnet ihn aus den Registern und dem Wert `HSE_VALUE` aus, der zum Quarz passen muss.

## Wenn etwas schiefgeht

| Rückgabe | Welcher Takt läuft? |
| --- | --- |
| `CLOCK_ERR_HSE` | HSI mit 8 MHz |
| `CLOCK_ERR_PLL` | HSI mit 8 MHz, die PLL kann später noch einrasten |
| `CLOCK_ERR_SWITCH` | **unklar**, die Umschaltung ist angefordert, aber nicht bestätigt |

In allen drei Fällen bleiben die Teiler gesetzt. Mit dem HSI läuft APB1 dann nur mit 4 MHz. Das zählt zum Beispiel, wenn der Fehler über USART2 gemeldet werden soll.

Für einen sicheren Rückfall muss das Programm den HSI ausdrücklich auswählen und auf `SWS` warten. Die Wait States bleiben dabei, wie sie sind. Kommt auch diese Bestätigung nicht, sollte nichts starten, das einen bestimmten Takt braucht.

## Zum Ausprobieren

Nach erfolgreichem Umschalten lassen sich die Register mit GDB prüfen. Die Maske blendet die Bits aus, die hier keine Rolle spielen:

| Register | Erwartet | Bedeutung |
| --- | --- | --- |
| `FLASH_ACR` | `0x32` | Prefetch an, 2 Wait States |
| `RCC_CR` | `0x3030003` | HSI, HSE und PLL an und bereit |
| `RCC_CFGR` | `0x1d840a` | HSE × 9, APB1 ÷ 2, ADC ÷ 6, PLL aktiv |
| `SystemCoreClock` | 72000000 | berechneter Takt in Hz |

```gdb
p/x (*(unsigned int *)0x40022000 & 0x37)
p/x (*(unsigned int *)0x40021000 & 0x03030003)
p/x (*(unsigned int *)0x40021004 & 0x003fffff)
p/d SystemCoreClock
```

Die Werte bestätigen die Einstellung. Die echte Frequenz messen sie nicht.

# Die Brücke zu anderen STM32

## Gleiches Prinzip, andere Zahlen

Auch beim F411 und beim C562 hängen die Wait States am Takt:

| | F103 | F411 | C562 |
| --- | --- | --- | --- |
| Kern | Cortex-M3 | Cortex-M4 | Cortex-M33 |
| Höchster Takt | 72 MHz | 100 MHz | 144 MHz |
| Takt nach dem Reset | 8 MHz | 16 MHz | 48 MHz (HSI ÷ 3) |
| 0 Wait States bis | 24 MHz | 30 MHz* | 34 MHz |
| Wait States beim höchsten Takt | 2 | 3* | 4 |
| Wait States nach dem Reset | 0 | 0 | 7 |
| Gegen die Wartezeit | Prefetch | Prefetch und Cache | Prefetch und Cache |
| Davon nach dem Reset aktiv | Prefetch | nichts | nichts |
| Schneller Takt aus | PLL | PLL | HSI oder PSI |

*Mit Stern: bei 2,7 bis 3,6 V. Werte aus [1], [3], [4] und [5].*

## STM32F4: Die Spannung zählt mit

Beim F411 hängt die Zahl der Wait States auch von der **Versorgungsspannung** ab. Für 100 MHz reichen bei 3,3 V drei, unter 2,1 V sind es sechs [3]. Unter 2,1 V muss außerdem der Prefetch aus sein.

Auch die interne Spannung spielt mit. Über 84 MHz muss das Feld `VOS` im Register `PWR_CR` auf `11` stehen, nach dem Reset steht es eine Stufe niedriger. Ändern lässt es sich nur, solange die PLL aus ist [3].

Drei Dinge sind anders als beim F103:

- Der Prefetch ist nach dem Reset **aus** und wird mit `PRFTEN` eingeschaltet.
- Ein Zugriff liefert 128 Bit. Das reicht für vier 32-Bit-Befehle, und bei 3 Wait States dauert er vier Takte. Bei geradem Code geht die Rechnung also genau auf.
- Dazu kommt ein kleiner **Cache** für Befehle und einer für Daten. Er merkt sich schon gelesene Zeilen und hilft damit dort, wo der Prefetch schwach ist: bei Schleifen und Sprüngen.

Das Reference Manual empfiehlt zusätzlich, `FLASH_ACR` nach dem Schreiben zurückzulesen und erst dann den Takt umzuschalten [3].

## STM32C5: Schnell ohne klassische PLL

Beim C562 läuft der interne HSI mit 144 MHz. Nach dem Reset arbeitet der Chip mit einem Drittel davon, also 48 MHz. Der volle Takt ist damit auch ohne Quarz und ohne PLL erreichbar.

An die Stelle der PLL tritt der **PSI**, ein Oszillator mit wählbarer Frequenz. Als Referenz kann er zum Beispiel den HSE nutzen [5].

Der Flash braucht auch hier seine Zeit. Im Register `FLASH_ACR` gehören dafür zwei Felder zusammen. `WRHIGHFREQ` wird beim Programmieren des Flashs wichtig [5]:

| C562 | `LATENCY` | `WRHIGHFREQ` |
| --- | --- | --- |
| Nach dem Reset, 48 MHz | 7 | `10` |
| Empfohlen für 48 MHz | 1 | `00` |
| Empfohlen für 144 MHz | 4 | `10` |

Der Chip startet also mit einem sehr vorsichtigen Wert. Auf dem Weg von 48 auf 144 MHz dürfen die Wait States sogar **sinken**, von 7 auf 4. Entscheidend ist nicht, dass die Zahl steigt, sondern dass sie **vor dem Umschalten für den Zieltakt reicht**.

Gegen die Wartezeit hat der Chip einen Befehls-Cache mit 8 KB [4]. Cache und Prefetch sind nach dem Reset beide aus. Der Prefetch füllt hier den Cache schneller nach und darf nur an sein, wenn es mindestens einen Wait State gibt [5].

{{< admonition tip "Fünf Fragen für jeden neuen Chip" >}}
1. Mit welchem Takt startet er?
2. Welche Flash-Einstellung braucht der Zieltakt, und zählt die Spannung mit?
3. Sind Prefetch und Cache nach dem Reset an oder aus?
4. Welche Grenzen haben die Busse?
5. Welche Ready-Flags gibt es, und woran ist das Umschalten zu erkennen?
{{< /admonition >}}

# Typische Fehler

| Fehler | Was man sieht |
| --- | --- |
| Wait States vergessen oder zu spät gesetzt | HardFault oder sporadische Fehler nach dem Umschalten |
| APB1-Teiler vergessen | APB1 läuft mit 72 statt 36 MHz und damit außerhalb der Vorgabe |
| Warten ohne Grenze | das Programm hängt, wenn der Quarz fehlt |
| PLL im laufenden Betrieb geändert | die neuen Werte werden nicht übernommen |
| `SystemCoreClock` nicht aktualisiert | Baudrate und Wartezeiten stimmen nicht |
| Beim Verlangsamen Wait States zuerst gesenkt | kurzzeitig zu wenig Zeit für den Flash |

# Kurz zusammengefasst

- HSI ist sofort da, HSE ist genau, die PLL macht schnell.
- Ein- und Umschalten sind Wünsche. Erst `HSERDY`, `PLLRDY` und `SWS` bestätigen sie.
- Wait States geben dem Flash genug Zeit, beim F103 rechnerisch mindestens rund 42 ns pro Zugriff.
- Vor dem Hochschalten müssen sie für den Zieltakt reichen. Beim Herunterschalten kommen sie zuletzt.
- Prefetch versteckt Wartezeit bei geradem Code. Er ersetzt keine Wait States.
- Andere STM32 haben andere Zahlen und zusätzliche Caches. Die Fragen bleiben dieselben.

Warum ein Chip überhaupt eingerichtet werden muss, steht im Beitrag [Warum muss ein Mikrocontroller initialisiert werden?]({{< relref "warum-initialisieren" >}}).

# Quellen

1. ST: [RM0008, Rev 21](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf), Wait States und Prefetch S. 58 bis 60, Taktbaum und Busgrenzen S. 93, HSE, Bypass, HSI und PLL S. 95 und 96, Umschalten des Systemtakts S. 97, RCC_CR und RCC_CFGR S. 99 bis 103, Takt des Watchdogs S. 494
2. ST: [DS5319, Rev 20, Datenblatt STM32F103x8/xB](https://www.st.com/resource/en/datasheet/stm32f103c8.pdf), HSE-Anlaufzeit S. 52, HSI-Genauigkeit und -Anlaufzeit S. 54, PLL S. 56 (Tabelle 27)
3. ST: [RM0383, Rev 4, STM32F411](https://www.st.com/resource/en/reference_manual/rm0383-stm32f411xce-advanced-armbased-32bit-mcus-stmicroelectronics.pdf), Wait States S. 45 (Tabelle 5), Umschaltreihenfolge und Prefetch S. 45 bis 47, Cache S. 48, FLASH_ACR S. 59, VOS S. 45, 72 und 86
4. ST: [DS14927, Rev 2, Datenblatt STM32C562](https://www.st.com/resource/en/datasheet/stm32c562ce.pdf), Befehls-Cache S. 1 und 8, Taktquellen S. 13
5. ST: [RM0522, Rev 1, STM32C5](https://www.st.com/resource/en/reference_manual/rm0522-stm32c5-series-armbased-32bit-mcus-stmicroelectronics.pdf), Prefetch S. 131, Wait States und `WRHIGHFREQ` S. 132 (Tabelle 20) und S. 135, FLASH_ACR S. 174, Cache nach dem Reset S. 209, Systemtakt nach dem Reset S. 254, HSE als PSI-Referenz S. 256
6. ST: [CMSIS-Systemdatei für den STM32F1, Version 4.3.5](https://github.com/STMicroelectronics/cmsis-device-f1/blob/v4.3.5/Source/Templates/system_stm32f1xx.c), `SystemCoreClockUpdate()`
