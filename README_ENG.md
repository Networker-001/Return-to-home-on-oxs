# Low-Cost Return to Home (RTH) for openXsensor (RP2040)

> **[Deutsch Version verfügbar (README.md)](README.md)**

## *Optimized Version* *(As of: 2026-12-05 – including new RTH parameters, setup help & telemetry encoding)*

### *A simple, low-cost Return-to-Home (RTH) system based on the Raspberry Pi RP2040 and openXsensor (oXs). It brings your model aircraft safely back to the launch point at the push of a button and circles it reliably – completely without a complicated flight controller.*

> **Hardware & Wiring:**  
> All details on physical assembly and connections can be found here:  
> **[Physical.md](Physical.md)**
>
> **Configuration File:**  
> The `RTH_2_CRSF.uf2` file for this project can be found in the Config folder:  
> **[RTH on OXS / Config](/Config)**
>
> **Central Source Code:**  
> The complete program code for this project can be found in the main repository:  
> **[Networker-001/oXs_on_RP2040-add-ons](https://github.com/Networker-001/oXs_on_RP2040-add-ons)**
> 
---

## The Basic Principle: Simple, Safe, and Affordable

Unlike full-fledged autopilots (such as INAV or ArduPilot), this RTH system remains deliberately straightforward and transparent:

* **Low-Cost Hardware:** A small RP2040 microcontroller (e.g., RP2040-Zero for just a few euros) and a simple GPS module are sufficient.
* **Stabilization Required:** The system requires basic flight attitude stabilization – either via the **optional MPU6050 gyro** from oXs or via a **stabilized receiver** (e.g., FrSky S6R/S8R, Jeti Assist, Lemon RX, etc.).
* **Main Control Remains in the Transmitter:** oXs does **not** intervene directly in the servos. Instead, oXs simply sends a steering recommendation via telemetry (`GPS BEARING` / `YAW`) to the transmitter. All mixes, servo throws, and manual override via the control sticks at any time remain safely in the transmitter.
* **Mixing Rudder and Aileron:** In the transmitter, the RTH signal is gently mixed onto the **rudder** (and slightly onto the **aileron** to support bank angle), while the stabilizer keeps the model cleanly level.
* **Safely Testable with an RC Car:** Since course calculation on the ground works the exact same way as in the air, you can mount the entire setup on a **simple RC car** before the maiden flight and calmly test the direction of action and circle radius on a field or parking lot.

---

## Hardware Setup & Test Platform

![Hardware Overview](/Aufbau.md)
*Typical setup: RP2040-Zero, GPS module.*

![RC Car Test Platform](images/RTH_Car.jpg)
*Safe ground test: Checking circle radius and steering direction on an RC car.*

---

## How Return-to-Home Works in Practice

![Flight Path Diagram](images/approach.jpg)
*The model approaches the target circle tangentially and transitions into a right-hand orbit at the perimeter.*

## 1. Two Supported GPS Variants & Satellite Encoding (`Sats`)
oXs optionally supports a **native u-blox GPS** (connected directly to `GPS_TX` / `GPS_RX`) or a **FrSky GPS via the S.Port converter** (`CONV_PIN`). oXs displays the lock status directly in the telemetry field **`Sats`** (as well as in plain text in the ELRS field **`FM`**):

| Display in `Sats` | Meaning (u-blox GPS) | FrSky GPS (emulated) |
| :--- | :--- | :--- |
| **`< 10`** (`FM`: `WAIT` / `WAIT_GPS`) | No stable 3D fix (value = actual number of satellites) | **`0`** |
| **`10+`** (`10 + Sats - 5`, e.g., `13` with 8 sats / `FM`: `LOCKING`) | Stable GPS fix – 9-second calibration in progress | **`12`** |
| **`20+`** (`20 + Sats - 5`, starting at `21` with 6 sats) | **Home position saved**, RTH ready for launch | **`24`** |

## 2. Return Flight (`APPROACH`) & Orbiting (`ORBIT`)
* **Approach (`APPROACH`):** Outside the target circle (`RTD` = diameter in meters, e.g., `80 m`), oXs guides the model tangentially toward the right edge of the home circle.
* **Orbiting (`ORBIT`) & Pilot Protection (`PILOT`):** At the circle's perimeter, the model transitions into a **continuous right-hand orbit** around the launch point. If it gets too close to the center of the circle, **Pilot Protection (`PILOT`)** sets the rudder to `0` (straight flight) until the safety distance is restored. *(With `RTO=N`, the model flies directly to the launch point and switches to `ARRIVED` / `0` upon arrival.)*

## 3. Flight Log Diagnostics via the ELRS Sensor Field `FM`

With **ELRS / CRSF**, oXs transmits the text telemetry field **`FM` (Flight Mode)** to diagnose the RTH algorithm (adapted without `TURN`, `APPROACH`, `RTA`, and `RTT`; supplemented by `DIRECT` and `ARRIVED`; rudder commands for `WAIT`, `WAIT_GPS`, and `LOCKING` each include a left test deflection).

| Display in `FM` | Meaning | Rudder Command |
| :--- | :--- | :--- |
| **`OFF`** | RTH function is disabled via `RTH=N` | `0` (Neutral) |
| **`WAIT`** / **`WAIT_GPS`** | Waiting for a valid 3D GPS fix | `0` (Neutral) |
| **`LOCKING`** | GPS stable – 9-second home point calibration in progress | `0` (Neutral) |
| **`LOW_SPD`** / **`LOW_STP`** | Airspeed below `RTS` (or position change too small) | `0` (Neutral) |
| **`PILOT`** | Pilot protection active (model is too close to the launch point) | `0` (Neutral) |
| **`TURN`** | **Phase 1:** Sharp turnaround curve toward the entry point (`|Angle| > RTT`) | Active (full) |
| **`APPROACH`** | **Phase 2:** Tangential approach to the target circle (with adaptive damping when `RTA=Y`) | Active (damped) |
| **`ORBIT`** | **Phase 3:** Continuous right-hand orbit on the target radius | Active (orbit) |
---

## Factory Default Pinout (Example `RTH_CRSF.uf2`)

| Function | RP2040 GPIO Pin / Value | Terminal Command |
| :--- | :--- | :--- |
| **Telemetry Output (TLM)** | **GPIO 0** | `TLM=0` |
| **GPS TX (from RP2040 to GPS RX)** | **GPIO 28** | `GPS_TX=28` |
| **GPS RX (from GPS TX to RP2040)** | **GPIO 29** | `GPS_RX=29` |
| **Receiver Protocol** | **ELRS / CRSF** | `PROTOCOL=C` |
| **RTH Master Switch (RTH)** | **Active (`Y`)** | `RTH=Y` |
| **Target Circle Diameter (RTD)** | **80 m** *(40 m radius)* | `RTD=80` |
| **Minimum Speed (RTS)** | **3 km/h** | `RTS=3` |
| **RTH Gain Factor (RTG)** | **1** *(Range `0`–`10`)* | `RTG=1` |
| **Primary RC Input (PRI)** | Disabled (`255`) | `PRI=255` |
| **Protocol Converter Pin (CONV_PIN)** | Disabled (`255`) | `CONV_PIN=255` |

---

## Configuration via USB Terminal (CoolTerm) & ELRS Lua Script

With **ELRS / CRSF (`PROTOCOL=C`)**, the RTH values can also be adjusted directly at the flying field via the **ExpressLRS Lua script** (*Other Devices -> oXs*). On a PC, **[CoolTerm](https://the-meiers.org)** (`115200` baud, `8-N-1`, *Enter Key Emulation*: `CR+LF`) is recommended.

| Command | Meaning | Recommendation / Notes |
| :--- | :--- | :--- |
| `PROTOCOL=<Type>` | Receiver protocol | `C` = ELRS/CRSF, `S` = FrSky S.Port, `F` = FrSky FBus, `J` = Jeti Ex, `H` = HoTT |
| `TLM=<Pin>` | Telemetry pin to receiver | Default: `0` (GPIO 0) |
| `GPS_TX=<Pin>` | TX pin to GPS module (to GPS RX) | Default: `28` (GPIO 28) |
| `GPS_RX=<Pin>` | RX pin from GPS module (to GPS TX) | Default: `29` (GPIO 29) |
| `CONV_PIN=<Pin>` | Input pin for FrSky GPS | `0`–`29` (GPIO pin) or `255` = Disabled |
| `RTH=<Y/N>` | **RTH Master Switch** | `Y` = Active (default), `N` = Off (always sends `0`) |
| `RTD=<1-255>` | **Target Circle Diameter** around launch point | RC car: `6`–`10` m \| Glider / Powered model: `80`–`120` m |
| `RTS=<1-255>` | **Minimum Speed** for steering | RC car: `1`–`3` km/h \| Glider / Powered model: `8`–`12` km/h |
| `RTG=<0-10>` | **RTH Gain Factor** | `0` = Center/Trim (no deflection), `1`–`10` = Deflection factor (default: `1`) |
| `RTH=?` | **Show RTH help in terminal** | Displays all RTH commands, setup notes & sat encoding directly |
| `SAVE` | **Save permanently** | Reboot the RP2040 once afterward |

**Example for a glider (80 m circle diameter, 10 km/h minimum speed, Gain 1):**
```text
RTH=Y; RTD=80; RTS=10; RTG=1; SAVE
```

### Quick Guide for CoolTerm

1. Connect the RP2040 to your PC via USB cable and launch **CoolTerm**.
2. Click on **Options** and select the appropriate COM port with **115200 baud** (`8-N-1`) under *Serial Port*.
3. Switch to **Terminal** in the left menu and set *Enter Key Emulation* to **CR+LF** (important so that oXs recognizes the commands).
4. Click **OK** and then **Connect** at the top. Press **Enter** once to display the current configuration.

---

## Flashing the Firmware

1. Download the appropriate firmware file for your system (e.g., **`RTH_CRSF.uf2`** for ELRS/CRSF) from [Config](/Config).
2. Press and hold the **BOOT button** on the RP2040 board while connecting it to your PC via USB.
3. Simply copy the downloaded `.uf2` file onto the newly appearing drive **`RPI-RP2`**.
4. Open **CoolTerm**, adjust the desired values, and save your changes with `SAVE` (without specific firmware notes regarding RTA, RTT, or RTG).

---

## Ground Setup Aid (Before Home Lock) & Terminal Help

* **Setup Aid in Unlocked State (`Sats < 20`):**  
  As long as the home point has not yet been saved, oXs outputs a defined deflection of **Max Steering Deflection (Right) * RTG** when the RTH switch is   active (negative yaw values = left, positive = right) so you can check the steering direction and adjust the throw: 
  * **`RTG = 0`:** Sends exact **`0` (Neutral)** – ideal for cleanly aligning the **rudder center / trim** on the transmitter.
  * **`RTG = 1` to `10` (Default: `1`):** Scaling factor for the steering deflection – ideal for adjusting the **direction of action and desired turn deflection** on the model before launch.
* **Built-in Terminal Help (`RTH=?`):**  
  Enter **`RTH=?`** in the USB terminal at any time to pull up the RTH command overview and satellite encoding directly from the RP2040.

---

## Example: Transmitter Setup (EdgeTX / OpenTX)

oXs transmits the steering signal via the standard telemetry value **GPS Home Bearing (`Bear`)** or in the **`YAW`** field for CRSF within a range of `-180` to `+180` (where **`0` corresponds to exact straight ahead / neutral**). Transmission occurs in parallel in the `YAW` sensor.

### Step 1: Center the Telemetry Signal (Inputs)

Create a new input (e.g., `I:RTH`):

* **Source:** `YAW` (Telemetry sensor)
* **Weight:** `100%`
* **Offset:** `0` *(at exact `0%` stick center)*

### Step 2: Mixing onto Rudder and Ailerons (Mixes)

Add a mix line to both the rudder and aileron channels, activated by your **RTH switch** (Mix type: **Add**, so your control sticks always retain full priority). Also make sure that your **stabilizer / gyro** is active whenever RTH is switched on.

| Test Vehicle / Model Type | `RTG` (Gain) | `RTD` (Diameter) | `RTS` (Min. Speed) | Rudder / Steering Mix | Aileron Mix |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **RC Car (Ground Test)** | `1` *(max. 10% deflection)* | `4` *(4 m)* | `1` *(1 km/h)* | **`30%`** | – |
| **2.40 m Glider** *(similar to MPX Heron)* | `1` *(max. 10% deflection)* | `80` *(80 m)* | `12` *(12 km/h)* | **`100%`** | **`100%`** |
| *model ...* | | | | | |

> *Note: This table will be gradually expanded with additional proven setup values from real-world flight testing.*


> **Maiden Flight Tuning Tip:**  
> For the first test flight, assign the rudder mix weight to a rotary knob or side slider (e.g., `S1` / `LS`) – or adjust the **RTH Gain (`RTG`)** value in the ELRS Lua script. This allows you to continuously test in flight at which deflection the model circles smoothly without oscillating, and then permanently save the determined value afterward.

