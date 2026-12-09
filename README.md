# bohnenwerk-dashboard

Übungsprojekt aus dem Kurs **Prozessautomatisierung und KI-Integration (PKI), Track C** am Franklin Institut.
Die BohnenWerk GmbH ist eine erfundene Firma. Hier liegen keine echten Kundendaten.

## Was liegt wo?

| Datei | Wofür | Wer ändert sie? |
|---|---|---|
| `index.html` | Startseite der BohnenWerk GmbH | ich, von Hand oder mit KI |
| `dashboard.html` | Vertriebs-Dashboard mit drei Kacheln: Leads offen, Wert offen, Angebote | ich, von Hand oder mit KI |
| `daten.json` | die Zahlen für das Dashboard (Anzahl und Summe je Status) | **n8n**, automatisch nach jeder neuen Anfrage |
| `README.md` | diese Beschreibung | ich |

## Adressen

- Startseite: `https://andreaschroeder-stack.github.io/bohnenwerk-dashboard/`
- Dashboard: `https://andreaschroeder-stack.github.io/bohnenwerk-dashboard/dashboard.html`

## Wichtig

- **Dateinamen nicht ändern.** GitHub Pages braucht `index.html` klein geschrieben, das Dashboard liest `daten.json`, und n8n schreibt genau in `daten.json`.
- **Das Repository ist öffentlich.** Nie Namen, E-Mail-Adressen oder Tokens hochladen. In `daten.json` stehen nur Summen je Status.
- Nach jeder Änderung bis zu 10 Minuten warten, dann die Seite neu laden. Unter **Actions** sieht man, ob die Veröffentlichung läuft.

## So fließen die Zahlen

Formular → Google-Tabelle → n8n rechnet Summen je Status → `daten.json` im Repository → Dashboard zeigt die neuen Zahlen.
