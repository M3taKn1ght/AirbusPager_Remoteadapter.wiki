# Hardware Aufbau / Hardware Setup

---

## Deutsch

Diese Seite beschreibt den schrittweisen Aufbau der PagerAlarm Docking Station.

### Benötigte Teile

#### Elektronik

| Teil | Anzahl | Hinweis |
|------|--------|---------|
| D1 Mini (ESP8266) | 1 | z.B. WeMos D1 Mini |
| Buchsenleiste für D1 Mini | 1 | Meist im Lieferumfang enthalten |
| Stiftleiste 2,54mm | 1-2 | Für Verbindung PCB ↔ Dockingstation |
| USB-Buchse Typ A | 1 | Stromversorgung Output |
| USB-Buchse Typ B | 1 | Stromversorgung Input |
| Widerstand 100 Ω | 1 | Optional — für rote LED |
| Rote LED | 1 | Optional — Statusanzeige |

#### Mechanik

| Teil | Quelle |
|------|--------|
| PCB | Selbst gefräst/ätzen aus KiCad- oder T3001-Dateien |
| Gehäuse | 3D-gedruckt aus `Housing/*.3mf` |

### Schritt-für-Schritt Aufbau

#### 1. PCB vorbereiten

- Lade die KiCad-Dateien (`Docking_Platine/`) oder die Target3001!-Datei (`Platine.T3001`)
- Fräse oder ätze die Platine
- Bohre die Löcher für die USB-Buchsen und die Stiftleisten

#### 2. D1 Mini vorbereiten

- Löte die **Buchsenleiste** auf die Unterseite des D1 Mini
- Achte auf die richtige Orientierung (USB-Anschluss zeigt zur Außenkante)

#### 3. USB-Buchsen löten

- Löte die **USB Typ B** Buchse für den Stromeingang
- Löte die **USB Typ A** Buchse für den Stromausgang zur Dockingstation

#### 4. Stiftleiste löten

- Löte eine **Stiftleiste (2,54mm)** für die Verbindung zwischen PCB und Dockingstation
- Diese überträgt den Signalpegel, wenn der Pager eingesteckt wird

#### 5. Optional: Status-LED

- Löte den **100 Ω Widerstand** in Serie mit der **roten LED**
- Verbinde mit einem freien GPIO (z.B. D2 / GPIO4)
- Konfiguriere `LED_PIN` in `config_dock.py`

#### 6. D1 Mini einsetzen

- Stecke den D1 Mini auf die Buchsenleiste
- Prüfe mit einem Multimeter:
  - 3,3 V und 5 V liegen an?
  - Der ALERT-Pin (default D1 / GPIO5) ist mit Pull-Up auf HIGH?

#### 7. Gehäuse montieren

- Drucke Oberteil (`Top-Koerper.3mf`) und Unterteil (`Buttom-Körper.3mf`)
- Platziere die PCB im Unterteil
- Schraube oder clicke das Oberteil auf
- Stelle sicher, dass die USB-Buchsen und der D1 Mini zugänglich sind

### Prüfung nach dem Aufbau

1. **Spannungsversorgung prüfen:** 5 V anlegen, LED auf dem D1 Mini leuchtet
2. **WiFi-Verbindung testen:** Serieller Monitor öffnen, SSID und Passwort prüfen
3. **MQTT testen:** Pager einstecken → `on` sollte auf `pageralarm/docking/alert` erscheinen
4. **Cooldown testen:** Innerhalb von 40 Sekunden kein zweiter Alarm

### Tipps

- Verwende einen Entlötkolben für Fehlbestückungen
- Löte die USB-Buchsen zuerst — sie benötigen viel Wärme
- Teste ohne Gehäuse, bevor du alles zusammenschraubst
- Markiere die korrekte Orientierung der Stiftleiste mit einem Filzstift

---

## English

This page describes the step-by-step assembly of the PagerAlarm docking station.

### Required Parts

#### Electronics

| Part | Qty | Note |
|------|-----|------|
| D1 Mini (ESP8266) | 1 | e.g. WeMos D1 Mini |
| Female pin header for D1 Mini | 1 | Usually included in delivery |
| Male pin header 2.54 mm | 1-2 | For PCB ↔ docking station connection |
| USB socket Type A | 1 | Power output |
| USB socket Type B | 1 | Power input |
| Resistor 100 Ω | 1 | Optional — for red LED |
| Red LED | 1 | Optional — status indicator |

#### Mechanics

| Part | Source |
|------|--------|
| PCB | Self-milled/etched from KiCad or T3001 files |
| Housing | 3D-printed from `Housing/*.3mf` |

### Step-by-Step Assembly

#### 1. Prepare PCB

- Load the KiCad files (`Docking_Platine/`) or the Target3001! file (`Platine.T3001`)
- Mill or etch the board
- Drill holes for USB sockets and pin headers

#### 2. Prepare D1 Mini

- Solder the **female pin header** to the bottom side of the D1 Mini
- Pay attention to correct orientation (USB connector points outward)

#### 3. Solder USB Sockets

- Solder the **USB Type B** socket for power input
- Solder the **USB Type A** socket for power output to docking station

#### 4. Solder Pin Header

- Solder a **male pin header (2.54 mm)** for connection between PCB and docking station
- This transfers the signal level when the pager is inserted

#### 5. Optional: Status LED

- Solder the **100 Ω resistor** in series with the **red LED**
- Connect to a free GPIO (e.g. D2 / GPIO4)
- Configure `LED_PIN` in `config_dock.py`

#### 6. Insert D1 Mini

- Plug the D1 Mini onto the female header
- Check with a multimeter:
  - Are 3.3 V and 5 V present?
  - Is the ALERT pin (default D1 / GPIO5) HIGH with pull-up?

#### 7. Mount Housing

- Print top part (`Top-Koerper.3mf`) and bottom part (`Buttom-Körper.3mf`)
- Place PCB in bottom part
- Screw or snap top part on
- Ensure USB sockets and D1 Mini remain accessible

### Post-Assembly Check

1. **Check power supply:** Apply 5 V, D1 Mini LED lights up
2. **Test WiFi:** Open serial monitor, check SSID and password
3. **Test MQTT:** Insert pager → `on` should appear on `pageralarm/docking/alert`
4. **Test cooldown:** No second alarm within 40 seconds

### Tips

- Use a desoldering pump for assembly mistakes
- Solder USB sockets first — they need a lot of heat
- Test without housing before screwing everything together
- Mark correct pin header orientation with a marker

---

*Fragen? / Questions? Siehe auch die / See also: [FAQ](FAQ) und / and [Troubleshooting](Troubleshooting)*