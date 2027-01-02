---
title: "CPU Cycle Budget: Why 600 µs Can Be Too Long for One Millisecond"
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
description: "How many cycles does a controller have on the STM32F103? Execution time, response time and timing margin in one example with DWT and PendSV."
tags: ["STM32F103", "Real-Time", "Interrupts", "DWT", "Basics"]
categories: ["Clock and Time"]
---

A controller receives a new measured value every millisecond. It needs 600 µs for the calculation. How much time is left?

1,000 µs − 600 µs = **400 µs**

That is the time left until the next measured value, if the controller can start immediately and nothing gets in the way. In this example, the result still arrives **30 µs too late**.

<!--more-->

{{< admonition warning "Applies to the STM32F103" >}}
The numbers for the controller are a worked example. The experiment at the end of this post recreates the sequence on an STM32F103 without an operating system. A Blue Pill or a NUCLEO-F103RB and a debugger are enough for it.
{{< /admonition >}}

# When Does the Controller Have to Be Done?

A small DC motor is supposed to hold its speed. For this, the current speed is provided every millisecond. From the deviation from the target speed, the controller calculates a new output value.

One piece of information is still missing from the task. **When is the output value collected?**

In this example, the output stage takes over the value 750 µs after the measured value has arrived. Whatever is in the output buffer by then is used. If the new value comes later, the output stage works with the old one for another round.

| Point in time | What happens? |
| --- | --- |
| 0 µs | The measured value is available. The controller may start. |
| 750 µs | The output stage takes over the output value. |
| 1,000 µs | The next measured value is available. |

The 250 µs between the takeover and the next measured value are available for other work. They no longer help the output value that has just been calculated.

## Four Times That Are Easily Confused

| Quantity | Meaning | In the example |
| --- | --- | --- |
| Period T | time between two releases | 1,000 µs |
| Relative deadline D | time from the release to the latest permitted completion | 750 µs |
| Execution time C | time the controller itself occupies the core | 600 µs |
| Response time R | time from the release to the finished result | still open |

The **release** is the moment from which the task may be executed [1]. Whether the processor has time for it at that moment is a different question.

For the controller, the task ends here as soon as the new output value is completely in the output buffer. Storing the value is therefore still part of the execution time. For the calculation, the deadline counts as met if the value is ready no later than the moment it is collected:

$$R \leq D$$

With a real output, it must be known how long before the takeover the value already has to be stable. This time is deducted from the time available.

## What Does Real-Time Mean?

Hardly anyone notices when a temperature display is updated 30 µs late for once. For the controller in the example, the same 30 µs can mean that the new value reaches the output a whole millisecond later.

With a **hard real-time requirement**, the deadline must be met under all intended operating conditions. With a **soft real-time requirement**, a late response reduces the quality of the result. Occasional misses may be acceptable [9]. Which requirement applies depends on what a late output means for the application.

# How Many Cycles Is That?

In this example, the STM32F103 runs at 72 MHz. One microsecond therefore holds 72 core cycles. The conversion is covered in [From MHz to Nanoseconds]({{< relref "frequency-and-cycle-time" >}}).

The number of core cycles available for a task is called its **CPU cycle budget**. It is worth asking which time window is meant.

| Core clock | Cycles in 1 ms | Cycles until the deadline of 750 µs |
| --- | ---: | ---: |
| 8 MHz | 8,000 | 6,000 |
| 16 MHz | 16,000 | 12,000 |
| 48 MHz | 48,000 | 36,000 |
| 72 MHz | 72,000 | 54,000 |

At 72 MHz and 750 µs, this gives:

$$N_D = f_{CPU} \cdot D = 72 \cdot 10^6\text{ Hz} \cdot 750 \cdot 10^{-6}\text{ s} = 54{,}000$$

The earlier takeover alone costs the controller 18,000 of the original 72,000 cycles. And it does not get all of the remaining 54,000 cycles either.

# Where the Time Goes

## Run A: The Controller Gets Its Turn Later

When the measured value arrives, the main program is still busy with another task. It calls the controller only after 100 µs. The controller needs its 600 µs and stores the output value.

100 µs + 600 µs = **700 µs**

This leaves 50 µs until the deadline. At 72 MHz, that is 3,600 cycles.

## Run B: An Interrupt Joins In

The controller again starts after 100 µs. It has already been calculating for 250 µs. Then an interrupt arrives. From the interruption to the return, 80 µs pass. After that, the controller still has 350 µs of work left.

100 µs + 250 µs + 80 µs + 350 µs = **780 µs**

The controller itself has again needed 600 µs. There are even 220 µs left until the next measured value. But the output stage already collected its value 30 µs ago.

## Run C: What Does an Optimization Achieve?

Suppose the second part of the calculation can be shortened from 350 to 250 µs. The start delay and the interrupt stay the same.

100 µs + 250 µs + 80 µs + 250 µs = **680 µs**

Now 70 µs are left.

![Three timelines on the same scale. A ends at 700 µs, B at 780 µs and C at 680 µs. The deadline is at 750 µs.](cpu-cycle-budget.svg)

*Fig. 1 – The numbers in the bars are times in microseconds. The red line marks the takeover of the output value. Only in run B does it come too late.*

## The Timing Margin

The margin to the deadline is the difference between the permitted and the actual response time:

$$S = D - R$$

| Run | Own execution time | Response time | Margin | Margin at 72 MHz |
| --- | ---: | ---: | ---: | ---: |
| A | 600 µs | 700 µs | +50 µs | +3,600 cycles |
| B | 600 µs | 780 µs | **−30 µs** | **−2,160 cycles** |
| C | 500 µs | 680 µs | +70 µs | +5,040 cycles |

A negative margin states how much time is missing. The time remaining until the deadline is also called *slack*. At exactly 0, the deadline is only just met in this model.

During development, the reverse calculation is often more interesting. How much may the controller itself use if a start delay of 100 µs and one interruption of 80 µs have to be expected?

750 µs − 100 µs − 80 µs = **570 µs**

570 µs × 72 MHz = **41,040 cycles**

With 43,200 cycles for the controller, exactly the 2,160 cycles from run B are missing. If an additional margin of 50 µs is to stay free, the controller may only use 520 µs or **37,440 cycles**.

{{< admonition tip "Rule to remember" >}}
The period says how often work comes up. The deadline says when it must be done. What is left of that for the actual code after all delays is its cycle budget.
{{< /admonition >}}

## 60 Percent Utilization and Still Too Late

Relative to one millisecond, the controller takes up the same share of the processing time in A and B:

$$U_{Controller} = \frac{C}{T} = \frac{600\text{ µs}}{1{,}000\text{ µs}} = 60\text{ }\\%$$

This does not yet say how busy the processor is overall.

Even if the first 100 µs in B are completely filled with other work and only the controller and the interrupt run after that, the core reaches a utilization of 78%. It could be idle for the remaining 22% of the period. The free time is just in the wrong place.

With percentages for the margin, the denominator deserves a look as well. The 50 µs from A are 5% of the period or about 6.7% of the deadline. Anyone comparing two series of measurements should state what the percentage refers to.

# What the Cycle Counter Really Measures

## Two Lines Around the Function

With `DWT->CYCCNT`, the Cortex-M3 in the STM32F103 has a 32-bit counter for the core cycles [2]. Once it is switched on, two reads are enough for a first measurement:

```c
uint32_t start = DWT->CYCCNT;
controller_step();
uint32_t elapsed = DWT->CYCCNT - start;
```

What does `elapsed` contain after run B? The choices are 600, 680 and 780 µs, each in cycles.

| What is covered? | Time | Cycles at 72 MHz |
| --- | ---: | ---: |
| Only the work of the controller | 600 µs | 43,200 |
| From the call to the return, with the interrupt | **680 µs** | **48,960** |
| From the arrival of the measured value to the result | 780 µs | 56,160 |

The counter keeps running during the interrupt handler. The first 100 µs, on the other hand, are missing, because the delay is already over at the first read. In the worked example, this gives 48,960 cycles. In practice, the overhead of the measurement is added.

Comparing the 680 µs with the deadline of 750 µs gives a **margin of 70 µs**. In fact, **30 µs are missing**. The counter has counted correctly. The measurement started 100 µs too late.

{{< admonition warning "Do not subtract twice" >}}
If the interruption is already included in the measured time, it must not be subtracted again when calculating the margin. The same applies to the start delay if the measurement already begins at the release.
{{< /admonition >}}

## Where the Measurement Has to Start

A timer triggers an interrupt. The very first C statement of the handler reads the cycle counter. Does this give the time of the timer event?

By the time this line runs, the core has already accepted the interrupt request and completed the entry into the handler. The interrupt may even have been blocked before that. What happens in the background is covered in [Race Conditions]({{< relref "race-conditions" >}}).

For a measurement with an oscilloscope, TIM2, for example, can toggle an output on a compare match and request an interrupt at the same time [8]. A second pin marks the moment the output value is stored. The time between the two edges then also includes the time during which the handler was not yet allowed to run. The additional GPIO access at the end is part of the test setup.

# Try It Out

## Three Runs on the STM32F103

The STM32F103 and a debugger are enough for the experiment. The three runs from Fig. 1 can be recreated with the cycle counter and PendSV. PendSV is an exception that the program can request itself [3].

The function `spend_us()` keeps the core busy for a given number of cycles. It stands in for the start delay, the two parts of the controller and the work in the interrupt handler. The three runs are started one by one. There is no periodic timer and no real output in the experiment.

Why is the calculation split into two parts? A single call to `spend_us(600U)` would simply count the time in the interrupt as well. A real controller, however, still has to execute all the instructions after the return that it did not get to before. That is why PendSV comes **between** the two calls.

{{< admonition warning "Use a separate test project" >}}
The example assumes a CMSIS project in C without an operating system. PendSV must be free and point to `PendSV_Handler` in the vector table. Other interrupts stay off for the experiment. The global interrupt masks must be open. The code uses the DWT cycle counter and leaves it switched on.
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

For the STM32F103C8 and the STM32F103RB, these compiler options are one possible choice:

```text
-mcpu=cortex-m3 -mthumb -mfloat-abi=soft -DSTM32F103xB -std=c11 -O2 -g3
```

The 8 MHz after reset are sufficient. To repeat the experiment at 72 MHz, set the clock before the call to `experiment()` and check whether the switch was successful. How this works is covered in [Clock Configuration]({{< relref "clock-configuration" >}}).

`SystemCoreClockUpdate()` calculates the core clock from the configuration [4]. With an external clock, `HSE_VALUE` must match the source in use. For 8 and 72 MHz, the division by one million leaves no remainder.

## What Exactly Is Measured?

In `run()`, the counter is read three times:

| Point in time | Meaning in the experiment |
| --- | --- |
| `release` | measured value is available |
| `start` | controller begins |
| `finish` | output value is available |

The differences are stored in `start_delay`, `elapsed` and `response`. For every run, this must hold:

```c
start_delay + elapsed == response
```

The timestamps have the type `uint32_t`. The difference also works across the wrap-around of the counter, as long as fewer than 2³² cycles lie between the reads.

The margin, on the other hand, needs a sign. It may become **negative**. That is why the experiment converts both values to `int32_t` before the subtraction. The short time spans are well within the range of values here. Subtracting the 56,160 cycles from B from 54,000 cycles without a sign at 72 MHz gives 4,294,965,136 instead of −2,160. The F103 does not have quite that much margin after all.

## Checking With GDB

Flash the program and connect GDB to OpenOCD. Let the program run through between the three timestamps. A breakpoint in the middle of the experiment changes the conditions.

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

GDB should report a hardware watchpoint for `done`. If it already stops while the global variables are being cleared, use `continue` until the value changes to something other than zero.

| `done` | Meaning |
| --- | --- |
| 1 | All three runs are finished. |
| 2 | The calculated core clock is neither 8 nor 72 MHz, or an interrupt mask is set. |
| 3 | The cycle counter did not move at the start. |
| 4 | The number of PendSV calls is wrong. |

With `done = 1`, compare `b.elapsed` and `b.response` first. The following values are **calculated without measurement overhead**:

| Field in B | 8 MHz | 72 MHz |
| --- | ---: | ---: |
| `start_delay` | 800 | 7,200 |
| `elapsed` | 5,440 | 48,960 |
| `response` | 6,240 | 56,160 |
| `margin` | −240 | −2,160 |
| `irq_count` | 1 | 1 |

In the experiment, the additional reads of the counter, the loop exits, the PendSV request, the barriers as well as exception entry and return are added. The 80 µs in the handler are only the artificial load. In the worked example, the 80 µs were already the entire interruption. The measured margin is therefore smaller. At 8 MHz, the same additional cycles cost more time than at 72 MHz.

The two barriers `__DSB()` and `__ISB()` ensure that the requested exception can be taken into account at the intended point [5]. The value of `calls` is checked before and after each run. This shows whether the handler really ran.

{{< admonition tip "One more experiment" >}}
In run B, change the 350 µs to **320 µs**. In the model, 100 + 250 + 80 + 320 gives exactly 750 µs. Which sign does `b.margin` have on the board?

Together, the four waiting loops in `spend_us()` already need the full 750 µs. Not a single cycle is left for the instructions in between.
{{< /admonition >}}

The waiting loops only serve to recreate the sequence. They say nothing about how fast the F103 calculates a real controller. At 72 MHz, the function deliberately waits nine times as many cycles as at 8 MHz.

# Is the Margin Always Enough?

## The Longest Measured Run

Suppose the waiting loops have been replaced by the real controller. After 10,000 runs, the longest measured response time is 720 µs. In the worst case **observed**, 30 µs would still be left.

What happens in run 10,001, when a sensor value is implausible for the first time and an additional calculation becomes necessary?

The longest possible execution time of the code itself under the specified conditions is called the **worst-case execution time**, or **WCET**. A measured maximum can be below it [6]. For the deadline, what matters in the end is the longest possible **response time**. It also includes the delay before the start and the interruptions.

| For the margin to the deadline | Calculation |
| --- | --- |
| A single run | deadline − measured response time |
| A series of measurements | deadline − largest measured response time |
| Guaranteed lower bound of the margin | deadline − proven upper bound of the response time |

The first two values can be determined on the test bench. For the third, it must be known, among other things, how often an interrupt can get in the way in the worst case.

## How Often Can the Same Interrupt Occur?

Here is a second worked example. The controller may start immediately and needs at most 600 µs itself. There is only one interrupt with a higher priority. Including entry and return, it needs at most 80 µs and can occur every 350 µs at the earliest.

The calculation assumes that the interrupt becomes pending at exactly the same time as the controller and then occurs as often as it is allowed to. The interrupt is served first. How many interruptions have to be planned for?

| Assumed time window | Possible requests from 0 µs on | New response time |
| --- | --- | ---: |
| 600 µs | 0 and 350 µs | 600 + 2 × 80 = 760 µs |
| 760 µs | 0, 350 and 700 µs | 600 + 3 × 80 = 840 µs |
| 840 µs | 0, 350 and 700 µs | 600 + 3 × 80 = 840 µs |

Only the first two interruptions make the time window long enough for the third one to fit in as well. At 840 µs, the calculation no longer changes. In the worst case, the deadline of 750 µs is missed by 90 µs.

This is how **response-time analysis** works for this simple case with fixed priorities [7]. It assumes independent tasks, no further blocking times, no additional delays at the release and fully included execution costs.

## What to Do When 30 µs Are Missing?

Back to run B, where 30 µs are missing. The first idea may be the compiler and its optimization level. Before that, it is worth looking at the three times separately:

- **100 µs until the start.** What else does the main program do after the measured value has arrived? Can this work be moved behind the output?
- **600 µs for the controller.** Which part needs the most cycles? Does a quantity that only depends on the configuration really have to be recalculated on every call?
- **80 µs in the interrupt.** Does the handler have to evaluate the received data right away, or is it enough to store it first?

Suppose 80 of the 100 µs before the controller can be moved behind the output. The amount of work stays the same. But now the output value is already available after 20 + 600 + 80 = **700 µs**. The controller has a margin of 50 µs again, without its calculation having become a single cycle faster. Whether the work that was moved meets its own deadline then has to be checked as well.

# In Short

- At 72 MHz, one millisecond holds 72,000 cycles. Until the deadline of 750 µs, there are only 54,000.
- The execution time counts the code's own work. The response time already starts at the release and also includes interruptions.
- The margin to the deadline can become negative. When calculating it in C, watch the sign.
- The cycle counter also keeps running during an interrupt handler.
- The longest measured run is not yet a guaranteed upper bound.

And the 400 µs from the beginning? 100 µs pass before the call, 80 µs in the interrupt. The remaining 220 µs come after the finished result. By the time the controller is done, the moment of collection is already 30 µs in the past.

# Sources

1. Linux kernel documentation: [Deadline Task Scheduling](https://docs.kernel.org/6.1/scheduler/sched-deadline.html), release, period, relative deadline and utilization
2. Arm: [Armv7-M Architecture Reference Manual, DDI 0403E.e](https://documentation-service.arm.com/static/606dc36485368c4c2b1bf62f), section C1.8.8, DWT_CYCCNT, p. 741
3. ST: [PM0056, Cortex-M3 Programming Manual](https://www.st.com/resource/en/programming_manual/cd00228163.pdf), Rev 7, SCB_ICSR and PENDSVSET p. 131 and 132
4. ST: [CMSIS system file for the STM32F1, v4.3.5](https://github.com/STMicroelectronics/cmsis-device-f1/blob/v4.3.5/Source/Templates/system_stm32f1xx.c), `SystemCoreClockUpdate()`
5. Arm: [Application Note 321, Cortex-M Programming Guide to Memory Barrier Instructions](https://documentation-service.arm.com/static/5efefb97dbdee951c1cd5aaf), immediate recognition of interrupts, p. 25–29
6. Wilhelm et al.: [The Worst-Case Execution-Time Problem – Overview of Methods and Survey of Tools](https://www.es.mdh.se/pdf_publications/1258.pdf), ACM Transactions on Embedded Computing Systems, 2008, "Measurement-Based Methods", p. 17
7. Burns and Wellings: [Real-Time Systems and Programming Languages, chapter 13](https://www.cs.york.ac.uk/rts/books/RTSbookThirdEdition/chap13.pdf#page=28), response-time analysis, slides 28 to 35
8. ST: [RM0008, Rev. 21](https://www.st.com/resource/en/reference_manual/cd00171190.pdf), TIM2 to TIM5, output compare mode p. 386
9. Bernat, Burns and Llamosí: [Weakly-Hard Real-Time Systems](https://www.cs.york.ac.uk/rts/publications/Bernat2001.html), 2001, distinction between hard and soft real-time requirements
