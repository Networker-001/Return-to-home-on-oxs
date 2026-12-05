# Kostengünstiges Return to Home (RTH) für openXsensor (RP2040)

> **[English Version available here (README_ENG.md)](README_ENG.md)**

Ein einfaches, **kostengünstiges Return-to-Home (RTH) System** auf Basis des **Raspberry Pi RP2040** und **openXsensor (oXs)**. Es bringt dein Flugmodell auf Knopfdruck sicher zum Startpunkt zurück und lässt es dort zuverlässig kreisen – ganz ohne komplizierten Flight Controller.

>  **Hardware & Verkabelung:**  
> Alle Details zum physischen Aufbau und Anschluss findest du hier:  
> **[Physical.md](Physical.md)**
>
>  **Konfigurationsdatei:**  
> Die `FrSky_2_CRSF.uf2` Datei für dieses Projekt findest du im Config-Ordner:  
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

![RC-Car Testträger](images/RTH_Car.jpg)
*Gefahrloser Bodentest: Überprüfung von Kreisradius und Lenkrichtung auf einem RC-Car.*

---

## So funktioniert der Rückflug in der Praxis (Die 3 Flugphasen)

![Flugbahn Diagramm](images/approach.jpg)
*Das Modell steuert den Zielkreis tangential an und geht ohne Überschwingen in einen Rechtskreis über.*

1. **Automatischer Home-Punkt (Anzeige im Feld `Sats` & `FM`):** Nach dem Einschalten prüft oXs den GPS-Empfang und zeigt den Status sowohl durch einen Offset im Telemetriefeld **`Sats`** als auch im Klartext im ELRS-Sensor **`FM`** an:
   * **Unter `50` (`FM`: `WAIT`):** Noch kein stabiler 3D-Fix.
   * **Ab `50` (`50` + Satellitenanzahl, z. B. `58` / `FM`: `LOCKING`):** Stabiler GPS-Fix erkannt – der 9-Sekunden-Countdown zum Speichern läuft.
   * **Ab `100` (`100` + Satellitenanzahl, ab `106`):** Nach 9 Sekunden stabilem Empfang ist der Startpunkt als **Home-Position** gespeichert und RTH ist startklar.
2. **RTH aktivieren – Die drei aktiven Flugphasen:** Legst du im Flug den RTH-Schalter am Sender um, steuert oXs das Modell in drei nahtlos ineinander übergehenden Phasen zurück:
   * **Phase 1 – Starke Umkehrkurve (`TURN`):** Fliegt das Modell noch schräg oder vom Startpunkt weg (Kursabweichung zur Tangente größer als `RTT`, Standard `45°`), lenkt oXs kräftig in Richtung Einstiegspunkt um.
   * **Phase 2 – Tangentiales Anfliegen (`APPROACH`):** Sobald die Nase bis auf `45°` an die Tangente herangedreht ist, führt oXs das Modell über `arcsin(R / D)` exakt auf den rechten Kreisrand zu. Bei aktiviertem **`RTA=Y`** (adaptive Lernfunktion) misst oXs aus der verstrichenen Zeit und der echten Drehgeschwindigkeit (`°/s`), wie wendig das Modell reagiert, und nimmt das Ruder rechtzeitig vor Erreichen des Leitstrahls zurück, um Schlangenlinien zu verhindern.
   * **Phase 3 – Orbit / Kreisflug (`ORBIT`):** Am Kreisrand geht das Modell weich in einen **kontinuierlichen Rechtskreis** um den Startpunkt über. Kommt es der Kreismitte zu nahe, greift automatisch der **Pilotenschutz (`PILOT`)** und stellt das Ruder auf `0` (Geradeausflug), bis der Sicherheitsabstand wieder erreicht ist. *(Alternativ kann über `RTO=N` ein reiner Direktflug zum Startpunkt gewählt werden.)*

---

## Vorkonfigurierte Firmware & Anpassung

Die hier bereitgestellten Firmware-Dateien sind bereits nach dem jeweiligen Empfängerprotokoll vorkonfiguriert (z. B. **`RTH_CRSF.uf2`** für ELRS / CRSF), sodass du ohne eigenes Kompilieren sofort starten kannst. GPIO 16 bleibt dabei frei für die interne RGB-LED des RP2040-Zero.

### Werkseitige Standard-Belegung (Beispiel `RTH_CRSF.uf2`)

| Funktion | Code-Definition (`config.h`) | RP2040 GPIO-Pin / Wert | Terminal-Befehl |
| :--- | :--- | :--- | :--- |
| **Telemetrie-Ausgang (TLM)** | `_pinTlm 0X00` | **GPIO 0** | `TLM=0` |
| **GPS TX (vom RP2040 zum GPS RX)** | `_pinGpsTx 0X1C` | **GPIO 28** | `GPS_TX=28` |
| **GPS RX (vom GPS TX zum RP2040)** | `_pinGpsRx 0X1D` | **GPIO 29** | `GPS_RX=29` |
| **Empfänger-Protokoll** | `_protocol 'C'` | **ELRS / CRSF** | `PROTOCOL=C` |
| **RTH Hauptschalter (RTH)** | `_rth_on 1` | **Aktiv (`Y`)** | `RTH=Y` |
| **Ziel-Kreisradius (RTD)** | `_rth_min_Dist 60` | **60 m** | `RTD=60` |
| **Mindestgeschwindigkeit (RTS)** | `_rth_min_Speed 12` | **12 km/h** | `RTS=12` |
| **Orbit-Modus (RTO)** | `_rth_orbit true` | **Orbit (`Y`)** | `RTO=Y` |
| **Adaptive APPROACH-Lernfunktion (RTA)** | `_rth_adapt 1` | **Aktiv (`Y`)** | `RTA=Y` |
| **Grenze TURN / APPROACH (RTT)** | `_rth_turn 45` | **45°** | `RTT=45` |
| **Steuersignal-Verstärkung (RTG)** | `_rth_gain 100` | **100 %** | `RTG=100` |
| **Primärer RC-Eingang (PRI)** | `_pinPrimIn 0XFF` | Deaktiviert | `PRI=255` |
| **INAV LTM Eingang / Konverter** | `_inav_ltm 0X00` | Deaktiviert | `CONV=0` |
---

## Komplette Konfiguration am PC (USB-Terminal) & per ELRS Lua-Skript

Bei Verwendung von **ELRS / CRSF (`PROTOCOL=C`)** lassen sich alle RTH-Parameter nicht nur per USB-Terminal, sondern auch bequem **kabellos am Platz über das ExpressLRS-Lua-Skript** auf dem Sender (unter *Other Devices -> oXs*) einstellen und speichern.

Für Anpassungen über USB empfiehlt sich das kostenlose und einsteigerfreundliche Programm **[CoolTerm](https://the-meiers.org)** (verfügbar für Windows, macOS und Linux). Es erfordert keine Installation und ermöglicht das bequeme Einfügen von Befehlen per Kopieren und Einfügen.

### Kurzanleitung für CoolTerm
1. Verbinde den RP2040 per USB-Kabel mit dem PC und starte **CoolTerm**.
2. Klicke auf **Options**, wähle unter *Serial Port* den passenden COM-Port mit **`115200` Baud** (`8-N-1`) aus.
3. Wechsle links im Menü auf **Terminal** und stelle *Enter Key Emulation* auf **`CR+LF`** (wichtig, damit oXs die Befehle erkennt).
4. Klicke auf **OK** und danach oben auf **Connect**. Drücke einmal **Enter**, um die aktuelle Konfiguration anzuzeigen.

### Übersicht aller relevanten Konfigurationsbefehle

Bestehende Werte lassen sich jederzeit anpassen und mehrere Befehle mit `;` kombinieren:

| Befehl | ELRS-Lua-Feld | Bedeutung | Empfehlung / Hinweise |
| :--- | :--- | :--- | :--- |
| `PROTOCOL=<Typ>` | – | Empfänger-Protokoll | `C` = ELRS/CRSF (Standard), `S` = FrSky S.Port, `F` = FrSky FBus, `J` = Jeti Ex, `H` = HoTT |
| `TLM=<Pin>` | – | Telemetrie-Pin zum Empfänger | Standard: `0` (GPIO 0) |
| `PRI=<Pin>` | – | RC-Kanal-Eingang vom Empfänger | Nur nötig, wenn oXs auch Servos oder den internen Gyro steuern soll (sonst deaktiviert) |
| `GPS_TX=<Pin>` | – | TX-Pin zum GPS-Modul (an GPS RX) | Standard: `28` (GPIO 28) |
| `GPS_RX=<Pin>` | – | RX-Pin vom GPS-Modul (an GPS TX) | Standard: `29` (GPIO 29) |
| `RTH=<Y/N>` | `RTH Active` | **RTH-Hauptschalter** | `Y` = RTH aktiv (Standard), `N` = RTH komplett aus (sendet immer `0`) |
| `RTD=<Meter>` | `RTH Min Dist` | **Ziel-Kreisradius** um den Startpunkt | RC-Car (Test): `3`–`5` m \| Segler / Motormodell: `60`–`80` m |
| `RTS=<km/h>` | `RTH Min Speed` | **Mindestgeschwindigkeit** für Lenkbefehle | RC-Car (Test): `1`–`3` km/h \| Segler / Motormodell: `5`–`12` km/h |
| `RTO=<Y/N>` | `RTH Orbit` | **Rückflug-Modus** | `Y` = Orbit-Kreisflug (Standard), `N` = Direktflug zum Startpunkt |
| `RTA=<Y/N>` | `RTH Adapt` | **Adaptive APPROACH-Lernfunktion** | `Y` = Dämpfung & Drehgeschwindigkeits-Lernen aktiv (Standard), `N` = klassisch |
| `RTT=<Grad>` | `RTH Turn` | **Grenze zwischen `TURN` und `APPROACH`** | `20`–`90`° (Standard: `45`°). Darunter greift die feine Anflug-Regelung |
| `RTG=<Prozent>` | `RTH Gain` | **Generelle Steuersignal-Verstärkung** | `20`–`300` % (Standard: `100` %). Passt die Ausschlagstärke an Sender/Modell an |
| `SAVE` | – | **Einstellungen dauerhaft speichern** | Nach `SAVE` den RP2040 einmal neu starten (Strom trennen / Reset) |

**Beispiel für eine Anpassung im Terminal (z. B. Segler mit 60 m Radius, 12 km/h Mindestgeschwindigkeit und aktiver Lernfunktion):**
```text
RTH=Y; RTD=60; RTS=12; RTO=Y; RTA=Y; RTT=45; RTG=100; SAVE
```

---

## Fluglog-Diagnose über das ELRS-Sensorfeld `FM`

Bei **ELRS / CRSF** überträgt oXs zusätzlich das Text-Telemetriefeld **`FM` (Flight Mode)**. Dadurch siehst du sowohl live auf dem Sender als auch nachträglich im **EdgeTX-Fluglog** exakt, welche Entscheidung der RTH-Algorithmus in jeder Sekunde getroffen hat:

| Anzeige in `FM` | Bedeutung | Ruderbefehl |
| :--- | :--- | :--- |
| **`OFF`** | RTH-Funktion ist über `RTH=N` deaktiviert | `0` (Neutral) |
| **`WAIT`** / **`WAIT_GPS`** | Warte auf gültigen 3D-GPS-Fix | `0` (Neutral) |
| **`LOCKING`** | GPS stabil – 9-Sekunden-Einmessung des Startpunkts läuft | `0` (Neutral) |
| **`LOW_SPD`** / **`LOW_STP`** | Fluggeschwindigkeit unter `RTS` (oder Positionsänderung zu klein) | `0` (Neutral) |
| **`PILOT`** | Pilotenschutz aktiv (Modell befindet sich zu nah am Startpunkt) | `0` (Neutral) |
| **`TURN`** | **Phase 1:** Starke Umkehrkurve auf den Einstiegspunkt (`|Winkel| > RTT`) | Aktiv (voll) |
| **`APPROACH`** | **Phase 2:** Tangentialer Anflug auf den Zielkreis (mit adaptiver Dämpfung bei `RTA=Y`) | Aktiv (gedämpft) |
| **`ORBIT`** | **Phase 3:** Kontinuierlicher Rechtskreis auf dem Zielradius | Aktiv (Kreis) |
| **`DIRECT`** / **`ARRIVED`** | Direktflug-Modus (`RTO=N`) aktiv bzw. Zielradius erreicht | Aktiv / `0` |

---

## Firmware aufspielen

1. Lade die passende Firmware-Datei für dein System (z. B. **`RTH_CRSF.uf2`** für ELRS/CRSF) unter [`Config`](https://github.com/Networker-001/oXs_on_RP2040-add-ons/tree/main/Config) herunter.
2. Halte die **BOOT-Taste** auf dem RP2040-Board gedrückt, während du es per USB mit dem PC verbindest.
3. Kopiere die heruntergeladene `.uf2`-Datei einfach auf das neu erscheinende Laufwerk `RPI-RP2`.
4. Öffne **CoolTerm**, prüfe oder passe die Werte (wie `RTD`, `RTS`, `RTA`, `RTT`, `RTG`) an und speichere Änderungen mit `SAVE`.

---

## Beispiel: Einrichtung im Sender (EdgeTX / OpenTX)

oXs überträgt das Lenksignal über den Standard-Telemetriewert **`GPS Home Bearing` (`Bear`)** oder im Feld **`YAW` bei CRSF** im Bereich von `-180` bis `+180` (wobei **`0` genau Geradeaus / Neutral** entspricht). Parallel erfolgt die Übertragung im Sensor `YAW`.

### Schritt 1: Telemetriesignal zentrieren (Inputs)
Lege einen neuen Input an (z. B. `I:RTH`):
* **Quelle:** `YAW` (Telemetriesensor)
* **Gewichtung:** `100%`
* **Offset:** `0` *(auf exakt `0%` Knüppelmitte)*

### Schritt 2: Auf Seiten- und Querruder mischen (Mischer)
Füge in den Mischern für Seite und Quer jeweils eine Zeile hinzu, die über deinen **RTH-Schalter** aktiviert wird (Mischertyp: **Addieren**, damit deine Knüppel jederzeit Vorrang haben):
* **Seitenruder:** `I:RTH` mit **`25%` bis `40%` Gewichtung** als Startwert beim Segler *(für RC-Car-Tests am Boden: `30%`)*.
* **Querruder (optional):** `I:RTH` mit **`10%` bis `20%` Gewichtung** für eine saubere Kurvenneigung ohne Schieben.
* **Stabilisierung:** Stelle sicher, dass beim Einschalten von RTH gleichzeitig dein Stabi/Gyro aktiv ist.

> **Tipp zum Einfliegen:**  
> Lege die Mischer-Gewichtung für das Seitenruder beim ersten Testflug auf einen Drehgeber oder seitlichen Schieber (z. B. `S1` / `LS`) – oder passe im ELRS-Lua-Skript den Wert **`RTH Gain` (`RTG`)** an. So kannst du im Flug stufenlos testen, ab welchem Ausschlag das Modell ruhig und ohne Aufschaukeln kreist, und den ermittelten Wert danach fest speichern.

> **Wichtiger Wirkrichtungstest vor dem Start:**  
> Warte, bis im Telemetriefeld **`Sats`** ein **Wert ab `106`** angezeigt wird (Home-Position nach 9 Sekunden gespeichert), und gehe ca. `15–20 m` vom Startpunkt weg. Gehe zügig vorwärts, lege den RTH-Schalter um und prüfe, ob das Seitenruder so ausschlägt, dass das Modell eine **Rechtskurve** zurück zum Startpunkt einleitet. Lenkt es in die falsche Richtung, drehe einfach das Vorzeichen (`+` / `-`) bei der Mischer-Gewichtung um.

---

### Optional: EdgeTX Farbdisplay-Widget (z. B. RadioMaster TX16S / TX18S)

Für EdgeTX-Sender mit Farbdisplay steht ein passendes **GPS Homer Widget** zur Verfügung, das die aktuelle Position, Flugrichtung und Entfernung zum Home-Punkt übersichtlich auf dem Sender-Bildschirm anzeigt:

* **Widget-Download & Anleitung:** **[EdgeTX GPS Homer Widget](https://github.com/Networker-001/Widgets/tree/main/EdgeTX/GPS%20Homer)**
