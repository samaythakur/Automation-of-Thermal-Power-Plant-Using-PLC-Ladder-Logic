# Automation-of-Thermal-Power-Plant-Using-PLC-Ladder-Logic

<!-- summary -->
# Summary

- **Problem:** Power plant machines must start in a strict order. Starting them by hand invites mistakes.
- **What I did:** In a team of three, I planned the machine order, wrote the ladder logic, tested it and wrote the report.
- **Result:** 19 rungs of logic, with a 5-second wait between machines, documented in a report.
- **Limit:** It moves on after a set time, without checking sensors.
- **Tools:** Allen-Bradley CompactLogix, Studio 5000, ladder logic

<!-- demo -->
# Demo

[![The first part of the ladder logic in Studio 5000](images/ladder.png)](https://samaythakur.vercel.app/media/plc_video.mp4)

*The first part of the ladder logic. [Watch the program in Studio 5000](https://samaythakur.vercel.app/media/plc_video.mp4).*

<img src="images/sequence.png" width="360" alt="Flowchart of the order in which the nine machines start">

*The start order, from the [report](Report/Report.pdf).*

# Project Overview
- Developed an automated Thermal Power Plant control system using PLC Ladder Logic programming for sequential startup and shutdown of major plant sub-systems.
- Designed industrial automation logic for ID Fan, FD Fan, Burner, Boiler-Heater, Steam Valve, Generator, Cooling Pump, Conveyor, and Ash Pump operations.
- Implemented sequential control using Allen-Bradley PLC addressing and On-Delay Timers (TON) with 5-second inter-stage delays for safe plant operation.
- Developed Start/Stop seal-in latch circuits, timer-based interlocking logic, and automated process sequencing using Ladder Logic instructions such as XIC, XIO, OTE, TON, and Done Bits (.DN).
- Applied PLC-based industrial automation concepts to improve operational safety, reliability, scalability, and reduced manual intervention in thermal power plant processes.

# Project Flowchart
1. Operator presses Start button.
2. Control Relay (CR) latch circuit energises and maintains system ON state.
3. ID Fan starts to create airflow inside the boiler furnace.
4. TON Timer t1 introduces 5-second delay.
5. FD Fan starts to push fresh air into the furnace.
6. TON Timer t2 introduces another 5-second delay.
7. Burner ignites to start fuel combustion.
8. TON Timer t3 stabilises combustion process.
9. Boiler-Heater activates to produce steam.
10. Steam Valve opens to allow steam flow toward the turbine.
11. Generator activates (the turbine has no separate output in the program).
12. Cooling Pump starts for condenser cooling operation.
13. Conveyor system starts supplying fuel continuously.
14. Ash Pump activates to remove combustion residue.
15. On pressing Stop button:
   - All outputs de-energise
   - Timers reset
   - Entire plant shuts down safely

# Results & Conclusion
- Successfully implemented PLC-based automation for sequential startup and shutdown of major Thermal Power Plant sub-systems.
- Achieved safe interlocked operation using 8 TON timers (19 rungs) with fixed 5-second inter-stage delays between each process stage.
- Demonstrated automated control of ID Fan, FD Fan, Burner, Boiler-Heater, Steam Valve, Generator, Cooling Pump, Conveyor, and Ash Pump using Ladder Logic programming.
- Implemented Start/Stop seal-in latch circuits and timer-based process sequencing for reliable industrial automation control.
- Achieved a complete sequential startup cycle of approximately 40 seconds for all nine machines.
- Limit: stages advance on time alone. A real plant would also need sensor feedback before each step.
- Demonstrated the effectiveness of PLC Ladder Logic for industrial automation applications requiring safety, reliability, fault isolation, and process sequencing.
- Validated that PLC-based automation reduces manual intervention, minimises operational errors, improves safety interlocking, and enhances overall plant efficiency.
- Concluded that PLC automation can be extended further with HMI panels, SCADA systems, remote monitoring, and fault-tolerant industrial control architectures.
