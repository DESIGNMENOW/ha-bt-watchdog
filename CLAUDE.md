# Hinweise für Claude

**Zu Beginn jeder Sitzung `docs/Projektkontext.md` lesen.** Dort stehen Setup, Entscheidungen und offene Punkte.

- Sprache: Deutsch, auch in Blueprint-Texten, README, Kommentaren und Commit-Nachrichten.
- Privates Ablage-Repo: Committen und Pushen auf `main` ist erwünscht.
- Repo `ha-toolbox` (früher `ha-bt-watchdog`) sammelt alle HA-Bausteine. Blueprints unter `blueprints/automation/designmenow/`, Vorlagen für Template-Sensoren unter `templates/`, Dashboards unter `dashboards/`, Skripte unter `scripts/`. Doku pro Baustein unter `docs/blueprints/` (bzw. `docs/dashboards/`, `docs/templates/`, `docs/snippets/`).
- Neuer oder geänderter Baustein: Zeile in der README-Tabelle, Eintrag im `CHANGELOG.md`, Tag `<baustein>-v<version>` (z. B. `watchdog-v1.1`), `Version:` im Blueprint-Beschreibungstext und `source_url` pflegen.
- Mindestversion Home Assistant 2024.10 (`triggers:`/`actions:`, Blueprint-Abschnitte, `sequence`-Aktion).
- Home Assistant lässt sich hier nicht ausführen: YAML auf Syntax prüfen (`!input` per eigenem Loader), Jinja-Logik nach Möglichkeit mit Testdaten. Dem Nutzer sagen, was ungetestet ist.
- In der Doku des Bausteins dokumentieren: neue Eingabefelder und geänderte Einrichtung. Notwendige Schritte beim Update bestehender Automationen zusätzlich im CHANGELOG.
- Versandaktionen im Normalbetrieb mit `continue_on_error: true`, im Testmodus ohne.
- Installation nicht über HACS (keine Blueprint-Kategorie). Wege: URL-Import bei vorübergehend öffentlichem Repo oder Datei von Hand kopieren.
- Gesamtkontext (Setup, Entscheidungen, offene Punkte): `docs/Projektkontext.md`. Bei neuen Erkenntnissen oder erledigten Punkten dort mitpflegen.
