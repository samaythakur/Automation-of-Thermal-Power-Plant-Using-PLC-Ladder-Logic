# Automation of Thermal Power Plant Using PLC Ladder Logic

This PLC ladder logic program automates the startup of nine thermal power plant machines in a fixed, safe sequence. It completes the full startup in about 40 seconds, using 19 rungs and 8 timers.

[Report](Report/Report.pdf) | [Video](https://samaythakur.vercel.app/media/plc_video.mp4) | [Project page](https://samaythakur.vercel.app/#thermal-power-plant-plc)

| Made for | When | Team | Tools |
|---|---|---|---|
| Course project, sixth semester | April – May 2026 | 3 students | Allen-Bradley CompactLogix, Studio 5000, ladder logic |

## Demonstration

[![The first part of the ladder logic in Studio 5000](images/ladder.png)](https://samaythakur.vercel.app/media/plc_video.mp4)

*The first part of the ladder logic. [Watch the program in Studio 5000](https://samaythakur.vercel.app/media/plc_video.mp4).*

## Introduction

The machines in a thermal power plant must start in a defined order. If the burner lights before air is flowing, fuel and gases can collect, which is dangerous. A person can forget a step, so the sequence should be controlled by a program.

This program runs on a programmable logic controller (PLC), an industrial computer that controls machines. It was completed by a team of three as a course project. I planned the sequence, wrote the ladder logic, tested it and prepared the report.

## Approach

A thermal power plant burns fuel to produce steam, and the steam drives a turbine to generate electricity. Fire needs air, steam needs fire, and the generator needs steam. Each machine therefore depends on an earlier one, and this gives the starting sequence.

## System design

When the operator presses Start, a control relay switches on and stays on. The first fan starts, and a 5-second timer runs before the next machine starts. A fixed interval was selected, because it is simple to test and explain.

The program is written in ladder logic, a programming style that looks like an electrical diagram. Each line is called a rung. Each machine except the last has one rung that switches it on and one that starts its timer.

Every machine depends on the same control relay. When Stop is pressed, the relay switches off, all nine machines stop together, and the timers return to zero.

## Results

The program has 19 rungs and 8 timers, and a complete startup takes about 40 seconds. It was developed as a course project and has not been connected to a physical plant.

## Limitations and future work

The sequence is controlled by time and does not check the machines. If a machine fails to start, the program continues to the next one. The order is also simplified.

Future work would add sensors, starting with an airflow check before the burner, because that mistake is the most dangerous. The Stop button would be wired so that a broken wire also stops the plant.

## Conclusion

The program gives the same startup sequence every time. It also shows that a timer alone does not confirm that a machine is ready, so a real plant would also need sensors.

The [project page](https://samaythakur.vercel.app/#thermal-power-plant-plc) gives the complete explanation, with pictures and references.

## Technical details

Select a line to open it.

<details>
<summary><b>What happens, second by second</b></summary>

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

</details>

<details>
<summary><b>Rung by rung</b></summary>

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

Timer names skip number 6, so there are eight timers. The report describes a turbine stage as well, but the final program does not have a separate output for it.

</details>

<details>
<summary><b>What happens on Stop</b></summary>

- The control relay switches off.
- Every machine rung checks that relay, so all nine outputs go off together.
- All the timers go back to zero.
- The next Start begins from the first fan again.
- After a power cut, the plant also stays off until Start is pressed.

</details>

<details>
<summary><b>Detailed limitations</b></summary>

- Stages advance on time alone. A real plant would also check pressure, flow and temperature.
- There is no fault handling if a machine fails to start. The program checks its own output signals, not the machines.
- If the wire to the Stop button breaks, the program does not detect it. Real plants wire Stop so that a broken wire also stops the plant, and add a separate emergency stop.
- The order is simplified. In a real plant, cooling water runs before steam reaches the turbine, and the coal supply is ready before the burner needs it.
- Some rung numbers and addresses in the report’s text differ from its ladder diagrams. This page follows the diagrams.
- It is a course project and was not connected to a real plant.

</details>

<details>
<summary><b>Terms</b></summary>

| Term | Definition |
|---|---|
| **PLC** | A programmable logic controller is a strong industrial computer that controls machines. |
| **Ladder logic** | Ladder logic is a programming style that looks like an electrical relay diagram. |
| **Rung** | A rung is one line of ladder logic, with a condition and an action. |
| **TON** | An on-delay timer waits for a set time and then gives a signal. |
| **Latch, or seal-in** | A latch keeps a signal on after the button is released. |
| **Induced and forced draft fans** | The induced draft fan pulls gases out of the furnace, and the forced draft fan pushes fresh air in. |
| **Interlock** | An interlock is a rule that blocks an action until it is safe. |
| **Normally closed button** | A normally closed button sends a signal until it is pressed. |

</details>

## Repository contents

| File or folder | What it is |
|---|---|
| [Report](Report/Report.pdf) | Every rung, timer and address |
| [Software Implementation](Software%20Implementation) | Video of the program in Studio 5000 |

The Studio 5000 project file is not included. The report shows the full program.

---

Built by [Samay Thakur](https://github.com/samaythakur). More projects on [samaythakur.vercel.app](https://samaythakur.vercel.app/).
