# Home Assistant – Projektkontext und Übergabe

Stand: 01.12.2026. Diese Datei fasst alles zusammen, was bisher erarbeitet wurde, damit neue Chats im Projekt „Home Assistant“ ohne Vorgeschichte weiterarbeiten können.

---

## 1. Arbeitsweise

- **Sprache:** Deutsch, auch in Code-Kommentaren, Blueprint-Texten, README und Commit-Nachrichten.
- **Ablage:** Alles Wiederverwendbare kommt in ein Git-Repo. Antworten im Chat geben zusätzlich den Code, wenn er kurz ist.
- **Repos sind privat** und dienen nur zur Ablage. Weitere Repos kommen voraussichtlich hinzu.
- **Committen und Pushen** auf `main` ist für diese Ablage-Repos ausdrücklich gewünscht.
- **Testen:** Claude kann Home Assistant nicht ausführen. YAML wird auf Syntax geprüft, Jinja-Logik möglichst mit Testdaten. Der Nutzer testet in seinem HA. Das immer offen dazusagen.
- **Mindestversion:** Home Assistant **2024.10** (neue `triggers:`/`actions:`-Syntax, Blueprint-Abschnitte, `sequence`-Aktion, `last_reported`).

---

## 2. Setup des Nutzers

| Bereich | Stand |
|---|---|
| Zentrale | Home Assistant |
| Zigbee | zigbee2mqtt (Syntax 2.x) |
| Heizung | Integration **Better Thermostat** (BT), 5 Zigbee-Heizkörperthermostate (TRVs) |
| Sensoren | 5 verschiedene Zigbee-Temperatur-/Feuchtesensoren (Modelle noch nicht genannt) |
| Räume | Teils **mehrere Heizkörper/TRVs pro Raum** |
| Helfer | `input_boolean` (Schalter-Helfer) für die **Heizperiode** („Heizmodus aktiv in der Winterzeit“). Im Blueprint ausgewählt, Entitäts-ID nicht notiert. |

### Empfohlene z2m-Konfiguration (configuration.yaml von z2m)

```yaml
availability:
  enabled: true
  active:
    timeout: 10     # Minuten, Geräte mit Netzstrom
  passive:
    timeout: 120    # Minuten, Batteriegeräte; > normales Meldeintervall
advanced:
  last_seen: ISO_8601
```

`last_seen` ist laut Nutzer aktiviert (01.12.2026). `availability` ist aktiv: `active` 10 min, `passive` seit 01.12.2026 120 min (vorher 1500 min, z2m-Standard). Selten meldende Geräte (Fernbedienungen, Taster) per Ausschlussliste im Blueprint „Zigbee-Verfügbarkeit“ behandeln.

---

## 3. Ausgangsproblem

Temperatursensoren verlieren gelegentlich die Zigbee-Verbindung. HA behält den letzten Wert (waagerechte Linie im Verlauf). BT hält den Raum für zu kalt, und das TRV bleibt dauerhaft auf Heizen.

**Lösungsansatz in drei Ebenen:**
1. Ausfall sichtbar machen: z2m-Availability einschalten, damit Sensoren `unavailable` werden.
2. Absichern: Watchdog-Blueprint und optional ein Fallback-Template-Sensor.
3. Ursache beheben: Zigbee-Mesh verbessern (siehe Abschnitt 7).

---

## 4. Repo `DESIGNMENOW/ha-toolbox`

- URL: https://github.com/DESIGNMENOW/ha-toolbox (privat). Hieß bis 01.12.2026 `ha-bt-watchdog`.
- Gemeinsames Repo für alle HA-Blueprints, Template-Vorlagen und Snippets (Entscheidung 01.12.2026).
- Branch: `main`. Versionierung pro Baustein mit Tags `<baustein>-v<version>`, aktuell `watchdog-v1.0`. Änderungen in `CHANGELOG.md`.

### Struktur

```
README.md                                                        # Übersicht aller Bausteine, Installation allgemein
CHANGELOG.md
blueprints/automation/designmenow/heizung_sensor_watchdog.yaml   # Watchdog-Blueprint
templates/temperatur_regelung.yaml                               # Vorlage Fallback-Template-Sensor
blueprints/automation/designmenow/zigbee_verfuegbarkeit.yaml     # Zigbee-Verfügbarkeit
templates/zigbee_offline.yaml                                    # Vorlage Dashboard-Sensor
docs/blueprints/zigbee_verfuegbarkeit.md
docs/blueprints/heizung_sensor_watchdog.md                       # Doku Watchdog und Fallback-Sensor
docs/Projektkontext.md
```

### Watchdog-Blueprint: Funktionsumfang

- **Eine Automation pro Sensor** (nicht pro Raum). Mehrere BT-Entitäten pro Sensor wählbar.
- **Heizperiode-Helfer** als übergeordnete Bedingung. Ist er aus, passiert nichts. Beim Ausschalten wird der Merker geleert, die Thermostate bleiben unverändert.
- **Ausfall-Erkennung:** Sensor `unavailable` länger als die Offline-Verzögerung (Standard 5 min) *oder* `last_reported` älter als die maximale Meldepause (Standard 90 min).
- **Wiederkehr:** gültiger Wert, jünger als „Wieder da“ (Standard 10 min).
- **Regelmäßige Prüfung alle 15 Minuten** plus beim Einschalten der Heizperiode. Template-Trigger feuern nach einem HA-Neustart nicht, wenn die Bedingung schon wahr ist. Die Prüfung fängt das ab.
- **Reaktion bei Ausfall:**
  - *Heizung abschalten:* Nur die gerade heizenden BT-Entitäten gehen auf `off`. Ihre IDs werden im Merker gespeichert, und bei Wiederkehr gehen nur diese zurück auf `heat`.
  - *Nur benachrichtigen:* Für den Einsatz mit dem Fallback-Sensor. Der Merker wird auf `gemeldet` gesetzt.
- **Merker:** `input_text` pro Sensor, maximale Länge 255. Leer heißt, der Watchdog ist nicht aktiv.
- **Benachrichtigung:** Ausfall und Wiederkehr getrennt schaltbar, Titel und Text frei mit Platzhaltern `{{ sensor_name }}`, `{{ sensor_zustand }}`, `{{ betroffene }}`, `{{ massnahme }}`.
- **Ziele (kombinierbar):** Companion-App-Geräte (Geräteauswahl, daraus wird `notify.mobile_app_<slug(name)>`), Notify-Entitäten (`notify.send_message`) und Notify-Dienste/YAML-Gruppen als Textliste.
- **Testmodus:** „Ausführen“ von Hand sendet eine Testnachricht an alle Ziele, ohne `continue_on_error`. Zusätzlich erscheint eine `persistent_notification` mit den ermittelten Diensten und dem Zustand. Im Normalbetrieb laufen Versandaktionen mit `continue_on_error: true`.
- Zusätzliche freie Aktionen bei Ausfall und Wiederkehr (eingeklappter Abschnitt).
- Eingaben sind in Abschnitte gegliedert: Grundeinstellungen, Zeiten und Reaktion, Benachrichtigung, Zusätzliche Aktionen.

### Fallback-Template-Sensor (`templates/temperatur_regelung.yaml`)

- Liefert den externen Sensorwert, solange er frisch ist (< 5400 s). Sonst liefert er den Mittelwert der `current_temperature` der **echten TRV-Entitäten aus z2m** (nicht der BT-Entitäten).
- Attribut `quelle`: `extern` / `thermostat`.
- Dieser Sensor wird in BT als externer Sensor eingetragen. Im Watchdog bleibt der echte Sensor ausgewählt, mit Reaktion „Nur benachrichtigen“.
- Bewusst ohne den `variables:`-Schlüssel in Template-Entitäten. Die Werte stehen direkt im Template, weil der Schlüssel nicht in allen HA-Versionen sicher verfügbar ist.
- Der Fallback misst zu hoch, weil der Sensor am Heizkörper sitzt. Das ist die sichere Fehlerrichtung.

### Installation (wie im README)

- **Nicht über HACS.** HACS hat keine Blueprint-Kategorie, und „Integration“ oder „Template“ passen nicht.
- **Variante A:** Repo vorübergehend auf öffentlich stellen, in HA „Blueprint importieren“ mit
  `https://github.com/DESIGNMENOW/ha-toolbox/blob/main/blueprints/automation/designmenow/heizung_sensor_watchdog.yaml`,
  danach wieder auf privat stellen. Updates laufen über „Blueprint erneut importieren“, ebenfalls mit dem Repo kurz auf öffentlich.
- **Variante B:** Die Datei von Hand nach `/config/blueprints/automation/designmenow/` kopieren.
- Der Blueprint enthält `source_url` (neue URL) und `min_version: 2024.10.0`.
- Nach dem letzten großen Update muss jede bestehende Automation einmal geöffnet werden: Heizperiode eintragen und die Benachrichtigung neu einrichten. Die alten Felder `benachrichtigen` und `notify_dienst` gibt es nicht mehr.

---

## 5. Offene Punkte

### Erledigt (01.12.2026)

- **Push-Nachricht:** Testlauf erfolgreich, Zustellung aufs Smartphone und in HA. Am 01.12. kamen auch echte Meldungen zu Ausfall und Wiederkehr eines Sensors.
- **Heizperiode:** Schalter-Helfer ist im Blueprint ausgewählt. Bei ausgeschaltetem Helfer getestet: keine Nachricht, wie vorgesehen.
- **z2m:** `last_seen` und `availability` aktiviert.
- **Repo-Umbau:** Gemeinsames Repo `ha-toolbox` mit README als Übersicht, Doku pro Baustein, CHANGELOG und Tags.

### Offen

1. **Blueprint „Zigbee-Verfügbarkeit“: gebaut am 01.12.2026 (`zigbee-v1.0`), alle Bausteine. Testmodus und Tageszusammenfassung laufen beim Nutzer (01.12.2026). Weitere Anpassungen später.** Doku: `docs/blueprints/zigbee_verfuegbarkeit.md`. Tags legt der Nutzer auf GitHub an (Tag-Push aus der Claude-Umgebung scheitert).
   - Empfohlen: MQTT-Trigger auf `zigbee2mqtt/+/availability`. Damit sind automatisch alle z2m-Geräte erfasst. Die Payload ist bei z2m 2.x JSON `{"state":"online"|"offline"}`, bei Legacy einfacher Text. Beides behandeln.
   - Bausteine: Ausschlussliste, Flatterschutz, Router hervorheben, Tageszusammenfassung, Dashboard-Sensor „Zigbee-Geräte offline“, Batteriewarnung, dieselben Benachrichtigungsziele und Testmodus wie im Watchdog.
   - Ausschlussliste als Blueprint-Eingabe, jederzeit in der Automation änderbar: Geräteauswahl (`integration: mqtt`, mehrfach) plus Textliste mit z2m-Friendly-Names. Der Trigger liefert den z2m-Namen aus dem Topic, der vom HA-Gerätenamen abweichen kann, deshalb beides.
   - Hinweis: Fernbedienungen und Taster melden sich selten. Sie gehören auf die Ausschlussliste oder bekommen in z2m einen eigenen Timeout pro Gerät.
   - Umsetzung: Netzstrom-Geräte = Geräte ohne Batterie-Entität (Heuristik für Router). Offline in Zusammenfassung/Dashboard = alle Entitäten `unavailable`. Wiederkehr per `wait_for_trigger`, geht bei HA-Neustart verloren. Nach HA-Neustart werden offline Geräte erneut gemeldet (retained MQTT).
2. **Dashboard „Heizung & Zigbee“: gebaut am 01.12.2026 (`dashboard-v1.0`), Test durch Nutzer steht aus.** Prototyp als Artifact abgenommen. Doku: `docs/dashboards/heizung_zigbee.md`. Räume per HA-Bereich, Merker per `input_text.watchdog_*` im Bereich oder `input_text.watchdog_<bereich>`. Abweichung vom Prototyp: ein Knopf „Watchdogs zurücksetzen“ (Skript) statt eines Knopfs pro Zeile, weil Markdown-Karten keine Knöpfe haben. Nutzer hat den Zigbee-Offline-Sensor als UI-Template-Helfer angelegt, er zeigte 12 Geräte offline: Ursache ungeklärt.
3. **Weitere Ideen** (nicht beauftragt, Nutzer: „später“): maximale Heizdauer, Plausibilitätsprüfung der Sensorwerte, Dashboard-Übersichtskarte, Versionierung mit Tags und CHANGELOG. Bewertung siehe unten.
4. Die **Sensormodelle** des Nutzers sind noch unbekannt. Damit ließe sich einschätzen, ob die Ausfälle am Sensor oder am Mesh liegen.
5. z2m `passive`-Timeout am 01.12.2026 auf 120 min gesetzt, z2m-Neustart stand noch aus.

### Bewertung der weiteren Ideen

| Idee | Nutzen | Aufwand | Empfehlung |
|---|---|---|---|
| Maximale Heizdauer | Fängt Fälle, die der Watchdog nicht sieht: Sensor meldet weiter, aber falsch, Fenster offen, Ventil klemmt. | Mittel. Eigener Blueprint, Raumtemperatur-Verlauf vergleichen (Anstieg nach X h < Y K). | Ja, als Nächstes nach „Zigbee-Verfügbarkeit“. |
| Plausibilitätsprüfung | Erkennt eingefrorene oder unsinnige Werte (Sprünge, außerhalb 5–35 °C, Abweichung zum TRV-Wert). | Mittel bis hoch, viele Fehlalarme ohne Feinabstimmung. | Später, teils durch maximale Heizdauer abgedeckt. |
| Dashboard-Übersichtskarte | Zustand aller Sensoren, Merker und Quellen auf einen Blick. | Gering. | Erledigt mit `dashboard-v1.0`. |
| Tags und CHANGELOG | Nachvollziehbar, was sich geändert hat und wann Automationen angepasst werden müssen. | Gering. | Erledigt mit `watchdog-v1.0`. |

5. **TRV TS0601 `_TZE204_pcdmj88b` geht ständig aus und heizt trotzdem voll** (gemeldet am 04.12.2026, nach Batteriewechsel). z2m-Modell `TS0601_thermostat_4` (EARU TV02). In z2m ist `system_mode` **weder setz- noch lesbar**. Better Thermostat kann das TRV also nicht per Modus aus- und einschalten. Vermutung: BT übernimmt den vom TRV gemeldeten Zustand und geht auf „aus“, das TRV behält aber den zuletzt gesetzten, hohen Sollwert. Empfohlen: im TRV das Preset `manual` setzen, Adaptionslauf nach dem Batteriewechsel abwarten (Anzeige „Ad“) und in BT die Optionen für TRVs ohne Aus-Modus prüfen. Nachtrag 04.12.: z2m meldet `current_heating_setpoint` 5 °C, der Heizkörper heizt trotzdem voll. Der Sollwert ist also nicht die Ursache. Neuer Verdacht: Der Ventilstift schließt nicht, weil der Adaptionslauf nach dem Batteriewechsel fehlgeschlagen ist oder der Ventilstift im Heizkörperventil klemmt. Achtung: Den Sollwert kann z2m bei diesem Modell nicht auslesen, der Wert ist eventuell nur der zuletzt gesendete. **Ergebnis offen.** Folge für den Watchdog: Bei solchen TRVs greift die Abschaltung nur, wenn BT den Sollwert auf das Minimum setzt.

## 6. Technische Erkenntnisse

- `last_reported` (ab HA 2024.3) ändert sich auch, wenn ein unveränderter Wert erneut gemeldet wird. Ein `state_changed`-Trigger feuert dabei aber nicht. Die Wiederkehr wird deshalb über Template-Trigger und die regelmäßige Prüfung erkannt.
- Template-Trigger feuern nur beim Wechsel von falsch auf wahr, nicht beim Start, wenn die Bedingung schon wahr ist.
- Im Blueprint gehen Variablen in Template-Triggern nur über `trigger_variables`, und die dürfen nur statische `!input`-Werte enthalten. Die `entity_id` in State-Triggern kann direkt `!input` nutzen.
- Beim Ausführen von Hand ist `trigger.id` nicht definiert. Darauf basiert der Testmodus.
- `continue_on_error` versteckt Versandfehler. Deshalb hat der Testmodus es nicht.
- Der Name des Companion-App-Dienstes kann vom Gerätenamen abweichen, z. B. wenn das Gerät umbenannt wurde. Dann den Dienst von Hand eintragen.
- BT kann den externen Sensor nicht während des Betriebs per Aktion umschalten. Deshalb wird der Fallback über einen Template-Sensor gelöst.
- HA importiert Blueprints per URL ohne Anmeldung. Bei privaten Repos klappt das nicht, als Alternative gibt es ein „secret“ Gist.
- Reconfigure in z2m erreicht schlafende Batteriegeräte nur, wenn man sie vorher per Tastendruck aufweckt. Bei verlorener Verbindung hilft nur neu anlernen.

---

## 7. Hardware-Empfehlungen (Stand Recherche 30.11.2026)

**USB-Geräte mit Temperatur/Feuchte:**
- IKEA VINDSTYRKA (E2112): Zigbee-Router (bestätigt), Temperatur, Feuchte, PM2.5, VOC. Ungenau (±2 °C), teils Auslaufmodell.
- Tuya Smart Air Box / Air House Keeper (TS0601): manche Varianten sind Router. Die CO2-Werte sind oft geschätzt.
- Tuya NDIR-CO2-Sensoren, EFEKTA AQ Box, Tuya 24-GHz-Präsenzsensoren mit Temperatur/Feuchte: Router-Funktion nicht verifiziert.
- Grundsätzlich gilt: USB heißt nicht automatisch Router, das in z2m prüfen. Geräte mit Lüfter erwärmen sich selbst und brauchen eine Kalibrierung.
- Der Aqara FP300 läuft nur mit Batterie.

**Batteriesensoren** (Test von SmartHomeScene mit z2m 2.12):
1. Sonoff SNZB-02P: Testsieger, Meldeintervall einstellbar, Kalibrierung in der Firmware, OTA, CR2477
2. Moes ZSS-S01-TH: Platz 2
3. Sonoff SNZB-02B: bester mit AAA-Batterien
- Aqara WSDCGQ11LM: genau, aber festes Meldeintervall und bekannte Probleme mit manchen Routern. Der Aqara T1 (WSDCGQ12LM) ist stabiler.
- Meiden: Third Reality T&H Sensor Lite (Meldelücken bis zu 6 Stunden).

**Mesh-Tipps:** Zwischenstecker mit Netzstrom als Router, USB-Verlängerung für den Koordinator (weg von USB-3-Geräten), Zigbee-Kanal gegen WLAN prüfen (15/20/25), Batterien prüfen, LQI auf der z2m-Karte ansehen.
