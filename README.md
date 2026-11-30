# ha-bt-watchdog

Home-Assistant-Blueprint, der Heizkörper absichert, wenn ein externer Zigbee-Temperatursensor ausfällt.

## Problem

Better Thermostat regelt die Heizkörperthermostate (TRVs) nach einem externen Temperatursensor. Verliert dieser Sensor die Zigbee-Verbindung, behält Home Assistant den letzten Wert. Im Verlauf erscheint eine waagerechte Linie. Better Thermostat glaubt dann, der Raum sei noch zu kalt, und heizt dauerhaft weiter.

## Lösung

Der Blueprint überwacht den Sensor und greift in zwei Fällen ein:

| Fall | Erkennung | Reaktion |
|---|---|---|
| Sensor offline | Zustand `unavailable` länger als *Offline-Verzögerung* (Standard 5 min) | Alle Better-Thermostat-Entitäten des Raums, die gerade heizen, werden auf `off` gestellt |
| Sensor stumm | Kein neuer Wert seit *Maximale Meldepause* (Standard 90 min) | wie oben |
| Sensor wieder da | Gültiger Wert, jünger als *Wieder da* (Standard 10 min) | Nur die vom Watchdog abgeschalteten Thermostate gehen zurück auf `heat` |

Welche Thermostate der Watchdog abgeschaltet hat, merkt er sich in einem Text-Helfer. Ein Heizkörper, den du bewusst ausgeschaltet hattest, wird so beim Wiederkommen des Sensors nicht eingeschaltet. Optional können bei Ausfall und Wiederkehr eigene Aktionen laufen, z. B. eine Push-Benachrichtigung.

## Voraussetzungen

- Home Assistant **2024.10** oder neuer
- [Better Thermostat](https://github.com/KartoffelToby/better_thermostat)
- zigbee2mqtt mit aktivierter **Availability**, damit ausgefallene Sensoren in HA als `unavailable` erscheinen (in der `configuration.yaml` von z2m, Syntax ab z2m 2.x):

  ```yaml
  availability:
    enabled: true
    active:
      timeout: 10    # Minuten, Geräte mit Netzstrom
    passive:
      timeout: 120   # Minuten, Batteriegeräte
  ```

  Der passive Timeout muss größer sein als das normale Meldeintervall der Sensoren.

## Installation

> **Nicht über HACS.** HACS hat keine Kategorie für Blueprints. Keiner der Typen (Integration, Template usw.) passt.

### Variante A: Import per URL

HA lädt die Datei ohne Anmeldung, deshalb muss das Repo dafür **vorübergehend öffentlich** sein.

1. Stelle das Repo auf GitHub auf öffentlich: *Settings → General → Danger Zone → Change repository visibility → Public*.
2. Geh in HA zu **Einstellungen → Automationen & Szenen → Blueprints → Blueprint importieren**.
3. Gib diese URL ein:
   ```
   https://github.com/DESIGNMENOW/ha-bt-watchdog/blob/main/blueprints/automation/designmenow/heizung_sensor_watchdog.yaml
   ```
4. Klick auf **Vorschau** und dann auf **Blueprint importieren**.
5. Stelle das Repo danach wieder auf privat. Der importierte Blueprint bleibt in HA erhalten.

**Updates:** Stell das Repo kurz wieder auf öffentlich. Wähle dann in HA beim Blueprint im Drei-Punkte-Menü **Blueprint erneut importieren** und stell das Repo anschließend wieder auf privat.

### Variante B: Von Hand kopieren (Repo bleibt privat)

1. Kopiere `blueprints/automation/designmenow/heizung_sensor_watchdog.yaml` nach
   `/config/blueprints/automation/designmenow/heizung_sensor_watchdog.yaml`
   (z. B. mit dem File-Editor- oder Samba-Add-on).
2. Lade unter **Entwicklerwerkzeuge → YAML → Automationen** neu oder starte HA neu.

## Einrichtung pro Sensor

1. **Text-Helfer anlegen:** Einstellungen → Geräte & Dienste → Helfer → *Text*, z. B. `input_text.watchdog_wohnzimmer`. Setze die **maximale Länge auf 255**.
2. **Automation anlegen:** Einstellungen → Automationen → Blueprints → *Heizung – Sensor-Watchdog für Better Thermostat*.
3. Felder ausfüllen:
   - **Temperatursensor:** der externe Sensor, den Better Thermostat nutzt
   - **Better Thermostat(e):** eine oder mehrere `climate`-Entitäten von Better Thermostat (nicht die TRVs selbst)
   - **Merker:** der Text-Helfer aus Schritt 1
   - **Benachrichtigung senden** (optional): schickt bei Ausfall und Wiederkehr eine Nachricht mit Sensorname und betroffenen Thermostaten
   - **Notify-Dienst / -Gruppe:** z. B. `notify.alle_handys` (Notify-Gruppe) oder `notify.mobile_app_pixel`
   - Zeiten und Zusatzaktionen nach Bedarf

Lege eine Automation **pro Sensor** an, nicht pro Raum. Gibt es mehrere Heizkörper im Raum, wählst du alle Better-Thermostat-Entitäten aus, die an diesem Sensor hängen. Fasst eine Better-Thermostat-Entität mehrere TRVs zusammen, reicht diese eine Entität.

## Hinweise

- Liefert ein Sensor nach dem Wiederkommen exakt denselben Wert wie vorher, schaltet die Heizung erst bei der nächsten Wertänderung wieder ein. Das liegt daran, dass HA unveränderte Werte nicht als Zustandsänderung meldet.
- Ist der Merker nach einem Test „hängen geblieben“, leere einfach den Text-Helfer von Hand.
- Fallen Sensoren häufig aus, liegt die Ursache meist im Zigbee-Netz: fehlende Router (Zwischenstecker mit Netzstrom), ein Koordinator ohne USB-Verlängerung oder WLAN-Überlappung. Batteriesensoren lassen sich in z2m per **Reconfigure** nur erreichen, wenn man sie vorher per Tastendruck aufweckt. Hat ein Sensor die Verbindung ganz verloren, hilft nur neu anlernen.

## Struktur

```
blueprints/
└── automation/
    └── designmenow/
        └── heizung_sensor_watchdog.yaml
```
