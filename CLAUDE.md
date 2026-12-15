# CLAUDE.md – training-tracker

Zweck: Trainings-Tracker (Winter 2026/27) als Web-App über GitHub Pages. Die Einträge liegen im privaten Repo paull-08/training-data (data.json, Format in dessen README).

## Projektregeln (mit Paul abgestimmt)

- Dieses Repo ist bewusst ÖFFENTLICH (nötig für GitHub Pages). Hier nie persönliche Einträge, data.json oder Tokens ablegen.
- Der Token liegt nur im localStorage der Geräte. Nie im Code, in Repos oder Logs.
- Sonst gelten die Kernregeln.

## Kernregeln

- Paul kennt Git nicht: Details selbst entscheiden, am Ende einfach erklären. Deutsch, per du, keine Emojis.
- Vor Beginn git pull, offene Branches und Pull Requests prüfen.
- Ein Arbeitspaket = ein Branch (feature/kurzname oder fix/kurzname). Nie direkt auf main committen.
- Nach jedem kleinen, funktionierenden Schritt committen (kurz, deutsch, was und warum) und sofort pushen.
- Pull Request, wenn fertig und getestet (Was, Warum, Wie getestet). Squash-Merge, Branch danach löschen.
- Vor dem Merge fragen bei Umbauten, Datenformat/Datenbank, Login/Rechten oder fehlschlagenden Tests.
- Rückgängig nur per Revert über Pull Request. Kein Force-Push, kein reset auf main.
- Nie committen: Passwörter, Tokens, Schlüssel, .env, echte Gesundheitsdaten, große Dateien, generierte Ordner.
- Nach jedem Schritt Status im claude-hub-github (paull-08/claude-hub-github, projects/training-tracker) aktualisieren.
- Bei Änderungen an index.html die Versionsnummer CACHE in service-worker.js erhöhen, damit Handys die neue Version laden.
