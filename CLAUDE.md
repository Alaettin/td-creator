# TD Creator

Browser-App ohne Server: führt ECLASS-Klassen-Submodelle zu einem flachen Superset im
IDTA-02003-Template Technical Data 2.0 zusammen. Die Merge-Regeln und Entscheidungen stehen in der
Outline-Akte `12 TD Creator`, nicht im Code.

**Das Repo ist öffentlich** (`Alaettin/td-creator`).

## Aufbau

| Ort | Inhalt |
|---|---|
| `src/merge` | Kern: `einlesen.ts`, `zusammenfuehren.ts` (Modus basic/advanced), `sammeln.ts`, `bericht.ts`, `typen.ts` |
| `src/ui` | React 19: `Auswahl.tsx`, `Ablage.tsx`, `Ergebnis.tsx` |
| `vorlagen/` | `IDTA-02003-TechnicalData-2.0.json`, das Zieltemplate |
| `test/` | Vitest: Zusammenführen, Advanced, Hilfen |
| `beispiele/`, `docs/` | nur lokal (Beispiel-AAS, IDTA-PDF), nicht im Image |
| `Dockerfile`, `Caddyfile` | Build mit Tests, Auslieferung über Caddy |

## Harte Regeln

1. **Merge-Logik nur in `src/merge`**, frei von React; die Oberfläche ruft sie nur auf.
2. Tests mit dem Beispiel-AAS laufen per `skipIf` nur, wenn die Datei lokal liegt. Im Container
   werden sie übersprungen; lokal deshalb immer selbst `npm test` laufen lassen.
3. Das Image entsteht nur aus grünen Tests (`npm test` im Dockerfile).

## Befehle

```
npm install
npm test             # Vitest
npm run typecheck
npm run build        # tsc und Vite-Build
npm run dev          # Vite
start.bat            # Vite auf 5191, Browser öffnen
```

## Deployment

Sliplane, `https://td-creator.sliplane.app`, Image aus `Dockerfile` (Tests, Build, dann Caddy auf
Port 8080, nur HTTP, TLS davor macht Sliplane). Autodeploy ist aus, Deploy per Sliplane-MCP
`deployService`. Kein Health-Endpunkt; nach dem Deploy die Seite aufrufen und die Logs prüfen.
