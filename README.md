# Home Assistant Toolbox

Sammlung von Home-Assistant-Bausteinen: Blueprints, Vorlagen für Template-Sensoren und Snippets. Alle Texte auf Deutsch, Mindestversion Home Assistant **2024.10**.

## Bausteine

| Baustein | Typ | Zweck | Version | Doku |
|---|---|---|---|---|
| Heizung – Sensor-Watchdog für Better Thermostat | Blueprint | Schaltet die Heizung ab oder benachrichtigt, wenn ein externer Zigbee-Temperatursensor ausfällt | `watchdog-v1.0` | [Doku](docs/blueprints/heizung_sensor_watchdog.md) |
| Zigbee – Verfügbarkeit überwachen | Blueprint | Meldet, wenn z2m-Geräte offline gehen und wiederkommen, tägliche Zusammenfassung mit Batteriewarnung | `zigbee-v1.0` | [Doku](docs/blueprints/zigbee_verfuegbarkeit.md) |
| Dashboard-Sensor „Zigbee-Geräte offline“ | Template-Vorlage | Zählt die z2m-Geräte, die gerade offline sind (gehört zur Zigbee-Überwachung) | `zigbee-v1.0` | [Doku](docs/blueprints/zigbee_verfuegbarkeit.md#dashboard-sensor-zigbee-geräte-offline-optional) |
| Dashboard „Heizung & Zigbee“ | Dashboard-Ansicht + Skript | Warnungen, Räume mit Watchdog-Status, Zigbee offline und Batterie, Test-Knöpfe. Räume per HA-Bereich erkannt | `dashboard-v1.0` | [Doku](docs/dashboards/heizung_zigbee.md) |
| Fallback-Temperatursensor | Template-Vorlage | Regelt bei Sensorausfall mit der Temperatur der Thermostate weiter (gehört zum Watchdog) | `watchdog-v1.0` | [Doku](docs/blueprints/heizung_sensor_watchdog.md#einrichtung-des-fallback-template-sensors-optional) |

Änderungen stehen im [CHANGELOG](CHANGELOG.md). Versioniert wird pro Baustein mit Tags im Format `<baustein>-v<version>`, z. B. `watchdog-v1.0`.

## Voraussetzungen

- Home Assistant **2024.10** oder neuer
- Für Zigbee-Bausteine: zigbee2mqtt mit aktivierter **Availability**, damit ausgefallene Geräte in HA als `unavailable` erscheinen (in der `configuration.yaml` von z2m, Syntax ab z2m 2.x):

  ```yaml
  availability:
    enabled: true
    active:
      timeout: 10    # Minuten, Geräte mit Netzstrom
    passive:
      timeout: 120   # Minuten, Batteriegeräte
  advanced:
    last_seen: ISO_8601
  ```

  Der passive Timeout muss größer sein als das normale Meldeintervall der Sensoren.

Weitere Voraussetzungen stehen in der Doku des jeweiligen Bausteins.

## Installation von Blueprints

> **Nicht über HACS.** HACS hat keine Kategorie für Blueprints. Keiner der Typen (Integration, Template usw.) passt.

### Variante A: Import per URL

HA lädt die Datei ohne Anmeldung, deshalb muss das Repo dafür **vorübergehend öffentlich** sein.

1. Stelle das Repo auf GitHub auf öffentlich: *Settings → General → Danger Zone → Change repository visibility → Public*.
2. Geh in HA zu **Einstellungen → Automationen & Szenen → Blueprints → Blueprint importieren**.
3. Gib die URL des Blueprints ein. Sie hat die Form
   ```
   https://github.com/DESIGNMENOW/ha-toolbox/blob/main/blueprints/automation/designmenow/<datei>.yaml
   ```
   Die genaue URL steht in der Doku des Bausteins.
4. Klick auf **Vorschau** und dann auf **Blueprint importieren**.
5. Stelle das Repo danach wieder auf privat. Der importierte Blueprint bleibt in HA erhalten.

**Updates:** Stell das Repo kurz wieder auf öffentlich. Wähle dann in HA beim Blueprint im Drei-Punkte-Menü **Blueprint erneut importieren** und stell das Repo anschließend wieder auf privat. Prüf vorher im [CHANGELOG](CHANGELOG.md), ob bestehende Automationen angepasst werden müssen.

### Variante B: Von Hand kopieren (Repo bleibt privat)

1. Kopiere die Datei aus `blueprints/automation/designmenow/` nach
   `/config/blueprints/automation/designmenow/` (z. B. mit dem File-Editor- oder Samba-Add-on).
2. Lade unter **Entwicklerwerkzeuge → YAML → Automationen** neu oder starte HA neu.

### Umzug von `ha-bt-watchdog`

Das Repo hieß früher `ha-bt-watchdog`. Bestehende Automationen sind von der Umbenennung nicht betroffen. Wurde ein Blueprint per URL importiert, beim nächsten Update einmal mit der neuen URL importieren, damit HA die neue Adresse speichert.

## Struktur

```
blueprints/
└── automation/
    └── designmenow/
        ├── heizung_sensor_watchdog.yaml   # Watchdog-Blueprint
        └── zigbee_verfuegbarkeit.yaml     # Zigbee-Verfügbarkeit
templates/
├── temperatur_regelung.yaml               # Vorlage Fallback-Template-Sensor
└── zigbee_offline.yaml                    # Vorlage Dashboard-Sensor Zigbee offline
docs/
├── blueprints/
│   ├── heizung_sensor_watchdog.md         # Doku Watchdog und Fallback-Sensor
│   └── zigbee_verfuegbarkeit.md           # Doku Zigbee-Verfügbarkeit
├── dashboards/
│   └── heizung_zigbee.md                  # Doku Dashboard
└── Projektkontext.md                      # Setup, Entscheidungen, offene Punkte
CHANGELOG.md
dashboards/
└── heizung_zigbee.yaml                    # Dashboard-Ansicht Heizung & Zigbee
scripts/
└── watchdog_zuruecksetzen.yaml            # Skript für den Knopf „Watchdogs zurücksetzen“
```

Neue Bausteine: Datei im passenden Ordner, Doku unter `docs/blueprints/` (bzw. `docs/templates/`, `docs/snippets/`), Zeile in der Tabelle oben, Eintrag im CHANGELOG.
