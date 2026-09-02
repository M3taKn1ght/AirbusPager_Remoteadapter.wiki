# Lötanleitung / Soldering Guide

---

## Deutsch

Diese Seite beschreibt detailliert, wie die PagerAlarm-Platine korrekt gelötet wird.

### Benötigtes Werkzeug

| Werkzeug                   | Empfohlene Spezifikation                  |
| -------------------------- | ----------------------------------------- |
| Lötkolben                  | 60–80 W, regelbar auf 300–350 °C          |
| Lötzinn                    | Bleifrei, 0,8–1,0 mm, mit Flussmittelkern |
| Entlötkolben / Entlötlitze | Für Korrekturen                           |
| Dritte Hand                | Mit Lupe und Krokodilklemmen              |
| Seitenschneider            | Für Stiftleisten                          |
| Multimeter                 | Zum Prüfen von Lötstellen                 |

### Lötreihenfolge

Löte immer von **klein zu groß** — so bleibt die Platine flach auf dem Tisch liegen:

#### 1. Widerstand (optional)

- Temperatur: **320 °C**
- Den 100 Ω Widerstand an die vorgesehenen Pads löten
- Kurze Anschlussdrähte abschneiden

#### 2. LED (optional)

- Temperatur: **320 °C**
- **Polarität beachten:** Die längere Anschlusskabel ist die **Anode (+)**, die kürzere die **Kathode (−)**
- Anode zum GPIO-Pin, Kathode zum Widerstand
- LED nicht überhitzen — max. 3 Sekunden pro Lötstelle

#### 3. Stiftleiste 2,54 mm

- Temperatur: **340 °C**
- Stiftleiste senkrecht in die Löcher stecken
- Ersten und letzten Pin anlöten, Ausrichtung prüfen
- Danach alle restlichen Pins löten
- Keine Kurzschlüsse zwischen den Pins!

#### 4. USB-Buchsen (Typ A und B)

- Temperatur: **360 °C**
- Das sind die wärmetechnisch anspruchsvollsten Teile
- Lötflächen gut vorheizen (2–3 Sekunden)
- Genügend Lötzinn für stabile mechanische Verbindung
- Nach dem Löten visuell prüfen: Alle Pins müssen fest sitzen

#### 5. Buchsenleiste für D1 Mini

- Temperatur: **340 °C**
- Meist im Lieferumfang des D1 Mini enthalten
- Auf die **Unterseite** des D1 Mini löten und die korrekte Ausrichtung beachten!
- Kurze Seite der Buchsenleiste zeigt nach unten (zur Platine hin)

### Löttechnik für Anfänger

1. **Lötspitze reinigen** — Mit feuchtem Schwamm abwischen
2. **Verzinnen** — Lötspitze kurz in Zinn tauchen
3. **Aufheizen** — Lötspitze 2–3 Sekunden auf Pad + Pin halten
4. **Zinn zuführen** — Nicht auf die Spitze, sondern auf das Pad
5. **Abziehen** — Erst das Zinn, dann die Spitze — alles in ca. 3 Sekunden

> 💡 **Goldene Regel:** Lieber etwas mehr Zinn als zu wenig. Trockene Lötstellen sind die häufigste Fehlerquelle.

### Häufige Fehler

| Fehler                    | Ursache            | Lösung                                                  |
| ------------------------- | ------------------ | ------------------------------------------------------- |
| Kalte Lötstelle           | Zu kurz aufgeheizt | Lötstelle erneut erwärmen, frisches Zinn zuführen       |
| Lötbrücke                 | Zu viel Zinn       | Entlötlitze verwenden oder mit sauberer Spitze absaugen |
| LED leuchtet nicht        | Falsch gepolt      | Polarität prüfen, ggf. umlöten                          |
| Lötkugel statt Verbindung | Oberfläche zu kalt | Spitze neu verzinnt, Temperatur erhöhen                 |

### Prüfung nach dem Löten

1. **Visuelle Kontrolle:** Keine Kurzschlüsse, alle Pins fest?
2. **Durchgangsprüfung:** Multimeter auf Durchgang (Piepton)
3. **Spannung:** 5 V anlegen — 3,3 V an den entsprechenden Pins messen?

---

## English

This page describes in detail how to solder the PagerAlarm PCB correctly.

### Required Tools

| Tool                    | Recommended Specification                 |
| ----------------------- | ----------------------------------------- |
| Soldering iron          | 60–80 W, adjustable to 300–350 °C         |
| Solder wire             | Lead-free, 0.8–1.0 mm, with flux core     |
| Desoldering pump / wick | For corrections                           |
| Helping hands           | With magnifying glass and crocodile clips |
| Side cutters            | For pin headers                           |
| Multimeter              | To check solder joints                    |

### Soldering Order

Always solder from **small to large** — this keeps the board flat on the table:

#### 1. Resistor (optional)

- Temperature: **320 °C**
- Solder the 100 Ω resistor to the designated pads
- Trim short leads

#### 2. LED (optional)

- Temperature: **320 °C**
- **Watch polarity:** The longer lead is the **anode (+)**, the shorter is the **cathode (−)**
- Anode to GPIO pin, cathode to resistor
- Do not overheat LED — max. 3 seconds per joint

#### 3. Pin Header 2.54 mm

- Temperature: **340 °C**
- Insert pin header perpendicular into holes
- Solder first and last pin, check alignment
- Then solder all remaining pins
- No shorts between pins!

#### 4. USB Sockets (Type A and B)

- Temperature: **360 °C**
- These are the most thermally demanding parts
- Preheat pads well (2–3 seconds)
- Use enough solder for stable mechanical connection
- Visually check after soldering: All pins must be secure

#### 5. Female Header for D1 Mini

- Temperature: **340 °C**
- Usually included with D1 Mini delivery
- Solder to the **bottom side** of D1 Mini
- Short side of header points downward (toward PCB)

### Soldering Technique for Beginners

1. **Clean tip** — Wipe with damp sponge
2. **Tin tip** — Briefly dip in solder
3. **Heat up** — Hold iron on pad + pin for 2–3 seconds
4. **Feed solder** — Not on the tip, but on the pad
5. **Remove** — Solder first, then tip — all within about 3 seconds

> 💡 **Golden Rule:** Better slightly too much than too little. Dry joints are the most common source of errors.

### Common Mistakes

| Mistake                      | Cause                  | Solution                           |
| ---------------------------- | ---------------------- | ---------------------------------- |
| Cold joint                   | Not heated long enough | Reheat joint, add fresh solder     |
| Solder bridge                | Too much solder        | Use desoldering wick or clean tip  |
| LED does not light up        | Wrong polarity         | Check polarity, resolder if needed |
| Solder ball instead of joint | Surface too cold       | Re-tin tip, increase temperature   |

### Post-Soldering Check

1. **Visual inspection:** No shorts, all pins secure?
2. **Continuity test:** Multimeter on continuity (beep mode)
3. **Voltage:** Apply 5 V — measure 3.3 V at corresponding pins?

---

*Fragen? / Questions? Siehe auch die / See also: [Hardware Aufbau](Hardware-Aufbau) und / and [Troubleshooting](Troubleshooting)*