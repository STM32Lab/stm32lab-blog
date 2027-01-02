---
title: "UART, SPI, I2C und CAN: Welche Schnittstelle passt wozu?"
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
description: "Vier Schnittstellen des STM32F103 im Vergleich: Leitungen, Rahmen, Tempo und typische Fehler. Mit demselben Byte auf UART, SPI, I2C und CAN."
tags: ["STM32F103", "UART", "SPI", "I2C", "CAN", "Grundlagen"]
categories: ["Schnittstellen"]
---

Ein Temperatursensor, ein Display, ein PC und eine Motorsteuerung am anderen Ende der Maschine sollen mit demselben STM32 reden. Am Ende geht es immer um Bytes. Trotzdem hängt jeder dieser vier Partner meist an einer anderen Schnittstelle.

**Warum reicht nicht eine für alle?**

<!--more-->

Dies ist der erste von drei Teilen. Er vergleicht die vier Schnittstellen. Teil 2 behandelt UART und SPI auf Registerebene, Teil 3 I2C und CAN.

{{< admonition warning "Gilt für den STM32F103" >}}
Register, Pins und Geschwindigkeiten gelten für den **STM32F103**. Der Aufbau der Übertragung ist auf anderen Controllern derselbe. Gemeint ist hier immer das klassische CAN mit 11-Bit-ID und höchstens acht Datenbytes, nicht das neuere CAN FD.
{{< /admonition >}}

# Vier Arten, Geräte zu verbinden

![Vier Schaltbilder. UART verbindet zwei Partner über Kreuz. SPI teilt drei Leitungen und hat pro Baustein eine eigene Auswahlleitung. Bei I2C hängen alle Bausteine an zwei Leitungen mit Pull-ups. Bei CAN sind mehrere Knoten über Transceiver mit einem Leitungspaar verbunden, das an beiden Enden einen Widerstand mit 120 Ohm hat.](verdrahtung.svg)

*Abb. 1 – Dieselbe Aufgabe, vier Verdrahtungen. Die gezeigten Aufbauten verwenden eine gemeinsame Masse (GND), sie ist hier nicht eingezeichnet.*

Gezeigt ist jeweils ein üblicher Aufbau: UART zwischen zwei Partnern, SPI in beide Richtungen und mit eigener Auswahlleitung je Baustein, I2C mit 7-Bit-Adressen und High-Speed-CAN mit 11-Bit-IDs. An der Verdrahtung lässt sich schon viel ablesen:

- **UART** verbindet zwei Partner. Der Sender des einen hängt am Empfänger des anderen, deshalb sind die Leitungen gekreuzt.
- **SPI** teilt sich drei Leitungen. Für jeden weiteren Baustein kommt eine eigene Auswahlleitung dazu.
- **I2C** kommt mit zwei Leitungen aus. Wer gemeint ist, sagt eine Adresse.
- **CAN** hat keinen Chef. Jeder Knoten darf senden, sobald die Leitung frei ist.

| | UART | SPI | I2C | CAN |
| --- | --- | --- | --- | --- |
| Signalleitungen | 2 | 3 + 1 je Baustein | 2 | 2 |
| Eigene Taktleitung | nein | ja | ja | nein |
| Teilnehmer | 2 | 1 Master, mehrere Slaves | mehrere, per Adresse | mehrere, kein Master |
| Beide Richtungen gleichzeitig | ja | ja | nein | nein |
| Höchstes Tempo beim F103 | 4,5 Mbit/s [2] | 18 Mbit/s [2] | 400 kbit/s [2] | 1 Mbit/s [2] |
| Bestätigung | keine | keine | ACK oder NACK nach jedem Byte | gemeinsam je Botschaft, ein Knoten genügt |
| Prüfung auf Fehler | Parität, wahlweise | CRC, nur nach Absprache | PEC, nur nach Absprache | CRC, immer dabei |

*Die 4,5 Mbit/s schafft nur USART1, die anderen kommen auf 2,25 Mbit/s [2]. SPI und I2C haben von sich aus keine Prüfsumme. Der F103 kann eine berechnen, bei I2C heißt sie PEC. Das hilft nur, wenn die Gegenstelle dasselbe Verfahren benutzt [1].*

{{< admonition tip "Master und Slave oder Controller und Target?" >}}
Gemeint ist dasselbe. Das Reference Manual des F103 schreibt Master und Slave, die aktuelle I2C-Spezifikation schreibt Controller und Target. Dieser Beitrag verwendet die Begriffe aus dem Reference Manual. Bei SPI stecken sie auch in den Signalnamen: MOSI steht für *Master Out / Slave In* [1].
{{< /admonition >}}

# Ein Byte, vier Rahmen

Wie sieht dasselbe Byte auf den vier Schnittstellen aus? Als Beispiel dient `0x53`, im ASCII-Code der Buchstabe `S`. In Bits geschrieben ist das `0101 0011`.

Ein **Rahmen** (englisch *Frame*) fasst die Bits einer Übertragung zusammen. Er besteht aus den Nutzdaten und aus Zusatzbits, zum Beispiel für Anfang, Adresse und Ende. Bei UART steckt darin ein Zeichen, bei CAN eine Botschaft. Bei SPI legt der Baustein fest, wie viele Bytes zu einem Zugriff gehören.

## UART: ohne gemeinsamen Takt

![Zeitverlauf der UART-Leitung. In Ruhe liegt sie auf High. Es folgen das Startbit 0, die Datenbits 1 1 0 0 1 0 1 0 und das Stoppbit 1.](uart.svg)

*Abb. 2 – Das Byte 0x53 über UART. Das niederwertigste Bit kommt zuerst, deshalb steht das Bitmuster rückwärts da.*

In Ruhe liegt die Leitung auf High. Mit dem Startbit fällt sie auf Low, und ab dieser Flanke zählt der Empfänger mit. Er liest jedes Bit ungefähr in der Mitte. Das Stoppbit bringt die Leitung wieder auf High.

Einen Takt überträgt UART nicht. Beide Seiten müssen das Tempo vorher kennen und ausreichend genau einhalten. Der F103 verträgt als Empfänger rund 3 % Abweichung, beide Seiten zusammengerechnet [1]. Üblich ist die Einstellung **115200 8N1**: 115200 Baud, 8 Datenbits, keine Parität, 1 Stoppbit.

{{< admonition warning "UART ist nicht RS-232" >}}
UART legt fest, in welcher Reihenfolge die Bits kommen. RS-232 legt die Spannungen fest. Ein RS-232-Sender gibt zwischen 5 V und 15 V aus, mal positiv und mal negativ. Eine logische 1 ist dort die negative Spannung [8]. Ein Pin des STM32 verträgt höchstens 0,3 V unter Masse [2]. Ein echter RS-232-Anschluss braucht deshalb einen Pegelwandler. Zum Anschluss an den PC eignet sich ein USB-UART-Adapter mit **3,3-V-Pegeln**.
{{< /admonition >}}

## SPI: Tauschen im Takt

![Zeitverlauf von SPI. CS geht auf Low, danach folgen acht Takte. MOSI überträgt 0 1 0 1 0 0 1 1, gleichzeitig überträgt MISO 0 0 1 0 1 1 0 0.](spi.svg)

*Abb. 3 – Das Byte 0x53 über SPI. Während der Master sendet, kommt vom Slave gleichzeitig ein anderes Byte zurück.*

Hier gibt der Master den Takt vor. Abb. 3 zeigt den Vollduplexbetrieb, also beide Richtungen gleichzeitig: Mit jedem Takt geht ein Bit auf MOSI hinaus und eines kommt auf MISO herein. **Für jedes gesendete Byte kommt eines zurück**, auch wenn es nichts bedeutet. Umgekehrt muss der Master in diesem Betrieb auch zum Lesen etwas senden, denn sonst läuft der Takt nicht. Oft ist das ein Dummy-Byte ohne Bedeutung. Welche der empfangenen Bytes gültig sind, steht im Datenblatt des Bausteins. Daneben kennt der F103 einen reinen Empfangsmodus, in dem er den Takt von allein erzeugt [1].

Start- und Stoppbits braucht SPI nicht. Anfang und Ende zeigt die Auswahlleitung CS. Der STM32 hat dafür den Pin NSS, ein normaler GPIO geht aber genauso.

Bei welcher Flanke gelesen wird, ist einstellbar. CPOL legt fest, ob der Takt in Ruhe auf Low oder auf High liegt. CPHA bestimmt, ob an der ersten oder an der zweiten Flanke jeder Taktperiode gelesen wird. Zusammen ergeben sich vier Modi [1]. Welcher passt, steht im Datenblatt des angeschlossenen Bausteins.

## I2C: erst die Adresse, dann die Daten

![Zeitverlauf von I2C mit den Leitungen SDA und SCL. Nach der Startbedingung folgen die Adresse 0x48, ein Schreibbit, ein ACK, das Datenbyte 0x53, ein zweites ACK und die Stoppbedingung.](i2c.svg)

*Abb. 4 – Das Byte 0x53 an den Baustein mit der Adresse 0x48. Die beiden gelben Bits kommen vom Empfänger.*

Alle Bausteine hören mit. Zuerst schickt der Master deshalb sieben Adressbits und ein Bit für die Richtung, 0 für Schreiben und 1 für Lesen. Wer die Adresse als seine eigene erkennt, zieht SDA beim neunten Takt auf Low. Das ist die Bestätigung, kurz **ACK**. Nach dem Datenbyte bestätigt der Baustein noch einmal [4].

Beim Lesen wechseln die Rollen. Der Baustein bestätigt nur seine Adresse, danach sendet er die Daten und der Master bestätigt. Nach dem letzten Byte lässt der Master SDA beim neunten Takt los. Dieses **NACK** ist kein Fehler. Der Master sagt damit, dass er genug Daten hat [4].

Im gezeigten Aufbau schaltet niemand eine Leitung aktiv auf High. Die Bausteine ziehen sie nur auf Low oder lassen sie los. Für das High sorgen die externen **Pull-up-Widerstände**. Beim F103 stehen SDA und SCL deshalb auf Open-Drain [1].

{{< admonition tip "0x48 oder 0x90?" >}}
In Abb. 4 stehen vor dem ersten ACK die Bits `1001 0000`. Das ist `0x90`, also die Adresse `0x48` um eine Stelle nach links geschoben, mit dem Schreibbit 0 am Ende. Manche Datenblätter nennen die eine Zahl, manche die andere. Antwortet ein Baustein nicht, lohnt sich zuerst dieser Vergleich.
{{< /admonition >}}

## CAN: Botschaften statt Adressen

![Aufbau eines CAN-Rahmens mit den Bitzahlen der Felder: SOF 1, ID 11, RTR und Steuerfeld 7, Daten 8, CRC 16, ACK 2 und Ende 7. Danach folgen 3 Bitzeiten Pause.](can.svg)

*Abb. 5 – Ein CAN-Rahmen mit 11-Bit-ID und dem Datenbyte 0x53. Bis zum Rahmenende sind es 52 Bits, mit der Pause vor dem nächsten Rahmen 55 Bitzeiten. Die Stopfbits sind weggelassen.*

Bei CAN heißt der Inhalt **Botschaft**. Dazu gehören die ID und die Daten. Der Rahmen bringt sie über die Leitung und ist deutlich länger: Für ein einziges Datenbyte sind es 52 Bits, danach müssen noch drei Bitzeiten Pause folgen. Dafür leistet CAN auch mehr:

- **ID:** Sie bezeichnet die Botschaft und nicht den Empfänger, zum Beispiel „Drehzahl“ oder „Öltemperatur“. Alle Knoten hören zu, und jeder entscheidet selbst, was er davon braucht.
- **Vorrang:** Beginnen zwei Knoten gleichzeitig, setzt sich die **kleinere ID** durch. Am ersten Bit, das sich unterscheidet, gewinnt die 0 gegen die 1. Der andere Knoten zieht sich zurück und versucht es später noch einmal. Die Botschaft mit Vorrang geht dabei nicht kaputt [5].
- **CRC und ACK:** Die Empfänger prüfen jede Botschaft mit einer Prüfsumme und bestätigen sie. Dem Sender genügt **ein einziger** Knoten, der bestätigt. Ob das gewünschte Gerät die Daten übernommen hat, erfährt er dadurch nicht [5]. Eine erfolglose Übertragung kann die Hardware des F103 von allein wiederholen [1].

Zusätzlich fügt der Sender Stopfbits ein, damit die Empfänger im Takt bleiben. Vom Startbit bis zum letzten Bit der Prüfsumme folgt nach fünf gleichen Bits immer eines mit dem anderen Wert. Für den Rest gilt die Regel nicht mehr, deshalb dürfen am Rahmenende sieben Einsen hintereinander stehen [5]. In Abb. 5 kommt mindestens ein Stopfbit dazu, egal welche ID der Rahmen hat: Bei einem einzigen Datenbyte beginnt das Feld zwischen ID und Daten mit sechs Nullen.

Auf dem Kabel zählt der **Unterschied** zwischen den beiden Leitungen CANH und CANL. Beim gezeigten High-Speed-CAN liegen in Ruhe beide typischerweise bei etwa 2,5 V. Bei einer 0 steigt CANH auf etwa 3,5 V und CANL sinkt auf etwa 1,5 V [6]. Eine Störung trifft meist beide Leitungen gleich und ändert am Unterschied wenig. Der STM32 selbst kann diese Spannungen nicht erzeugen, er braucht einen **CAN-Transceiver**.

# Was das Tempo wirklich bedeutet

Wie lange dauern acht Datenbytes? Dafür zählen die Nutzdaten und die Zusatzbits, bei CAN auch die Pause nach dem Rahmen:

| | Tempo | Bitzeiten oder Takte | davon Nutzdaten |
| --- | --- | ---: | ---: |
| UART | 115200 Baud | 8 × 10 = 80 | 80 % |
| CAN | 500 kbit/s | 108 + 3 = 111 | 58 % |
| I2C | 400 kbit/s | 9 × 9 = 81 | 79 % |
| SPI | 9 Mbit/s | 8 × 8 = 64 | 100 % |

Bei UART kommen zu jedem Byte ein Start- und ein Stoppbit dazu. Bei I2C sind es neun Takte je Byte, und vor den acht Datenbytes steht noch das Adressbyte. CAN braucht 47 Bitzeiten zusätzlich, 44 im Rahmen und 3 für die Pause, egal wie viele Datenbytes in der Botschaft stecken. Bei SPI ist nur eine Richtung gezählt.

![Balkendiagramm zur Dauer von acht Datenbytes: UART 694 µs, CAN 222 µs, I2C 203 µs und SPI 7 µs.](vergleich.svg)

*Abb. 6 – Gerechnet und nicht gemessen. Bei CAN fehlen die Stopfbits, bei I2C die kurzen Start- und Stoppbedingungen und mögliche Wartezeiten.*

Ein Blick auf CAN und I2C lohnt sich: CAN läuft mit dem höheren Tempo und braucht trotzdem etwas länger, weil der Rahmen größer ist. Mit der theoretischen Obergrenze von 24 Stopfbits werden aus 222 µs sogar 270 µs. Muss der Knoten warten oder die Botschaft wiederholen, dauert es noch länger.

In der Praxis kommt noch etwas dazu. Ein Flash-Baustein will vor den Daten einen Befehl sehen, ein Sensor die Nummer des Registers. Bei kleinen Datenmengen macht das oft mehr aus als der Takt. Beim Lesen aus einem I2C-Sensor kommen zum Beispiel die Registernummer und eine zweite Adresse dazu. Aus 203 µs werden so rund 248 µs, und CAN liegt wieder vorn.

Und was tut die CPU in den 694 µs? Bei 72 MHz sind das rund **50 000 Takte**. Wer in dieser Zeit nur wartet, verschenkt sie. Interrupts und DMA nehmen der CPU das Warten ab. Wie sich Takte und Zeit umrechnen lassen, steht im Beitrag [Von MHz zu Nanosekunden]({{< relref "frequenz-und-zykluszeit" >}}).

# Welche Schnittstelle wofür?

```mermaid
flowchart TD
    A{"Mehrere Geräte an<br/>einem langen Kabel?"}
    B{"PC oder Funkmodul<br/>als Partner?"}
    C{"Viele Daten oder<br/>hohes Tempo?"}
    CAN["CAN"]
    UART["UART"]
    SPI["SPI"]
    I2C["I2C"]

    A -->|"Ja"| CAN
    A -->|"Nein"| B
    B -->|"Ja"| UART
    B -->|"Nein"| C
    C -->|"Ja"| SPI
    C -->|"Nein"| I2C

    style A fill:#334155,color:#ffffff
    style B fill:#334155,color:#ffffff
    style C fill:#334155,color:#ffffff
    style CAN fill:#2563eb,color:#ffffff
    style UART fill:#2563eb,color:#ffffff
    style SPI fill:#2563eb,color:#ffffff
    style I2C fill:#2563eb,color:#ffffff
```

*Abb. 7 – Eine Faustregel. Oft ist die Frage schon entschieden, weil der gewünschte Baustein nur eine Schnittstelle hat.*

| Partner | Übliche Schnittstelle | Grund |
| --- | --- | --- |
| PC, GPS- oder Funkmodul | UART, beim PC über USB-UART-Adapter oder ST-Link | zwei Partner, einfach anzuschließen |
| Display, SD-Karte, Flash | SPI | viele Daten |
| Temperatursensor, Uhr, EEPROM | I2C | wenige Daten, viele Bausteine an zwei Pins |
| Motorsteuerung, Fahrzeug, Maschine | CAN | lange Leitung, Störungen, mehrere Steuergeräte |

Auch bei der möglichen Leitungslänge unterscheiden sich die Schnittstellen deutlich. Als Richtwert schafft CAN mit 1 Mbit/s etwa 40 m und mit 250 kbit/s etwa 200 m [7]. SPI und I2C sind für kurze Wege gedacht, am besten auf derselben Platine. Bei I2C steckt die Grenze in der Kapazität der Leitung: Bis 400 kbit/s erlaubt die Spezifikation höchstens 400 pF für jede der beiden Leitungen. Bei 400 kbit/s darf der Wechsel von Low auf High außerdem höchstens 300 ns dauern [4].

# Was der STM32 daraus macht

## Immer dieselben fünf Schritte

So verschieden die Leitungen aussehen, im Programm wiederholt sich der Ablauf:

```mermaid
flowchart LR
    A["1. Takt<br/>einschalten"] --> B["2. Pins<br/>einstellen"]
    B --> C["3. Tempo<br/>festlegen"]
    C --> D["4. Schnittstelle<br/>einschalten"]
    D --> E["5. Daten<br/>übertragen"]

    style A fill:#334155,color:#ffffff
    style B fill:#334155,color:#ffffff
    style C fill:#334155,color:#ffffff
    style D fill:#334155,color:#ffffff
    style E fill:#15803d,color:#ffffff
```

*Abb. 8 – Der gemeinsame Ablauf. Bei CAN kommt noch ein Initialisierungsmodus dazu, zum Empfangen außerdem mindestens ein Filter.*

Die Ausgänge steuert jeweils die Peripherie. Beim F103 heißt diese Einstellung *Alternate Function*. TX, CAN_TX und beim Master auch SCK und MOSI arbeiten als Push-Pull, SDA und SCL als Open-Drain. RX, MISO und CAN_RX werden dagegen als **Eingänge** eingestellt [1].

Das Tempo entsteht in allen vier Fällen durch Teilen des Bustakts. Bei SPI und I2C stellt es der Master ein, und der Slave richtet sich danach. Bei I2C darf ein langsamer Baustein den Takt außerdem kurz anhalten [4]. Bei UART und CAN stellt jeder Teilnehmer sein Tempo selbst ein, und alle müssen zusammenpassen. In diesem Beispiel läuft APB2 mit 72 MHz und APB1 mit 36 MHz:

| | Register | Rechnung | Ergebnis |
| --- | --- | --- | --- |
| USART1 | `USART_BRR` = `0x0271`, also 625 | 72 MHz ÷ 625 | 115200 Baud |
| SPI1 | `BR` = `010` in `SPI_CR1` | 72 MHz ÷ 8 | 9 MHz, also 9 Mbit/s je Richtung |
| I2C1 | `I2C_CCR` = `0x801E`, also Fast Mode und `CCR` = 30 | 36 MHz ÷ (3 × 30) | nominal 400 kHz [2] |
| CAN | `BRP` = 3 in `CAN_BTR`, also Teiler 4, und 18 Zeitabschnitte pro Bit | 36 MHz ÷ (4 × 18) | 500 kbit/s |

Im Register steht nicht immer die Zahl aus der Rechnung. Für den Teiler 4 bekommt CAN eine 3 [1]. Bei I2C reicht die 30 allein nicht, denn dann fehlt das Bit für den Fast Mode.

Stimmt der Bustakt nicht, stimmt auch das Tempo nicht. Bei falscher Baudrate gehört deshalb zuerst die [Clock-Konfiguration]({{< relref "clock-konfiguration" >}}) geprüft.

## Wie viele gibt es davon?

| | F103C6 | F103C8 | F103RB (Nucleo) |
| --- | ---: | ---: | ---: |
| USART | 2 | 3 | 3 |
| SPI | 1 | 2 | 2 |
| I2C | 1 | 2 | 2 |
| CAN | 1 | 1 | 1 |

*Werte aus [2] und [3].*

{{< admonition warning "CAN oder USB, nicht beides zugleich" >}}
Beim STM32F103 teilen sich CAN und USB einen Speicher von 512 Byte. Ein Programm darf beide enthalten, aber nicht gleichzeitig benutzen [1]. Andere Pins für CAN zu wählen, hilft dagegen nicht.
{{< /admonition >}}

Auch bei anderen STM32 lohnt sich der Blick ins Datenblatt. Der STM32F411 hat gar kein CAN [9]. Im STM32C562 steckt mit FDCAN bereits der Nachfolger [10].

# Wenn nichts ankommt

| | Was auffällt | Häufige Ursache |
| --- | --- | --- |
| UART | gar nichts | TX mit TX verbunden, GND fehlt |
| UART | falsche Zeichen | Baudrate oder Bustakt stimmt nicht |
| SPI | Werte um ein Bit verschoben | falscher Modus (CPOL, CPHA) |
| SPI | immer `0x00` oder `0xFF` | Low-aktives CS bleibt auf High, MISO nicht verbunden |
| I2C | kein ACK auf die Adresse, Flag `AF` gesetzt | falsche Adresse, `0x48` und `0x90` verwechselt |
| I2C | Leitungen kommen nicht auf High | Pull-ups fehlen |
| CAN | Sender wiederholt ohne Ende | kein zweiter Knoten, der bestätigt |
| CAN | nur Fehler | Transceiver oder 120 Ω fehlen, unterschiedliche Bitraten |

Der vorletzte Fall überrascht viele beim ersten Versuch mit CAN. Ein Knoten allein am Bus bekommt nie ein ACK. Er hält seine eigene Botschaft für fehlerhaft und sendet sie in der Grundeinstellung immer wieder. Zum Üben hat der F103 einen Loop-back-Modus, in dem er die eigenen Botschaften empfängt und das fehlende ACK ignoriert. Einen passenden Filter braucht er zum Empfangen auch dort [1].

# Zum Ausprobieren

Das Bitmuster aus Abb. 2 lässt sich mit wenigen Zeilen erzeugen. Der Code sendet immer wieder ein `S` über USART2 an Pin PA2. Er setzt voraus, dass der F103 noch mit den 8 MHz nach dem Reset läuft, also ohne eigene Clock-Konfiguration.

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

Die kurze Lücke zwischen den Zeichen hat einen Grund. Kommen die `S` ohne Lücke und schaltet sich der Empfänger mittendrin ein, kann er ein Datenbit für das Startbit halten. Dann liest er dauerhaft ein falsches Zeichen und bemerkt keinen Fehler.

Beim NUCLEO-F103RB ist PA2 ab Werk mit dem virtuellen COM-Port des ST-Link verbunden [11]. Ein USB-Kabel und ein Terminalprogramm mit 115200 8N1 genügen. Bei der Blue Pill kommt ein USB-UART-Adapter dazu: PA2 an RX, GND an GND.

Im Terminal sollte eine Reihe von `S` erscheinen. Ein Logikanalysator an PA2 zeigt das Muster aus Abb. 2. Bei genau 8 MHz ergibt der Teiler 69 rund 115942 Baud, das sind 0,64 % zu viel. Ein Bit dauert rechnerisch 8,625 µs. Die Messung weicht davon etwas ab, weil auch der interne RC-Oszillator nicht genau mit 8 MHz läuft [2]. Wie viel Abweichung erlaubt ist, hängt vom Empfänger ab, hier also vom Adapter oder vom ST-Link.

{{< admonition tip "Noch ein Versuch" >}}
Aus dem `'S'` ein `'U'` machen und die Schleife mit der Lücke entfernen. Das `U` ist `0x55`, in Bits `0101 0101`. Mit Start- und Stoppbit wechselt die Leitung dann bei jedem Bit. Zwischen zwei steigenden Flanken liegen zwei Bitzeiten, rechnerisch also 17,25 µs. So lässt sich die Baudrate gut nachmessen. Die fehlende Lücke stört hier nicht, denn beim `U` passt jede fallende Flanke als Startbit.
{{< /admonition >}}

# Kurz zusammengefasst

- **UART** verbindet zwei Partner ohne gemeinsamen Takt. Beide müssen dasselbe Tempo eingestellt haben.
- **SPI** ist am schnellsten und kann in beide Richtungen gleichzeitig übertragen. Dafür braucht jeder Baustein eine eigene Auswahlleitung.
- **I2C** spricht viele Bausteine über zwei Leitungen an. Ohne Pull-ups geht nichts.
- **CAN** verbindet gleichberechtigte Knoten über lange Leitungen. Prüfsumme, Bestätigung und Wiederholung erledigt die Hardware.
- Das Tempo allein sagt wenig. Es zählt auch, wie groß der Rahmen ist.
- Im STM32 läuft es immer ähnlich ab: Takt, Pins, Tempo, einschalten, übertragen.

In Teil 2 geht es um UART und SPI auf Registerebene.

# Quellen

1. ST: [RM0008, Rev 21](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf), Pins S. 166 bis 168, CAN und USB S. 622, CAN Loop-back S. 659, CAN-Filter S. 662, CAN-Wiederholung S. 675, CAN-Teiler S. 684, SPI-Leitungen S. 702, SPI-Modi S. 704 und 705, SPI nur empfangen S. 708, SPI-CRC S. 715, I2C-PEC S. 770, UART-Rahmen S. 790 und 791, Abweichung der Baudrate S. 800
2. ST: [DS5319, Rev 20, Datenblatt STM32F103x8/xB](https://www.st.com/resource/en/datasheet/stm32f103c8.pdf), Anzahl der Schnittstellen S. 10, Geschwindigkeiten S. 19, Grenzwerte der Pins S. 37, interner Oszillator S. 54, I2C mit 400 kHz S. 68 und 69
3. ST: [DocID15060, Rev 7, Datenblatt STM32F103x4/x6](https://www.st.com/resource/en/datasheet/stm32f103c4.pdf), Anzahl der Schnittstellen S. 11
4. NXP: [UM10204, Rev 7.0, I2C-Spezifikation](https://www.pololu.com/file/0J435/UM10204.pdf) (Kopie bei Pololu), Pull-ups S. 8, Start und Stopp S. 9, ACK und NACK S. 10, Adresse und angehaltener Takt S. 12, Kapazität und Anstiegszeit S. 44
5. Bosch: [CAN Specification 2.0](http://esd.cs.ucr.edu/webres/can20.pdf), Vorrang und Wiederholung S. 9 und 10, Rahmen S. 12 bis 16, ACK S. 16, Pause S. 21, Stopfbits S. 24 (Seiten im PDF)
6. Texas Instruments: [SLOA101B, Introduction to the Controller Area Network](https://www.ti.com/lit/pdf/sloa101), Spannungen und Abschluss S. 7
7. Texas Instruments: [SLLA270, CAN Physical Layer Requirements](https://www.ti.com/lit/pdf/slla270), Leitungslängen S. 5
8. Texas Instruments: [SLLA037A, Interface Circuits for TIA/EIA-232-F](https://www.ti.com/lit/pdf/slla037), Spannungen S. 8 im PDF
9. ST: [Datenblatt STM32F411xC/xE](https://www.st.com/resource/en/datasheet/stm32f411ce.pdf), Ausstattung S. 13
10. ST: [DS14927, Rev 2, Datenblatt STM32C562](https://www.st.com/resource/en/datasheet/stm32c562ce.pdf), Ausstattung S. 2
11. ST: [UM1724, Rev 17, STM32 Nucleo-64](https://www.st.com/resource/en/user_manual/um1724-stm32-nucleo64-boards-mb1136-stmicroelectronics.pdf), USART2 am ST-Link S. 26
