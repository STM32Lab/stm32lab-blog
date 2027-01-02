---
title: "Was ist Low-Level? Schichten und der Preis der Abstraktion"
date: 2026-12-24
draft: false
translationKey: "what-is-low-level"
params:
  # Internal number, matches the local folder with the sources. Not shown on the page.
  nr: "002"
description: "Vom Register bis zur Anwendung: welche Schichten es gibt, was Abstraktion am STM32F103 kostet und wie Automotive-Software aufgebaut ist."
tags: ["STM32F103", "Low-Level", "HAL", "AUTOSAR", "Grundlagen"]
categories: ["Einstieg"]
---

Im Testprogramm zu diesem Beitrag schaltet der STM32F103 eine LED mit drei Maschinenbefehlen ein. Über die HAL-Bibliothek von ST sind es für dieselbe Aufgabe acht. Der Pin ist in beiden Fällen schon als Ausgang eingerichtet. Woher kommen die fünf zusätzlichen Befehle, und wann spielen sie eine Rolle?

<!--more-->

{{< admonition warning "Gilt für den STM32F103" >}}
Register, Adressen und Messwerte beziehen sich auf den **STM32F103**. Die Schichten gibt es überall, die Details sind je nach Chip verschieden. Deshalb immer im passenden **Reference Manual (RM)**, **Datenblatt (DS)** und **Errata Sheet (ES)** des eigenen Chips nachsehen.
{{< /admonition >}}

# Grundlagen

## Was bedeutet Low-Level?

Low-Level heißt: nah an der Hardware. Der Code arbeitet mit Registern, Adressen, Bits und Takten. High-Level heißt: nah an der Aufgabe. Dort steht „LED an“ oder „Temperatur senden“, und wie das elektrisch passiert, ist egal.

Eine feste Grenze gibt es nicht. Für jemanden, der Webseiten baut, ist C schon Low-Level. Für jemanden, der Assembler schreibt, ist C bequem. In diesem Beitrag ist Low-Level alles, was direkt auf Register zugreift, dazu Startup-Code und Linker-Skript.

{{< admonition tip "Merksatz" >}}
Low-Level ist keine Sprache, sondern eine **Blickrichtung**: Wie viel vom Chip muss man kennen, um die Zeile zu verstehen?
{{< /admonition >}}

## Die Schichten

```mermaid
flowchart TD
    APP["Anwendung<br/>LED blinkt, Messwert senden"]
    MW["Middleware und RTOS<br/>FreeRTOS, USB, Dateisystem"]
    DRV["Treiber<br/>HAL, LL oder eigener Treiber"]
    REG["Registerzugriff in C<br/>CMSIS-Namen"]
    ASM["Maschinenbefehle<br/>ldr, orr, str"]
    HW["Hardware<br/>Register, Bus, Pin"]

    APP --> MW
    APP --> DRV
    MW --> DRV
    DRV --> REG
    REG -->|"Compiler erzeugt"| ASM
    ASM --> HW

    style APP fill:#334155,color:#ffffff
    style MW fill:#334155,color:#ffffff
    style DRV fill:#2563eb,color:#ffffff
    style REG fill:#15803d,color:#ffffff
    style ASM fill:#15803d,color:#ffffff
    style HW fill:#d97706,color:#ffffff
```

*Abb. 1 – Vereinfachte Schichten einer Mikrocontroller-Firmware. Grün ist Low-Level, Blau der Übergang: Ein Treiber ist innen Low-Level und bietet nach außen eine einfachere Schnittstelle.*

Ganz oben steht die Anwendung, ganz unten die Hardware. Die unterste Schicht, die Software noch erreicht, sind Maschinenbefehle, die Register lesen und schreiben.

| Schicht | Beispiel | Was man dafür kennen muss |
| --- | --- | --- |
| Anwendung | `led_on()` | die Aufgabe |
| Middleware, RTOS | `vTaskDelay()` | Tasks, Prioritäten, Protokolle |
| HAL | `HAL_GPIO_WritePin()` | Bibliothek und Peripherie in groben Zügen |
| LL | `LL_GPIO_ResetOutputPin()` | Peripherie im Detail |
| Register | `GPIOC->BSRR = ...` | Reference Manual |
| Maschinenbefehl | `str r2, [r3, #16]` | Befehlssatz und Speicherkarte |

Drei Namen tauchen dabei immer wieder auf:

- **CMSIS** kommt von Arm. CMSIS-Core gibt Zugriff auf den Prozessorkern und die Peripherie, zum Beispiel über einheitliche Definitionen für SysTick und NVIC [1]. Namen wie `GPIOC->BSRR` stehen im Device-Header des Chipherstellers.
- **HAL** kommt von ST und soll möglichst portabel sein. Sie versteckt die Details von Mikrocontroller und Peripherie [2].
- **LL** kommt ebenfalls von ST und liegt näher an der Hardware. Viele Funktionen sind kurze Inline-Zugriffe auf Register. LL ist weniger portabel und nur für einen Teil der Peripherie verfügbar [2].

# Eine LED, drei Wege

Die Aufgabe ist immer gleich: Die LED der Bluepill hängt an PC13 und leuchtet, wenn der Pin auf Low liegt. Alle drei Varianten schalten denselben Pin. Sie unterscheiden sich nur darin, wie viel der Code vom Chip zeigt.

```mermaid
flowchart TD
    Z["Ziel: LED an PC13<br/>einschalten"]
    H["HAL<br/>HAL_GPIO_WritePin()"]
    L["LL<br/>LL_GPIO_ResetOutputPin()"]
    R["Register<br/>GPIOC->BSRR = ..."]
    HF["Prüft Sollzustand<br/>und verschiebt die Maske"]
    W["Ein Schreibzugriff auf<br/>ein Register von Port C"]
    P["PC13 geht auf Low<br/>LED leuchtet"]

    Z --> H
    Z --> L
    Z --> R
    H --> HF
    HF -->|"8 Befehle"| W
    L -->|"3 Befehle"| W
    R -->|"3 Befehle"| W
    W --> P

    style Z fill:#334155,color:#ffffff
    style H fill:#2563eb,color:#ffffff
    style HF fill:#2563eb,color:#ffffff
    style L fill:#2563eb,color:#ffffff
    style R fill:#15803d,color:#ffffff
    style W fill:#15803d,color:#ffffff
    style P fill:#d97706,color:#ffffff
```

*Abb. 2 – Drei Wege zur selben LED im Testprogramm mit `-O2`. Registerzugriff und LL benötigen jeweils drei Befehle. Bei der HAL sind es einschließlich Aufruf und Rückkehr acht.*

## Mit der HAL

```c
HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_RESET);
```

Port, Pin, Zustand. Welches Register dahintersteckt, sieht man nicht.

## Mit LL

```c
LL_GPIO_ResetOutputPin(GPIOC, LL_GPIO_PIN_13);
```

Der Aufbau ist fast gleich, nur der Zustand steckt schon im Funktionsnamen. LL schreibt dabei in `BRR`, das Register, das Pins nur zurücksetzt [3]. Der Effekt ist derselbe wie über `BSRR`.

HAL und LL lassen sich hier mischen: PC13 mit `HAL_GPIO_Init()` einrichten und danach mit LL schalten. Das geht, weil der GPIO-Treiber ohne HAL-Handle auskommt [2].

## Mit Registern

```c
/* Bits 31:16 of BSRR reset a pin, bits 15:0 set it. */
GPIOC->BSRR = GPIO_BSRR_BR13;
/* Alternative: GPIOC->BSRR = (1U << 29); */
```

Hier muss man wissen, dass die obere Hälfte von `BSRR` Pins zurücksetzt: 13 + 16 = 29 [3].

## Was der Compiler daraus macht

Aus der Registerzeile macht der Compiler (GCC 15.3, `-O2`):

```asm
mov.w  r2, #536870912     @ 0x20000000 = 1 << 29
ldr    r3, [pc, #4]       @ GPIOC base address 0x40011000
str    r2, [r3, #16]      @ offset 0x10 = BSRR
```

Drei Befehle: Wert laden, Adresse laden, schreiben. Die Adresse steht als Konstante im Flash hinter dem Code, im Literalpool, und `ldr` holt sie von dort. Die Adresse `0x40011000` und der Offset `0x10` stehen genau so im Reference Manual [3]. Tiefer kommt Software nicht, ab hier übernimmt die Hardware.

Beim HAL-Aufruf laufen diese acht Befehle, Aufruf und Rückkehr mitgezählt:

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

Am Ende steht derselbe Schreibzugriff auf `BSRR`. Die fünf Befehle mehr entstehen durch Parameter, Aufruf, Abfrage, Schieben und Rücksprung.

# Der Preis der Abstraktion

## Gemessen: Flash

Die Flash-Tabelle beantwortet eine andere Frage als die Befehle oben, denn hier zählt die Initialisierung mit. Dasselbe kleine Programm wurde dreimal gebaut: Takt für Port C einschalten, PC13 als Ausgang einstellen, LED an. Die Tabelle zeigt, wie viel Flash gegenüber einem leeren `main()` dazukommt.

| Variante | `-O2` | `-Os` |
| --- | --- | --- |
| Register | 56 Byte | 56 Byte |
| LL | 168 Byte | 152 Byte |
| HAL | 640 Byte | 524 Byte |

Der größte Teil bei der HAL ist `HAL_GPIO_Init()` mit 540 Byte bei `-O2`. Die Funktion kann alle Pins und alle Modi einstellen, auch wenn nur ein einziger Ausgang gebraucht wird.

Dieser Preis fällt aber nur einmal an. Danach wurde PA5 als zweiter Ausgang eingerichtet, ebenfalls mit `-O2`:

| Variante | Zusätzlicher Flash für PA5, mit Takt für Port A |
| --- | --- |
| Register | 28 Byte |
| LL | 132 Byte |
| HAL | 32 Byte |

LL wächst beim zweiten Pin am stärksten. Am Takt für Port A liegt das kaum, wie ein Kontrollversuch zeigt. Kommt zu PA5 noch PA6 dazu, also gleicher Port und gleiches Konfigurationsregister, ergibt sich mit `-O2`:

| Variante | Zusätzlicher Flash für PA6 |
| --- | --- |
| Register | 16 Byte |
| LL | 120 Byte |
| HAL | 12 Byte |

Die Hauptursache ist die Bitposition. LL berechnet sie aus der Pinmaske mit den Befehlen `rbit` und `clz`. `rbit` steht im verwendeten CMSIS-Header als Inline-Assembler, deshalb kann der Compiler das Ergebnis nicht vorab ausrechnen. Der Code dafür landet bei jedem Pin erneut im Flash. Wird die Berechnung testweise durch eine ersetzt, die der Compiler auflösen kann, sinken die 132 Byte für PA5 auf 48 Byte. Die HAL ruft dagegen nur ihre schon vorhandene Funktion ein weiteres Mal auf.

{{< admonition tip "Das heißt" >}}
Die HAL ist beim **ersten** Pin teuer. Beim zweiten sind es nur noch **4 Byte** mehr als mit Registern. Bei 64 KiB Flash sind 640 Byte rund **1 %**. Das ist oft egal, sollte aber eine bewusste Entscheidung sein.
{{< /admonition >}}

Verglichen wurde nur GPIO, mit GCC 15.3 und HAL-Treiber v1.1.9 [7]. `assert_param` und LTO waren aus, `HAL_Init()` und die Taktkonfiguration sind nicht enthalten. Gebaut wurde jeweils mit `-O2` oder `-Os` und diesen Optionen:

```text
-mcpu=cortex-m3 -mthumb -mfloat-abi=soft -DSTM32F103xB -DNDEBUG
-ffunction-sections -fdata-sections
--specs=nano.specs --specs=nosys.specs -Wl,--gc-sections
```

Gemessen ist der Zuwachs in der Spalte `text` von `arm-none-eabi-size` gegenüber dem leeren Programm. `text` enthält Code und schreibgeschützte Daten [8]. Initialisierte Variablen (`data`) gibt es in diesen Programmen nicht. Bei LL wird der Pin mit `LL_GPIO_SetPinMode()`, `LL_GPIO_SetPinSpeed()` und `LL_GPIO_SetPinOutputType()` eingerichtet. Andere Peripherie, Versionen und Einstellungen ergeben andere Zahlen.

## Warum ist ein CubeMX-Blink viel größer?

Wer mit CubeMX ein Blink-Projekt erzeugt, landet bei mehreren KB. Das ist kein Widerspruch: Die Tabellen oben zeigen nur den GPIO-Teil, ein CubeMX-Projekt bringt deutlich mehr mit. Zum Vergleich wurde ein Blink im typischen CubeMX-Aufbau nachgebaut, mit `HAL_Init()`, 72 MHz über HSE und PLL und `HAL_Delay()`. Hier zählt der gesamte Flash, einschließlich Vektortabelle und Startup-Code. Das ist `text + data`, denn die Startwerte initialisierter Variablen liegen ebenfalls im Flash. Beim CubeMX-Aufbau sind das 12 Byte (`-Os`: 2912 + 12). Die Summe entspricht der Größe der `.bin`-Datei:

| Programm | Optimierung | Flash gesamt |
| --- | --- | --- |
| Leeres `main()` | `-Os` | 592 Byte |
| GPIO-Test mit HAL | `-Os` | 1116 Byte |
| CubeMX-Aufbau ohne Taktkonfiguration | `-Os` | 1588 Byte |
| CubeMX-Aufbau komplett | `-Os` | 2924 Byte |
| CubeMX-Aufbau komplett | `-O0` | 4616 Byte |

Der größte Posten ist nicht die LED, sondern der Takt: Bei `-O0` braucht `HAL_RCC_OscConfig()` allein 1284 Byte, `HAL_GPIO_Init()` 732 Byte. Echte Projekte weichen davon ab, je nach Modulen, Version und Optionen.

Dass sich der GPIO-Teil trotzdem einzeln messen lässt, hat drei Gründe:

1. **Die Funktionen sind eigenständig.** `HAL_GPIO_Init()` und `HAL_GPIO_WritePin()` brauchen weder `HAL_Init()` noch die HAL-Zeitbasis. Es genügt, die Datei `stm32f1xx_hal_gpio.c` mitzubauen. Bei LL reichen die Header.
2. **Der Linker wirft Unbenutztes weg.** Mit `-ffunction-sections` liegt jede Funktion in einem eigenen Abschnitt, und `--gc-sections` entfernt Abschnitte, auf die nichts verweist [9].
3. **Das leere Programm wird abgezogen.** Vektortabelle und Startup-Code stecken in jeder Variante. Übrig bleibt, was die LED-Aufgabe selbst kostet: 1116 − 592 = 524 Byte.

{{< admonition tip "Schlussfolgerung" >}}
Die HAL ist kein fester Block. Mit eigenen Abschnitten pro Funktion kann der Linker **viele ungenutzte Funktionen entfernen**, und deshalb lässt sich ein Teil wie GPIO einzeln messen. Ein fertiges Projekt ist groß, weil es viele Teile benutzt, nicht weil das Schalten einer LED so teuer ist.
{{< /admonition >}}

Ganz genau trifft „nur bezahlen, was man aufruft“ aber nicht zu:

- Was im Flash bleibt, hängt auch von referenzierten Daten, der Vektortabelle und dem Linker-Skript ab. Im CubeMX-Aufbau bleibt zum Beispiel `SysTick_Handler` erhalten, weil die Vektortabelle darauf verweist. Im C-Code ruft ihn niemand auf.
- Eine eingebundene Funktion kann Code für Betriebsarten enthalten, die das Programm nie nutzt. `HAL_GPIO_Init()` ist dafür das beste Beispiel.

## Gezählt: Befehle

Wie viele Takte die drei oder acht Befehle brauchen, hängt unter anderem von den Flash-Wartezyklen ab und wurde hier nicht gemessen.

Für eine LED spielen fünf Befehle mehr keine Rolle. In einer Interrupt-Routine, die 100 000-mal pro Sekunde läuft, sind es schon 500 000 zusätzliche Befehle pro Sekunde, wenn der Compiler dort denselben Code erzeugt.

ST schreibt selbst, dass die HAL durch die hohe Abstraktion Mehraufwand verursachen kann [2].

## Abstraktion ohne Aufpreis

Abstraktion muss zur Laufzeit nichts kosten. Ein kleiner eigener Treiber:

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

Der Aufruf `gpio_clear(GPIOC, 13U)` ergibt bei `-O2` und `-Os` exakt dieselben Maschinenbefehle wie die Registerzeile. Port und Pin stehen beim Übersetzen fest, also rechnet der Compiler alles vorher aus und lässt auch die Prüfung weg.

Die Prüfung ist trotzdem wichtig: `GPIO_PIN_13` aus der HAL ist eine Maske mit dem Wert 8192, keine Pinnummer. Ohne Prüfung würde der Helfer damit um 8208 Stellen schieben, und das ist in C undefiniert. Mit Prüfung kommt `GPIO_ERR_INVALID_PIN` zurück, und kein Register ändert sich.

{{< admonition warning "Kleine Masken rutschen durch" >}}
`GPIO_PIN_0` bis `GPIO_PIN_3` haben die Werte 1, 2, 4 und 8 und sehen damit wie gültige Pinnummern aus. Wer `GPIO_PIN_3` als `pin_index` übergibt, setzt versehentlich **Pin 8** zurück. Das kann die Prüfung nicht erkennen.
{{< /admonition >}}

## Wenn die Abstraktion undicht wird

Der zweite Preis steht in keiner Tabelle. Joel Spolsky hat ihn 2002 so formuliert [4]:

> All non-trivial abstractions, to some degree, are leaky.

Sinngemäß: Jede nicht triviale Abstraktion ist irgendwo undicht. Früher oder später kommt ein Detail von unten nach oben durch.

Ein Beispiel vom STM32F103x8/xB: SDA und SCL liegen außen auf High, aber der interne Analogfilter des I2C meldet weiter Low. Das kann nach dem Einschalten oder durch elektrostatische Entladung passieren. Das `BUSY`-Flag ist dann gesetzt. Ein Reset löscht es nur, solange er anliegt, danach ist es sofort wieder da. ST beschreibt als Abhilfe 15 Schritte: Über Pegelwechsel an den GPIO-Pins werden die Filterausgänge aktualisiert, danach wird die I2C-Peripherie zurückgesetzt [5].

Bleibt `BUSY` gesetzt, kann `HAL_I2C_Master_Transmit()` mit `HAL_BUSY` zurückkehren. Für diese erste Prüfung sieht der Treiber ein Timeout von 25 ms vor, das eine laufende HAL-Zeitbasis braucht [7]. Denselben Rückgabewert gibt es aber auch, wenn das Handle noch mit einer anderen Übertragung beschäftigt ist. Der Rückgabewert allein verrät die Ursache also nicht. Dafür muss man den Zustand der Hardware verstehen.

{{< admonition warning "Merksatz" >}}
Abstraktion spart Arbeit, solange alles läuft. Bei der **Fehlersuche** muss man die Schicht darunter trotzdem kennen.
{{< /admonition >}}

# Vor- und Nachteile

## Low-Level

| Vorteile | Nachteile |
| --- | --- |
| Kleiner Code, direkter Einfluss auf die Befehlsfolge | Mehr Zeit bis zum ersten Ergebnis |
| Jede Zeile lässt sich mit dem Reference Manual prüfen | Ein falsches Bit fällt oft erst am Chip auf |
| Alle Funktionen der Peripherie nutzbar | Kaum portabel, schon der STM32F4 hat andere GPIO-Register |
| Keine fremde Bibliothek nötig | Fehlerbehandlung und Tests muss man selbst bauen |

## High-Level

| Vorteile | Nachteile |
| --- | --- |
| Schnell am Ziel, viele Beispiele | Je nach Implementierung zusätzlicher Flash- und Laufzeitbedarf |
| Leichter auf andere Chips übertragbar | Timing schwerer vorherzusagen |
| Lesbar ohne Registerkenntnisse | Fehler liegen manchmal in einer Schicht, die man nicht kennt |
| USB oder Netzwerk sind ohne fertigen Stack kaum zu stemmen | Abhängig von Pflege und Fehlern der Bibliothek |

## Was passt wann?

- **Register oder LL:** kurze Interrupt-Routinen, enges Timing, wenig Flash, Bootloader, Fehlersuche
- **HAL:** Prototypen, komplexe Peripherie wie USB, Projekte für mehrere STM32-Familien
- **Beides:** ST sieht die Mischung ausdrücklich vor. Bei GPIO ist das unproblematisch. Bei Treibern mit Handle, etwa I2C, ist Vorsicht nötig: Nach direkten Registeränderungen passt der im Handle gespeicherte Zustand womöglich nicht mehr zur Hardware [2].

# Blick ins Auto

## Schichten nach AUTOSAR

In Steuergeräten ist die Aufteilung in Schichten standardisiert. AUTOSAR Classic unterscheidet auf oberster Ebene drei Softwareschichten: Anwendung, Runtime Environment (RTE) und Basissoftware. Die Basissoftware ist weiter unterteilt [6].

```mermaid
flowchart TD
    A["Application Layer"]
    R["Runtime Environment (RTE)"]
    S["Services Layer"]
    E["ECU Abstraction Layer"]
    M["Microcontroller<br/>Abstraction Layer (MCAL)"]
    C["Complex Drivers"]
    U["Mikrocontroller"]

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

*Abb. 3 – Schichten der AUTOSAR Classic Platform, vereinfacht nach [6]. Grün sind die Teile mit direktem Hardwarezugriff. Die Pfeile zeigen ausgewählte Zugriffswege. Complex Drivers gehören ebenfalls zur Basissoftware.*

## Vergleich mit einem STM32-Projekt

Die Zuordnung ist nur ein grober Vergleich, damit man sich etwas darunter vorstellen kann:

| AUTOSAR Classic | Aufgabe laut AUTOSAR [6] | Im kleinen STM32-Projekt etwa |
| --- | --- | --- |
| Application Layer | Anwendungslogik ausführen | Funktion zur LED-Steuerung |
| RTE | Kommunikation der Softwarekomponenten, Zugang zu Diensten | keine eigene Schicht, Funktionen werden direkt aufgerufen |
| Services Layer | Betriebssystem, Netzwerk, Speicher, Diagnose | FreeRTOS, Dateisystem |
| ECU Abstraction Layer | macht unabhängig vom Aufbau des Steuergeräts | `board.h`: LED an PC13 oder PA5 |
| MCAL | macht unabhängig vom Mikrocontroller | HAL oder eigener Treiber |

Zwei Dinge fallen auf:

- **Die unterste Schicht ist Low-Level.** Der MCAL enthält Treiber mit direktem Zugriff auf den Mikrocontroller. Innen hängt er vom Chip ab, nach oben ist die Schnittstelle standardisiert [6].
- **Es gibt einen offiziellen Weg an den Schichten vorbei.** Complex Drivers reichen von der Hardware bis zur RTE. Sie sind unter anderem für Funktionen mit sehr hohen Timing-Anforderungen gedacht [6].

{{< admonition tip "Das heißt" >}}
Auch in einer streng geschichteten Architektur verschwindet Low-Level nicht. Hardwarezugriffe sind in **dafür vorgesehenen Modulen** gebündelt, damit der Rest davon nichts wissen muss.
{{< /admonition >}}

# Warum Low-Level in diesem Blog?

Unter jedem HAL-Treiber liegen am Ende Registerzugriffe. Wer sie einmal selbst geschrieben hat, liest auch die HAL anders.

- **Fehler finden:** Bleibt die LED an PC13 dunkel, ist `RCC->APB2ENR` die erste Anlaufstelle. Ist dort das Bit `IOPCEN` (Bit 4) nicht gesetzt, hat Port C keinen Takt. In GDB zeigt das `x/wx 0x40021018`.
- **Dokumentation lesen:** Reference Manual, Datenblatt und Errata Sheet beschreiben Register, keine HAL-Funktionen.
- **Entscheiden können:** Ob 640 Byte oder fünf Befehle stören, lässt sich nur beurteilen, wenn man beide Seiten kennt.
- **Übertragbar:** Takt einschalten, Pin einstellen, Flag abfragen. Die Registernamen ändern sich von Chip zu Chip, die Denkweise bleibt.

Das ist kein Argument gegen die HAL. Für ein Produkt mit Termin ist sie oft die vernünftige Wahl. Hier geht es ums Verstehen, und dafür ist der längere Weg der bessere.

# Quellen

1. Arm: [CMSIS-Core (Cortex-M), Overview](https://arm-software.github.io/CMSIS_6/main/Core/index.html)
2. ST: [UM1850, Rev 3, Description of STM32F1 HAL and low-layer drivers](https://www.st.com/resource/en/user_manual/um1850-description-of-stm32f1-hal-and-lowlayer-drivers-stmicroelectronics.pdf), HAL und LL im Vergleich S. 1 und 40, gemeinsame Nutzung S. 46 (Abschnitt 5.2), Mehraufwand S. 1182
3. ST: [RM0008, Rev 21](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf), Adresse von Port C S. 51, RCC_APB2ENR S. 112 bis 114, GPIOx_BSRR S. 173, GPIOx_BRR S. 174
4. Joel Spolsky: [The Law of Leaky Abstractions](https://www.joelonsoftware.com/2002/11/11/the-law-of-leaky-abstractions/), 11.11.2002
5. ST: [ES096, Rev 15, Errata Sheet STM32F103x8/xB](https://www.st.com/resource/en/errata_sheet/cd00190234-stm32f101x8-b-stm32f102x8-b-and-stm32f103x8-b-medium-density-device-limitations-stmicroelectronics.pdf), Abschnitt 2.8.7, S. 20
6. AUTOSAR: [Layered Software Architecture, Classic Platform R24-11, Document ID 53](https://www.autosar.org/fileadmin/standards/R24-11/CP/AUTOSAR_CP_EXP_LayeredSoftwareArchitecture.pdf), Seiten 22 bis 29
7. ST: [STM32F1 HAL-Treiber v1.1.9](https://github.com/STMicroelectronics/stm32f1xx-hal-driver/tree/v1.1.9), Quellcode für den Vergleich, I2C-Verhalten in [stm32f1xx_hal_i2c.c](https://github.com/STMicroelectronics/stm32f1xx-hal-driver/blob/v1.1.9/Src/stm32f1xx_hal_i2c.c)
8. GNU Binutils: [size](https://sourceware.org/binutils/docs/binutils/size.html), Bedeutung der Spalten im Berkeley-Format
9. GNU ld: [Options](https://sourceware.org/binutils/docs/ld/Options.html), Beschreibung von `--gc-sections`
