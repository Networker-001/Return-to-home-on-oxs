# Kostengünstiges Return to Home (RTH) für openXsensor (RP2040)

> **[English Version available here (README_ENG.md)](README_ENG.md)**

## Aktuelle Version: n16 *(Stand: 18.12.2026)*

* **Neue RTH- und STABI-Unterstützung** über `YAW`, `ROLL` und `PITCH`
* **GPS M10** und **115200 Baud** Version

### *Ein einfaches, kostengünstiges Return-to-Home (RTH) System auf Basis des Raspberry Pi RP2040 und openXsensor (oXs). Es bringt dein Flugmodell auf Knopfdruck sicher zum Startpunkt zurück und lässt es dort zuverlässig kreisen – ganz ohne komplizierten Flight Controller.*

>  **Hardware & Verkabelung:**  
> Alle Details zum physischen Aufbau und Anschluss findest du hier:  
> **[Physical.md](Physical.md)**
>
>  **Konfigurationsdatei:**  
> Die `RTH_2_CRSF.uf2` Datei für dieses Projekt findest du im Config-Ordner:  
> **[RTH on OXS / Config](/Config)**
>
> **Zentraler Quellcode:**  
> Den vollständigen Programmcode für dieses Projekt findest du im Haupt-Repository:  
> **[Networker-001/oXs_on_RP2040-add-ons](https://github.com/Networker-001/oXs_on_RP2040-add-ons)**
> 
---

## Das Grundprinzip: Einfach, sicher und günstig

Im Gegensatz zu ausgewachsenen Autopiloten (wie INAV oder ArduPilot) bleibt dieses RTH-System bewusst überschaubar und transparent:

* **Kostengünstige Hardware:** Ein kleiner RP2040-Mikrocontroller (z. B. RP2040-Zero für wenige Euro) und ein einfaches GPS-Modul genügen.
* **Stabilisierung erforderlich:** Das System benötigt eine grundlegende Fluglagestabilisierung – entweder über den **optionalen MPU6050-Gyro** von oXs oder über einen **stabilisierten Empfänger** (z. B. FrSky S6R/S8R, Jeti Assist, Lemon RX etc.).
* **Die Hauptsteuerung bleibt im Sender:** oXs greift **nicht** direkt in die Servos ein. Stattdessen sendet oXs lediglich eine Lenkempfehlung per Telemetrie (`GPS BEARING` / `YAW`) an den Sender. Alle Mischer, Servowege und der jederzeitige manuelle Eingriff über die Steuerknüppel bleiben sicher im Sender.
* **Mischung von Seitenruder und Querruder:** Im Sender wird das RTH-Signal sanft auf das **Seitenruder** (und leicht auf das **Querruder** zur Unterstützung der Kurvenlage) gemischt, während der Stabi das Modell sauber in der Waage hält.
* **Gefahrlos mit einem RC-Car erprobbar:** Da die Kursberechnung am Boden exakt genauso funktioniert wie in der Luft, kannst du die gesamte Technik vor dem Erstflug auf einem **einfachen RC-Car** montieren und Wirkrichtung sowie Kreisradius in Ruhe auf der Wiese oder dem Parkplatz testen.

---

## Hardware-Aufbau & Testträger

![Hardware Übersicht](/Aufbau.md)
*Typischer Aufbau: RP2040-Zero, GPS-Modul.*

| ![RTH_mit GPS](images/RTH_GPS.jpg) | ![RTH_Einbau](images/RTH_Einbau.jpg) |
| :---: | :---: |
| *Handlicher Aufbau mit GPS* | *Einbau ins Modell mit zusätzlichem Stabi* |


![RC-Car Testträger](images/RTH_Car.jpg)
*Gefahrloser Bodentest: Überprüfung von Kreisradius und Lenkrichtung auf einem RC-Car.*

---

## So funktioniert der Rückflug in der Praxis

![Flugbahn Diagramm](images/RTH.jpg)

*Das Modell steuert den Zielkreis tangential an und geht am Kreisrand in einen Rechtskreis über.*

## 1. Zwei unterstützte GPS-Varianten & Satelliten-Codierung (`Sats`)
oXs unterstützt wahlweise ein **natives u-blox-GPS** (direkt an `GPS_TX` / `GPS_RX`) oder ein **FrSky-GPS über den S.Port-Umsetzer** (`CONV_PIN`). Den Lock-Status zeigt oXs direkt im Telemetriefeld **`Sats`** (sowie im Klartext im ELRS-Feld **`FM`**) an:

| Anzeige in `Sats` | Bedeutung (u-blox GPS) | FrSky-GPS (emuliert) |
| :--- | :--- | :--- |
| **`< 10`** (`FM`: `WAIT` / `WAIT_GPS`) | Kein stabiler 3D-Fix (Wert = echte Satellitenanzahl) | **`0`** |
| **`10+`** (`10 + Sats - 5`, z. B. `13` bei 8 Sats / `FM`: `LOCKING`) | Stabiler GPS-Fix – 9-Sekunden-Einmessung läuft | **`12`** |
| **`20+`** (`20 + Sats - 5`, ab `21` bei 6 Sats) | **Home-Position gespeichert**, RTH startklar | **`24`** |

## 2. Rückflug (`APPROACH`) & Kreisflug (`ORBIT`)
* **Anflug (`APPROACH`):** Außerhalb des Zielkreises (`RTD` = Durchmesser in Metern, z. B. `80 m`) führt oXs das Modell tangential an den rechten Rand des Startkreises heran.
* **Kreisflug (`ORBIT`) & Pilotenschutz (`PILOT`):** Am Kreisrand geht das Modell in einen **kontinuierlichen Rechtskreis** um den Startpunkt über. Kommt es der Kreismitte zu nahe, stellt der **Pilotenschutz (`PILOT`)** das Ruder auf `0` (Geradeausflug), bis der Sicherheitsabstand wieder erreicht ist. *(Mit `RTO=N` fliegt das Modell direkt zum Startpunkt und schaltet dort auf `ARRIVED` / `0`.)*

## 3. Fluglog-Diagnose über das ELRS-Sensorfeld `FM`

Bei **ELRS / CRSF** überträgt oXs das Text-Telemetriefeld **`FM` (Flight Mode)** zur Diagnose des RTH-Algorithmus (angepasst ohne `TURN`, `APPROACH`, `RTA` und `RTT`; ergänzt um `DIRECT` und `ARRIVED`; Ruderbefehle für `WAIT`, `WAIT_GPS` und `LOCKING` jeweils mit Testausschlag Links).

| Anzeige in `FM` | Bedeutung | Ruderbefehl |
| :--- | :--- | :--- |
| **`OFF`** | RTH-Funktion ist über `RTH=N` deaktiviert | `0` (Neutral) |
| **`WAIT`** / **`WAIT_GPS`** | Warte auf gültigen 3D-GPS-Fix | `0` (Neutral) |
| **`LOCKING`** | GPS stabil – 9-Sekunden-Einmessung des Startpunkts läuft | `0` (Neutral) |
| **`LOW_SPD`** / **`LOW_STP`** | Fluggeschwindigkeit unter `RTS` (oder Positionsänderung zu klein) | `0` (Neutral) |
| **`PILOT`** | Pilotenschutz aktiv (Modell befindet sich zu nah am Startpunkt) | `0` (Neutral) |
| **`TURN`** | **Phase 1:** Starke Umkehrkurve auf den Einstiegspunkt (`|Winkel| > RTT`) | Aktiv (voll) |
| **`APPROACH`** | **Phase 2:** Tangentialer Anflug auf den Zielkreis \ | Aktiv (gedämpft) |
| **`ORBIT`** | **Phase 3:** Kontinuierlicher Rechtskreis auf dem Zielradius () | Aktiv (Kreis) |
---

## Werkseitige Standard-Belegung (Beispiel `RTH_CRSF.uf2`)

| Funktion | RP2040 GPIO-Pin / Wert | Terminal-Befehl |
| :--- | :--- | :--- |
| **Telemetrie-Ausgang (TLM)** | **GPIO 0** | `TLM=0` |
| **GPS TX (vom RP2040 zum GPS RX)** | **GPIO 28** | `GPS_TX=28` |
| **GPS RX (vom GPS TX zum RP2040)** | **GPIO 29** | `GPS_RX=29` |
| **Empfänger-Protokoll** | **ELRS / CRSF** | `PROTOCOL=C` |
| **RTH-Hauptschalter (RTH)** | **Aktiv (`Y`)** | `RTH=Y` |
| **Zielkreis-Durchmesser (RTD)** | **80 m** *(40 m Radius)* | `RTD=80` |
| **Mindestgeschwindigkeit (RTS)** | **3 km/h** | `RTS=3` |
| **RTH-Verstärkungsfaktor (RTG)** | **10** *(Bereich `0`–`10`)* | `RTG=10` |
| **Primärer RC-Eingang (PRI)** | Deaktiviert (`255`) | `PRI=255` |
| **Protokoll-Konverter-Pin (CONV_PIN)** | Deaktiviert (`255`) | `CONV_PIN=255` |

---

## Konfiguration per USB-Terminal (CoolTerm) & ELRS Lua-Skript

Bei **ELRS / CRSF (`PROTOCOL=C`)** lassen sich die RTH-Werte auch direkt am Platz über das **ExpressLRS-Lua-Skript** (*Other Devices -> oXs*) einstellen. Am PC eignet sich **[CoolTerm](https://the-meiers.org)** (`115200` Baud, `8-N-1`, *Enter Key Emulation*: `CR+LF`).

| Befehl | Bedeutung | Empfehlung / Hinweise |
| :--- | :--- | :--- |
| `PROTOCOL=<Typ>` | Empfänger-Protokoll | `C` = ELRS/CRSF, `S` = FrSky S.Port, `F` = FrSky FBus, `J` = Jeti Ex, `H` = HoTT |
| `TLM=<Pin>` | Telemetrie-Pin zum Empfänger | Standard: `0` (GPIO 0) |
| `GPS_TX=<Pin>` | TX-Pin zum GPS-Modul (an GPS RX) | Standard: `28` (GPIO 28) |
| `GPS_RX=<Pin>` | RX-Pin vom GPS-Modul (an GPS TX) | Standard: `29` (GPIO 29) |
| `CONV_PIN=<Pin>` | Eingangspin für FrSky GPS | `0`–`29` (GPIO-Pin) oder `255` = Deaktiviert |
| `RTH=<Y/N>` | **RTH-Hauptschalter** | `Y` = Aktiv (Standard), `N` = Aus (sendet immer `0`) |
| `RTD=<1-255>` | **Zielkreis-Durchmesser** um Startpunkt | RC-Car: `6`–`10` m \| Segler / Motormodell: `80`–`120` m |
| `RTS=<1-255>` | **Mindestgeschwindigkeit** für Lenkung | RC-Car: `1`–`3` km/h \| Segler / Motormodell: `8`–`12` km/h |
| `RTG=<0-10>` | **RTH-Verstärkungsfaktor** | `0` = Mitte/Trim (kein Ausschlag), `1`–`10` = Ausschlagfaktor (Standard: `10`) |
| `RTH=?` | **RTH-Hilfe im Terminal anzeigen** | Zeigt alle RTH-Befehle, Setup-Hinweis & Sat-Codierung direkt an |
| `SAVE` | **Dauerhaft speichern** | Danach RP2040 einmal neu starten |

**Beispiel für einen Segler (80 m Kreisdurchmesser, 10 km/h Mindestgeschwindigkeit, Gain 1):**
```text
RTH=Y; RTD=80; RTS=10; RTG=10; SAVE
```
### Kurzanleitung für CoolTerm
1. Verbinde den RP2040 per USB-Kabel mit dem PC und starte **CoolTerm**.
2. Klicke auf **Options**, wähle unter *Serial Port* den passenden COM-Port mit **`115200` Baud** (`8-N-1`) aus.
3. Wechsle links im Menü auf **Terminal** und stelle *Enter Key Emulation* auf **`CR+LF`** (wichtig, damit oXs die Befehle erkennt).
4. Klicke auf **OK** und danach oben auf **Connect**. Drücke einmal **Enter**, um die aktuelle Konfiguration anzuzeigen.

---

## Firmware aufspielen

1. Lade die passende Firmware-Datei für dein System (z. B. **`RTH_CRSF.uf2`** für ELRS/CRSF) herunter.
2. Halte die **BOOT-Taste** auf dem RP2040-Board gedrückt, während du es per USB mit dem PC verbindest.
3. Kopiere die heruntergeladene `.uf2`-Datei einfach auf das neu erscheinende Laufwerk `RPI-RP2`.
4. Öffne **CoolTerm**, passe die gewünschten Werte an und speichere Änderungen mit `SAVE` (ohne spezifische Firmware-Hinweise zu RTA, RTT oder RTG).

---
## Einstellhilfe am Boden (vor dem Home-Lock) & Terminal-Hilfe
* **Einstellhilfe im nicht gelockten Zustand (`Sats < 20`):**  
  Solange der Home-Punkt noch nicht gespeichert ist, gibt oXs bei aktivem RTH-Schalter einen definierten Ausschlag **`Maximaler Steuerausschlag Rechts * RTG`** aus (negative Yaw-Werte = Links, positive = Rechts):
  * **`RTG = 0`:** Sendet exakt **`0` (Neutral)** – ideal, um die **Ruder-Mitte / Trimmung** am Sender sauber abzugleichen.
  * **`RTG = 1` bis `10` (Standard: `10`):** Skalierungsfaktor für den Lenkausschlag – ideal, um vor dem Start **Wirkrichtung und gewünschten Kurvenausschlag** am Modell einzustellen.
* **Integrierte Terminal-Hilfe (`RTH=?`):**  
  Gib im USB-Terminal **`RTH=?`** ein, um jederzeit die RTH-Befehlsübersicht und die Satelliten-Codierung direkt vom RP2040 abzurufen.
  
## Beispiel: Einrichtung im Sender (EdgeTX / OpenTX)

oXs überträgt das Lenksignal über den Standard-Telemetriewert **`GPS Home Bearing` (`5102`)** oder im Feld **`YAW` bei CRSF** im Bereich von `-100` bis `+100` (wobei **`0` genau Geradeaus / Neutral** entspricht). Parallel erfolgt die Übertragung im Sensor `YAW`.

### Schritt 1: Telemetriesignal zentrieren (Inputs)
Lege einen neuen Input an (z. B. `I:RTH`):
* **Quelle:** `YAW` (Telemetriesensor)
* **Gewichtung:** `100%`
* **Offset:** `0` *(auf exakt `0%` Knüppelmitte)*

### Schritt 2: Auf Seiten- und Querruder mischen (Mischer)

Füge in den Mischern für Seite und Quer jeweils eine Zeile hinzu, die über deinen **RTH-Schalter** aktiviert wird (Mischertyp: **Addieren**, damit deine Knüppel jederzeit Vorrang haben). Stelle außerdem sicher, dass beim Einschalten von RTH gleichzeitig deine **Stabilisierung (Stabi / Gyro)** aktiv ist.

| Testobjekt / Modelltyp | `RTG` (Gain) | `RTD` (Durchmesser) | `RTS` (Min. Speed) | Mischer Seite / Lenkung | Mischer Querruder |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **RC-Car (Bodentest)** ELRS EDGETX| `10` *(max. 10 % Ausschlag)* | `4` *(4 m)* | `1` *(1 km/h)* | **`30 %`** | – |
| **2,40 m Segler** *(ähnlich MPX Heron)* ELRS ETHOS | `10` *(max. 10 % Ausschlag)* | `80` *(80 m)* | `12` *(12 km/h)* | **`50 %`** | **`30 %`** |
| *Dein Modell ...* | | | | | |

> *Hinweis: Diese Tabelle wird nach und nach mit weiteren erprobten Einstellwerten aus der Flugpraxis ergänzt.*

> **Tipp zum Einfliegen:**  
> Lege die Mischer-Gewichtung für das Seitenruder beim ersten Testflug auf einen Drehgeber oder seitlichen Schieber (z. B. `S1` / `LS`) – oder passe im ELRS-Lua-Skript den Wert **`RTH Gain` (`RTG`)** an. So kannst du im Flug stufenlos testen, ab welchem Ausschlag das Modell ruhig und ohne Aufschaukeln kreist, und den ermittelten Wert danach fest speichern.



---

