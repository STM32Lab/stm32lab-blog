---
title: "Disassembly lesen: Warum steht da ein LDR, obwohl nur geschrieben wird?"
date: 2027-01-09
draft: false
translationKey: "disassembly"
params:
  # Internal number, matches the local folder with the sources. Not shown on the page.
  nr: "008"
  code:
    copy: true
    maxShownLines: 60
description: "Was macht der Compiler aus einer Zeile C für den STM32F103? Mit objdump und GDB einen GPIO-Zugriff lesen und herausfinden, warum eine Warteschleife hängen bleibt."
tags: ["STM32F103", "Disassembly", "Assembler", "GDB", "Grundlagen"]
categories: ["Fehlersuche"]
---

Die LED auf der Blue Pill soll leuchten. Der Pin ist schon als Ausgang eingerichtet. Es fehlt noch eine Zeile.

```c
GPIOC->BSRR = (1U << 29);
```

Daraus macht der Compiler in diesem Beispiel drei Befehle.

```asm
mov.w  r2, #536870912
ldr    r3, [pc, #4]
str    r2, [r3, #16]
```

`str` steht für *Store*, also schreiben. Das war zu erwarten. Aber `ldr` steht für *Load*, also lesen.

**Was liest der STM32 hier eigentlich?** Den alten Zustand der LED braucht er doch gar nicht.

<!--more-->

{{< admonition warning "Gilt für den STM32F103" >}}
Die Beispiele sind für den Cortex-M3 im STM32F103 übersetzt. Zum Nachmachen reichen die Arm GNU Toolchain und die Datei `disassembly.c`. Die Blue Pill kann in der Schublade bleiben.
{{< /admonition >}}

# Woher kommen diese drei Zeilen?

Der Compiler übersetzt den C-Code in Assemblersprache. Der Assembler macht aus den Assemblerbefehlen Maschinencode. Der Linker setzt die einzelnen Teile des Programms zusammen und legt fest, wo sie im Speicher liegen.

Mit einem Disassembler kann man sich den Maschinencode wieder als lesbare Befehle anzeigen lassen. Diese Darstellung heißt **Disassembly**.

Das Disassembly einer ganzen Firmware füllt schnell ein paar Tausend Zeilen. Zum Glück kann man sich auch eine einzelne Funktion anzeigen lassen.

## Eine Funktion reicht

Für den Versuch steht die Zeile von oben in einer eigenen Funktion. Damit sich die Datei ohne ein STM32-Projekt übersetzen lässt, ist die Adresse von `GPIOC->BSRR` hier direkt angegeben [1].

```c
#include <stdint.h>

#define GPIOC_BSRR (*(volatile uint32_t *)0x40011010U)

void led_on_bsrr(void)
{
    GPIOC_BSRR = (1U << 29);
}
```

Im Verzeichnis mit der Datei `disassembly.c` reichen zwei Aufrufe.

```bash
arm-none-eabi-gcc -mcpu=cortex-m3 -mthumb -std=c11 -ffreestanding \
    -O2 -g3 -Wall -Wextra -c disassembly.c -o disassembly.o

arm-none-eabi-objdump --disassemble=led_on_bsrr disassembly.o
```

Mit `-c` endet der erste Aufruf bei der Objektdatei. Dadurch sind weder eine `main()` noch ein Startup-Code oder ein Linkerskript nötig. `-O2` schaltet die Optimierung ein, `-g3` ergänzt Informationen für den Debugger. Beides geht gleichzeitig. Die vollständige Datei enthält auch die drei Funktionen für die weiteren Versuche.

So sieht der Ausschnitt mit GCC 15.3.1 und GNU objdump 2.45.1 aus [2]. Mit einer anderen Version können die Register und Adressen anders aussehen.

```asm
00000000 <led_on_bsrr>:
   0:  f04f 5200   mov.w  r2, #536870912    @ 0x20000000
   4:  4b01        ldr    r3, [pc, #4]    @ (c <led_on_bsrr+0xc>)
   6:  611a        str    r2, [r3, #16]
   8:  4770        bx     lr
   a:  bf00        nop
   c:  40011000    .word  0x40011000
```

Jetzt sind es auf einmal sechs Zeilen. Welche davon schalten die LED ein?

# Wie liest man eine Zeile?

Am einfachsten ist der Einstieg bei dem Befehl, der zu erwarten war. Irgendwo muss der Wert ja in das Register geschrieben werden.

```asm
6:   611a    str    r2, [r3, #16]
```

| Teil | Bedeutung |
| --- | --- |
| `6:` | Der Befehl beginnt hier bei Offset `0x06` im Codeabschnitt `.text`. |
| `611a` | Das ist der Maschinenbefehl in hexadezimaler Darstellung. |
| `str` | Schreibe ein 32-Bit-Wort in den Speicher. |
| `r2` | In diesem CPU-Register steht der Wert, der geschrieben wird. |
| `[r3, #16]` | Die Zieladresse ergibt sich aus dem Inhalt von `r3` plus 16 Byte. |

Das Wort *Register* kommt beim STM32 an zwei Stellen vor. `r2` und `r3` sind Register **im Prozessorkern**. `BSRR` ist ein Register **im GPIO-Port**. Der Kern erreicht es über eine Speicheradresse.

Die eckigen Klammern sind dabei eine gute Orientierung. Was zwischen ihnen steht, beschreibt hier die Adresse. Das `#` vor der 16 bedeutet, dass die Zahl direkt im Befehl steckt [3].

Die ganze Zeile lässt sich jetzt schon lesen. **Schreibe den Inhalt von `r2` an die Adresse `r3 + 16`.** Es fehlen nur noch die beiden Inhalte.

## Was steht in r2?

```asm
0:   f04f 5200   mov.w   r2, #536870912    @ 0x20000000
```

Die Zahl sieht im Dezimalsystem etwas unhandlich aus. Hinter dem `@` hat `objdump` sie schon umgerechnet. `0x20000000` ist genau die Maske `1U << 29` aus der C-Zeile.

Die LED der üblichen Blue Pill hängt an **PC13** und leuchtet bei Low. Im Bit Set/Reset Register setzen die unteren 16 Bits den jeweiligen Ausgang auf High. Die oberen 16 setzen ihn auf Low. Für PC13 ist das Bit 13 + 16 = **29** [1].

Wo ist eigentlich der Schiebebefehl für `<< 29` geblieben? Beide Zahlen sind beim Übersetzen bekannt. Der Compiler hat die Maske bereits ausgerechnet.

## Was steht in r3?

```asm
4:   4b01       ldr    r3, [pc, #4]    @ (c <led_on_bsrr+0xc>)
```

Die Abkürzung `pc` steht für *Program Counter*, den Programmzähler. Hier lohnt sich der Blick ganz nach rechts. Das kleine `c` im Kommentar ist eine Hexadezimalzahl. An der Stelle `0x0C` steht die letzte Zeile der Ausgabe.

```asm
c:   40011000   .word  0x40011000
```

Dort liegt eine Konstante. Solche Konstanten legt der Compiler gern in der Nähe des Codes ab. Diesen Bereich nennt man *Literalpool*.

`ldr` holt den Wert **von der Stelle `0x0C`**. Danach steht **der Wert `0x40011000`** in `r3`. Das ist die Basisadresse von Port C. Auf den Port selbst hat der Prozessor bis hierhin noch gar nicht zugegriffen.

{{< admonition tip "Warum 0x0C? 4 + 4 ergibt doch 8." >}}
Bei diesem Thumb-Befehl rechnet der Cortex-M3 mit der Befehlsadresse plus vier Byte, abgerundet auf eine durch vier teilbare Adresse [3]. Der Befehl steht bei `0x04`. Damit ist die Basis `0x08`. Erst jetzt kommt der Offset `#4` aus der Klammer dazu. Das ergibt `0x0C`.
{{< /admonition >}}

## Wo landet der Wert?

Jetzt geht es zurück zum `str`.

| Was ist bekannt? | Wert |
| --- | --- |
| Inhalt von `r2` | `0x20000000` |
| Inhalt von `r3` | `0x40011000` |
| Offset `#16` in Hexadezimaldarstellung | `0x10` |
| Zieladresse | `0x40011010` |

Im Reference Manual steht für `GPIOx_BSRR` der Offset `0x10` [1]. Zur Basisadresse von Port C addiert, ergibt er genau die Adresse aus der C-Datei.

Damit ist die Frage vom Anfang beantwortet. **Der STM32 liest die Adresse von Port C aus dem Literalpool und schreibt anschließend die Maske in das BSRR.** Das `BSRR` wird dabei kein einziges Mal gelesen.

## Und die übrigen drei Zeilen?

Mit `bx lr` kehrt die Funktion zum Aufrufer zurück. Im Link Register (`lr`) steht dafür die Rücksprungadresse. Das `nop` dahinter füllt hier zwei Byte auf, damit die Konstante an einer durch vier teilbaren Adresse liegt. Die Zeile mit `.word` enthält die Konstante selbst.

Beim normalen Aufruf führt der Kern also **drei Befehle für den GPIO-Zugriff und einen für die Rückkehr** aus. Das `nop` erreicht er gar nicht.

Noch etwas fällt auf. Vom ersten zum zweiten Befehl springt die Adresse von `0` auf `4`, danach von `4` auf `6`. Der Cortex-M3 kennt 16 und 32 Bit lange Thumb-Befehle. Die Endung `.w` kennzeichnet die breite Kodierung, `.n` die schmale. Das `str` bei `0x06` ist nur zwei Byte lang und schreibt trotzdem vier Byte.

# Wie sähe ein echter Lesezugriff auf den Port aus?

Die LED lässt sich auch über das Ausgangsregister `ODR` einschalten. Dazu wird Bit 13 gelöscht, die übrigen Bits bleiben stehen.

```c
GPIOC->ODR &= ~(1U << 13);
```

Im Disassembly der zweiten Funktion stehen diesmal **zwei** Ladebefehle.

```bash
arm-none-eabi-objdump --disassemble=led_on_odr disassembly.o
```

```asm
00000010 <led_on_odr>:
  10:  4a02        ldr    r2, [pc, #8]    @ (1c <led_on_odr+0xc>)
  12:  68d3        ldr    r3, [r2, #12]
  14:  f423 5300   bic.w  r3, r3, #8192    @ 0x2000
  18:  60d3        str    r3, [r2, #12]
  1a:  4770        bx     lr
  1c:  40011000    .word  0x40011000
```

Der erste `ldr` holt wieder die Basisadresse von Port C, diesmal nach `r2`. Beim zweiten steht in der Klammer jetzt `r2` statt `pc`.

`0x40011000 + 12 = 0x4001100C`

Das ist die Adresse von `GPIOC->ODR`. Der zweite `ldr` liest den Inhalt des Ausgangsregisters. `bic` (*Bit Clear*) löscht Bit 13 in der Kopie in `r3`. Erst der `str` schreibt die Kopie zurück.

Ein Gedankenbeispiel: PC14 ist ein weiterer Ausgang und liegt auf Low. (Auf der Blue Pill hängt an diesem Pin meist der 32-kHz-Quarz [1].) Was passiert, wenn eine Interrupt-Routine genau nach dem zweiten `ldr` den Ausgang PC14 auf High setzt? In der Kopie steht noch der alte Zustand von PC14. Der `str` schreibt ihn mit zurück. Damit kann eine Zeile, in der nur die 13 vorkommt, auch **PC14** verändern.

Beim Schreiben ins `BSRR` gibt es diese alte Kopie gar nicht. Genau deshalb lohnt sich der Vergleich der beiden Funktionen. Wie so ein verlorener Schreibzugriff entsteht und was dagegen hilft, steht im Beitrag [Race Conditions]({{< relref "race-conditions" >}}).

# Zum Ausprobieren

## Liest der STM32 den Wert noch einmal?

Eine Funktion wartet, bis ein Wert ungleich null ist. Der Zeiger auf diesen Wert wird als erstes Argument in `r0` übergeben [4].

```c
void wait_flag(volatile const uint32_t *flag)
{
    while (*flag == 0U) {
    }
}
```

`const` bedeutet hier, dass die Funktion den Wert über diesen Zeiger nur lesen darf. `volatile` sagt dem Compiler, dass sich der Wert auch außerhalb des für ihn sichtbaren Programmablaufs ändern kann [5].

In `wait_plain()` fehlt nur das `volatile`. Der Zeiger selbst bleibt in beiden Varianten gleich. Dieser Aufruf zeigt beide Funktionen.

```bash
arm-none-eabi-objdump -d disassembly.o
```

```asm
00000020 <wait_flag>:
  20:  6803        ldr    r3, [r0, #0]
  22:  2b00        cmp    r3, #0
  24:  d0fc        beq.n  20 <wait_flag>
  26:  4770        bx     lr

00000028 <wait_plain>:
  28:  6803        ldr    r3, [r0, #0]
  2a:  b103        cbz    r3, 2e <wait_plain+0x6>
  2c:  4770        bx     lr
  2e:  e7fe        b.n    2e <wait_plain+0x6>
```

Beide Funktionen haben vier Befehle. In beiden steht genau einmal `ldr`. Angenommen, beim ersten Lesen steht im Speicher eine Null. **Welche der beiden Funktionen kommt ein zweites Mal beim `ldr` vorbei?**

Ein Tipp zum Lesen. Die Zahl unmittelbar hinter `beq.n` oder `b.n` ist das Sprungziel in hexadezimaler Schreibweise. Bei `cbz` steht es hinter dem Komma.

### Mit volatile

`cmp` vergleicht den geladenen Wert mit null. Bei Gleichheit springt `beq` (*Branch if Equal*) zur Adresse `0x20`. Dort steht der `ldr`. Die CPU liest den Wert erneut. Sobald er ungleich null ist, geht es über `bx lr` zurück.

### Ohne volatile

`cbz` (*Compare and Branch if Zero*) springt bei null zur Adresse `0x2E`. Dort steht diese Zeile.

```asm
2e:   e7fe   b.n   2e <wait_plain+0x6>
```

Der Befehl an Adresse `0x2E` springt zur Adresse **`0x2E`**. Immer wieder. Selbst wenn sich der Wert im Speicher jetzt ändert, bekommt die CPU davon in dieser Schleife nichts mehr mit.

```mermaid
flowchart TD
    V["wait_flag · 0x20 lesen"] --> C{"Wert gleich 0?"}
    C -->|Ja| V
    C -->|Nein| R["Rückkehr"]
    P["wait_plain · 0x28 lesen"] --> Z{"Wert gleich 0?"}
    Z -->|Nein| R
    Z -->|Ja| B["0x2E · Sprung auf sich selbst"]
    B --> B
```

*Abb. 1 – Bei der ersten Funktion liegt der Lesezugriff innerhalb der Schleife. Bei der zweiten liegt er davor. Beide Abläufe stammen aus dem hier gezeigten Build mit `-O2`.*

{{< admonition warning "Nur zum Übersetzen" >}}
Beide Schleifen können unbegrenzt warten. In einer Anwendung muss geklärt sein, was passiert, wenn das erwartete Ereignis ausbleibt. Ein Timeout mit Fehlerbehandlung ist eine Möglichkeit. `volatile` allein macht mehrere Zugriffe nicht atomar. Für die Synchronisation zwischen Threads braucht es weitere Maßnahmen.
{{< /admonition >}}

## Warum lief das gestern noch?

Dieselbe Datei lässt sich auch ohne Optimierung übersetzen.

```bash
arm-none-eabi-gcc -mcpu=cortex-m3 -mthumb -std=c11 -ffreestanding \
    -O0 -g3 -Wall -Wextra -c disassembly.c -o disassembly_O0.o

arm-none-eabi-objdump --disassemble=wait_plain disassembly_O0.o
```

Mit GCC 15.3.1 springt `beq.n` jetzt von `0x62` zurück nach `0x5C`. Bei `0x5C` holt der Prozessor den Zeiger vom Stack, bei `0x5E` liest er den Wert über diesen Zeiger. Ohne `volatile` und trotzdem bei jedem Durchlauf.

Das gilt nicht nur für `-O0`. Auch mit `-Og`, das viele Projekte für den Debug-Build verwenden, liest `wait_plain()` hier bei jedem Durchlauf neu.

| Optimierung | `wait_plain()` in diesem Beispiel |
| --- | --- |
| `-O0`, `-Og` | Liest den Wert bei jedem Durchlauf neu. |
| `-O1`, `-O2`, `-O3`, `-Os` | Liest den Wert einmal. Bei null endet die Schleife nie. |

Wer nur den Debug-Build ausprobiert, merkt vom fehlenden `volatile` womöglich gar nichts. Der Fehler zeigt sich erst im optimierten Build. Dass der Compiler den Wert mit `-O0` oder `-Og` hier erneut lädt, ist keine Zusicherung für den nächsten Build.

# Welche Befehle reichen für den Anfang?

| Befehl | Worauf es ankommt |
| --- | --- |
| `mov`, `movs` | Welcher Wert landet in welchem CPU-Register? |
| `ldr`, `str` | Von welcher Adresse wird gelesen, an welche wird geschrieben? |
| `ldrb`, `ldrh`, `strb`, `strh` | Erfolgt der Zugriff auf ein Byte oder ein Halbwort mit 16 Bit? |
| `orr`, `bic`, `eor` | Welche Bits werden gesetzt, gelöscht oder umgeschaltet? |
| `and`, `tst` | Welche Bits interessieren hier? `tst` aktualisiert die Statusflags, ohne das Ergebnis zu speichern. |
| `lsl`, `lsr` | Um wie viele Stellen wird nach links oder logisch nach rechts geschoben? |
| `cmp`, `beq`, `bne` | Was wird verglichen? Wohin geht es bei Gleichheit oder Ungleichheit? |
| `cbz`, `cbnz` | Wohin geht es bei null bzw. ungleich null? |
| `b`, `bl`, `bx lr` | Sprung, Aufruf mit Rücksprungadresse oder hier die Rückkehr zum Aufrufer? |
| `push`, `pop` | Welche Register werden auf dem Stack gesichert oder von dort geladen? |

Die Tabelle ist zum Nachschlagen gedacht. Für die Frage vom Anfang haben `mov`, `ldr` und `str` gereicht.

# Im eigenen Projekt nachsehen

Für die eigene Firmware zählt die **ELF-Datei genau des Builds, der auf dem Controller läuft**. Beim Linken können sich Adressen ändern. Mit Link-Time-Optimierung kann sich sogar der Code selbst noch ändern.

```bash
arm-none-eabi-objdump -d -S firmware.elf > firmware.lst
```

`-d` zeigt den Maschinencode als Assemblerbefehle. `-S` mischt den C-Quelltext dazu, sofern die Debug-Informationen und die Quelldateien verfügbar sind [2]. Fehlt eine kleine Funktion, lohnt sich ein Blick in den Aufrufer. Beim *Inlining* kann ihr Inhalt direkt dort stehen.

## Warum zeigt GDB plötzlich zwei weitere Befehle?

Das lässt sich sogar ohne Board ausprobieren. Der Aufruf `arm-none-eabi-gdb disassembly.o` öffnet die Objektdatei aus dem ersten Versuch. Die Adresse `0x0C` gilt hier nur für die oben gezeigte Objektdatei. Dort lag die Basisadresse von Port C.

```text
(gdb) x/wx 0xc
0xc <led_on_bsrr+12>:  0x40011000

(gdb) x/2i 0xc
0xc <led_on_bsrr+12>:  asrs  r0, r0, #32
0xe <led_on_bsrr+14>:  ands  r1, r0
```

Dieselben vier Byte, einmal als 32-Bit-Wort in Hexadezimaldarstellung und einmal als zwei Befehle interpretiert. Beides kann GDB anzeigen. Welchen Weg der Prozessor nimmt, ist schon bekannt. Er ist bei `0x08` mit `bx lr` zum Aufrufer zurückgekehrt.

## Mit GDB am Controller

Ist GDB bereits mit dem angehaltenen Controller verbunden und die passende ELF-Datei geladen, reichen für den Einstieg diese Befehle [6].

| GDB-Befehl | Was macht er? |
| --- | --- |
| `disassemble /s main` | C-Quelltext und Maschinenbefehle von `main()` |
| `x/5i $pc` | Fünf aufeinanderfolgende Befehle ab dem Programmzähler, ohne sie auszuführen |
| `info registers r2 r3 pc lr` | Die aktuellen Inhalte dieser vier CPU-Register |
| `stepi` oder `si` | Führt einen Maschinenbefehl aus, auch in einen Aufruf hinein |
| `nexti` oder `ni` | Geht bei einem Funktionsaufruf in der Regel bis hinter den Aufruf |

Wer im eigenen Projekt unmittelbar vor dem gezeigten `str r2, [r3, #16]` anhält, kann die Rechnung direkt überprüfen.

```gdb
x/i $pc
p/x $r2
p/x $r3 + 16
```

Erwartet werden `0x20000000` als Wert und `0x40011010` als Zieladresse. Praktisch dabei ist, dass nur die beiden CPU-Register abgefragt werden. Das `BSRR` selbst ist beim F103 nur zum Schreiben vorgesehen [1].

{{< admonition tip "Vier Befehle, also vier Takte?" >}}
Die Befehlsfolge verrät, welche Arbeit anfällt. Wie lange sie dauert, hängt unter anderem von Speicherzugriffen, Wartezyklen und Unterbrechungen ab. Für die Laufzeitmessung am F103 eignen sich zum Beispiel der DWT-Zyklenzähler oder ein GPIO und ein Oszilloskop. Einzelschritte im Debugger eignen sich dafür nicht. Eine Messung mit dem DWT-Zyklenzähler zeigt der Beitrag [CPU Cycle Budget]({{< relref "cpu-cycle-budget" >}}).
{{< /admonition >}}

# Kurz zusammengefasst

Bei der LED war die Frage, **woher der `ldr` liest**. Bei der Warteschleife ging es darum, **wohin der Sprung geht**. In beiden Fällen hat es gereicht, zwei Stellen im Disassembly miteinander zu verbinden.

Das klappt genauso mit einer Zeile aus dem eigenen Projekt: einen Schreibzugriff heraussuchen, die Adresse in der eckigen Klammer ausrechnen und im Reference Manual nachschlagen. Wenn dafür drei Zeilen reichen, darf die Datei nach drei Zeilen wieder zu.

# Quellen

1. STMicroelectronics, [RM0008](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-reference-manual-stmicroelectronics.pdf#page=173), Rev. 21, Speicherbelegung von Port C S. 51, Abschnitte 9.2.4 und 9.2.5 zu `GPIOx_ODR` und `GPIOx_BSRR` S. 173, PC14 als Anschluss für den 32-kHz-Quarz Abschnitt 9.3.1 (S. 175)
2. GNU Binutils, [objdump](https://sourceware.org/binutils/docs/binutils/objdump.html), `--disassemble` und `--source`
3. STMicroelectronics, [PM0056, Cortex-M3 Programming Manual](https://www.st.com/resource/en/programming_manual/cd00228163-stm32f10xxx20xxx21xxxl1xxxx-cortexm3-programming-manual-stmicroelectronics.pdf), Rev 7, Kapitel 3, insbesondere Abschnitte 3.3.6 (S. 56) und 3.4.5 (S. 65) zur PC-relativen Adressierung
4. Arm, [Procedure Call Standard for the Arm Architecture](https://github.com/ARM-software/abi-aa/blob/main/aapcs32/aapcs32.rst), Core Registers und Parameter Passing
5. GCC, [When is a Volatile Object Accessed?](https://gcc.gnu.org/onlinedocs/gcc/Volatiles.html)
6. GNU GDB, [Source and Machine Code](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Machine-Code.html), [Examining Memory](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Memory.html) und [Continuing and Stepping](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Continuing-and-Stepping.html)
