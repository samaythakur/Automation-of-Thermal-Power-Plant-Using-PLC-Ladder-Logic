# Automation of Thermal Power Plant Using PLC Ladder Logic

We wrote a program for an industrial controller (PLC) that starts nine power plant machines in a safe order from one button. It waits 5 seconds between machines, and one Stop button turns everything off. It is a course project and was not connected to a real plant.

[Report](Report/Report.pdf) | [Video](https://samaythakur.vercel.app/media/plc_video.mp4) | [Project page](https://samaythakur.vercel.app/#thermal-power-plant-plc)

| Made for | When | Team | Tools |
|---|---|---|---|
| Course project, sixth semester | 2025–26 | 3 students | Allen-Bradley CompactLogix, Studio 5000, ladder logic |

## See it work

[![The first part of the ladder logic in Studio 5000](images/ladder.png)](https://samaythakur.vercel.app/media/plc_video.mp4)

*The first part of the ladder logic. [Watch the program in Studio 5000](https://samaythakur.vercel.app/media/plc_video.mp4).*

## The project, start to end

**1. The problem**

- Power plant machines must start in the right order.
- If the burner lights before air moves, it is dangerous.
- Doing it by hand invites mistakes.

**2. My part**

- Team of three.
- I planned the machine order, wrote the ladder logic, tested it and wrote the report.

**3. How it starts**

- One Start button.
- Nine machines, one after another, 5 seconds apart.
- Fans first, then burner, heater, steam valve, generator, cooling pump, conveyor and ash pump.

**4. How it works inside**

- Start switches on a control relay, which stays on.
- Each machine starts a timer. When it ends, the next machine starts.
- Stop switches off the relay, so everything stops together.

**5. The result**

- 19 rungs and 8 timers.
- Full startup in about 40 seconds.

**6. What is missing**

- It works on time alone, with no sensors.
- If a machine fails to start, the program still moves on.
- It was not connected to a real plant.

**7. What I would change**

- Add sensors, starting with airflow before the burner.
- Wire Stop so that a broken wire also stops the plant.
- Start cooling before steam flows.

**8. What I learned**

- A timer shows that time has passed, not that a machine is ready.

## In one picture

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

## Questions and answers

Click a line to open it.

<details>
<summary><b>What questions</b></summary>

**What is a PLC?**<br>
An industrial computer that controls machines. It reads inputs, runs the program and switches outputs, again and again.

**What is ladder logic?**<br>
A way to program a PLC that looks like an electrical diagram. Each line is called a rung.

**What hardware and software did you use?**<br>
It was written for an Allen-Bradley CompactLogix PLC in Studio 5000.

**What is the main weakness?**<br>
It uses time only. Nothing confirms that a machine is really running.

</details>

<details>
<summary><b>Why questions</b></summary>

**Why does the fan start before the burner?**<br>
Air must move through the furnace first, so fuel and gases don’t collect before ignition.

**Why 5 seconds?**<br>
It is easy to test and explain. In a real plant, each wait would depend on the machine and its sensors.

**Why use a PLC and not a normal computer?**<br>
It is built for heat, dust and vibration, and it repeats the same order every time.

**Why is there no timer 6?**<br>
It was meant for a turbine stage. The final program goes from the steam valve straight to the generator.

</details>

<details>
<summary><b>How questions</b></summary>

**How does it stay on after Start is released?**<br>
The Start signal switches on a control relay, and the relay keeps itself on until Stop is pressed.

**How does one machine wait for another?**<br>
Each has a 5-second timer. The next one starts only when the timer is done and the one before is on.

**How does Stop work?**<br>
It switches off the relay. All nine outputs go off, and the timers go back to zero.

**How long does startup take?**<br>
About 40 seconds: eight waits of five seconds.

</details>

<details>
<summary><b>What if questions</b></summary>

**What if a machine fails to start?**<br>
The program still moves on after five seconds. Sensor feedback would fix that.

**What if the Stop wire breaks?**<br>
The program would not notice. I would use a normally closed button, so a broken wire also stops the plant.

**What if the power goes and comes back?**<br>
Everything stays off until someone presses Start.

**What if this was a real plant?**<br>
I would add sensors, alarms, an emergency stop and a controlled shutdown order, such as keeping cooling on for longer.

</details>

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
<summary><b>Decisions and trade-offs</b></summary>

| Decision | Why |
|---|---|
| **One relay controls everything** | A single Stop shuts down every machine at once |
| **Fixed 5-second waits** | Easy to test and explain, but they don’t prove a machine is ready |
| **One timer for each stage** | Each wait can be changed without touching the others |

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
