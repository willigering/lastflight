# Last Flight

Endlos-Survivalspiel auf schrumpfenden Mini-Planeten: abbauen, eine modular wachsende Rakete bauen, manuell zwischen den Welten fliegen und rückwärts landen.

Reines HTML5-Canvas/CSS/JavaScript, kein Backend, keine externen Dienste. `index.html` im Browser öffnen oder per statischem Webserver ausliefern.

Steuerung: A/D oder Pfeile laufen bzw. drehen, Q Detektor, G Abbaumaschine aufstellen (halten: abbauen), E Stapel einsammeln / von Hand abbauen / tanken / versorgen, R halten Tank ausbauen, X halten Rumpf reparieren, F Start, Leertaste/W Schub, ▼/S Bremse, Esc Pause, M Karte. Touch-Tasten erscheinen automatisch.

## Welt (ab v0.28)

- Das Startgebiet („altes Sternenfeld“) entsteht wie bisher beim Laufbeginn. Darum herum wächst die Welt in Sektoren (14.000 km) endlos weiter: Jeder Sektor wird aus Startwert des Laufs + Sektorposition berechnet (`natSector`), genau einmal fertig erzeugt (`finSector`) und bleibt samt Abbauzustand im Lauf erhalten. Erzeugt wird rund um den Standort und entlang der Flugrichtung, höchstens ein Sektor pro Bild.
- Mit dem Abstand vom Start werden Sonnensysteme und Meteoriten seltener und Systeme weiter – die typischen Sprünge werden länger.
- Reichweitenmodell (`hopNeed`): Startverbrauch, Kurskorrektur (Wenden + Zielorbit), Beschleunigen, ggf. schnelle Teilstrecke mit Bremsen, Landereserve und Strombudget im Flug. Für jede Welt wird berechnet, was ein Spieler mit leeren Händen allein aus ihren Vorkommen vorbereiten kann (`prepOf`). Hat eine Etappe zu wenige machbare Weiterflugziele, entstehen deterministisch Brücken-Welten (`planBridges`); bei der Landung prüft ein Sicherheitsnetz (`ensureFromHere`), dass ein unbesuchtes Ziel erreichbar bleibt.
- Jede Welt hat einen Mindestvorrat an Eis, Metall und Zellen; Handabbau ist überall möglich.

## Debug/Test

`window.LF` bietet u. a. `G`, `step`, `manual`, `newGame(seed)`, `tryLaunch`, `placeRig`, `hopNeed`, `reachFor`, `prepOf`, `natSector`, `finSector`, `routeTargets`, `predictCourse`, `onCourse`, `ensureFromHere`.
