# Automation of Thermal Power Plant Using PLC Ladder Logic

We wrote a program for an industrial controller (PLC) that starts nine power plant machines in a safe order from one button. It waits 5 seconds between machines, and one Stop button turns everything off. It is a course project and was not connected to a real plant.

[Report](Report/Report.pdf) | [Video](https://samaythakur.vercel.app/media/plc_video.mp4) | [Project page](https://samaythakur.vercel.app/#thermal-power-plant-plc)

| Made for | When | Team | Tools |
|---|---|---|---|
| Course project, sixth semester | April – May 2026 | 3 students | Allen-Bradley CompactLogix, Studio 5000, ladder logic |

## See it work

[![The first part of the ladder logic in Studio 5000](images/ladder.png)](https://samaythakur.vercel.app/media/plc_video.mp4)

*The first part of the ladder logic. [Watch the program in Studio 5000](https://samaythakur.vercel.app/media/plc_video.mp4).*

## Project walkthrough

### 1. The problem

Machines in a power plant must start in the correct order. If the burner lights before air is moving, fuel and gases can collect, which is dangerous. A person can forget a step, so the order should be controlled by a program. I worked in a team of three. I planned the order, wrote the ladder logic, tested it and wrote the report.

### 2. The basic idea

A power plant burns fuel to make steam, and the steam turns a turbine to produce electricity. Fire needs air, steam needs fire, and the generator needs steam. Each machine therefore depends on an earlier one, and this gives the starting order.

### 3. What we chose, and why

Three decisions shaped the program.

- **A PLC:** It is built for heat, dust and vibration, and it repeats the same order every time.
- **One control relay:** A single Stop button can switch off the whole plant.
- **A 5-second wait:** It is simple to test and explain.

### 4. How it works

When the operator presses Start, a control relay switches on and holds itself on. The first fan starts, and a 5-second timer runs before the next machine starts. The order is two fans, burner, boiler heater, steam valve, generator, cooling pump, conveyor and ash pump. When Stop is pressed, the relay switches off, all nine machines stop, and the timers reset.

### 5. The result

The program has 19 rungs of logic and 8 timers, and a full startup takes about 40 seconds. It is a course project and was not connected to a real plant.

### 6. What can go wrong

The program depends on time and does not check the machines.

- **A machine fails to start:** The program still continues to the next one.
- **The Stop wire breaks:** The program would not detect it.
- **The power fails:** Everything stays off until Start is pressed again, which is the safe behavior.

### 7. What I would change

I would add sensors, beginning with airflow before the burner, because that mistake is the most dangerous. I would wire the Stop button so that a broken wire also stops the plant. I would also start the cooling before steam flows.

### 8. What I learned

A timer shows that time has passed. It does not show that a machine is ready.

## The steps at a glance

| Step | What happens |
|---|---|
| **1. Induced draft fan** | Gets air moving |
| **2. Forced draft fan** | Feeds air to the furnace |
| **3. Burner** | Lights the fuel |
| **4. Boiler heater** | Makes steam |
| **5. Steam valve** | Lets steam through |
| **6. Generator** | Produces power |
| **7. Cooling pump** | Cools the steam |
| **8. Conveyor** | Keeps fuel coming |
| **9. Ash pump** | Clears the waste |

## More details

Click a line to open it.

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

Timer names skip number 6, so there are eight timers. The report describes a turbine stage as well, but the final program doesn’t have a separate output for it.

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
<summary><b>Limits</b></summary>

- Stages advance on time alone. A real plant would also check pressure, flow and temperature.
- There is no fault handling if a machine fails to start. The program checks its own output signals, not the machines.
- If the wire to the Stop button breaks, the program can’t tell. Real plants wire Stop so that a broken wire also stops the plant, and add a separate emergency stop.
- The order is simplified. In a real plant, cooling water runs before steam reaches the turbine, and the coal supply is ready before the burner needs it.
- Some rung numbers and addresses in the report’s text differ from its ladder diagrams. This page follows the diagrams.
- It is a course project and was not connected to a real plant.

</details>

<details>
<summary><b>Terms used</b></summary>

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

</details>

## What is in this repository

| File or folder | What it is |
|---|---|
| [Report](Report/Report.pdf) | Every rung, timer and address |
| [Software Implementation](Software%20Implementation) | Video of the program in Studio 5000 |

The Studio 5000 project file is not included. The report shows the full program.

---

Built by [Samay Thakur](https://github.com/samaythakur). More projects on [samaythakur.vercel.app](https://samaythakur.vercel.app/).
