# Stand Space Invaders — 03.12.2026

## Läuft

- Gemeinsame `GameEngine` für Swing-Client und Browser-Renderer.
- Wellen mit drei Alien-Typen, steigende Geschwindigkeit.
- Zufällige Verteilung mit seitlichem Einflug.

## Zuletzt geändert

- 03.12.2026 — Kontrastkorrektur und Doku auf den neuen Standard umgestellt

## Bekannte Fehler

- Keine bekannt (Stand 03.12.2026).

## Nächste Schritte

- [ ] Highscore lokal speichern
- [ ] Steuerung per Touch im Browser
- [ ] Schwierigkeitsgrade

## Deploy

| Was | Wert |
|---|---|
| Container | `(keiner — Java-Desktop/Browser-Spiel)` |
| Domain | `(lokal)` |
| Datenbank | keine |
| Build | `mvn package` |
| Deploy | lokaler Start per Maven; kein Container-Deployment |
| Rollback | — |

## Fallstricke

- **Die Spiellogik kennt kein AWT** — sie liefert entweder `Graphics2D`-Aufrufe oder JSON.
