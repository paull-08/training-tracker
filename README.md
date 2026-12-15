# Trainings-Tracker Winter 2026/27

Web-App für den Winter-Trainingsplan vom 07.12.2026 bis 28.02.2027 (12 Wochen).

**App:** https://paull-08.github.io/training-tracker/

## Was die App macht

- Zeigt pro Woche alle Tage mit geplanter Einheit, Details und Steigerung.
- Einträge: Umgeplant, Was gemacht, Erledigt, Dauer, Notiz und Wiederholungen je Satz.
- Prüft Regeln beim Umplanen (rot = Verstoß, orange = Hinweis).
- Speichert jede Änderung nach 2 Sekunden in einem privaten Repo (`training-data/data.json`) über die GitHub-API.
  Zusätzlich immer eine Kopie im Browser, damit die App auch offline funktioniert.
- Lässt sich als App auf dem Startbildschirm installieren (Manifest + Service Worker).

## Sicherheit

Dieses Repo ist öffentlich und enthält **keine** persönlichen Einträge und **keinen** Token.
Der Token wird in der App unter „Mehr“ eingegeben und nur im Browser des jeweiligen Geräts gespeichert.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | Die ganze App (Plan, Regeln, Speichern) |
| `manifest.json` | Name und Symbol für den Startbildschirm |
| `service-worker.js` | Offline-Start |
| `icons/` | App-Symbole |
