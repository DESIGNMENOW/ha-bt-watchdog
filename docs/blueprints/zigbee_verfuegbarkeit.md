# Zigbee – Verfügbarkeit überwachen (zigbee2mqtt)

Blueprint, der meldet, wenn ein zigbee2mqtt-Gerät offline geht und wieder online kommt. Dazu eine tägliche Zusammenfassung mit Batteriewarnung und ein optionaler Dashboard-Sensor.

- Blueprint: [`blueprints/automation/designmenow/zigbee_verfuegbarkeit.yaml`](../../blueprints/automation/designmenow/zigbee_verfuegbarkeit.yaml)
- Vorlage Dashboard-Sensor: [`templates/zigbee_offline.yaml`](../../templates/zigbee_offline.yaml)
- Installation: siehe [README](../../README.md#installation-von-blueprints)

## Funktionsweise

| Fall | Erkennung | Reaktion |
|---|---|---|
| Gerät offline | z2m sendet `offline` auf `<basis>/<gerät>/availability` | Wartet den *Flatterschutz* ab (Standard 5 min). Ist das Gerät dann noch offline, kommt eine Nachricht. |
| Gerät wieder online | `online` auf demselben Topic | Nachricht mit der Dauer, nur wenn der Ausfall gemeldet wurde |
| Tägliche Zusammenfassung | Zur eingestellten Uhrzeit | Liste der Geräte, die gerade offline sind, und der Geräte mit schwacher Batterie |

- **Alle z2m-Geräte** sind automatisch erfasst, auch neu angelernte. Es gibt keine Geräteliste zu pflegen, nur die Ausschlussliste.
- **Payload:** z2m 2.x sendet JSON (`{"state":"offline"}`), ältere Versionen einfachen Text. Beides wird erkannt.
- **Netzstrom-Geräte hervorheben:** Ein Gerät ohne Batterie-Entität gilt als Netzstrom-Gerät und ist meist ein Router. Fällt es aus, verlieren oft auch Geräte dahinter die Verbindung. Die Meldung bekommt dann einen Hinweis, in der Zusammenfassung steht „(Netzstrom)“ hinter dem Namen.
- **Batteriewarnung:** Alle Batterie-Entitäten der z2m-Geräte unter der Schwelle (Standard 20 %) stehen in der Zusammenfassung.

## Voraussetzungen

- Home Assistant **2024.10** oder neuer, MQTT-Integration
- zigbee2mqtt mit eingeschalteter **availability** (siehe [README](../../README.md#voraussetzungen)). Empfohlen: `active` 10 min, `passive` 120 min.

## Installation

Wie im [README](../../README.md#installation-von-blueprints) beschrieben. Import-URL:

```
https://github.com/DESIGNMENOW/ha-toolbox/blob/main/blueprints/automation/designmenow/zigbee_verfuegbarkeit.yaml
```

## Einrichtung

Eine Automation für das ganze Zigbee-Netz anlegen: Einstellungen → Automationen → Blueprints → *Zigbee – Verfügbarkeit überwachen (zigbee2mqtt)*.

**Grundeinstellungen**
- **z2m-Basis-Topic:** `base_topic` aus der z2m-Konfiguration, meist `zigbee2mqtt`
- **Ausschluss: Geräte:** Geräte direkt aus HA auswählen. Gedacht für Fernbedienungen, Taster und andere Geräte, die sich selten melden.
- **Ausschluss: z2m-Namen:** Friendly Names aus z2m, ein Name pro Zeile. Nötig, wenn ein Gerät in HA anders heißt als in z2m, denn die Meldung kommt mit dem z2m-Namen an. Groß-/Kleinschreibung ist egal.

Die Ausschlussliste lässt sich jederzeit in der Automation ändern.

**Verhalten**
- **Flatterschutz:** So lange muss ein Gerät offline bleiben, bevor eine Nachricht kommt. 0 meldet sofort.
- **Geräte mit Netzstrom hervorheben:** Hinweis in der Meldung und „(Netzstrom)“ in der Zusammenfassung

**Tägliche Zusammenfassung und Batterie**
- **Tägliche Zusammenfassung senden**, **Uhrzeit**
- **Nur senden, wenn etwas auffällig ist:** Aus heißt, die Nachricht kommt jeden Tag.
- **Batteriewarnung unter:** Schwelle in Prozent, 0 schaltet die Warnung aus.

**Benachrichtigung**
- **Bei offline senden** / **Bei Wiederkehr senden**, jeweils mit Titel und Text. Wiederkehr wird nur gemeldet, wenn auch der Ausfall gemeldet wurde.
- **Titel** und **Text der Zusammenfassung**
- Platzhalter:

  | Platzhalter | Inhalt | Wo |
  |---|---|---|
  | `{{ geraet }}` | z2m-Name des Geräts | offline, online |
  | `{{ router_hinweis }}` | Hinweis bei Netzstrom-Geräten, sonst leer | offline |
  | `{{ dauer }}` | Minuten offline | online |
  | `{{ anzahl_offline }}` | Anzahl der Geräte, die gerade offline sind | Zusammenfassung |
  | `{{ offline_liste }}` | Namen dieser Geräte oder „keine“ | Zusammenfassung |
  | `{{ batterie_liste }}` | Geräte mit schwacher Batterie und Stand | Zusammenfassung |

- **Ziele:** wie beim Heizungs-Watchdog Geräte (Companion App), Notify-Entitäten und Notify-Dienste / YAML-Gruppen, kombinierbar.

**Zusätzliche Aktionen** (eingeklappt)
- Eigene Aktionen bei offline und bei Wiederkehr. Die Variablen `geraet` und `router_hinweis` stehen darin zur Verfügung.

## Benachrichtigung testen

Automation öffnen, im Drei-Punkte-Menü **Ausführen**. Es kommt eine Testnachricht an alle Ziele. Zusätzlich legt HA eine Benachrichtigung an (Glocke) mit den ermittelten Notify-Diensten, der Zahl der erkannten z2m-Geräte, den Geräten, die gerade offline sind, und der Ausschlussliste. Fehler beim Versand stehen im Trace.

## Dashboard-Sensor „Zigbee-Geräte offline“ (optional)

Zwei Wege: über die Oberfläche (ohne Datei-Bearbeitung, nur die Anzahl) oder in YAML (Anzahl plus Namen als Attribute).

### Variante A: Template-Helfer in der Oberfläche

Ein Template-Helfer aus der Oberfläche hat keine Attribute. Er liefert nur die Anzahl. Das reicht für Verlauf, Badge und bedingte Karten. Die Namen kann die Dashboard-Karte selbst ermitteln.

1. Einstellungen → Geräte & Dienste → Helfer → **Helfer erstellen** → **Template** → **Template-Sensor**.
2. Name: `Zigbee-Geräte offline`, Maßeinheit: `Geräte`, Zustandsklasse: `Messung`.
3. Als Zustandsvorlage einfügen (Ausschlussliste in der ersten Zeile anpassen):

   ```jinja
   {% set ausschluss = [] %}
   {% set ns = namespace(n=0) %}
   {% for d in integration_entities('mqtt') | map('device_id') | reject('none') | unique %}
     {% set name = device_attr(d, 'name_by_user') or device_attr(d, 'name') or d %}
     {% if (device_attr(d, 'identifiers') | string) is search('zigbee2mqtt_0x')
           and (name | lower) not in ausschluss %}
       {% set werte = device_entities(d) | map('states') | list %}
       {% if werte | select('eq', 'unavailable') | list | count > 0
             and werte | reject('in', ['unavailable', 'unknown']) | list | count == 0 %}
         {% set ns.n = ns.n + 1 %}
       {% endif %}
     {% endif %}
   {% endfor %}
   {{ ns.n }}
   ```

4. Die Vorschau zeigt sofort die aktuelle Zahl. **Absenden**.

Der Helfer aktualisiert sich, sobald sich eine der Entitäten ändert, nicht im Minutentakt.

### Variante B: YAML mit Attributen


1. **Datei öffnen:** `/config/configuration.yaml` mit dem File-Editor- oder Studio-Code-Server-Add-on öffnen.
2. **Prüfen, wie `template:` eingebunden ist:**
   - Steht dort noch kein `template:`, den ganzen Inhalt von [`templates/zigbee_offline.yaml`](../../templates/zigbee_offline.yaml) ab der Zeile `template:` ans Ende der Datei kopieren.
   - Steht dort schon `template:` mit Einträgen darunter, nur den Teil ab `- triggers:` darunter einfügen, auf gleicher Einrückung wie die vorhandenen Einträge.
   - Steht dort `template: !include templates.yaml`, den Teil ab `- triggers:` in die `templates.yaml` einfügen, ohne Einrückung.
3. **Anpassen (optional):**
   - `{% set ausschluss = [] %}` kommt dreimal vor. Überall dieselbe Liste eintragen, Gerätenamen wie in HA angezeigt und kleingeschrieben, z. B. `{% set ausschluss = ['fernbedienung bad', 'taster flur'] %}`.
   - `{% set schwelle = 20 %}`: Batteriewarnung in Prozent.
4. **Prüfen:** Entwicklerwerkzeuge → YAML → **Konfiguration prüfen**. Es darf kein Fehler erscheinen.
5. **Laden:** Entwicklerwerkzeuge → YAML → **Template-Entitäten** neu laden. Ein Neustart ist nicht nötig.
6. **Kontrolle:** Entwicklerwerkzeuge → Zustände, nach `zigbee` suchen. Spätestens nach einer Minute hat der Sensor einen Wert (Zahl der Geräte, die offline sind).

Bei Variante B zählt der Sensor `sensor.zigbee_gerate_offline` die Geräte, die gerade offline sind. Die Attribute `geraete` und `batterie_schwach` enthalten die Namen. Er aktualisiert sich jede Minute. Beispiel für eine Karte:

```yaml
type: markdown
content: >
  **Offline:** {{ state_attr('sensor.zigbee_gerate_offline', 'geraete') | join(', ') or 'keine' }}

  **Batterie schwach:** {{ state_attr('sensor.zigbee_gerate_offline', 'batterie_schwach') | join(', ') or 'keine' }}
```

Die Entitäts-ID kann abweichen, sie steht nach dem Anlegen unter Einstellungen → Entitäten.

## Hinweise

- **Offline** heißt in der Zusammenfassung und im Dashboard-Sensor: Alle Entitäten des Geräts sind `unavailable`. Das passt zur z2m-availability.
- **Nach einem HA-Neustart** liefert MQTT den letzten Stand aller Geräte erneut. Geräte, die zu diesem Zeitpunkt offline sind, werden deshalb noch einmal gemeldet.
- **Wiederkehr-Meldung:** Das Warten auf `online` geht bei einem HA-Neustart oder beim Neuladen der Automationen verloren. Dann kommt keine Wiederkehr-Meldung für dieses Gerät.
- **z2m-Namen mit Schrägstrich** (z. B. `kueche/sensor`) werden nicht erfasst, weil das Topic-Muster nur eine Ebene abdeckt.
- **Fernbedienungen und Taster** melden sich oft seltener als der `passive`-Timeout. Sie gehören auf die Ausschlussliste, sonst gelten sie regelmäßig als offline.
