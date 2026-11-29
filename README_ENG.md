# Low-Cost Return to Home (RTH) for openXsensor (RP2040)

> **[Deutsche Anleitung hier lesen (README.md)](README.md)**

A simple, **low-cost Return-to-Home (RTH) system** based on the **Raspberry Pi RP2040** and **openXsensor (oXs)**. It brings your model airplane safely back to the starting point and lets it circle reliably overhead—without requiring a complex flight controller.

> **Source Code Repository:**  
> The full source code is maintained in the central project repository:  
> **[Networker-001/oXs_on_RP2040-add-ons](https://github.com/Networker-001/oXs_on_RP2040-add-ons)**
>
> The `FrSky_2_CRSF.uf2` file for this project can be found in the Config folder:  
> **[Networker-001/oXs_on_RP2040-add-ons/Config](https://github.com/Networker-001/oXs_on_RP2040-add-ons/tree/main/Config))**

---

## The Core Idea: Simple, Safe & Affordable

Unlike full autopilots (such as INAV or ArduPilot), this RTH extension keeps things intentionally simple and transparent:

* **Low-Cost Hardware:** Built on a tiny RP2040 board (e.g., RP2040-Zero) paired with a standard GPS module.
* **Stabilization Required:** The system relies on basic flight stabilization (either using the **optional MPU6050 gyro** of oXs or a **stabilized receiver** such as FrSky S6R/S8R, Jeti Assist, Lemon RX, etc.).
* **Full Control Stays in Your Transmitter:** oXs does **not** take over your servos directly. Instead, it sends a simple steering recommendation via telemetry (`GPS BEARING` / `YAW`) to your radio. All mixing, limits, and manual stick overrides remain safely in your transmitter.
* **Rudder & Aileron Mixing for Clean Turns:** In your transmitter, the RTH signal is gently mixed onto **Rudder** (and lightly onto **Aileron** for coordinated turns) while the gyro keeps the wings level and maintains pitch.
* **Easy & Safe Testing with an RC Car:** Because the guidance logic works identically in 2D, you can mount the hardware on a **standard RC car** and test all settings, directions, and circle radii safely on the ground before your first flight.

---

## Hardware Setup & Test Platform

![Hardware Overview](/Aufbau.md)
*Typical setup: RP2040-Zero, GPS module.*

![RC Car Testbed](images/RTH_Car.jpg)
*Safe ground testing: Verifying the RTH circle radius and steering direction on an RC car.*

---

## How Return-to-Home Works in Practice (The 3 Flight Phases)

![Flight Path Diagram](images/approach.jpg)
*The aircraft approaches the target circle tangentially and transitions smoothly into a clockwise orbit without overshooting.*

1. **Automatic Home Point (Displayed in `Sats` & `FM`):** After powering up, oXs checks GPS reception and shows the current status both via an offset in the **`Sats`** telemetry sensor and in plain text in the ELRS **`FM`** sensor:
   * **Below `50` (`FM`: `WAIT`):** No stable 3D fix yet.
   * **From `50` (`50` + satellite count, e.g. `58` / `FM`: `LOCKING`):** Stable GPS fix detected – the 9-second home-lock countdown is running.
   * **From `100` (`100` + satellite count, from `106`):** After 9 seconds of stable reception, the launch point is saved as the **Home Position** and RTH is ready.
2. **Activating RTH – The Three Active Flight Phases:** When you flip the RTH switch on your transmitter in flight, oXs guides the aircraft back in three seamless phases:
   * **Phase 1 – Strong Turnaround (`TURN`):** If the aircraft is still flying away or at a steep angle relative to the tangent (heading error greater than `RTT`, default `45°`), oXs commands a strong turn toward the entry point.
   * **Phase 2 – Tangential Approach (`APPROACH`):** Once the nose turns within `45°` of the tangent, oXs guides the aircraft via `arcsin(R / D)` directly onto the right-hand edge of the target circle. With **`RTA=Y`** enabled (adaptive learning), oXs continuously measures elapsed time and actual turn rate (`°/s`) to learn how agile the aircraft is, returning the rudder to neutral just before reaching the tangent line to prevent S-turn oscillations.
   * **Phase 3 – Orbit / Circling (`ORBIT`):** At the perimeter, the aircraft transitions smoothly into a **continuous clockwise orbit** around the home point. If it gets too close to the center, **Pilot Protection (`PILOT`)** automatically sets the rudder to `0` (straight flight) until a safe distance is restored. *(Alternatively, setting `RTO=N` selects a direct flight straight to the home point.)*


---

## Pre-Configured Firmware & Customization

The provided pre-compiled firmware builds are named according to the pre-configured receiver protocol (e.g., **`RTH_CRSF.uf2`** for ELRS / CRSF), allowing you to get started immediately without compiling the code yourself. GPIO 16 remains free for the onboard RGB LED of the RP2040-Zero.

### Factory Default Pinout & Parameters (Example: `RTH_CRSF.uf2`)

| Function | Code Definition (`config.h`) | RP2040 GPIO Pin / Value | Terminal Command |
| :--- | :--- | :--- | :--- |
| **Telemetry Output (TLM)** | `_pinTlm 0X00` | **GPIO 0** | `TLM=0` |
| **GPS TX (RP2040 TX to GPS RX)** | `_pinGpsTx 0X1C` | **GPIO 28** | `GPS_TX=28` |
| **GPS RX (GPS TX to RP2040 RX)** | `_pinGpsRx 0X1D` | **GPIO 29** | `GPS_RX=29` |
| **Receiver Protocol** | `_protocol 'C'` | **ELRS / CRSF** | `PROTOCOL=C` |
| **Target Orbit Radius (RTD)** | `_rth_radius 60` *(Default)* | **60 m** | `RTD=60` |
| **Minimum Speed (RTS)** | `_rth_min_speed 5` *(Default)* | **5 km/h** | `RTS=5` |
| **Primary RC Input (PRI)** | `_pinPrimIn 0XFF` | Disabled | `PRI=255` |
| **INAV LTM Input / Converter** | `_inav_ltm 0X00` | Disabled | `CONV=0` |
| **RTH Master Switch (RTH)** | `_rth_on 1` | **Active (`Y`)** | `RTH=Y` |
| **Target Orbit Radius (RTD)** | `_rth_min_Dist 60` | **60 m** | `RTD=60` |
| **Minimum Groundspeed (RTS)** | `_rth_min_Speed 12` | **12 km/h** | `RTS=12` |
| **Orbit Mode (RTO)** | `_rth_orbit true` | **Orbit (`Y`)** | `RTO=Y` |
| **Adaptive APPROACH Learning (RTA)** | `_rth_adapt 1` | **Active (`Y`)** | `RTA=Y` |
| **TURN / APPROACH Threshold (RTT)** | `_rth_turn 45` | **45°** | `RTT=45` |
| **Steering Output Gain (RTG)** | `_rth_gain 100` | **100 %** | `RTG=100` |

---

## Full Configuration via USB Terminal (CoolTerm)

For configuring the RP2040 via USB, we recommend the free, user-friendly serial terminal **[CoolTerm](https://the-meiers.org)** (available for Windows, macOS, and Linux). It requires no installation and makes copying and pasting configuration commands effortless.

### Quick Setup for CoolTerm
1. Connect the RP2040 to your PC via USB and open **CoolTerm**.
2. Click **Options**, select your COM port under *Serial Port*, and set the baud rate to **`115200`** (`8-N-1`).
3. Switch to the **Terminal** tab on the left and set *Enter Key Emulation* to **`CR+LF`** (required for oXs to recognize commands).
4. Click **OK**, then click **Connect**, and press **Enter** once to display the current configuration.

### Overview of Relevant Configuration Commands

Existing values can be adjusted at any time, and multiple commands can be combined using `;`:

| Command | ELRS Lua Field | Description | Recommendation / Notes |
| :--- | :--- | :--- | :--- |
| `PROTOCOL=<Type>` | – | Receiver protocol | `C` = ELRS/CRSF (default), `S` = FrSky S.Port, `F` = FrSky FBus, `J` = Jeti Ex, `H` = HoTT |
| `TLM=<Pin>` | – | Telemetry pin to receiver | Default: `0` (GPIO 0) |
| `PRI=<Pin>` | – | RC channel input from receiver | Only required if oXs also drives servos or the internal gyro (otherwise disabled) |
| `GPS_TX=<Pin>` | – | TX pin to GPS module (to GPS RX) | Default: `28` (GPIO 28) |
| `GPS_RX=<Pin>` | – | RX pin from GPS module (to GPS TX) | Default: `29` (GPIO 29) |
| `RTH=<Y/N>` | `RTH Active` | **RTH master switch** | `Y` = RTH enabled (default), `N` = RTH completely disabled (always outputs `0`) |
| `RTD=<Meters>` | `RTH Min Dist` | **Target circle radius** around home | RC car (testing): `3`–`5` m \| Sailplane / powered aircraft: `60`–`80` m |
| `RTS=<km/h>` | `RTH Min Speed` | **Minimum speed** for steering output | RC car (testing): `1`–`3` km/h \| Sailplane / powered aircraft: `5`–`12` km/h |
| `RTO=<Y/N>` | `RTH Orbit` | **Return flight mode** | `Y` = Orbit circling (default), `N` = Direct flight to home point |
| `RTA=<Y/N>` | `RTH Adapt` | **Adaptive APPROACH learning** | `Y` = Turn-rate damping & learning enabled (default), `N` = classic |
| `RTT=<Degrees>` | `RTH Turn` | **Threshold between `TURN` and `APPROACH`** | `20`–`90`° (default: `45`°). Below this angle, fine approach control takes over |
| `RTG=<Percent>` | `RTH Gain` | **Overall steering signal gain** | `20`–`300` % (default: `100` %). Scales output strength for your radio/aircraft |
| `SAVE` | – | **Save settings permanently** | Power-cycle / reset the RP2040 once after `SAVE` |

**Example configuration in the terminal (e.g. sailplane with 60 m radius, 12 km/h minimum speed, and adaptive learning enabled):**
```text
RTH=Y; RTD=60; RTS=12; RTO=Y; RTA=Y; RTT=45; RTG=100; SAVE
```

## Flight Log Diagnostics via ELRS `FM` Telemetry

When using **ELRS / CRSF**, oXs also transmits the **`FM` (Flight Mode)** text telemetry field. This lets you see—both live on your radio and afterward in the **EdgeTX flight log**—the exact decision made by the RTH algorithm every second:

| `FM` Display | Meaning | Rudder Output |
| :--- | :--- | :--- |
| **`OFF`** | RTH is disabled via `RTH=N` | `0` (Neutral) |
| **`WAIT`** / **`WAIT_GPS`** | Waiting for a valid 3D GPS fix | `0` (Neutral) |
| **`LOCKING`** | GPS stable – 9-second home-point calibration in progress | `0` (Neutral) |
| **`LOW_SPD`** / **`LOW_STP`** | Groundspeed below `RTS` (or position step too small) | `0` (Neutral) |
| **`PILOT`** | Pilot protection active (aircraft is too close to the home center) | `0` (Neutral) |
| **`TURN`** | **Phase 1:** Strong turnaround toward entry point (`|angle| > RTT`) | Active (full) |
| **`APPROACH`** | **Phase 2:** Tangential approach to target circle (with adaptive damping if `RTA=Y`) | Active (damped) |
| **`ORBIT`** | **Phase 3:** Continuous clockwise orbit along the target radius | Active (orbit) |
| **`DIRECT`** / **`ARRIVED`** | Direct flight mode (`RTO=N`) active / target radius reached | Active / `0` |

**Example of a customization in the terminal (e.g., glider with 60 m radius and 8 km/h minimum speed):**
```text
RTD=60; RTS=8; SAVE
```

---

## Installing the Firmware

1. Download the matching firmware file for your radio protocol (e.g., **`RTH_CRSF.uf2`** for ELRS/CRSF) from the [`Config`](https://github.com/Networker-001/oXs_on_RP2040-add-ons/tree/main/Config) folder.
3. Hold the **BOOT** button on the RP2040 board while connecting it to your PC via USB.
4. Copy the downloaded `.uf2` file onto the `RPI-RP2` drive that appears.
5. Open **CoolTerm**, check or customize your parameters (such as `RTD` and `RTS`), and save changes with `SAVE`.

---

## Example: Transmitter Setup (EdgeTX / OpenTX)

oXs transmits the steering command through the standard **`GPS Home Bearing` (`Bear`)** telemetry value—or in the **`YAW`** field when using CRSF—covering a range from `-180` to `+180` (where **`0` is neutral / straight ahead**). Transmission occurs in parallel via the `YAW` sensor.

### Step 1: Center the Telemetry Signal (Inputs)
Create a new Input (e.g., `I:RTH`):
* **Source:** `YAW` (telemetry sensor)
* **Weight:** `100%`
* **Offset:** `0` *(centered at exact `0%` stick neutral)*

### Step 2: Mix onto Rudder & Aileron (Mixer)
Add a mixer line controlled by your **RTH Switch** (using **Multiplex: Add** so your sticks always override the RTH):
* **Rudder Channel:** Add `I:RTH` with **`25%` to `40%` weight** as a starting value for gliders *(for RC car ground testing: `30%`)*.
* **Aileron Channel (optional):** Add `I:RTH` with **`10%` to `20%` weight** to support smooth, coordinated banking into the turn.
* **Stabilization:** Make sure your gyro stabilization mode is active whenever RTH is switched on.

> **Tuning Tip for Maiden Flights:**  
> Assign the rudder mixer weight to a potentiometer or side slider (e.g., `S1` / `LS`) during your first test flights. This lets you smoothly dial in the ideal turn authority in the air without oscillation, and save the final percentage afterward.

> **Important Direction Check Before Takeoff:**  
> Wait until the **`Sats`** telemetry field shows a **value of `106` or higher** (Home point saved after 9 seconds), then walk about `15–20 m` away from your starting point. Walk forward at a brisk pace, flip the RTH switch, and check that the rudder deflects to steer the model in a **clockwise** turn back toward Home. If it steers the wrong way, simply invert the `+` / `-` sign of the mixer weight.

---

### Optional: EdgeTX Color Screen Widget (e.g., RadioMaster TX16S / TX18S)

For EdgeTX transmitters equipped with a color display, a dedicated **GPS Homer Widget** is available to visualize your model's position, heading, and distance relative to the Home point directly on your radio screen:

* **Widget-Download & Setup:** **[EdgeTX GPS Homer Widget](https://github.com/Networker-001/Widgets/tree/main/EdgeTX/GPS%20Homer)**
