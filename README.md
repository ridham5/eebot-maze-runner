# eebot Maze Runner

**An autonomous robot that drives itself through a maze, written in HCS12 assembly for the
Freescale 9S12C32 microcontroller.**

The eebot follows a guide line on the floor with five light sensors, makes partial and
aligning turns at junctions, backs up and turns around when its front bumper hits a wall, and
shows its live state, battery voltage and sensor readings on an LCD. Everything runs on the bare metal: no
operating system, no C, about 800 lines of assembly.

Built by a 2-person team in Fall 2024 for Microprocessor Systems at Toronto Metropolitan University.

![The eebot robot on the course maze](docs/maze.jpg)

*The eebot robot and the course maze every team used (photo of the shared setup, not our run).*

<!-- Demo video: add the link here -->

## How it works

```mermaid
stateDiagram-v2
    [*] --> ALL_STOP
    ALL_STOP --> START: bumper pressed
    START --> FWD: bumper released
    FWD --> REV_TRN: front bumper hits a wall
    REV_TRN --> FWD: back on the line
    FWD --> LEFT_TRN: line branches left
    FWD --> RIGHT_TRN: line branches right
    FWD --> LEFT_ALIGN: drifting right of the line
    FWD --> RIGHT_ALIGN: drifting left of the line
    LEFT_TRN --> FWD: front sensor finds the line
    RIGHT_TRN --> FWD: front sensor finds the line
    LEFT_ALIGN --> FWD
    RIGHT_ALIGN --> FWD
```

The main loop runs forever:

1. **Read the sensors.** Turn the guider LEDs on, read the 5 photo sensors (bow, port, mid,
   starboard and the line sensor) through the 8-bit A/D converter, then turn the LEDs off.
2. **Update the LCD** with the current state, the battery voltage and every sensor reading.
3. **Dispatch** to the handler for the current state, which drives the motors and picks the
   next state.

Details that make it work on a real robot:

- **Calibrated thresholds.** Each sensor has its own baseline and variance, measured on the
  actual maze floor, so lighting and sensor-to-sensor differences don't cause false turns.
- **Timed turns.** A timer-overflow interrupt (`TOF_ISR`) ticks a counter at about 23 Hz;
  turns are timed against it instead of busy-waiting.
- **Line centering.** The line sensor's reading tells the robot which side of the line it has
  drifted to, so it makes small left or right corrections before it loses the line.
- **Wall recovery.** On a front-bumper hit it reverses, turns, and only resumes forward once
  the bow sensor sees the line again.

## Hardware

| Part | Used for |
|---|---|
| Freescale MC9S12C32 (HCS12) | CPU, 24 MHz bus |
| 5 photo sensors + guider LEDs | line following (via the A/D converter) |
| Bumper switch | wall detection and start |
| 2 DC motors (PWM speed + direction pins) | driving and turning |
| 16×2 character LCD (8-bit interface) | live state and sensor readout |

## Code map (`src/main.asm`)

| Section | What it does |
|---|---|
| `MAIN` | read sensors → update display → dispatch, forever |
| `DISPATCHER`, `VERIFY_*` | jump table that runs the current state's handler |
| `START_ST`, `FWD_ST`, `REV_TRN_ST`, `ALL_STOP_ST`, `LEFT`, `RIGHT` | state handlers: decisions and transitions |
| `INIT_FWD`, `INIT_REV`, `INIT_LEFT`, `INIT_RIGHT`, `INIT_STOP` | motor direction and on/off |
| `READ_SENSORS`, `SELECT_SENSOR` | step through the 5 sensors and store each reading |
| `TOF_ISR`, `ENABLE_TOF` | timer interrupt used for timed turns |
| `UPDT_DISPL`, `initLCD`, `putsLCD`, `int2BCD`, `BCD2ASC` | LCD driver and number-to-text conversion |

## Build and run

1. Open the project in **CodeWarrior for HCS12** (absolute assembly project).
2. Replace the generated `main.asm` with `src/main.asm`.
3. Build, then download to the eebot over the BDM/serial monitor.
4. Place the robot on the line and press the bumper to start.

## Tech

HCS12 assembly · Freescale 9S12C32 · A/D converter · timer interrupts · motor control · LCD driver · finite-state machine
