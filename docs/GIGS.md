# Synthiago-Live-Termine pflegen

Die Termine auf der Website stehen in der Datei `docs/gigs.json`.

## Termin hinzufügen

Öffne `docs/gigs.json` auf GitHub und klicke auf den Stift zum Bearbeiten. Jeder Auftritt ist ein Objekt in der Liste:

```json
[
  {
    "date": "2027-07-24",
    "time": "18:00 Uhr",
    "venue": "Que Sera",
    "city": "Bonn",
    "note": "Italo per Tutti",
    "url": "https://example.com"
  }
]
```

- `date`: Datum im Format `JJJJ-MM-TT` (wichtig für die Sortierung)
- `time`: Uhrzeit (optional)
- `venue`: Veranstaltungsort
- `city`: Stadt
- `note`: kurzer Zusatz, z. B. Veranstaltungsname (optional)
- `url`: Link mit `https://` oder `http://` (optional)

Mehrere Termine werden durch Kommas getrennt und automatisch chronologisch sortiert. Abgelaufene Termine werden auf der Website nicht mehr angezeigt. Zum Löschen einfach das entsprechende Objekt entfernen.

**Wichtig:** Auf gültige JSON-Syntax achten: doppelte Anführungszeichen verwenden, nach dem letzten Eintrag kein Komma setzen. Nach dem Speichern kann es ein paar Minuten dauern, bis GitHub Pages die Änderung veröffentlicht.
