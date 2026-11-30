# Home Assistant Watchdog for Better Thermostat

Home-Assistant-Blueprint, der Heizkörper absichert, wenn ein externer Zigbee-Temperatursensor ausfällt.

## Problem

Better Thermostat regelt die Heizkörperthermostate (TRVs) nach einem externen Temperatursensor. Verliert dieser Sensor die Zigbee-Verbindung, behält Home Assistant den letzten Wert. Im Verlauf erscheint eine waagerechte Linie. Better Thermostat glaubt dann, der Raum sei noch zu kalt, und heizt dauerhaft weiter.

## Lösung

Das Repo enthält zwei Bausteine, die einzeln oder zusammen genutzt werden können:

1. **Watchdog-Blueprint:** Er erkennt den Ausfall und schaltet die Heizung ab oder benachrichtigt nur.
2. **Fallback-Template-Sensor (optional):** Er regelt bei Ausfall mit der Temperatur der Thermostate weiter, statt die Heizung abzuschalten.

### Watchdog-Blueprint

| Fall | Erkennung | Reaktion „Heizung abschalten“ | Reaktion „Nur benachrichtigen“ |
|---|---|---|---|
| Sensor offline | Zustand `unavailable` länger als *Offline-Verzögerung* (Standard 5 min) | Alle zugeordneten Better-Thermostat-Entitäten, die gerade heizen, gehen auf `off` | Nachricht, Heizung bleibt unverändert |
| Sensor stumm | Kein neuer Wert seit *Maximale Meldepause* (Standard 90 min) | wie oben | wie oben |
| Sensor wieder da | Gültiger Wert, jünger als *Wieder da* (Standard 10 min) | Nur die vom Watchdog abgeschalteten Thermostate gehen zurück auf `heat` | Nachricht |

Den Zustand merkt sich der Watchdog in einem Text-Helfer pro Sensor. Ein Heizkörper, den du bewusst ausgeschaltet hattest, wird so beim Wiederkommen des Sensors nicht eingeschaltet. Benachrichtigungen an einen Notify-Dienst oder eine Notify-Gruppe lassen sich optional einschalten. Zusätzlich kannst du eigene Aktionen hinterlegen.

### Fallback-Template-Sensor

Better Thermostat bekommt statt des echten Sensors einen Template-Sensor. Der liefert den Wert des echten Sensors, solange dieser frisch ist. Fällt der echte Sensor aus, liefert er den Mittelwert der internen Temperaturen der Thermostate (TRVs) im Raum. Die Heizung regelt also weiter, statt abzuschalten.

Der Sensor im Thermostat sitzt am warmen Heizkörper und misst zu hoch. Better Thermostat drosselt deshalb im Fallback eher zu früh, und der Raum wird etwas kühler. Das ist die sichere Fehlerrichtung. Ein Attribut `quelle` (`extern` / `thermostat`) zeigt, welcher Wert gerade aktiv ist.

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

## Installation des Blueprints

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

**Grundeinstellungen**
- **Heizperiode aktiv:** Schalter-Helfer für die Heizperiode. Ist er aus, macht der Watchdog nichts. Beim Ausschalten leert er den Merker und lässt die Thermostate, wie sie sind.
- **Temperatursensor:** der echte externe Sensor (auch bei Einsatz des Fallback-Sensors)
- **Better Thermostat(e):** eine oder mehrere `climate`-Entitäten von Better Thermostat (nicht die TRVs selbst)
- **Merker:** der Text-Helfer aus Schritt 1

**Zeiten und Reaktion**
- **Offline-Verzögerung**, **Maximale Meldepause**, **Wieder da: Wert jünger als**
- **Reaktion bei Ausfall:** *Heizung abschalten* oder *Nur benachrichtigen* (siehe unten)

**Benachrichtigung**
- **Bei Ausfall senden** / **Bei Wiederverfügbarkeit senden:** jeweils einzeln ein- und ausschaltbar
- **Titel** und **Text** je Ereignis, frei formulierbar. Diese Platzhalter sind möglich:

  | Platzhalter | Inhalt |
  |---|---|
  | `{{ sensor_name }}` | Anzeigename des Sensors |
  | `{{ sensor_zustand }}` | aktueller Wert mit Einheit, z. B. `21.3 °C`, oder `unavailable` |
  | `{{ betroffene }}` | Namen der abgeschalteten bzw. wieder eingeschalteten Thermostate |
  | `{{ massnahme }}` | fertiger Satz, was der Watchdog getan hat |

- **Ziele.** Die drei Felder lassen sich kombinieren:
  - **Geräte (Companion App):** Handys/Tablets mit der HA-App, direkt aus HA auswählbar
  - **Notify-Entitäten:** z. B. Notify-Gruppen aus dem Gruppen-Helfer oder Telegram
  - **Notify-Dienste / YAML-Gruppen:** Notify-Gruppen aus der `configuration.yaml` (z. B. `notify.alle_handys`), die HA nicht zur Auswahl anbietet. Ein Dienst pro Zeile.

**Zusätzliche Aktionen** (eingeklappt)
- Beliebige eigene Aktionen bei Ausfall und bei Wiederkehr

Lege eine Automation **pro Sensor** an, nicht pro Raum. Gibt es mehrere Heizkörper im Raum, wählst du alle Better-Thermostat-Entitäten aus, die an diesem Sensor hängen. Fasst eine Better-Thermostat-Entität mehrere TRVs zusammen, reicht diese eine Entität.

Für **Reaktion bei Ausfall** gilt:
- **Heizung abschalten:** wenn Better Thermostat direkt den echten Sensor nutzt.
- **Nur benachrichtigen:** wenn Better Thermostat den Fallback-Template-Sensor nutzt. Schalte dann auch **Benachrichtigung senden** ein.

## Einrichtung des Fallback-Template-Sensors (optional)

1. Öffne `templates/temperatur_regelung.yaml` und kopiere den Beispiel-Block pro Raum in die `configuration.yaml` unter `template:` (oder in eine eingebundene `templates.yaml`).
2. Passe in jedem Block an:
   - `name` und `unique_id`
   - `sensor.wohnzimmer_temperatur`: den echten externen Sensor (3×)
   - `climate.wohnzimmer_trv_*`: die **echten TRV-Entitäten aus zigbee2mqtt**, nicht die Better-Thermostat-Entitäten (2×)
   - `5400`: maximale Meldepause in Sekunden (2×). Nimm denselben Wert wie *Maximale Meldepause* im Blueprint.
3. Prüf die Konfiguration unter **Entwicklerwerkzeuge → YAML → Konfiguration prüfen** und lade dann **Template-Entitäten** neu.
4. Trag in **Better Thermostat** (Integration → Konfigurieren) den neuen Template-Sensor als externen Temperatursensor ein.
5. Im Watchdog wählst du weiterhin den **echten** Sensor und stellst die Reaktion auf **Nur benachrichtigen**.

Arbeitet Better Thermostat mit einem „Local Temperature Offset“ als Kalibrierung, enthält die Temperatur der Thermostate bereits den zuletzt gesetzten Offset. Der Fallback ist dann etwas genauer, aber nicht exakt.

## Benachrichtigung testen

Öffne die Automation und wähle im Drei-Punkte-Menü **Ausführen**. Der Watchdog erkennt den Start von Hand und macht dann zwei Dinge:

- Er sendet eine **Testnachricht** an alle eingetragenen Ziele, auch wenn die Senden-Schalter aus sind.
- Er legt in HA eine **Benachrichtigung** an (Glocke links unten). Sie zeigt, an welche Notify-Dienste gesendet wird, und den aktuellen Zustand von Sensor, Merker und Heizperiode.

Kommt die Testnachricht nicht an, zeigt der **Trace** der Automation die genaue Fehlermeldung. Im Normalbetrieb werden Versandfehler dagegen ignoriert, damit die Heizungsabschaltung nicht daran scheitert.

## Hinweise

- **Regelmäßige Prüfung:** Zusätzlich zu den Triggern prüft der Watchdog alle 15 Minuten den Zustand. Dadurch greift er auch nach einem HA-Neustart, beim Einschalten der Heizperiode und wenn ein Trigger verpasst wurde.
- **Geräte-Ziele:** Der Dienstname wird aus dem Gerätenamen gebildet (`notify.mobile_app_<name>`). Wurde das Gerät in der App umbenannt, kommt die Nachricht unter Umständen nicht an. Trag den Dienst dann unter *Notify-Dienste* von Hand ein.
- **Update von einer älteren Version:** Nach dem erneuten Import jede Watchdog-Automation einmal öffnen, den **Heizperiode-Helfer** eintragen und die Benachrichtigung neu einrichten. Die alten Felder *Benachrichtigung senden* und *Notify-Dienst* gibt es nicht mehr.

- Liefert ein Sensor nach dem Wiederkommen exakt denselben Wert wie vorher, schaltet die Heizung erst bei der nächsten Wertänderung wieder ein. Das liegt daran, dass HA unveränderte Werte nicht als Zustandsänderung meldet.
- Ist der Merker nach einem Test „hängen geblieben“, leere einfach den Text-Helfer von Hand.
- Fallen Sensoren häufig aus, liegt die Ursache meist im Zigbee-Netz: fehlende Router (Zwischenstecker mit Netzstrom), ein Koordinator ohne USB-Verlängerung oder WLAN-Überlappung. Batteriesensoren lassen sich in z2m per **Reconfigure** nur erreichen, wenn man sie vorher per Tastendruck aufweckt. Hat ein Sensor die Verbindung ganz verloren, hilft nur neu anlernen.

## Struktur

```
blueprints/
└── automation/
    └── designmenow/
        └── heizung_sensor_watchdog.yaml   # Watchdog-Blueprint
templates/
└── temperatur_regelung.yaml               # Vorlage Fallback-Template-Sensor
```
