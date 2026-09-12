# PagerAlarm Wiki

---

## Deutsch

Willkommen im **PagerAlarm Docking Adapter** Wiki! Hier findest du detaillierte Anleitungen, Troubleshooting und erweiterte Dokumentation.

### Schnell-Links

| Seite                              | Beschreibung                                  |
| ---------------------------------- | --------------------------------------------- |
| [Lötanleitung](Lötanleitung)       | Detaillierte Schritt-für-Schritt Lötanleitung |
| [Hardware Aufbau](Hardware-Aufbau) | Aufbau, Montage und Gehäuse                   |
| [Node-RED Setup](Node-RED-Setup)   | Node-RED- und Telegram-Bot-Konfiguration      |
| [Troubleshooting](Troubleshooting) | Häufige Probleme und Lösungen                 |
| [FAQ](FAQ)                         | Häufig gestellte Fragen                       |
| [Changelog](Changelog)             | Versionshistorie und große Änderungen         |

### Projektübersicht

**PagerAlarm** ist ein leichter MicroPython-basierter MQTT-Sender für den D1 Mini (ESP8266). Er erkennt, wenn ein Pager in eine Dockingstation gesteckt wird, und löst über MQTT einen Alarm aus.

- **Repository:** [AirbusPager_Remoteadapter](https://github.com/M3taKn1ght/AirbusPager_Remoteadapter)
- **Aktuelles Release:** [v0.0.3](https://github.com/M3taKn1ght/AirbusPager_Remoteadapter/releases/tag/v0.0.3)
- **Lizenz:** MIT

> ⚠️ **Hinweis:** Dieses Projekt nutzt die frei verwendbare Relaisschnittstelle der Airbus P8GR-Dockingstation. Es greift **nicht** auf die sogenannte Modem-Funktion zu. Dadurch wird nur die Auslösung (Alarmierung) des Pagers erkannt – es können keine Inhalte oder Informationen der Meldung ausgelesen werden.

### Quick Start

1. MicroPython auf den D1 Mini flashen
2. `umqtt.simple` installieren (`mpremote mip install umqtt.simple`)
3. `config_dock.py` konfigurieren
4. `main.py`, `config_dock.py` und `netconn.py` hochladen

Die vollständige Anleitung findest du in der [README](https://github.com/M3taKn1ght/AirbusPager_Remoteadapter/blob/main/README.md).

---

## English

Welcome to the **PagerAlarm Docking Adapter** wiki! This is the place for detailed guides, troubleshooting, and extended documentation.

### Quick Links

| Page                               | Description                                      |
| ---------------------------------- | ------------------------------------------------ |
| [Soldering Guide](Lötanleitung)    | Detailed step-by-step soldering guide            |
| [Hardware Setup](Hardware-Aufbau)  | Assembly, mounting and housing                   |
| [Node-RED Setup](Node-RED-Setup)   | Detailed Node-RED and Telegram bot configuration |
| [Troubleshooting](Troubleshooting) | Common problems and solutions                    |
| [FAQ](FAQ)                         | Frequently asked questions                       |
| [Changelog](Changelog)             | Version history and major changes                |

### Project Overview

**PagerAlarm** is a lightweight MicroPython-based MQTT sender for the D1 Mini (ESP8266). It detects when a pager is inserted into a docking station and triggers remote alerts via MQTT.

- **Repository:** [AirbusPager_Remoteadapter](https://github.com/M3taKn1ght/AirbusPager_Remoteadapter)
- **Latest Release:** [v0.0.3](https://github.com/M3taKn1ght/AirbusPager_Remoteadapter/releases/tag/v0.0.3)
- **License:** MIT

> ⚠️ **Disclaimer:** This project uses the freely available relay interface of the Airbus P8GR docking station. It does **not** use the so-called modem function. Therefore, only the pager's alert (activation) is detected — no contents or information from the message can be read out.

### Getting Started (Quick)

1. Flash MicroPython to your D1 Mini
2. Install `umqtt.simple` (`mpremote mip install umqtt.simple`)
3. Configure `config_dock.py`
4. Upload `main.py`, `config_dock.py`, and `netconn.py`

For the full setup, see the [README](https://github.com/M3taKn1ght/AirbusPager_Remoteadapter/blob/main/README.md).