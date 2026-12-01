# Hinweise für Claude

**Zu Beginn jeder Sitzung `docs/Projektkontext.md` lesen.** Dort stehen Setup, Entscheidungen und offene Punkte.

- Sprache: Deutsch, auch in Blueprint-Texten, README, Kommentaren und Commit-Nachrichten.
- Privates Ablage-Repo: Committen und Pushen auf `main` ist erwünscht.
- Blueprints liegen unter `blueprints/automation/designmenow/`, Vorlagen für Template-Sensoren unter `templates/`.
- Mindestversion Home Assistant 2024.10 (`triggers:`/`actions:`, Blueprint-Abschnitte, `sequence`-Aktion).
- Home Assistant lässt sich hier nicht ausführen: YAML auf Syntax prüfen (`!input` per eigenem Loader), Jinja-Logik nach Möglichkeit mit Testdaten. Dem Nutzer sagen, was ungetestet ist.
- Im README dokumentieren: neue Eingabefelder, geänderte Einrichtung und notwendige Schritte beim Update bestehender Automationen.
- Versandaktionen im Normalbetrieb mit `continue_on_error: true`, im Testmodus ohne.
- Installation nicht über HACS (keine Blueprint-Kategorie). Wege: URL-Import bei vorübergehend öffentlichem Repo oder Datei von Hand kopieren.
- Gesamtkontext (Setup, Entscheidungen, offene Punkte): `docs/Projektkontext.md`. Bei neuen Erkenntnissen oder erledigten Punkten dort mitpflegen.
