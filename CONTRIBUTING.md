# Mitmachen — Space Invaders

## Einrichten

```bash
git clone https://github.com/Sarkei/space-invaders.git
cd space-invaders
```

`mvn package`

Werte aus `.env` (Vorlage: `.env.example`). Die `.env` wird nie committet.

## Arbeiten

- **Ein Commit pro Gedanke.** Nachricht: was und warum, nicht „fix".
- **Vor dem Push:** Build muss grün sein.
- **Farben nie direkt im Code** — alles über die Tokens aus `design/`, erzeugt aus
  `knowledge/design-system/kit/paletten.json`.
- **Datenbankänderung?** Immer als Migration, nie von Hand.
- **Neue Abhängigkeit?** Erst prüfen, ob es ohne geht.

## Deploy

lokaler Start per Maven; kein Container-Deployment

Rollback: —
