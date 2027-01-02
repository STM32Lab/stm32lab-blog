---
title: "Race Conditions: Wo ist der achte Impuls geblieben?"
date: 2027-01-03
draft: false
translationKey: "race-conditions"
params:
  # Internal number, matches the local folder with the sources. Not shown on the page.
  nr: "006"
  code:
    copy: true
    maxShownLines: 80
description: "Wie beim STM32F103 ein gezählter Impuls verloren geht, was volatile bewirkt und wie sich der Fehler mit PendSV gezielt nachstellen lässt."
tags: ["STM32F103", "Interrupts", "Race Conditions", "GPIO", "Grundlagen"]
categories: ["Fehlersuche"]
---

Ein Rad dreht sich. Ein Sensor liefert bei jedem Zahn einen Impuls, und bei jedem Impuls zählt der STM32F103 eine Variable hoch. Acht Impulse kommen an, die Interrupt-Routine läuft achtmal. Das Hauptprogramm zählt trotzdem nur sieben.

Der Fehler steckt in diesen beiden Zeilen:

```c
uint32_t n = pulses;
pulses = 0U;
```

Der Zähler ist übrigens schon als `volatile` deklariert.

<!--more-->

{{< admonition warning "Gilt für den STM32F103" >}}
Hier arbeiten das Hauptprogramm und eine Interrupt-Routine auf einem Cortex-M3 ohne Betriebssystem. Nur diese eine Routine erhöht den Zähler. Für den Versuch reichen eine Blue Pill oder ein NUCLEO-F103RB und ein Debugger. Rad und Sensor werden dafür nicht gebraucht.
{{< /admonition >}}

# Ein Zähler für zwei

## Was das Programm machen soll

Aus der Zahl der Impulse pro Sekunde lässt sich die Drehzahl des Rades berechnen. Ein Beispiel: Die Scheibe hat 48 Zähne. Kommen in einer Sekunde 96 Impulse an, hat sich das Rad zweimal gedreht. Das sind 120 Umdrehungen pro Minute.

Die Interrupt-Routine, kurz ISR (Interrupt Service Routine), hat wenig zu tun. Ausgewertet wird nur die steigende Flanke, also eine pro Zahn. Bei jeder dieser Flanken ruft die Routine diese Funktion auf:

```c
static volatile uint32_t pulses;

static void count_pulse(void)
{
    pulses++;
}
```

Das Hauptprogramm holt sich einmal pro Sekunde die Anzahl ab und setzt den Zähler für die nächste Sekunde zurück:

```c
static uint32_t take_pulses(void)
{
    uint32_t n = pulses;
    pulses = 0U;
    return n;
}
```

Sieben Impulse hat die Routine schon gezählt. Jetzt kommt der achte. Was passiert, wenn er genau zwischen den beiden Zugriffen auf `pulses` ankommt?

## Der fehlende Impuls

```mermaid
sequenceDiagram
    participant M as Hauptprogramm
    participant P as pulses im RAM
    participant I as Interrupt-Routine
    P->>M: 7 lesen
    Note over M: n = 7
    Note over M,I: Der achte Impuls kommt an
    P->>I: 7 lesen
    I->>P: 8 schreiben
    Note over M,I: Rückkehr ins Hauptprogramm
    M->>P: 0 schreiben
    Note over M,P: n = 7, pulses = 0
```

*Abb. 1 – Die Interrupt-Routine hat die 8 ins RAM geschrieben. Das Hauptprogramm hat die 7 aber schon abgeholt und löscht anschließend die 8.*

Es gibt nur drei Stellen, an denen die Routine in diesem Beispiel drankommen kann. Zwei davon sind harmlos:

| Wann läuft die Interrupt-Routine? | Jetzt abgeholt | Für später übrig | Summe |
| --- | ---: | ---: | ---: |
| Vor dem Lesen | 8 | 0 | **8** |
| Zwischen Lesen und Löschen | 7 | 0 | **7** |
| Nach dem Löschen | 7 | 1 | **8** |

Ob der achte Impuls zur alten oder zur neuen Sekunde gehört, ist hier die kleinere Frage. In der mittleren Zeile gehört er zu **keiner von beiden**.

So einen Fehler nennt man **Race Condition**. Ob das Ergebnis stimmt, hängt davon ab, in welcher Reihenfolge die Zugriffe stattfinden.

## Wie geht das mit nur einem Kern?

Auf dem Cortex-M3 läuft in jedem Moment entweder das Hauptprogramm oder die Interrupt-Routine. Der Kern kann das Hauptprogramm unterbrechen, die Interrupt-Routine abarbeiten und danach an der alten Stelle weitermachen [1]. Die lokale Kopie `n` hat dann noch ihren alten Wert. Im RAM kann längst etwas anderes stehen.

Die beiden Abläufe sind **nebenläufig**. Ihre Ausführung kann sich zeitlich verschachteln, obwohl sie sich einen Kern teilen.

{{< admonition tip "Merksatz" >}}
Der Interrupt darf vor dem Abholen kommen oder danach. Dazwischen darf er den Zähler nicht ändern.
{{< /admonition >}}

# Was volatile leistet

## Warum es überhaupt gebraucht wird

Angenommen, das Hauptprogramm wartet auf den ersten Impuls:

```c
while (pulses == 0U) {
}
```

Im Schleifenrumpf ändert niemand den Wert. Ohne `volatile` kann der Compiler den Zähler einmal lesen und bei einer 0 in eine Schleife springen, die nie wieder nachsieht.

Mit `volatile` liest der vom Compiler erzeugte Code bei jeder Prüfung erneut aus dem Speicher [2]. In der Warteschleife ist genau das gewollt. Eine feste Reihenfolge für Zugriffe auf andere, gewöhnliche Variablen garantiert `volatile` damit nicht. Für einen echten Sensor fehlt hier noch eine Abbruchbedingung, falls kein Impuls kommt.

Beim Abholen des Zählers hat der Prozessor aber schon alles getan, was im Programm steht. Er hat die 7 gelesen und später die 0 geschrieben. Auch ein zweites Lesen würde das Problem nur verschieben. Der Interrupt könnte gleich danach kommen.

## Ist ein Zugriff mit 32 Bit nicht atomar?

Doch. Liegt ein 32-Bit-Wert im SRAM an einer durch vier teilbaren Adresse, ist ein einzelner Wortzugriff mit `ldr` oder `str` auf dem Cortex-M3 atomar [3]. Die Interrupt-Routine sieht beim Schreiben entweder den alten oder den neuen Wert. Sie erwischt keinen halb geschriebenen Zähler.

Das Wort **einzeln** ist wichtig. Selbst in einer einzigen C-Zeile können zwei Speicherzugriffe stecken:

```c
pulses++;
```

Steht die Adresse von `pulses` schon in `r0`, kann das in Assembler so aussehen:

```asm
ldr   r1, [r0]      @ read
adds  r1, r1, #1    @ increment
str   r1, [r0]      @ write back
```

Lesen, ändern, zurückschreiben. Auf Englisch heißt das **Read-Modify-Write**. Dazwischen kann der Prozessor einen Interrupt annehmen.

Muss jetzt auch das `pulses++` in der Routine geschützt werden? In diesem Beispiel nicht. Während die Routine läuft, kann das Hauptprogramm sie nicht unterbrechen. Eine zweite, höher priorisierte Interrupt-Routine, die denselben Zähler erhöht, würde die Sache ändern.

{{< admonition tip "Drei verschiedene Fragen" >}}
- **volatile:** Greift der erzeugte Code an dieser Stelle tatsächlich auf die Variable zu?
- **Atomarität:** Kann ein anderer Zugriff einen Zwischenstand sehen?
- **Nebenläufigkeit:** Wer kann hier wen unterbrechen und dabei dieselben Daten ändern?
{{< /admonition >}}

# Der kritische Abschnitt

## Kurz sperren

Beim Abholen gehören das Lesen und das Löschen zusammen. Diesen Teil des Programms nennt man einen **kritischen Abschnitt**. Auf dem F103 lässt er sich mit drei CMSIS-Aufrufen schützen [4]:

```c
static uint32_t take_pulses(void)
{
    const uint32_t saved = __get_PRIMASK();
    __disable_irq();

    const uint32_t n = pulses;
    pulses = 0U;

    __set_PRIMASK(saved);
    return n;
}
```

`PRIMASK` ist ein Register im Prozessorkern. Hier ist nur ein einziges Bit wichtig [1]:

| Bit 0 | Wirkung |
| --- | --- |
| `0` | PRIMASK sperrt keine Interrupts |
| `1` | Ausnahmen mit einstellbarer Priorität können nicht neu zur Ausführung kommen |

Zu diesen Ausnahmen gehören die Interrupts der Timer, der seriellen Schnittstellen und der externen Eingänge. Auch SysTick und PendSV gehören dazu. NMI und HardFault lassen sich damit nicht sperren. Ein DMA-Kanal arbeitet ebenfalls weiter.

## Warum nicht einfach wieder einschalten?

Angenommen, der Aufrufer hat die Interrupts schon gesperrt. Dann ruft er `take_pulses()` auf. Würde die Funktion am Ende mit `__enable_irq()` die Interrupts freigeben, wäre der Schutz des Aufrufers plötzlich weg.

| PRIMASK beim Eintritt | Nach `__enable_irq()` | Nach `__set_PRIMASK(saved)` |
| --- | --- | --- |
| 0 | 0 | 0 |
| 1 | **0** | **1** |

Was passiert, wenn der achte Impuls schon zwischen `__get_PRIMASK()` und `__disable_irq()` kommt? Dann zählt die Routine noch auf 8 hoch. Das Hauptprogramm hat seinen Wert zu diesem Zeitpunkt noch gar nicht gelesen. Das ist die erste Zeile der Tabelle mit den drei Zeitpunkten.

## Wo bleibt der Interrupt?

Die Anforderung kann auch bei gesetztem `PRIMASK` ankommen. Sie bleibt **pending**, also zur Bearbeitung vorgemerkt [1]. Sobald die Routine wieder laufen darf, findet sie den geleerten Zähler vor und zählt von 0 auf 1.

Die längere Wartezeit bis zur Ausführung ist der Preis für den Schutz. Wie viel Zeit schon wenige Takte ausmachen, steht in [Von MHz zu Nanosekunden]({{< relref "frequenz-und-zykluszeit" >}}).

Ein Pending-Bit kann sich allerdings nur merken, **dass** etwas ansteht. Fordert dieselbe Quelle während der Sperre dreimal einen Interrupt an, sind damit noch keine drei Aufrufe garantiert. Ob alle Ereignisse erhalten bleiben, hängt auch von der Peripherie ab.

Deshalb stehen nur die beiden Zugriffe im kritischen Abschnitt. Die Drehzahl berechnet das Hauptprogramm anschließend mit seiner eigenen Kopie. Auch die Ausgabe über UART kann warten, bis die Interrupts wieder freigegeben sind.

{{< admonition warning "Wenn jeder Zahn zählt" >}}
Bei vielen schnellen Impulsen lohnt sich ein Blick auf die Timer des F103. Ein Timer kann Flanken an einem passenden Eingang selbst zählen [5]. Dann muss der Prozessor nicht für jeden Zahn in eine Interrupt-Routine springen.
{{< /admonition >}}

# Zum Ausprobieren

## Den Interrupt genau im falschen Moment auslösen

Bei einem echten Sensor kann die Lücke zwischen Lesen und Löschen sehr klein sein. Wer das Programm mit dem Debugger anhält, verändert obendrein den zeitlichen Ablauf.

Der Cortex-M3 hat für diesen Versuch eine praktische Ausnahme. Sie heißt **PendSV** und lässt sich vom Programm selbst anfordern. Dazu schreibt man eine 1 in Bit 28 des Registers `SCB->ICSR` [1]:

```c
SCB->ICSR = SCB_ICSR_PENDSVSET_Msk;
/* Alternative: SCB->ICSR = (1U << 28); */
```

Warum der Umweg über ein Register? Ein direkter Aufruf von `PendSV_Handler()` wäre ein gewöhnlicher Funktionsaufruf. Den führt der Prozessor auch bei gesperrten Interrupts aus.

## Zweimal derselbe achte Impuls

Die ersten sieben Aufrufe spart sich der Test und schreibt gleich eine 7 in den Zähler. Für den achten Impuls fordert er PendSV mitten in der Lücke an. Im ersten Durchlauf darf die Routine sofort laufen. Im zweiten Durchlauf sind die Interrupts für die Dauer des Aufrufs gesperrt.

{{< admonition warning "Ein eigenes Testprojekt nehmen" >}}
Das Beispiel setzt ein leeres CMSIS-Projekt in C mit passender Startup-Datei voraus. Es startet nach dem Reset mit freigegebenen Interrupts. Der Eintrag für PendSV in der Vektortabelle muss auf `PendSV_Handler` zeigen. Falls das Projekt schon eine leere Funktion mit diesem Namen enthält, diese ersetzen. Ein Betriebssystem wie FreeRTOS kann PendSV für den Taskwechsel belegen.
{{< /admonition >}}

```c
#include <stdint.h>
#include "stm32f1xx.h"

static volatile uint32_t pulses;
static volatile uint32_t calls;

/* Keep both results visible in GDB. */
volatile uint32_t taken_a, left_a;
volatile uint32_t taken_b, left_b;
volatile uint32_t done;

void PendSV_Handler(void)
{
    pulses++;
    calls++;
}

static uint32_t take_with_test_pulse(void)
{
    const uint32_t n = pulses;

    /* Test only: request one pulse in the critical gap. */
    SCB->ICSR = SCB_ICSR_PENDSVSET_Msk;
    /* Alternative: SCB->ICSR = (1U << 28); */
    __DSB();
    __ISB();

    pulses = 0U;
    return n;
}

int main(void)
{
    /* A: let PendSV run between the two accesses. */
    pulses = 7U;
    taken_a = take_with_test_pulse();
    left_a = pulses;

    /* B: same request, but defer the handler. */
    pulses = 7U;
    const uint32_t saved = __get_PRIMASK();
    __disable_irq();
    const uint32_t n = take_with_test_pulse();
    __set_PRIMASK(saved);
    __ISB();

    taken_b = n;
    left_b = pulses;
    done = 1U;

    for (;;) {
        __NOP();
    }
}
```

Für den STM32F103C8 oder RB passen zum Beispiel diese Compileroptionen:

```text
-mcpu=cortex-m3 -mthumb -mfloat-abi=soft -DSTM32F103xB -std=c11 -Og -g3
```

Die 8 MHz nach dem Reset reichen aus. Weder ein Quarz noch ein GPIO muss für den Versuch eingerichtet werden.

## Wozu die zusätzlichen Befehle?

Die beiden Aufrufe `__DSB()` und `__ISB()` gehören zum Versuchsaufbau. Die Anforderung soll genau an dieser Stelle wirksam werden können [6].

- `__DSB()` wartet, bis die vorherigen Speicherzugriffe abgeschlossen sind.
- `__ISB()` sorgt dafür, dass der Kern die folgenden Befehle unter den jetzt geltenden Bedingungen ausführt.

Im ersten Durchlauf wird die Anforderung so vor dem Löschen des Zählers berücksichtigt. Im zweiten Durchlauf bleibt die Anforderung gesperrt. Das letzte `__ISB()` nach dem Wiederherstellen von `PRIMASK` dient dazu, den anstehenden PendSV vor dem Ablesen von `left_b` zum Zug kommen zu lassen.

Die Barrieren schützen den Zähler nicht. Sie stehen sogar in beiden Durchläufen an derselben Stelle in der Funktion. Den Unterschied macht `PRIMASK`. Im eigentlichen `take_pulses()` weiter oben sind weder der künstliche Impuls noch die Barrieren aus dem Versuch nötig.

## Mit GDB nachsehen

Das Programm flashen und mit GDB über OpenOCD verbinden. Die folgenden Befehle setzen den Chip zurück und halten ihn an, sobald das Programm die Ergebnisse abgelegt hat:

```gdb
monitor reset halt
watch done
continue
p/d calls
p/d taken_a
p/d left_a
p/d taken_b
p/d left_b
```

GDB sollte für `done` einen Hardware-Watchpoint melden. So kann der Versuch bis zum Ende durchlaufen. Falls GDB schon bei der Initialisierung der globalen Variablen anhält, mit `continue` bis zum Wechsel auf 1 weiterlaufen lassen.

Diese Werte sind zu erwarten:

| Durchlauf | Abgeholt | Übrig | Summe |
| --- | ---: | ---: | ---: |
| A, ohne Schutz | `taken_a = 7` | `left_a = 0` | **7** |
| B, mit Schutz | `taken_b = 7` | `left_b = 1` | **8** |

`calls` muss am Ende **2** sein. Das ist die Gegenprobe. Die Routine ist also insgesamt zweimal gelaufen. Auch die beiden abgeholten Werte sind gleich. Wer nur diese beiden Werte im Debugger ansieht, übersieht den ganzen Fehler.

{{< admonition tip "Noch ein Versuch" >}}
Die Anforderung von PendSV zusammen mit `__DSB()` und `__ISB()` im Test vor das Lesen von `pulses` verschieben. Welche Werte haben jetzt `taken_a` und `taken_b`?

Ohne Schutz ist der achte Impuls schon mit dabei. Mit Schutz wartet er bis zur Freigabe. Die Summe ist diesmal in beiden Fällen 8.
{{< /admonition >}}

# Dasselbe Problem an einem GPIO

Die LED der Blue Pill wurde im Beitrag [Warum muss ein Mikrocontroller initialisiert werden?]({{< relref "warum-initialisieren" >}}) über das Register `BSRR` geschaltet. Warum eigentlich? Ein einzelnes Bit lässt sich doch auch im Ausgangsregister `ODR` setzen.

Als Beispiel dienen zwei freie Ausgänge an Port B. PB0 und PB1 liegen beide auf Low. Das Hauptprogramm setzt PB0, eine Interrupt-Routine setzt PB1:

```c
/* Main */
GPIOB->ODR |= GPIO_ODR_ODR0;
/* Alternative: GPIOB->ODR |= (1U << 0); */

/* Interrupt handler */
GPIOB->ODR |= GPIO_ODR_ODR1;
/* Alternative: GPIOB->ODR |= (1U << 1); */
```

Hauptprogramm und Interrupt-Routine ändern hier **verschiedene Pins**. Trotzdem kann einer der beiden Schreibzugriffe die Wirkung des anderen wieder aufheben.

| Schritt | Hauptprogramm | Interrupt-Routine | ODR, Bits 1 und 0 |
| --- | --- | --- | --- |
| 1 | liest `00` | | `00` |
| 2 | | liest `00` | `00` |
| 3 | | setzt Bit 1 und schreibt `10` | `10` |
| 4 | setzt Bit 0 in der alten Kopie und schreibt `01` | | `01` |

PB1 war kurz auf High und ist wieder auf Low. Wer nur den Endwert im Debugger liest, sieht von dem kurzen Puls nichts mehr.

## Ohne Interrupts zu sperren

Für genau diesen Fall hat der F103 das **Bit Set/Reset Register** [5]. Beide Stellen schreiben nur die Maske für ihren eigenen Pin:

```c
/* Main */
GPIOB->BSRR = GPIO_BSRR_BS0;
/* Alternative: GPIOB->BSRR = (1U << 0); */

/* Interrupt handler */
GPIOB->BSRR = GPIO_BSRR_BS1;
/* Alternative: GPIOB->BSRR = (1U << 1); */
```

Der Port setzt die angegebenen Bits. Die übrigen behalten ihren Wert. Egal, welcher der beiden Schreibzugriffe zuerst kommt, am Ende steht in den unteren beiden Bits `11`.

Das Gleichheitszeichen ist Absicht. Mit `|=` würde der Compiler vorher wieder lesen. Und wenn nur die Interrupt-Routine `BSRR` benutzt, kann das Hauptprogramm mit seiner alten Kopie von `ODR` immer noch alles überschreiben.

{{< admonition warning "Und wenn beide denselben Pin schalten?" >}}
Setzt das Hauptprogramm PB0 und setzt die Interrupt-Routine PB0 zurück, entscheidet wieder die Reihenfolge. Beide Schreibzugriffe sind für sich atomar. Am einfachsten ist es, wenn nur eine Stelle im Programm über den Zustand des Pins entscheidet.
{{< /admonition >}}

# Was passt wann?

| Aufgabe | Eine mögliche Lösung |
| --- | --- |
| Das Hauptprogramm fragt ein von der ISR gesetztes Flag ab | `volatile`, wenn nur der aktuelle Zustand interessiert |
| Einen Zähler abholen und gleichzeitig leeren | kurzer kritischer Abschnitt |
| Verschiedene Pins desselben Ports setzen oder löschen | alle beteiligten Stellen schreiben über `BSRR` |
| Viele schnelle Flanken zählen | Timer mit externem Takt |
| Zu jedem Impuls einen eigenen Zeitstempel behalten | Timer mit Input Capture und passend ausgelegtem Puffer, bei Bedarf DMA |

# Kurz zusammengefasst

- Für eine Race Condition reicht ein einziger Prozessorkern.
- `volatile` verhindert, dass der Compiler den nötigen Zugriff einspart. Zwischen zwei Zugriffen kann immer noch ein Interrupt kommen.
- Ein ausgerichteter 32-Bit-Zugriff auf das SRAM ist beim F103 atomar. Lesen und anschließendes Löschen bilden zusammen keinen atomaren Zugriff.
- Ein kritischer Abschnitt sollte kurz sein. Am Ende gilt wieder die Interruptmaske vom Anfang.
- Manchmal hat die Hardware schon eine Lösung. Beim GPIO des F103 heißt sie `BSRR`.

Wo ist also der achte Impuls geblieben? Die Interrupt-Routine hat ihn gezählt. Gelöscht hat ihn das eigene Hauptprogramm.

# Quellen

1. ST: [PM0056, Cortex-M3 Programming Manual](https://www.st.com/resource/en/programming_manual/cd00228163.pdf), Rev 7, PRIMASK S. 20, Zustand „pending“ S. 32, Unterbrechen und Rückkehr S. 37, SCB_ICSR S. 131 und 132
2. GCC: [When is a Volatile Object Accessed?](https://gcc.gnu.org/onlinedocs/gcc/Volatiles.html), Zugriffe auf volatile-Objekte und Grenzen gegenüber anderen Speicherzugriffen
3. Arm: [ARMv7-M Architecture Reference Manual, DDI 0403E.e](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f), Abschnitt A3.5.3, Single-copy atomicity, S. 79 im PDF
4. Arm: [CMSIS-Core, Core Register Access](https://arm-software.github.io/CMSIS_5/Core/html/group__Core__Register__gr.html), `__get_PRIMASK`, `__disable_irq` und `__set_PRIMASK`
5. ST: [RM0008, Rev. 21](https://www.st.com/resource/en/reference_manual/cd00171190.pdf), atomares Setzen S. 161, GPIOx_ODR und GPIOx_BSRR S. 173, Timer TIM2 bis TIM5: Clock selection S. 379, Input capture mode S. 384
6. Arm: [Application Note 321, Cortex-M Programming Guide to Memory Barrier Instructions](https://documentation-service.arm.com/static/5efefb97dbdee951c1cd5aaf), sofortige Erkennung anstehender Interrupts mit DSB und ISB S. 25 und 26, nach dem Freigeben S. 28 und 29
