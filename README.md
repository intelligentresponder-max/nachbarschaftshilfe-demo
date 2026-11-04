# Nachbarschaftshilfe Preungesheim – Demo

Klickbarer Prototyp einer Koordinations-App für eine ehrenamtliche Nachbarschaftshilfe.

**Nur Beispieldaten.** Alle Namen, Straßenangaben und Einträge sind erfunden. Bitte hier **keine echten Namen,
Adressen, Telefonnummern oder Gesundheitsangaben** eingeben. Eingaben bleiben nur im eigenen Browser (localStorage)
und werden nirgends hin übertragen. Diese Demo ist nicht für den Echtbetrieb gedacht.

## Starten

Über GitHub Pages (Einstellungen → Pages → Branch `main`, Ordner `/ (root)`) oder lokal:

```bash
python3 -m http.server 8000
```

Dann `http://localhost:8000` öffnen.

## Hinweise

- Keine Verbindung zu Fremdservern: Schriften liegen lokal in `fonts/` (SIL Open Font License, Lizenzen dabei).
- Vereinsangaben und Listen stehen in `config.json`.
- Alle Rechte an der Software vorbehalten (keine Open-Source-Lizenz). Schriften: siehe `fonts/LICENSE-*.txt`.
- Stand der Quelle: Hauptrepository (privat), Commit fe54e73.
