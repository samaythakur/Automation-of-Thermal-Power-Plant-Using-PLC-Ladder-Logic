# Automation of Thermal Power Plant Using PLC Ladder Logic

**A PLC program that starts nine power plant machines in a safe order from one button, and stops them all with another.**

[Report](Report/Report.pdf) | [Video](https://samaythakur.vercel.app/media/plc_video.mp4) | [Project page](https://samaythakur.vercel.app/#thermal-power-plant-plc)

| Made for | When | Team |
|---|---|---|
| Course project, sixth semester | 2025–26 | 3 students |

## Contents

1. [At a glance](#at-a-glance)
2. [See it work](#see-it-work)
3. [Understand the project](#understand-the-project)
4. [How it works](#how-it-works)
5. [Decisions and results](#decisions-and-results)
6. [Terms and takeaways](#terms-and-takeaways)
7. [What is in this repository](#what-is-in-this-repository)

**Short on time?** Read [At a glance](#at-a-glance). New words are explained in [Terms and takeaways](#terms-and-takeaways).

## At a glance

- **Problem:** Power plant machines must start in a strict order. Starting them by hand invites mistakes.
- **What I did:** In a team of three, I planned the machine order, wrote the ladder logic, tested it and wrote the report.
- **Result:** 19 rungs of logic, with a 5-second wait between machines, documented in a report.
- **Limit:** It moves on after a set time, without checking sensors.
- **Tools:** Allen-Bradley CompactLogix, Studio 5000, ladder logic

## See it work

[![The first part of the ladder logic in Studio 5000](images/ladder.png)](https://samaythakur.vercel.app/media/plc_video.mp4)

*The first part of the ladder logic. [Watch the program in Studio 5000](https://samaythakur.vercel.app/media/plc_video.mp4).*

## Understand the project

### In simple words

A power plant has many machines, and they must start in the right order. For example, air must be moving before you light the fire, or it is dangerous.

We wrote a program for an industrial controller, called a PLC. An operator presses Start once. The program switches on nine machines one after another, waiting five seconds between each.

Pressing Stop turns everything off together. The program works on time alone, so it doesn’t check that a machine really started. In a real plant, sensors should confirm each step.

### Problem

Power plant machines have to start in a strict order. A burner that lights before there is airflow is dangerous. Doing this by hand invites mistakes, so the order belongs in the control program.

### Goal

- Start every machine in the right order from one button.
- Wait 5 seconds before each next machine.
- Keep running after the Start button is released.
- Stop the whole plant with one button.

### Why use a PLC

- It repeats the same order every time, so a step can’t be forgotten.
- The order can be changed in the program, without rewiring.
- It is built for factories, with heat, dust and vibration.
- The program can be watched live, which makes faults easier to find.

## How it works

### The start order

```mermaid
flowchart TD
    S0["<b>Induced draft fan</b><br/>Gets air moving"]
    S1["<b>Forced draft fan</b><br/>Feeds air to the furnace"]
    S2["<b>Burner</b><br/>Lights the fuel"]
    S3["<b>Boiler heater</b><br/>Makes steam"]
    S4["<b>Steam valve</b><br/>Lets steam through"]
    S5["<b>Generator</b><br/>Produces power"]
    S6["<b>Cooling pump</b><br/>Cools the steam"]
    S7["<b>Conveyor</b><br/>Keeps fuel coming"]
    S8["<b>Ash pump</b><br/>Clears the waste"]
    S0 --> S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8
```

### What each machine does

| Machine | Its job in the plant |
|---|---|
| **Induced draft fan** | Pulls gases out of the furnace and through the chimney |
| **Forced draft fan** | Pushes fresh air into the furnace |
| **Burner** | Lights the fuel and keeps it burning |
| **Boiler heater** | Turns water into high-pressure steam |
| **Steam valve** | Lets steam flow from the boiler to the turbine |
| **Generator** | Is turned by the turbine and makes electricity |
| **Cooling pump** | Sends cooling water to turn used steam back into water |
| **Conveyor** | Carries coal to the furnace |
| **Ash pump** | Removes the ash left after burning |

The turbine sits between the steam valve and the generator. It has no output of its own in this program.

### What happens, second by second

| Time after Start | What switches on | Timer that starts |
|---|---|---|
| **0 s** | Induced draft fan | Timer 1 |
| **5 s** | Forced draft fan | Timer 2 |
| **10 s** | Burner | Timer 3 |
| **15 s** | Boiler heater | Timer 4 |
| **20 s** | Steam valve | Timer 5 |
| **25 s** | Generator | Timer 7 |
| **30 s** | Cooling pump | Timer 8 |
| **35 s** | Conveyor | Timer 9 |
| **40 s** | Ash pump | None, startup is complete |

### How the logic works

- Pressing Start latches a control relay, so the system stays on after the button is released.
- Each machine starts a 5-second on-delay timer. When it finishes, the next machine starts.
- A machine can start only if the one before it is on.
- Pressing Stop drops the relay, which switches off every output and resets the sequence.

### What happens on Stop

- The control relay switches off.
- Every machine rung checks that relay, so all nine outputs go off together.
- All the timers go back to zero.
- The next Start begins from the first fan again.
- After a power cut, the plant also stays off until Start is pressed.

### Rung by rung

| Rungs | What they do |
|---|---|
| **0** | Start and Stop buttons, with a latch that keeps the control relay on |
| **1 and 2** | Induced draft fan on, then timer 1 starts |
| **3 and 4** | Forced draft fan on, then timer 2 |
| **5 and 6** | Burner on, then timer 3 |
| **7 and 8** | Boiler heater on, then timer 4 |
| **9 and 10** | Steam valve opens, then timer 5 |
| **11 and 12** | Generator on, then timer 7 |
| **13 and 14** | Cooling pump on, then timer 8 |
| **15 and 16** | Conveyor on, then timer 9 |
| **17** | Ash pump on, the last machine |
| **18** | Resets timer 1 when the control relay is off |

Timer names skip number 6, so there are eight timers. The report describes a turbine stage as well, but the final program doesn’t have a separate output for it.

### Inputs and outputs, in full

<details>
<summary><b>Show the address of each signal</b></summary>

| Signal | Address in the PLC | Type |
|---|---|---|
| **Start button** | Local:1:I.Data.0 | Input |
| **Stop button** | Local:1:I.Data.1 | Input |
| **Induced draft fan** | Local:1:O.Data.0 | Output |
| **Forced draft fan** | Local:1:O.Data.1 | Output |
| **Burner** | Local:1:O.Data.2 | Output |
| **Boiler heater** | Local:1:O.Data.3 | Output |
| **Steam valve** | Local:1:O.Data.4 | Output |
| **Generator** | Local:1:O.Data.6 | Output |
| **Cooling pump** | Local:1:O.Data.7 | Output |
| **Conveyor** | Local:2:O.Data.0 | Output |
| **Ash pump** | Local:2:O.Data.1 | Output |

An address reads as chassis, slot, input or output, and bit. For example, Local:1:O.Data.2 is slot 1, output, bit 2.

</details>

### Instructions used

| Instruction | What it does |
|---|---|
| **XIC** | True when a signal is on |
| **XIO** | True when a signal is off |
| **OTE** | Switches an output on while the rung is true |
| **TON** | Waits a set time, then signals done |
| **.DN** | The done signal of a timer |
| **RES** | Sets a timer back to zero |

## Decisions and results

### Decisions and trade-offs

| Decision | Why |
|---|---|
| **One relay controls everything** | A single Stop shuts down every machine at once |
| **Fixed 5-second waits** | Easy to test and explain, but they don’t prove a machine is ready |
| **One timer for each stage** | Each wait can be changed without touching the others |

### Results

The program covers all nine machines with 8 timers and 19 rungs. A full startup takes about 40 seconds. The report includes every rung and the input and output map.

### Limits

- Stages advance on time alone. A real plant would also check pressure, flow and temperature.
- There is no fault handling if a machine fails to start. The program checks its own output signals, not the machines.
- If the wire to the Stop button breaks, the program can’t tell. Real plants wire Stop so that a broken wire also stops the plant, and add a separate emergency stop.
- The order is simplified. In a real plant, cooling water runs before steam reaches the turbine, and the coal supply is ready before the burner needs it.
- Some rung numbers and addresses in the report’s text differ from its ladder diagrams. This page follows the diagrams.
- It is a course project and was not connected to a real plant.

### What I would do next

- Replace waits with sensor checks at the burner and boiler first, where a mistake is most dangerous.
- Rewire Stop as a normally closed button, so a broken wire stops the plant.
- Move the cooling pump ahead of the steam valve.
- Add an operator screen, alarms and a controlled shutdown order.

## Terms and takeaways

### Words to know

| Term | Plain meaning |
|---|---|
| **PLC** | Programmable logic controller: a tough computer that runs machines |
| **Ladder logic** | A programming style that looks like an electrical relay diagram |
| **Rung** | One line of ladder logic: a condition and an action |
| **TON** | On-delay timer: waits a set time, then signals done |
| **Latch, or seal-in** | A path that keeps a signal on after the button is released |
| **Induced and forced draft fans** | One pulls gases out of the furnace, the other pushes fresh air in |
| **Interlock** | A rule that blocks an action until it is safe |
| **Normally closed button** | A button that sends a signal until it is pressed |

### What I learned

- Order is a safety feature. Put it in the program, not in someone’s memory.
- A timer shows that time has passed, not that the machine is ready.
- Simple, repeated logic is easier to check and to repair.

## What is in this repository

| File or folder | What it is |
|---|---|
| [Report](Report/Report.pdf) | Every rung, timer and address |
| [Software Implementation](Software%20Implementation) | Video of the program in Studio 5000 |

The Studio 5000 project file is not included. The report shows the full program.

---

Built by [Samay Thakur](https://github.com/samaythakur). More projects on [samaythakur.vercel.app](https://samaythakur.vercel.app/).
