## 29.12.2026: Anmelden und Netzausfall ohne Datenverlust
- Erstes Anmelden mit Code fragt nach, wenn auf dem Gerät schon eigene Daten liegen; dann wird zusammengeführt. Warum: sie wurden still ersetzt.
- Bricht beim ersten Erstellen das Netz weg, bleiben die Daten als ungesendet gemerkt. Warum: Abmelden konnte sie löschen.
- Geprüft in headless Chrome mit nachgebauter Datenbank und erfundenen Daten. Nicht geprüft: iPhone.

## 29.12.2026: Design-Runde (v17)
- Start zeigt oben „x Sachen offen“ mit Namen, sonst „Alles festgehalten“ mit gezeichnetem Haken; beim Abhaken fliegt ein Punkt dorthin. Warum: Offenes sofort sehen, Geschafftes feiern.
- Bunte Kartenkanten weg, das Schild sagt es in Worten. Warum: ruhiger und auch ohne Farbe verständlich.
- Speichern zeigt Ring und Haken; leere Ideen führen zu den Vorlagen; Themen laufen am Rand weich aus. `feinschliff.js` und Link-Vorschau eingebaut. Gleich in Anouk-App.
- Geprüft am Mac (390 px, hell und dunkel, erfundene Daten, ohne Netz). Nicht geprüft: iPhone, angemeldet mit echten Daten.

## 25.12.2026: Optik-Prüfrunde (v15)
- Untere Leiste passt wieder in die Handybreite. Warum: sechs Knöpfe waren zusammen breiter als der Schirm, „Start“ und „Mehr“ standen am Rand über.
- Kalender-Legende bricht nur noch zwischen den Einträgen um. Warum: Farbpunkt und Wort standen in verschiedenen Zeilen.
- Geprüft am Mac in Handybreite mit nachgebauter Statusleiste, ohne Netz. Nicht geprüft: iPhone, angemeldet mit echten Daten.

## 24.12.2026 nachts: Fehlerbehebung (v13)
- Seite „Essen“ stürzt ab 4 Jahren nicht mehr ab, Honig-Warnung auch klein geschrieben, Hinweis bei fehlender Menge, Frist-Warnung trotz verpasstem Vormonat, Meldung bei vollem Speicher. Warum: Absturz und stille Verluste. Gleich in Anouk-App.
- Geprüft am Mac mit erfundenen Daten. Nicht geprüft: iPhone, angemeldet mit echten Daten.

## 22.12.2026 abends: Lebender Hintergrund
- Neu: `szene.js` (gemeinsamer Baustein aus `_gemeinsam`), Motiv: Luftballons. Warum: Julius wollte alle Apps und Websites schöner, mit Animation im Hintergrund; jede soll ein eigenes, passendes Motiv haben.
- 30 Bilder pro Sekunde, Pause beim Scrollen und im Hintergrund, Standbild bei „Bewegung reduzieren“. Warum: Akku und Lesbarkeit.
- Geprüft am Mac (headless, hell und dunkel, erfundene Daten). Nicht geprüft: iPhone, Akkuverbrauch, angemeldete Ansicht mit echten Daten.

