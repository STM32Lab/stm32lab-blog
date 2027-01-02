---
title: "Nucleo vs. Blue Pill: Wie verlässlich sind die Messwerte?"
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
description: "Was Nucleo-F103RB und Blue Pill unterscheidet, wie sich C6 und C8 unterscheiden, woran ein Clone zu erkennen ist und warum ein sicheres Original auf den Tisch gehört."
tags: ["STM32F103", "Nucleo", "Blue Pill", "Hardware", "Grundlagen"]
categories: ["Einstieg"]
---

Eine Funktion braucht auf dem Nucleo 13,89 µs, auf der Blue Pill 14,10 µs. Beide Controller sollen mit 72 MHz laufen. Liegt der Unterschied am Takt, am Chip oder an der Messung?

Das Nucleo kommt von ST und hat ein Handbuch. Bei der Blue Pill ist oft nicht einmal klar, wer sie gebaut hat und welcher Chip wirklich darauf sitzt. Zum Lernen reichen beide. Sobald aber gemessen wird, lohnt sich ein genauer Blick auf die Hardware.

<!--more-->

{{< admonition warning "Gilt für den STM32F103" >}}
Verglichen werden das **NUCLEO-F103RB** und die **Blue Pill** mit STM32F103C6 oder C8. Blue Pills gibt es in vielen Varianten. Die Angaben zur Platine müssen deshalb nicht auf jedes Exemplar zutreffen. Für den Chip gelten immer das passende **Reference Manual (RM)** und **Datenblatt (DS)**.
{{< /admonition >}}

# Die beiden Boards

## Was steckt auf den Boards?

| | NUCLEO-F103RB | Blue Pill |
| --- | --- | --- |
| Hersteller | STMicroelectronics | meist unbekannt [2] |
| Chip | STM32F103RBT6 [1] | laut Aufdruck C6 oder C8 |
| Gehäuse und GPIOs des Chips | 64 Pins, 51 GPIOs [3] | 48 Pins, 37 GPIOs [3][4] |
| Debugger | ST-Link ist auf dem Board | externer SWD-Debugger nötig |
| 8-MHz-Takt | vom ST-Link (ab Revision C-02) [1] | meist ein 8-MHz-Quarz [2] |
| LED | PA5, leuchtet bei High [1] | PC13, leuchtet bei Low [2] |
| Taster | PC13 und Reset [1] | nur Reset [2] |
| Serielle Schnittstelle zum PC | über den ST-Link, USART2 [1] | meist USB-UART-Adapter nötig |
| Strom des Chips messen | Jumper JP6 [1] | nicht vorgesehen |
| Schaltplan und Handbuch | von ST | nur von der Community |

Die Blue Pill ist klein, günstig und passt auf ein Steckbrett. Das Nucleo ist größer, dafür ist alles dabei: ein USB-Kabel reicht zum Flashen, Debuggen und für die serielle Ausgabe.

{{< admonition warning "PC13 ist nicht gleich PC13" >}}
Auf der Blue Pill hängt an PC13 die **LED**, auf dem Nucleo der **Taster**. Ein Blinkprogramm für die Blue Pill macht auf dem Nucleo also den Tasterpin zum Ausgang. Für die LED des Nucleo muss es PA5 verwenden und die Logik umkehren: High schaltet ein.
{{< /admonition >}}

## Schwachstellen der Blue Pill

- **USB:** Am Pin D+ gehört ein Widerstand mit 1,5 kΩ. Auf manchen Boards sitzen dort 10 kΩ oder 4,7 kΩ [2]. Manche PCs erkennen das Board dann nicht.
- **5 V:** Die 5-V-Pins sind direkt mit der USB-Buchse verbunden, ohne Schutz [2]. USB und ein externes 5-V-Netzteil gehören deshalb nie gleichzeitig angeschlossen.
- **Reset:** Der Debug-Anschluss hat nur vier Pins: 3,3 V, SWDIO, SWCLK und GND [2]. Soll der Debugger auch den Reset steuern, muss zusätzlich NRST verbunden werden. Zur Not hilft die Reset-Taste von Hand.

Das Verbinden bei gehaltenem Reset ist nützlich, wenn ein laufendes Programm den Debugger aussperrt. Beim Nucleo ist die Reset-Leitung zum ST-Link schon auf dem Board vorhanden.

# F103C6 vs. F103C8

Der STM32F103C6T6A und der STM32F103C8T6 haben beide 48 Pins im LQFP-Gehäuse. Die Unterschiede liegen im Speicher und in der Peripherie:

| | F103C6T6A | F103C8 | F103RB (Nucleo) |
| --- | --- | --- | --- |
| Gruppe | Low-Density | Medium-Density | Medium-Density |
| Flash | 32 KB | 64 KB | 128 KB |
| RAM | 10 KB | 20 KB | 20 KB |
| Timer (normal + advanced) | 2 + 1 | 3 + 1 | 3 + 1 |
| USART | 2 | 3 | 3 |
| SPI / I2C | 1 / 1 | 2 / 2 | 2 / 2 |
| Device-ID | `0x412` | `0x410` | `0x410` |
| Datenblatt | DocID15060 [4] | DS5319 [3] | DS5319 [3] |

*Werte aus [3], [4] und [5].*

Für den C8 ist das Nucleo damit ein guter Vergleich: gleiche Gruppe, gleiches Datenblatt, gleich viel RAM, nur mehr Flash und mehr Pins.

## Wenn das Programm nicht passt

Ein Programm für den C6 läuft auf dem C8 in der Regel auch, umgekehrt ist das nicht sicher. Der Grund steckt schon in der ersten Zahl, die der Chip lädt: dem Stackpointer. Beim üblichen Linkerskript steht er direkt hinter dem letzten Byte des RAM, und der Stack wächst von dort nach unten.

C8: `0x20000000` + 20 × 1024 = `0x20005000`

C6: `0x20000000` + 10 × 1024 = `0x20002800`

Läuft das C8-Programm auf dem C6, liegt der Stack in einem Bereich, den es dort nicht gibt. Das Programm scheitert dann schon beim ersten Zugriff auf den Stack. Deshalb müssen Linkerskript, Startup-Datei und Device-Makro zum Chip passen: `STM32F103x6` für den C6, `STM32F103xB` für C8 und RB.

{{< admonition tip "Auf das A achten" >}}
Der STM32F103C6T6**A** ist der Low-Density-Chip mit dem Errata Sheet ES0348 [12]. Ohne das `A` am Ende gehören 32-KB-Typen laut ST zur Medium-Density-Gruppe und damit zum ES096 [6].
{{< /admonition >}}

# Originale und Clones

## Drei verschiedene Dinge

Bei der Blue Pill muss man zwischen Platine und Chip unterscheiden. Eine „originale“ Platine gibt es kaum, denn einen offiziellen Hersteller kennt man nicht. Die Frage nach dem Original betrifft den **Chip**:

| Art | Kennzeichen | Beispiel |
| --- | --- | --- |
| **Original** | von ST gefertigt | STM32F103C8T6 |
| **Kompatibler Chip** | eigener Name | GD32F103, APM32F103, CKS32F103 |
| **Fälschung** | Aufdruck STM32F103, aber nicht von ST | umbeschrifteter CKS32F103 [7] |

Ein kompatibler Chip ist nichts Schlechtes. Er hat einen eigenen Hersteller und ein eigenes Datenblatt. Problematisch ist die Fälschung: Dort passt das Datenblatt, in dem man nachschlägt, nicht zum Chip. Am Aufdruck allein lässt sich beides nicht unterscheiden.

Dass es Fälschungen gibt, ist belegt. Forscher bestellten für eine Untersuchung auffällig günstige Chips mit dem Aufdruck STM32F103C8T6. Der Debugger warnte vor einer falschen ID, und unter starkem Licht war noch schwach der Schriftzug CKS zu sehen [7].

## Was anders sein kann

- **Tempo:** GigaDevice gibt für den GD32F103 bis zu 108 MHz und Flash-Zugriffe ohne Wait States an [8]. Dieselbe Schleife kann dort also auch bei gleichem Takt weniger Takte brauchen.
- **Peripherie:** In einem Test lief derselbe I2C-Code auf manchen Clones, auf GD32F103 und HK32F103 aber nicht [9].
- **Fehler:** Ein Clone hat nicht unbedingt die Fehler aus STs Errata Sheet, dafür vielleicht eigene. An einer Fälschung wurden zum Beispiel überzählige DMA-Interrupts beobachtet [10].

Warum Wait States so viel ausmachen, steht im Beitrag [Clock-Konfiguration]({{< relref "clock-konfiguration" >}}).

## Was die Chipkennungen verraten

Kein einzelnes Merkmal reicht als Beweis. Mehrere zusammen ergeben ein Bild:

| Prüfung | Original STM32F103 | Aussagekraft |
| --- | --- | --- |
| Aufdruck | STM32F103…, sauber | gering, lässt sich fälschen |
| ID am Debug-Anschluss (SWD) | `0x1BA01477` [5] | gut, CKS32 meldet `0x2BA01477` [7] |
| CPUID | `0x411FC231` (r1p1) [11] | gut, laut [9] unter den getesteten Chips nur beim Original |
| Hersteller in der ROM-Tabelle | ST | gut, aber keine Garantie [9] |
| Device-ID und Flash-Größe | passend zum Typ | gering, lässt sich kopieren |
| Bootloader | von ST | gering, wurde schon kopiert [7] |

Die letzte Zeile überrascht. Der Bootloader ist das Programm, das der Hersteller ab Werk in den Chip schreibt. In der Studie stimmte er bei APM32F103 und CKS32F103 zu mehr als 97 % mit dem von ST überein [7]. Ein passender Bootloader belegt die Herkunft also nicht.

# Warum das Nucleo die Referenz ist

## Warum ein Board mit bekannter Herkunft hilft

Angenommen, eine Messung auf der Blue Pill passt nicht zum Datenblatt. Dann kommen viele Ursachen infrage: das eigene Programm, die Messung, die Platine oder ein Chip, der gar kein STM32 ist. Mit nur einem Board lässt sich das kaum trennen.

Mit einem Nucleo daneben wird die Suche kürzer:

```mermaid
flowchart TD
    A["Fehler auf der<br/>Blue Pill"]
    B{"Tritt der Fehler auch<br/>auf dem Nucleo auf?"}
    C["Programm und<br/>Messung prüfen"]
    D["Pins, Takt, Platine<br/>und Chip prüfen"]

    A --> B
    B -->|"Ja"| C
    B -->|"Nein"| D

    style A fill:#d97706,color:#ffffff
    style B fill:#334155,color:#ffffff
    style C fill:#2563eb,color:#ffffff
    style D fill:#15803d,color:#ffffff
```

*Abb. 1 – Der Test auf einem zweiten Board grenzt die Ursachen ein. Tritt der Fehler nur auf der Blue Pill auf, kommen zuerst Pinbelegung, Taktquelle und Initialisierung für dieses Board an die Reihe.*

{{< admonition tip "Empfehlung" >}}
Mindestens **ein Board mit sicherer Herkunft** sollte immer da sein, zum Beispiel ein Nucleo aus dem Fachhandel. Die Blue Pill darf dann ruhig günstig sein.
{{< /admonition >}}

In diesem Blog gilt deshalb: **Gemessen wird zuerst auf dem Nucleo.** Danach läuft derselbe Test auf der Blue Pill, und beide Werte werden verglichen.

## Fair vergleichen

Ein Vergleich sagt nur etwas aus, wenn alles andere gleich ist:

1. gleicher Testcode, gleicher Compiler, gleiche Optimierung
2. gleicher Kerntakt und gleicher Takt für die benutzte Peripherie
3. gleiche Wait States und gleicher Prefetch
4. gleicher Messpin, gleiche Messmethode, mehrere Durchläufe

Zwei Punkte brauchen besondere Aufmerksamkeit:

- **Taktquelle:** HSE ist nicht gleich HSE. Auf dem Nucleo kommt ein fertiger 8-MHz-Takt vom ST-Link, dafür ist der **HSE-Bypass** vorgesehen [1][5]. Auf der Blue Pill schwingt ein Quarz, dort bleibt der Bypass aus. Beide Wege führen zu 72 MHz, aber die Initialisierung unterscheidet sich.
- **Messpin:** PA5 auf dem einen und PC13 auf dem anderen Board sind kein fairer Vergleich. An beiden hängt eine LED, und für PC13 gelten strengere Grenzen [3]. Besser ist ein freier Pin, den beide Boards haben.

## Takte und Zeit sind zweierlei

Takte zählt der Chip selbst, zum Beispiel mit `DWT->CYCCNT`. Die Zeit misst ein Gerät von außen, etwa ein Logikanalysator. Damit lässt sich das Beispiel vom Anfang untersuchen. Die Zahlen sind gerechnet, nicht gemessen.

Angenommen, der Zähler liefert auf beiden Boards 1000 Takte. Bei 72 MHz sind das:

1000 ÷ 72 MHz = **13,89 µs**

Auf der Blue Pill zeigt der Logikanalysator aber 14,10 µs. Für die zusätzlichen 0,21 µs gibt es zwei Erklärungen:

- **Der Takt ist langsamer:** 1000 ÷ 14,10 µs = **70,9 MHz** statt 72 MHz
- **Die Messung erfasst mehr:** 0,21 µs × 72 MHz ≈ **15 Takte** zusätzlich, etwa durch das Schalten des Messpins

Aus dem einen Wert lässt sich das nicht entscheiden. Zuerst wird deshalb geprüft, ob Zähler und Logikanalysator wirklich denselben Abschnitt messen.

{{< admonition tip "Takt oder Messung?" >}}
Die Funktion einmal, zehnmal und hundertmal innerhalb eines einzigen Pulses aufrufen. Bleibt der Unterschied ungefähr gleich, liegt er eher an der Messung. Wächst er mit, liegt es eher an der Taktfrequenz oder an der Zeitbasis des Messgeräts.
{{< /admonition >}}

| Ergebnis | Wo zuerst suchen? |
| --- | --- |
| Takte gleich, Zeit gleich | die Boards verhalten sich hier gleich |
| Takte gleich, Zeit anders | Messgrenzen, dann der tatsächliche Kerntakt |
| Takte anders | Einstellungen, Wait States, danach der Chip |
| Strom anders | Messpunkt, LEDs, Spannungsregler |

Eine Abweichung allein beweist noch keinen Clone. Sie zeigt nur, wo sich das Nachsehen lohnt. Und auch das Nucleo ist kein Messgerät: Es liefert einen Vergleichswert, dessen Herkunft klar ist.

Wie Takte in Zeit umgerechnet werden, steht im Beitrag [Von MHz zu Nanosekunden]({{< relref "frequenz-und-zykluszeit" >}}).

# Zum Ausprobieren

## IDs mit OpenOCD auslesen

Dieser Aufruf programmiert den Flash nicht. Er setzt den Chip zurück, hält ihn zum Auslesen an und startet ihn mit einem zweiten Reset neu:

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

Beispielausgaben für originale Chips:

| Ausgabe | C6T6A | C8 | RB |
| --- | --- | --- | --- |
| CPUID | `0x411fc231` | `0x411fc231` | `0x411fc231` |
| Revision und Device-ID | `0x10006412` | `0x20036410` | `0x20036410` |
| Flash in KB | `0x20` (32) | `0x40` (64) | `0x80` (128) |
| ROM-Tabelle, ST | `0x10 0x4 0xa` | `0x10 0x4 0xa` | `0x10 0x4 0xa` |

- **Device-ID:** Es zählen die letzten drei Stellen, `412` oder `410`. C8 und RB lassen sich daran nicht unterscheiden.
- **Revision:** Das sind die ersten vier Stellen. Bei C8 und RB nennt ST mehrere gültige Werte [5].
- **ROM-Tabelle:** In den drei Werten steckt der Herstellercode `0x20`. Er steht für ST.

Die ID des SWD-Anschlusses liest keine dieser Zeilen aus. OpenOCD prüft sie schon beim Verbinden. Meldet es `UNEXPECTED idcode: 0x2ba01477`, weicht sie vom erwarteten Wert ab. Dann zuerst nachsehen, ob die richtige Zieldatei gewählt und das richtige Board angeschlossen ist: Ein STM32F411 meldet diese ID ebenfalls. Passt beides, ist ein Clone wahrscheinlich.

## Was ein dokumentierter Chipfehler verrät

Beim originalen STM32F103 hat ST einen Fehler dokumentiert: Liest das **Programm selbst** die Device-ID, bekommt es `0`. Nur ein Debugger sieht den echten Wert [6][12]. Beim CS32F103 und bei einer untersuchten Fälschung tritt dieser Fehler nicht auf [10].

Das lässt sich auf der Blue Pill mit der LED an PC13 zeigen. Aus dem Beitrag [Warum muss ein Mikrocontroller initialisiert werden?]({{< relref "warum-initialisieren" >}}) werden die Schritte 1 bis 3 übernommen. Dieser Code **ersetzt Schritt 4**, denn der würde die LED immer einschalten:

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

Vorher mit einem Blinkprogramm prüfen, ob die LED überhaupt funktioniert. Dann den Test flashen, Strom und ST-Link trennen und das Board ohne Debugger neu starten.

| LED | Bedeutung |
| --- | --- |
| an | das Programm hat einen Wert gelesen, das passt nicht zum dokumentierten Verhalten |
| aus | passt zum Original, oder das Programm ist gar nicht bis zum Test gekommen |

Auch dieser Versuch allein beweist die Herkunft nicht.

# Welches Board wofür?

| Aufgabe | Empfehlung |
| --- | --- |
| Lernen, Ausprobieren, Steckbrett | Blue Pill oder Nucleo |
| Messen und Vergleichen | Nucleo, danach Blue Pill |
| Fehlersuche | beide nebeneinander |
| Fester Einbau in ein Bastelprojekt | Blue Pill |
| Produkt | Chip aus dem autorisierten Handel, eigene Platine |

# Kurz zusammengefasst

- Das Nucleo kommt von ST, mit Debugger und Handbuch. Bei der Blue Pill ist die Herkunft oft offen.
- C6 und C8 passen auf dieselben Pins, haben aber verschieden viel Speicher und Peripherie.
- Ein kompatibler Chip mit eigenem Namen ist in Ordnung. Eine Fälschung führt ins falsche Datenblatt.
- Kein einzelner Test beweist ein Original. Auch ein passender Bootloader belegt die Herkunft nicht.
- Gemessen wird zuerst auf dem Nucleo, dann wird mit der Blue Pill verglichen.
- Gleiche Takte und andere Zeit heißt: erst die Messung prüfen, dann den Takt.
- Ein Board mit sicherer Herkunft gehört auf jeden Arbeitstisch.

# Quellen

1. ST: [UM1724, Rev 17, STM32 Nucleo-64](https://www.st.com/resource/en/user_manual/um1724-stm32-nucleo64-boards-mb1136-stmicroelectronics.pdf), Chip S. 7, LED, Taster und JP6 S. 24, HSE S. 25 und 28, USART S. 26
2. STM32-base: [Blue Pill](https://stm32-base.org/boards/STM32F103C8T6-Blue-Pill), Bestückung, Anschlüsse und Warnungen
3. ST: [DS5319, Rev 20, Datenblatt STM32F103x8/xB](https://www.st.com/resource/en/datasheet/stm32f103c8.pdf), Tabelle 2 S. 10, Grenzen von PC13 S. 33
4. ST: [DocID15060, Rev 7, Datenblatt STM32F103x4/x6](https://www.st.com/resource/en/datasheet/stm32f103c4.pdf), Tabelle 2 S. 11, Kompatibilität S. 14
5. ST: [RM0008, Rev 21](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf), HSE-Bypass S. 95, Flash-Größe S. 1076, Device-ID und Revision S. 1087 und 1088, ID am SWD-Anschluss S. 1091
6. ST: [ES096, Rev 15, Errata Sheet STM32F103x8/xB](https://www.st.com/resource/en/errata_sheet/cd00190234-stm32f101x8-b-stm32f102x8-b-and-stm32f103x8-b-medium-density-device-limitations-stmicroelectronics.pdf), betroffene Typen S. 1, Debug-Register S. 7 (Abschnitt 2.2.2)
7. Obermaier, Schink, Moczek: [One Exploit to Rule them All?](https://www.usenix.org/system/files/woot20-paper-obermaier.pdf), USENIX WOOT 2020, Fälschung und Bootloader S. 2 und 3
8. GigaDevice: [GD32F103xx, Rev 3.2, Datenblatt](https://www.gd32mcu.com/data/documents/datasheet/GD32F103xx%20Datasheet_Rev3.2.pdf), Takt und Flash-Zugriff S. 8
9. BlaatSchaap: [Identifying 32F103 clones](https://www.blaatschaap.be/identifying-32f103-clones/), 2022, I2C-Test und ROM-Tabelle, auch in den Kommentaren
10. Keir Fraser: [STM32 Fakes](https://github.com/keirf/greaseweazle/wiki/STM32-Fakes), Greaseweazle-Wiki
11. ST: [PM0056, Rev 7](https://www.st.com/resource/en/programming_manual/pm0056-stm32f10xxx20xxx21xxxl1xxxx-cortexm3-programming-manual-stmicroelectronics.pdf), CPUID S. 130
12. ST: [ES0348, Rev 10, Errata Sheet STM32F103x4/x6](https://www.st.com/resource/en/errata_sheet/es0348-stm32f101x46-stm32f102x46-stm32f103x46-device-errata-stmicroelectronics.pdf), Debug-Register S. 7 (Abschnitt 2.2.2)
