---
title: "CPU Cycle Budget: Warum 600 µs für eine Millisekunde zu lang sein können"
date: 2027-01-06
draft: false
translationKey: "cpu-cycle-budget"
params:
  # Internal number, matches the local folder with the sources. Not shown on the page.
  nr: "007"
  code:
    copy: true
    maxShownLines: 130
  # Load KaTeX for the formulas on this page.
  math:
    enable: true
description: "Wie viele Takte bleiben einem Regler auf dem STM32F103? Ausführungszeit, Antwortzeit und Rechenzeitreserve an einem Beispiel mit DWT und PendSV."
tags: ["STM32F103", "Echtzeit", "Interrupts", "DWT", "Grundlagen"]
categories: ["Takt und Zeit"]
---

Ein Regler bekommt jede Millisekunde einen neuen Messwert. Für die Berechnung braucht er 600 µs. Wie viel Zeit ist noch übrig?

1 000 µs − 600 µs = **400 µs**

So viel Zeit bleibt bis zum nächsten Messwert, wenn der Regler sofort anfangen kann und niemand dazwischenkommt. In diesem Beispiel kommt das Ergebnis trotzdem **30 µs zu spät**.

<!--more-->

{{< admonition warning "Gilt für den STM32F103" >}}
Die Zahlen zum Regler sind ein Rechenbeispiel. Der Versuch am Ende des Beitrags stellt den Ablauf auf einem STM32F103 ohne Betriebssystem nach. Dafür reichen eine Blue Pill oder ein NUCLEO-F103RB und ein Debugger.
{{< /admonition >}}

# Wann muss der Regler fertig sein?

Ein kleiner Gleichstrommotor soll seine Drehzahl halten. Dazu wird jede Millisekunde die aktuelle Drehzahl bereitgestellt. Aus der Abweichung zur Solldrehzahl berechnet der Regler einen neuen Stellwert.

Jetzt fehlt in der Aufgabenstellung noch eine Angabe. **Wann wird der Stellwert abgeholt?**

In diesem Beispiel übernimmt die Ausgabe den Wert 750 µs nach dem Eintreffen des Messwerts. Was bis dahin im Ausgabepuffer steht, wird verwendet. Kommt der neue Wert später, arbeitet die Ausgabe noch eine Runde mit dem alten.

| Zeitpunkt | Was passiert? |
| --- | --- |
| 0 µs | Der Messwert liegt vor. Der Regler darf anfangen. |
| 750 µs | Die Ausgabe übernimmt den Stellwert. |
| 1 000 µs | Der nächste Messwert liegt vor. |

Die 250 µs zwischen der Übernahme und dem nächsten Messwert stehen für andere Arbeiten zur Verfügung. Dem gerade berechneten Stellwert helfen sie nicht mehr.

## Vier Zeiten, die gern verwechselt werden

| Größe | Bedeutung | Im Beispiel |
| --- | --- | --- |
| Periodendauer T | Abstand zwischen zwei Freigaben | 1 000 µs |
| Relative Deadline D | Zeit von der Freigabe bis zum spätesten erlaubten Abschluss | 750 µs |
| Ausführungszeit C | Zeit, die der Regler selbst auf dem Kern belegt | 600 µs |
| Antwortzeit R | Zeit von der Freigabe bis zum fertigen Ergebnis | noch offen |

Die **Freigabe** ist der Zeitpunkt, ab dem die Aufgabe ausgeführt werden darf [1]. Ob der Prozessor dann auch Zeit dafür hat, ist eine andere Frage.

Für den Regler endet die Aufgabe hier, sobald der neue Stellwert vollständig im Ausgabepuffer steht. Das Ablegen des Wertes gehört also noch zur Ausführungszeit. Für die Rechnung gilt die Deadline als eingehalten, wenn der Wert spätestens zum Abholzeitpunkt bereitsteht:

$$R \leq D$$

Bei einem echten Ausgang muss bekannt sein, wie lange vor der Übernahme der Wert schon stabil vorliegen muss. Diese Zeit geht von der verfügbaren Frist ab.

## Was heißt Echtzeit?

Eine Temperaturanzeige, die einmal 30 µs später aktualisiert wird, fällt kaum jemandem auf. Beim Regler aus dem Beispiel können dieselben 30 µs dazu führen, dass der neue Wert eine ganze Millisekunde später am Ausgang ankommt.

Bei einer **harten Echtzeitbedingung** muss die Frist unter allen vorgesehenen Betriebsbedingungen eingehalten werden. Bei einer **weichen Echtzeitbedingung** verschlechtert eine verspätete Antwort die Qualität des Ergebnisses. Einzelne Überschreitungen können zulässig sein [9]. Welche Anforderung gilt, hängt davon ab, was eine verspätete Ausgabe für die Anwendung bedeutet.

# Wie viele Takte sind das?

Der STM32F103 läuft in diesem Beispiel mit 72 MHz. In eine Mikrosekunde passen also 72 Kerntakte. Die Umrechnung steht im Beitrag [Von MHz zu Nanosekunden]({{< relref "frequenz-und-zykluszeit" >}}).

Die Zahl der Kerntakte, die für eine Aufgabe zur Verfügung stehen, nennt man **CPU Cycle Budget**. Hier lohnt sich die Frage, welches Zeitfenster gemeint ist.

| Kerntakt | Takte in 1 ms | Takte bis zur Deadline von 750 µs |
| --- | ---: | ---: |
| 8 MHz | 8 000 | 6 000 |
| 16 MHz | 16 000 | 12 000 |
| 48 MHz | 48 000 | 36 000 |
| 72 MHz | 72 000 | 54 000 |

Bei 72 MHz und 750 µs sind es:

$$N_D = f_{CPU} \cdot D = 72 \cdot 10^6\text{ Hz} \cdot 750 \cdot 10^{-6}\text{ s} = 54\text{ }000$$

Allein durch den früheren Abholzeitpunkt fallen für den Regler schon 18 000 der ursprünglich 72 000 Takte weg. Von den verbleibenden 54 000 Takten bekommt er auch noch nicht alle.

# Wo die Zeit bleibt

## Durchlauf A: Der Regler kommt später dran

Wenn der Messwert eintrifft, ist das Hauptprogramm noch mit einer anderen Aufgabe beschäftigt. Erst 100 µs später ruft es den Regler auf. Der braucht seine 600 µs und legt den Stellwert ab.

100 µs + 600 µs = **700 µs**

Bis zur Deadline bleiben 50 µs. Bei 72 MHz sind das 3 600 Takte.

## Durchlauf B: Ein Interrupt kommt dazu

Der Regler beginnt wieder nach 100 µs. Er hat schon 250 µs gerechnet. Dann kommt ein Interrupt. Vom Unterbrechen bis zur Rückkehr vergehen 80 µs. Danach fehlen dem Regler noch 350 µs Arbeit.

100 µs + 250 µs + 80 µs + 350 µs = **780 µs**

Der Regler selbst hat wieder 600 µs gebraucht. Bis zum nächsten Messwert sind sogar noch 220 µs Zeit. Die Ausgabe hat ihren Wert aber schon vor 30 µs abgeholt.

## Durchlauf C: Was bringt eine Optimierung?

Angenommen, der zweite Teil der Rechnung lässt sich von 350 auf 250 µs verkürzen. Die Startverzögerung und der Interrupt bleiben gleich.

100 µs + 250 µs + 80 µs + 250 µs = **680 µs**

Jetzt sind 70 µs übrig.

![Drei Zeitverläufe auf derselben Skala. A endet bei 700 µs, B bei 780 µs und C bei 680 µs. Die Deadline liegt bei 750 µs.](cpu-cycle-budget.svg)

*Abb. 1 – Die Zahlen in den Balken sind Zeiten in Mikrosekunden. Der rote Strich markiert die Übernahme des Stellwerts. Nur in Durchlauf B kommt er zu spät.*

## Die Rechenzeitreserve

Die Reserve bis zur Deadline ist die Differenz aus erlaubter und tatsächlicher Antwortzeit:

$$S = D - R$$

| Durchlauf | Eigene Ausführungszeit | Antwortzeit | Reserve | Reserve bei 72 MHz |
| --- | ---: | ---: | ---: | ---: |
| A | 600 µs | 700 µs | +50 µs | +3 600 Takte |
| B | 600 µs | 780 µs | **−30 µs** | **−2 160 Takte** |
| C | 500 µs | 680 µs | +70 µs | +5 040 Takte |

Eine negative Reserve gibt an, wie viel Zeit fehlt. Die verbleibende Zeit bis zur Deadline heißt auch *Slack*. Bei genau 0 ist die Frist in diesem Modell gerade noch eingehalten.

Für die Entwicklung ist oft der umgekehrte Rechenweg interessanter. Wie viel darf der Regler selbst verbrauchen, wenn mit 100 µs Startverzögerung und einmal 80 µs Unterbrechung gerechnet werden muss?

750 µs − 100 µs − 80 µs = **570 µs**

570 µs × 72 MHz = **41 040 Takte**

Bei 43 200 Takten für den Regler fehlen genau die 2 160 Takte aus Durchlauf B. Soll zusätzlich eine Reserve von 50 µs frei bleiben, darf der Regler nur 520 µs oder **37 440 Takte** brauchen.

{{< admonition tip "Merksatz" >}}
Die Periodendauer sagt, wie oft Arbeit anfällt. Die Deadline sagt, bis wann sie erledigt sein muss. Was davon nach allen Verzögerungen noch für den eigenen Code übrig bleibt, ist sein Taktbudget.
{{< /admonition >}}

## 60 Prozent Auslastung und trotzdem zu spät

Auf eine Millisekunde bezogen belegt der Regler in A und B jeweils denselben Anteil der Rechenzeit:

$$U_{Regler} = \frac{C}{T} = \frac{600\text{ µs}}{1\text{ }000\text{ µs}} = 60\text{ }\\%$$

Wie viel der Prozessor insgesamt zu tun hat, ist damit noch offen.

Selbst wenn in B die ersten 100 µs vollständig mit anderer Arbeit belegt sind und danach nur noch der Regler und der Interrupt laufen, kommt der Kern auf 78 % Auslastung. Er könnte die restlichen 22 % der Periode untätig sein. Die freie Zeit liegt bloß an der falschen Stelle.

Auch bei Prozentangaben zur Reserve lohnt sich ein Blick auf den Nenner. Die 50 µs aus A sind 5 % der Periode oder rund 6,7 % der Deadline. Wer zwei Messreihen vergleicht, sollte dazuschreiben, worauf sich die Prozentzahl bezieht.

# Was der Zykluszähler wirklich misst

## Zwei Zeilen um die Funktion

Der Cortex-M3 im STM32F103 hat mit `DWT->CYCCNT` einen 32-Bit-Zähler für die Kerntakte [2]. Ist er eingeschaltet, reichen für eine erste Messung zwei Lesezugriffe:

```c
uint32_t start = DWT->CYCCNT;
controller_step();
uint32_t elapsed = DWT->CYCCNT - start;
```

Was steht nach Durchlauf B in `elapsed`? Zur Auswahl stehen 600, 680 und 780 µs, jeweils in Takten.

| Was wird erfasst? | Zeit | Takte bei 72 MHz |
| --- | ---: | ---: |
| Nur die Arbeit des Reglers | 600 µs | 43 200 |
| Vom Aufruf bis zur Rückkehr, mit Interrupt | **680 µs** | **48 960** |
| Vom Eintreffen des Messwerts bis zum Ergebnis | 780 µs | 56 160 |

Der Zähler läuft während der Interrupt-Routine weiter. Die ersten 100 µs fehlen dagegen, denn beim ersten Lesen ist die Verzögerung schon vorbei. Im Rechenbeispiel sind es also 48 960 Takte. In der Praxis kommt noch der Aufwand für die Messung dazu.

Wer die 680 µs mit der Deadline von 750 µs vergleicht, kommt auf **70 µs Reserve**. Tatsächlich fehlen **30 µs**. Der Zähler hat richtig gezählt. Die Messung hat 100 µs zu spät angefangen.

{{< admonition warning "Nicht zweimal abziehen" >}}
Ist die Unterbrechung in der gemessenen Zeit schon enthalten, darf sie bei der Berechnung der Reserve nicht noch einmal abgezogen werden. Das Gleiche gilt für die Startverzögerung, wenn die Messung bereits mit der Freigabe beginnt.
{{< /admonition >}}

## Wo die Messung anfangen muss

Ein Timer löst einen Interrupt aus. Gleich im ersten C-Befehl der Routine wird der Zykluszähler gelesen. Ist damit der Zeitpunkt des Timerereignisses bekannt?

Bis zu dieser Zeile hat der Kern die Interruptanforderung bereits angenommen und den Einsprung in die Routine erledigt. Vielleicht war der Interrupt vorher sogar gesperrt. Was dabei im Hintergrund passiert, steht im Beitrag [Race Conditions]({{< relref "race-conditions" >}}).

Für die Messung am Oszilloskop kann zum Beispiel TIM2 bei einem Vergleichstreffer einen Ausgang umschalten und gleichzeitig einen Interrupt anfordern [8]. Ein zweiter Pin markiert das Ablegen des Stellwerts. Zwischen den beiden Flanken liegt dann auch die Zeit, in der die Routine noch gar nicht laufen durfte. Der zusätzliche GPIO-Zugriff am Ende gehört zum Messaufbau.

# Zum Ausprobieren

## Drei Durchläufe auf dem STM32F103

Für den Versuch reichen der STM32F103 und ein Debugger. Die drei Durchläufe aus Abb. 1 lassen sich mit dem Zykluszähler und PendSV nachstellen. PendSV ist eine Ausnahme, die das Programm selbst anfordern kann [3].

Die Funktion `spend_us()` beschäftigt den Kern für eine vorgegebene Zahl von Takten. Sie ersetzt die Startverzögerung, die beiden Teile des Reglers und die Arbeit in der Interrupt-Routine. Die drei Durchläufe werden einzeln gestartet. Es gibt im Versuch keinen periodischen Timer und keine echte Ausgabe.

Warum wird die Rechnung in zwei Teile aufgeteilt? Ein einziger Aufruf von `spend_us(600U)` würde die Zeit im Interrupt einfach mitzählen. Ein echter Regler muss nach der Rückkehr aber noch alle Befehle ausführen, die er vorher nicht geschafft hat. Deshalb kommt PendSV **zwischen** die beiden Aufrufe.

{{< admonition warning "Ein eigenes Testprojekt nehmen" >}}
Das Beispiel setzt ein CMSIS-Projekt in C ohne Betriebssystem voraus. PendSV muss frei sein und in der Vektortabelle auf `PendSV_Handler` zeigen. Andere Interrupts bleiben für den Versuch aus. Die globalen Interruptmasken müssen offen sein. Der Code benutzt den DWT-Zykluszähler und lässt ihn eingeschaltet.
{{< /admonition >}}

```c
#include <stdint.h>
#include "stm32f1xx.h"

/* Standalone lab, STM32F103, no RTOS, no other interrupts. */
enum { START_US = 100, IRQ_US = 80, DEADLINE_US = 750 };

typedef struct {
    uint32_t start_delay;
    uint32_t elapsed;
    uint32_t response;
    int32_t  margin;
    uint32_t irq_count;
} sample_t;

volatile sample_t a, b, c;
volatile uint32_t done;
static volatile uint32_t calls;
static uint32_t ticks_us;

static uint32_t now(void)
{
    return DWT->CYCCNT;
}

/* Artificial load only. The DWT must be running. */
static void spend_us(uint32_t us)
{
    const uint32_t ticks = us * ticks_us;
    const uint32_t start = now();

    while ((uint32_t)(now() - start) < ticks) {
        __NOP();
    }
}

void PendSV_Handler(void)
{
    ++calls;
    spend_us(IRQ_US);
}

static void run(volatile sample_t *s, uint32_t inject,
                uint32_t second_us)
{
    const uint32_t before = calls;
    const uint32_t release = now();
    spend_us(START_US);

    const uint32_t start = now();
    spend_us(250U);

    if (inject != 0U) {
        SCB->ICSR = SCB_ICSR_PENDSVSET_Msk;
        /* Alternative: SCB->ICSR = (1U << 28); */
        __DSB();
        __ISB();
    }

    spend_us(second_us);
    const uint32_t finish = now();

    /* Evaluate only after taking the last timestamp. */
    s->start_delay = start - release;
    s->elapsed = finish - start;
    s->response = finish - release;
    s->margin = (int32_t)(DEADLINE_US * ticks_us)
              - (int32_t)s->response;
    s->irq_count = calls - before;
}

static uint32_t experiment(void)
{
    SystemCoreClockUpdate();
    if ((SystemCoreClock != 8000000U && SystemCoreClock != 72000000U)
        || __get_PRIMASK() || __get_BASEPRI() || __get_FAULTMASK()) {
        return 2U;
    }
    ticks_us = SystemCoreClock / 1000000U;

    CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;
    /* Alternative: CoreDebug->DEMCR |= (1U << 24); */
    DWT->CTRL |= DWT_CTRL_CYCCNTENA_Msk;
    /* Alternative: DWT->CTRL |= (1U << 0); */

    const uint32_t first = now();
    for (uint32_t i = 0U; i < 32U; ++i) {
        __NOP();
    }
    if (now() == first) {
        return 3U;
    }

    run(&a, 0U, 350U);
    run(&b, 1U, 350U);
    run(&c, 1U, 250U);

    if (a.irq_count != 0U || b.irq_count != 1U || c.irq_count != 1U) {
        return 4U;
    }
    return 1U;
}

int main(void)
{
    done = experiment();
    for (;;) {
        __NOP();
    }
}
```

Für den STM32F103C8 und den STM32F103RB passen zum Beispiel diese Compileroptionen:

```text
-mcpu=cortex-m3 -mthumb -mfloat-abi=soft -DSTM32F103xB -std=c11 -O2 -g3
```

Die 8 MHz nach dem Reset reichen aus. Wer den Versuch mit 72 MHz wiederholen möchte, stellt den Takt vor dem Aufruf von `experiment()` ein und prüft, ob die Umschaltung gelungen ist. Wie das geht, steht im Beitrag [Clock-Konfiguration]({{< relref "clock-konfiguration" >}}).

`SystemCoreClockUpdate()` berechnet den Kerntakt aus der Konfiguration [4]. Bei einem externen Takt muss `HSE_VALUE` zur verwendeten Quelle passen. Für 8 und 72 MHz geht die Division durch eine Million ohne Rest auf.

## Was genau wird gemessen?

In `run()` wird der Zähler dreimal gelesen:

| Zeitpunkt | Bedeutung im Versuch |
| --- | --- |
| `release` | Messwert liegt vor |
| `start` | Regler beginnt |
| `finish` | Stellwert liegt vor |

Die Differenzen stehen in `start_delay`, `elapsed` und `response`. Für jeden Durchlauf muss gelten:

```c
start_delay + elapsed == response
```

Die Zeitstempel haben den Typ `uint32_t`. Die Differenz funktioniert auch über den Nulldurchgang des Zählers hinweg, solange zwischen den Ablesungen weniger als 2³² Takte liegen.

Für die Reserve braucht man dagegen ein Vorzeichen. Sie darf **negativ** werden. Deshalb werden beide Werte im Versuch vor der Subtraktion in `int32_t` umgewandelt. Die kurzen Zeitspannen liegen hier weit innerhalb des Wertebereichs. Wer bei 72 MHz die 56 160 Takte aus B von 54 000 Takten ohne Vorzeichen abzieht, bekommt statt −2 160 den Wert 4 294 965 136. So viel Reserve hat der F103 dann doch nicht.

## Mit GDB nachsehen

Das Programm flashen und GDB mit OpenOCD verbinden. Das Programm zwischen den drei Zeitstempeln durchlaufen lassen. Ein Haltepunkt mitten im Versuch verändert die Bedingungen.

```gdb
monitor reset halt
watch done
continue
p/d done
p/d SystemCoreClock
p/d a
p/d b
p/d c
```

GDB sollte für `done` einen Hardware-Watchpoint melden. Falls es schon beim Löschen der globalen Variablen anhält, mit `continue` bis zum Wechsel auf einen Wert ungleich null weiterlaufen lassen.

| `done` | Bedeutung |
| --- | --- |
| 1 | Alle drei Durchläufe sind fertig. |
| 2 | Der berechnete Kerntakt ist weder 8 noch 72 MHz oder eine Interruptmaske ist gesetzt. |
| 3 | Der Zykluszähler ist beim Start stehen geblieben. |
| 4 | Die Zahl der PendSV-Aufrufe stimmt nicht. |

Bei `done = 1` zuerst `b.elapsed` und `b.response` vergleichen. Die folgenden Werte sind **Rechenwerte ohne Messaufwand**:

| Feld in B | 8 MHz | 72 MHz |
| --- | ---: | ---: |
| `start_delay` | 800 | 7 200 |
| `elapsed` | 5 440 | 48 960 |
| `response` | 6 240 | 56 160 |
| `margin` | −240 | −2 160 |
| `irq_count` | 1 | 1 |

Beim Versuch kommen die zusätzlichen Abfragen des Zählers, der Schleifenausstieg, die Anforderung von PendSV, die Barrieren sowie Einsprung und Rückkehr dazu. Die 80 µs im Handler sind nur die künstliche Last. Im Rechenbeispiel waren die 80 µs schon die gesamte Unterbrechung. Die gemessene Reserve fällt dadurch kleiner aus. Bei 8 MHz kosten dieselben zusätzlichen Takte mehr Zeit als bei 72 MHz.

Die beiden Barrieren `__DSB()` und `__ISB()` sorgen dafür, dass die angeforderte Ausnahme an der vorgesehenen Stelle berücksichtigt werden kann [5]. Der Stand von `calls` wird vor und nach jedem Durchlauf abgefragt. Damit lässt sich kontrollieren, ob der Handler tatsächlich lief.

{{< admonition tip "Noch ein Versuch" >}}
In Durchlauf B die 350 µs auf **320 µs** ändern. Im Modell ergeben 100 + 250 + 80 + 320 genau 750 µs. Welches Vorzeichen hat `b.margin` auf dem Board?

Die vier Warteschleifen in `spend_us()` brauchen zusammen schon die vollen 750 µs. Für die Befehle dazwischen ist kein einziger Takt mehr übrig.
{{< /admonition >}}

Die Warteschleifen dienen nur dazu, den Ablauf nachzustellen. Eine Aussage darüber, wie schnell der F103 einen echten Regler berechnet, lässt sich daraus nicht ableiten. Bei 72 MHz wartet die Funktion absichtlich neunmal so viele Takte wie bei 8 MHz.

# Reicht die Reserve immer?

## Der längste gemessene Durchlauf

Angenommen, die Warteschleifen sind inzwischen durch den echten Regler ersetzt. Nach 10 000 Durchläufen ist die längste gemessene Antwortzeit 720 µs. Damit blieben im ungünstigsten **beobachteten** Fall noch 30 µs.

Was passiert im Durchlauf 10 001, wenn zum ersten Mal ein Sensorwert unplausibel ist und eine zusätzliche Berechnung nötig wird?

Die längste mögliche eigene Ausführungszeit unter den festgelegten Bedingungen heißt **Worst-Case Execution Time**, kurz **WCET**. Ein gemessener Höchstwert kann darunter liegen [6]. Für die Deadline interessiert am Ende die längste mögliche **Antwortzeit**. Dazu gehören auch die Verzögerung bis zum Start und die Unterbrechungen.

| Für die Reserve bis zur Deadline | Rechnung |
| --- | --- |
| Ein einzelner Durchlauf | Deadline − gemessene Antwortzeit |
| Eine Messreihe | Deadline − größte gemessene Antwortzeit |
| Garantierte Untergrenze der Reserve | Deadline − nachgewiesene Obergrenze der Antwortzeit |

Die ersten beiden Werte lassen sich am Prüfstand ermitteln. Für den dritten muss unter anderem bekannt sein, wie häufig ein Interrupt im ungünstigsten Fall dazwischenkommen kann.

## Wie oft kann derselbe Interrupt kommen?

Dazu ein zweites Rechenbeispiel. Der Regler darf sofort anfangen und braucht selbst höchstens 600 µs. Es gibt nur einen höher priorisierten Interrupt. Er braucht einschließlich Einsprung und Rückkehr höchstens 80 µs und kann frühestens alle 350 µs kommen.

Die Rechnung geht davon aus, dass der Interrupt genau mit dem Regler ansteht und dann so oft kommt, wie er darf. Der Interrupt kommt zuerst dran. Wie viele Unterbrechungen sind einzuplanen?

| Angenommenes Zeitfenster | Mögliche Anforderungen ab 0 µs | Neue Antwortzeit |
| --- | --- | ---: |
| 600 µs | 0 und 350 µs | 600 + 2 × 80 = 760 µs |
| 760 µs | 0, 350 und 700 µs | 600 + 3 × 80 = 840 µs |
| 840 µs | 0, 350 und 700 µs | 600 + 3 × 80 = 840 µs |

Erst die beiden ersten Unterbrechungen machen das Zeitfenster so lang, dass auch noch die dritte hineinpasst. Bei 840 µs ändert sich die Rechnung nicht mehr. Die Deadline von 750 µs wird im ungünstigsten Fall um 90 µs verfehlt.

So funktioniert die **Antwortzeitanalyse** für diesen einfachen Fall mit festen Prioritäten [7]. Vorausgesetzt sind hier unabhängige Aufgaben, keine weiteren Sperrzeiten, keine zusätzlichen Verzögerungen bei der Freigabe und vollständig berücksichtigte Ausführungskosten.

## Was tun, wenn 30 µs fehlen?

Zurück zu Durchlauf B. Dort fehlen 30 µs. Der erste Griff geht vielleicht zum Compiler und zur Optimierungsstufe. Vorher lohnt es sich, die drei Zeiten getrennt anzusehen:

- **100 µs bis zum Start.** Was macht das Hauptprogramm nach dem Eintreffen des Messwerts noch? Kann diese Arbeit hinter die Ausgabe verschoben werden?
- **600 µs für den Regler.** Welcher Teil braucht die meisten Takte? Muss eine Größe, die nur von der Konfiguration abhängt, wirklich bei jedem Aufruf neu berechnet werden?
- **80 µs im Interrupt.** Muss die Routine die empfangenen Daten gleich auswerten, oder reicht es, sie zunächst abzulegen?

Angenommen, von den 100 µs vor dem Regler lassen sich 80 µs hinter die Ausgabe verschieben. Die Arbeit bleibt dieselbe. Jetzt liegt der Stellwert aber schon nach 20 + 600 + 80 = **700 µs** vor. Der Regler hat wieder 50 µs Reserve, ohne dass seine Berechnung einen einzigen Takt schneller geworden ist. Ob die verschobene Arbeit ihre eigene Frist einhält, ist anschließend ebenfalls zu prüfen.

# Kurz zusammengefasst

- Bei 72 MHz passen 72 000 Takte in eine Millisekunde. Bis zur Deadline von 750 µs sind es nur 54 000.
- Die Ausführungszeit zählt die eigene Arbeit. Die Antwortzeit beginnt schon mit der Freigabe und enthält auch Unterbrechungen.
- Die Rechenzeitreserve bis zur Deadline kann negativ werden. Beim Nachrechnen in C auf das Vorzeichen achten.
- Der Zykluszähler läuft auch während einer Interrupt-Routine weiter.
- Der längste gemessene Durchlauf ist noch keine garantierte Obergrenze.

Und die 400 µs vom Anfang? 100 µs vergehen vor dem Aufruf, 80 µs im Interrupt. Die übrigen 220 µs liegen hinter dem fertigen Ergebnis. Als der Regler fertig wird, ist der Abholzeitpunkt schon 30 µs vorbei.

# Quellen

1. Linux-Kernel-Dokumentation: [Deadline Task Scheduling](https://docs.kernel.org/6.1/scheduler/sched-deadline.html), Freigabe, Periodendauer, relative Deadline und Auslastung
2. Arm: [Armv7-M Architecture Reference Manual, DDI 0403E.e](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f), Abschnitt C1.8.8, DWT_CYCCNT, S. 741
3. ST: [PM0056, Cortex-M3 Programming Manual](https://www.st.com/resource/en/programming_manual/cd00228163.pdf), Rev 7, SCB_ICSR und PENDSVSET S. 131 und 132
4. ST: [CMSIS-Systemdatei für den STM32F1, v4.3.5](https://github.com/STMicroelectronics/cmsis-device-f1/blob/v4.3.5/Source/Templates/system_stm32f1xx.c), `SystemCoreClockUpdate()`
5. Arm: [Application Note 321, Cortex-M Programming Guide to Memory Barrier Instructions](https://documentation-service.arm.com/static/5efefb97dbdee951c1cd5aaf), sofortige Berücksichtigung von Interrupts, S. 25–29
6. Wilhelm et al.: [The Worst-Case Execution-Time Problem – Overview of Methods and Survey of Tools](https://www.es.mdh.se/pdf_publications/1258.pdf), ACM Transactions on Embedded Computing Systems, 2008, „Measurement-Based Methods“, S. 17
7. Burns und Wellings: [Real-Time Systems and Programming Languages, Kapitel 13](https://www.cs.york.ac.uk/rts/books/RTSbookThirdEdition/chap13.pdf#page=28), Response-Time Analysis, Folien 28 bis 35
8. ST: [RM0008, Rev. 21](https://www.st.com/resource/en/reference_manual/cd00171190.pdf), TIM2 bis TIM5, Output compare mode S. 386
9. Bernat, Burns und Llamosí: [Weakly-Hard Real-Time Systems](https://www.cs.york.ac.uk/rts/publications/Bernat2001.html), 2001, Abgrenzung harter und weicher Echtzeitbedingungen
