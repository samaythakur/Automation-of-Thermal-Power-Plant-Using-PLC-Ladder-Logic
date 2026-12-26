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

**1. The problem**<br>
Power plant machines must start in the right order. If the burner lights before air is moving, it is dangerous. Doing this by hand invites mistakes.

**2. My part**<br>
In a team of three, I planned the machine order, wrote the ladder logic, tested it and wrote the report.

**3. The order**<br>
The fans start first to move air, then the burner, boiler heater and steam valve. After that come the generator, cooling pump, coal conveyor and ash pump.

**4. How the program works**<br>
Pressing Start switches on a control relay, which stays on after you let go. The first machine starts, and a 5-second timer runs. When it finishes, the next machine starts, and so on.

**5. How it stops**<br>
Every machine depends on that one relay. Pressing Stop switches it off, so all nine machines stop together and the timers reset.

**6. The result**<br>
19 rungs of logic and 8 timers. A full startup takes about 40 seconds.

**7. Its main weakness**<br>
It works on time alone. If a machine fails to start, the program still moves on. A broken wire to the Stop button would also go unnoticed.

**8. What I would change**<br>
Add sensors, starting with airflow before the burner. Wire Stop so that a broken wire also stops the plant. Start cooling before steam flows.

**9. What I learned**<br>
A timer shows that time has passed, not that a machine is ready.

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

<details>
<summary><b>Questions you might have</b></summary>

**Is the interlocking real?**<br>
Only inside the program. Each step needs the one before it to be switched on, but nothing confirms that the machine is really running. A real interlock would read a sensor, such as an airflow switch.

**What if the wire to the Stop button breaks?**<br>
The program would not notice, because it stops only when it receives a signal. I would use a normally closed button, so losing the signal stops the plant.

**Why is there no timer 6?**<br>
It was meant for a turbine stage. The final program goes from the steam valve straight to the generator, so timer 6 isn’t used.

**Why does the fan start before the burner?**<br>
Air has to move through the furnace first, so fuel and gases don’t collect before ignition.

**What happens if a machine fails to start?**<br>
The program would still move on after five seconds. That is its main weakness, and sensor feedback would fix it.

**Why does the plant stay on after Start is released?**<br>
The Start signal latches a control relay. The relay keeps itself on until Stop is pressed.

**Is stopping everything at once safe?**<br>
It is simple and fine for a course project. A real plant needs a controlled order, such as keeping cooling on for longer.

**How long does startup take?**<br>
About 40 seconds: eight waits of five seconds.

</details>

## What is in this repository

| File or folder | What it is |
|---|---|
| [Report](Report/Report.pdf) | Every rung, timer and address |
| [Software Implementation](Software%20Implementation) | Video of the program in Studio 5000 |

The Studio 5000 project file is not included. The report shows the full program.

---

Built by [Samay Thakur](https://github.com/samaythakur). More projects on [samaythakur.vercel.app](https://samaythakur.vercel.app/).
