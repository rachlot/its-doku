# ITS Doku

Übungswerkzeug für die Dokumentation auf der Intensivstation. Nur fiktive Fälle, keine echten Patientendaten.

## Aufbau
- `index.html`: die komplette App
- `netlify/functions/ki.mjs`: Server für die KI-Anfragen, der API-Key bleibt dort
- `netlify.toml`: Netlify-Einstellungen

## Einrichten in Netlify
Unter „Project configuration“ › „Environment variables“:
- `ANTHROPIC_API_KEY`: API-Key aus der Claude Console
- `ZUGANGSCODE`: Code, den Nutzer einmal in der App eingeben
- `MODELL` (optional): Standard ist `claude-sonnet-5-5`

Danach einmal neu veröffentlichen („Deploys“ › „Trigger deploy“).
