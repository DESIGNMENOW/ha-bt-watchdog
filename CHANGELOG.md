# Changelog

Versioniert wird pro Baustein. Tags: `<baustein>-v<version>`.

## Dashboard (`heizung_zigbee.yaml`, `watchdog_zuruecksetzen.yaml`)

### dashboard-v1.0 – 01.12.2026

Erste Version. In HA noch nicht getestet.

- Warnungen (rot/orange), nur sichtbar bei Störungen
- Heizungs-Tabelle mit Räumen aus HA-Bereichen: Temperatur, letzte Meldung, Quelle, Watchdog-Status, Thermostate
- Zigbee: Geräte offline, Batterie schwach
- Knöpfe: Watchdogs testen, Zigbee testen, Watchdogs zurücksetzen (Skript)

## Zigbee-Verfügbarkeit (`zigbee_verfuegbarkeit.yaml`, `zigbee_offline.yaml`)

### zigbee-v1.0 – 01.12.2026

Erste Version. In HA noch nicht getestet.

- MQTT-Trigger auf `<basis>/+/availability`, z2m 2.x JSON und Legacy-Text
- Ausschlussliste per Geräteauswahl und z2m-Namen
- Flatterschutz, Wiederkehr-Meldung mit Dauer
- Netzstrom-Geräte (meist Router) hervorheben
- Tägliche Zusammenfassung mit Batteriewarnung
- Testmodus beim Ausführen von Hand
- Vorlage Dashboard-Sensor „Zigbee-Geräte offline“

## Watchdog (`heizung_sensor_watchdog.yaml`)

### watchdog-v1.0 – 01.12.2026

Erster versionierter Stand. Im Betrieb getestet: Ausfall- und Wiederkehr-Meldung kommen an, bei ausgeschalteter Heizperiode bleibt der Watchdog still.

- Eine Automation pro Sensor, mehrere Better-Thermostat-Entitäten wählbar
- Heizperiode-Helfer als übergeordnete Bedingung
- Ausfall-Erkennung über `unavailable` und `last_reported`, regelmäßige Prüfung alle 15 Minuten
- Reaktion „Heizung abschalten“ (mit Merker) oder „Nur benachrichtigen“
- Benachrichtigung mit Platzhaltern an Companion-App-Geräte, Notify-Entitäten und Notify-Dienste
- Testmodus beim Ausführen von Hand
- `source_url` im Blueprint, Import-URL auf `ha-toolbox` umgestellt

**Update von einer Version vor dem Testmodus:** Jede Watchdog-Automation einmal öffnen, den Heizperiode-Helfer eintragen und die Benachrichtigung neu einrichten. Die alten Felder `benachrichtigen` und `notify_dienst` gibt es nicht mehr.

## Fallback-Template-Sensor (`temperatur_regelung.yaml`)

Wird zusammen mit dem Watchdog versioniert.
