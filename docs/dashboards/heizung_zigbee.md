# Dashboard „Heizung & Zigbee“

Eine Dashboard-Ansicht mit dem Zustand aller Watchdogs, Thermostate und Zigbee-Geräte. Nur Standardkarten von HA, keine Custom Cards.

- Ansicht: [`dashboards/heizung_zigbee.yaml`](../../dashboards/heizung_zigbee.yaml)
- Skript für den Knopf „Watchdogs zurücksetzen“: [`scripts/watchdog_zuruecksetzen.yaml`](../../scripts/watchdog_zuruecksetzen.yaml)

## Inhalt

| Karte | Inhalt |
|---|---|
| Warnungen | Rot: Watchdog hat die Heizung abgeschaltet. Orange: Fallback aktiv, Zigbee-Geräte offline, Batterie schwach. Leer, wenn alles in Ordnung ist. |
| Heizperiode | Schalter für den Heizperiode-Helfer |
| Heizung | Eine Zeile pro Raum: Temperatur, letzte Meldung des Sensors, Quelle (extern / Thermostat), Watchdog-Status, Modus der Thermostate |
| Zigbee | Geräte, die offline sind (mit Versorgung Netzstrom/Batterie), Geräte mit schwacher Batterie |
| Knöpfe | Watchdogs testen, Zigbee testen, Watchdogs zurücksetzen |

## Wie die Räume erkannt werden

Die Heizungs-Tabelle geht alle HA-Bereiche durch. Ein Bereich erscheint, sobald ihm eine **Better-Thermostat-Entität** zugeordnet ist. Pro Bereich ermittelt die Karte:

- **Merker:** ein `input_text.watchdog_*` im Bereich. Gibt es keinen, sucht sie `input_text.watchdog_<bereichs-id>`, z. B. `input_text.watchdog_wohnzimmer`. Wird keiner gefunden, steht beim Watchdog „–“.
- **Sensor:** der erste Temperatursensor im Bereich, der nicht zu einem Thermostat gehört. Sein Alter ergibt „Letzte Meldung“.
- **Fallback-Sensor:** ein Temperatursensor mit dem Attribut `quelle` im Bereich. Er bestimmt die Spalte „Quelle“.
- Ohne passenden Sensor zeigt die Zeile die Temperatur der Better-Thermostat-Entität und bei „Letzte Meldung“ „–“.

**Bereiche zuweisen:** Better-Thermostat-Entität, echter Sensor (über sein Gerät) und Merker-Helfer jeweils demselben Bereich zuordnen. Beim Helfer: Einstellungen → Geräte & Dienste → Helfer → Helfer öffnen → Zahnrad → Bereich. Neue Räume erscheinen dann automatisch.

Hat ein Raum mehrere Temperatursensoren (z. B. zusätzlich einen Luftqualitätssensor), nimmt die Karte den alphabetisch ersten. Ist das der falsche, den anderen Sensor einem anderen oder keinem Bereich zuordnen.

## Einrichtung

1. **Skript anlegen:** Einstellungen → Automationen & Szenen → Skripte → **Skript erstellen** → Drei-Punkte-Menü → **In YAML bearbeiten**. Den Inhalt von `scripts/watchdog_zuruecksetzen.yaml` ab `alias:` einfügen und speichern. Die Entitäts-ID muss `script.watchdog_zuruecksetzen` sein.
2. **Ansicht einfügen:** Dashboard öffnen → Stift (Bearbeiten) → Drei-Punkte-Menü → **Raw-Konfigurationseditor**. Unter `views:` den Block aus `dashboards/heizung_zigbee.yaml` ab `- title: Heizung & Zigbee` einfügen, auf gleicher Einrückung wie die vorhandenen Ansichten. Speichern.
   Alternativ ein neues Dashboard nur dafür anlegen: Einstellungen → Dashboards → **Dashboard hinzufügen** → „Neu beginnen“, dann im Raw-Konfigurationseditor den gesamten Inhalt ab `views:` einfügen.
3. **Anpassen** (im Raw-Editor oder pro Karte über „Bearbeiten“):
   - `input_boolean.heizperiode`: dein Heizperiode-Helfer
   - Knopf „Watchdogs testen“: alle Watchdog-Automationen unter `entity_id` eintragen
   - Knopf „Zigbee testen“: deine Zigbee-Automation
   - `ausschluss` und `schwelle` in den Karten „Warnungen“ und „Zigbee“: dieselben Werte wie im Zigbee-Blueprint. Namen kleingeschrieben, wie in HA angezeigt, z. B. `{%- set ausschluss = ['fernbedienung bad'] -%}`.

## Hinweise

- **Watchdogs zurücksetzen** leert alle Merker und schaltet abgeschaltete Thermostate wieder auf Heizen. Ist ein Sensor dann noch ausgefallen, greift der Watchdog bei der nächsten Prüfung, spätestens nach 15 Minuten, erneut. Der Knopf fragt vorher nach.
- Die Test-Knöpfe lösen die Automationen wie „Ausführen“ aus, also im Testmodus.
- „Letzte Meldung“ aktualisiert sich, sobald sich ein Wert ändert, nicht im Minutentakt.
- **Offline** heißt: Alle Entitäten des Geräts sind `unavailable`, wie beim Zigbee-Blueprint und dem Dashboard-Sensor.
