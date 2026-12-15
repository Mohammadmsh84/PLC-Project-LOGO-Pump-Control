# Siemens LOGO! Pump Control and Simulation

## Project and logic

This Siemens LOGO! Soft Comfort project controls a pump with a function-block diagram. Four digital inputs feed timed blocks and four status outputs. The EMPTY logic and a level-side set/reset block feed the pump permissive. A separate set/reset latch handles Start and Stop. An AND block combines the latched enable and the process permissive before driving the PUMP output.

| Part | What to inspect |
|---|---|
| Time conditioning | Manipulate the four level inputs and watch the timed status outputs. |
| Level permissive | Follow the EMPTY signal and the set/reset block associated with the level signals. |
| Start/Stop | Verify how the Start input and inverted Stop path act on the enable latch. |
| Pump output | The PUMP_CONTROL AND block goes high when both its process and enable inputs are high. |
| Simulated transitions | Compare the logic layout in the first recording with the live states shown in the second. |

## Run the project

Open pump-control.lsc in Siemens LOGO! Soft Comfort and select simulation mode. Start from the default input states, toggle the level and Start/Stop controls, and compare the block colors, timers, and PUMP output against the recordings. The project is distributed as a native simulation file and the two demonstrations are included as MP4 videos. The screenshots below show the actual diagrams and simulated states from the recordings.

## Files

- [pump-control.lsc](pump-control.lsc) · Native Siemens LOGO! Soft Comfort function-block program
- [demonstration-1.mp4](demonstration-1.mp4) · Full screen recording 1, with identifying project-tab text covered
- [demonstration-2.mp4](demonstration-2.mp4) · Full screen recording 2, with identifying project-tab text covered

## Output gallery

**Demonstration 1 at 0:30**

![Demonstration 1 at 0:30](demonstration-1-frame-1.jpg)

**Demonstration 1 at 1:30**

![Demonstration 1 at 1:30](demonstration-1-frame-2.jpg)

**Demonstration 1 at 2:40**

![Demonstration 1 at 2:40](demonstration-1-frame-3.jpg)

**Demonstration 1 at 3:40**

![Demonstration 1 at 3:40](demonstration-1-frame-4.jpg)

**Demonstration 2 at 0:30**

![Demonstration 2 at 0:30](demonstration-2-frame-1.jpg)

**Demonstration 2 at 1:30**

![Demonstration 2 at 1:30](demonstration-2-frame-2.jpg)

**Demonstration 2 at 2:40**

![Demonstration 2 at 2:40](demonstration-2-frame-3.jpg)

**Demonstration 2 at 3:40**

![Demonstration 2 at 3:40](demonstration-2-frame-4.jpg)
