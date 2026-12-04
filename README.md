# Last Flight

Endlos-Survivalspiel auf schrumpfenden Mini-Planeten: abbauen, eine modular wachsende Rakete bauen, manuell zwischen den Welten fliegen und rückwärts landen.

Reines HTML5-Canvas/CSS/JavaScript, kein Backend, keine externen Dienste. `index.html` im Browser öffnen oder per statischem Webserver ausliefern.

Steuerung: A/D oder Pfeile laufen bzw. drehen, Leertaste springen (am Boden; im Flug Schub, im Dialog bestätigen), Q Detektor, G Abbaumaschine aufstellen (halten: abbauen), E von Hand abbauen / tanken / versorgen / Antwort bestätigen (Stapel werden beim Hinlaufen automatisch eingesammelt), ↑/↓ bzw. W/S und 1–3 Antwort wählen, R halten Tank ausbauen, X halten Rumpf reparieren, F Start, Leertaste/W Schub, ▼/S Bremse, Esc Pause, M Übersicht (nur im Flug). Touch-Tasten erscheinen automatisch.

## Welt (ab v0.28)

- Das Startgebiet („altes Sternenfeld“) entsteht wie bisher beim Laufbeginn. Darum herum wächst die Welt in Sektoren (14.000 km) endlos weiter: Jeder Sektor wird aus Startwert des Laufs + Sektorposition berechnet (`natSector`), genau einmal fertig erzeugt (`finSector`) und bleibt samt Abbauzustand im Lauf erhalten. Erzeugt wird rund um den Standort und entlang der Flugrichtung, höchstens ein Sektor pro Bild.
- Mit dem Abstand vom Start werden Sonnensysteme und Meteoriten seltener und Systeme weiter – die typischen Sprünge werden länger.
- Reichweitenmodell (`hopNeed`): Startverbrauch, Kurskorrektur (Wenden + Zielorbit), Beschleunigen, ggf. schnelle Teilstrecke mit Bremsen, Landereserve und Strombudget im Flug. Für jede Welt wird berechnet, was ein Spieler mit leeren Händen allein aus ihren Vorkommen vorbereiten kann (`prepOf`). Hat eine Etappe zu wenige machbare Weiterflugziele, entstehen deterministisch Brücken-Welten (`planBridges`); bei der Landung prüft ein Sicherheitsnetz (`ensureFromHere`), dass ein unbesuchtes Ziel erreichbar bleibt.
- Jede Welt hat einen Mindestvorrat an Eis, Metall und Uran; Handabbau ist überall möglich.

## v0.29

- **Solar-Ausleger** (Werkstatt, ersetzt die Solarzellen-Hülle, interner Schlüssel `sail`): lädt im Flug `solarGain()` = 2,2/s · min(1, (Kern·1,1 + 1.400)/Abstand), sanft auslaufend bis 9.000 km von der nächsten Sonne, danach 0. Der Flugverbrauch 0,5/s gilt immer.
- Reichweitenmodell: `hopNeed(D, r, solarE)` rechnet die Solarladung nur ein, wenn sie übergeben wird. Die Weltgenerierung übergibt nie Solarladung (Garantie unverändert, Rechnung ohne Ausleger). Der Bodenhinweis rechnet mit Ausleger pro Ziel die Ladung entlang der geraden Strecke (`routeSolarE`, konservativ bei Tempo 165 und 80 %), höchstens 100 Strom. Die Reichweitenanzeige an der Rakete bleibt ohne Sonnennähe (Deckelung ~19.600 km) und nennt die Ausnahme.
- **Rückmeldung** für jede Ressourcengewinnung: `gain(art, n, pos)` (Popup, Zähler-Aufleuchten, Ton, in Spielzeit gedrosselt); Dauerquellen (Tanken, Solarladung) gebündelt über `gainFlow`.
- **Adventure-Dialog** statt Dialogfenster: `talk(titel, optionen, rückruf, { pause })`; Sprechzeile über dem Astronauten, Antwortzeilen unten.

## v0.31

- Neues HUD im Sci-Fi-Stil (nur CSS, Inline-SVG und vorhandene Pixel-Icons, keine Bilddateien): Logo, Statuspanel (Rumpf/Strom/Wasser/Treibstoff, Abbau, Punkte), Navigation (Bauen, Flugbuch, Anleitung), Rohstoffleiste, Knöpfe Hilfe/Ton/Einstellungen/Menü, Missionsziele, Radar unten links (am Boden Planetenkarte), Aktionsleiste mit Kontexttitel, START-Knopf (nur bei Startbereitschaft; auf Touch-Geräten übernimmt die START-Taste).
- HUD schreibt nur bei Änderung ins DOM (`setT/setH/setC/setW`), Aktualisierung 20× pro Sekunde.
- Fundstellen-Schild (`drawDepCallout`): Panel mit Ressourcen-Icon, Restmenge und Fortschrittsbalken; wählt den ersten freien Platz, der weder Astronaut noch HUD-Panels überdeckt.
- Stapel werden beim Hinlaufen automatisch eingesammelt (Reichweite 30 um den Stapel).
- Responsiv: Desktop 1280×720 bis 1920×1080, Mobil hoch/quer; Panels verkleinern bzw. klappen zusammen, Safe-Area wird beachtet.

## v0.32

- Fähnchen: Der Detektor setzt an jeder gefundenen Lagerstätte ein dauerhaftes Fähnchen (Farbe + Rohstoff-Symbol). Bekannte Fundstellen gelten ohne Detektor (Maschine aufstellen, Handabbau). Der Detektor sucht nur noch unbekannte Vorkommen. Steht eine Maschine dort, ersetzt sie das Fähnchen; ist das Vorkommen leer, ist es ausgeblichen.
- Abbau der Maschine (G halten) als Job mit der Bauanimation rückwärts; die Maschine ist erst danach im Gepäck.
- Haufen: Brocken ploppen aus einem Schacht und stapeln sich pyramidenförmig; eigene Pixelform je Rohstoff (`PILE_SPR`). Beim Einsammeln fliegen sie zum Astronauten.
- Schwerkraft je Welt (`gravOf`, 0,3–2,5 g, Rubra 1 g, aus Größe, Typ und Startwert): Sprunghöhe und -dauer, Squash/Stretch der Figur und das Stapelverhalten (zusätzlich Schwere je Rohstoff, `RES_W`). Rein Bewegung und Optik – Start, Treibstoff und Reichweitenmodell sind unverändert.

## v0.34

- **Forschung statt Bauen** (Taste B, per Maus/Touch bedienbar): Technologien mit Stufen (`RESEARCH`, `G.research`), gelten planetenübergreifend für den ganzen Lauf. Solarpanel (−20/−35/−48/−58/−65 % Strom an Land), Generator, Trinkwasser-Generator, Uran-Aufbereitung, Bohrtechnik (×1,3…2,5), Werkstatt I–III (Schiffsteile frei, Ausbaulimit +3/+5/+7). Kosten etwa ×2 je Stufe, höhere Stufen mit Gold/Seltenen Erden. Forschung läuft kurz am Landemodul; die Anlagen erscheinen bei jeder Landung von selbst (Stufen-Punkte darüber). Forschung ist optional: Weltgenerierung und Reichweitenprüfung rechnen ohne sie.
- **Uran statt Zellen**: Anzeige, Icon (Brennstab mit Strahlungszeichen), grün leuchtende Pellets, Texte. Interner Schlüssel bleibt `cells`.
- **Weniger, weiter entfernte Welten**: Startfeld 15–19 statt 47 Körper, Sektoren mit weniger Systemen/Meteoriten, Brücken weiter draußen, höchstens 2 Welten je System im Startfeld. Flug-Stromverbrauch 0,35/s (vorher 0,5), damit längere Etappen machbar sind.
- **Weniger Vorkommen**: 3–5 je Welt (kleine Welten 3, mittlere 4), dafür ergiebiger.
- **Basisbereich frei** (`setupBase`): Landeplatz nahe der Ankunft, Vorkommen werden deterministisch aus dem Bereich von Rakete, Landemodul und Anlagen geschoben.

## v0.35

- Langsamer Auszoom bis ins Hauptmenü bei allen Enden im freien All: im All verloren (Tank oder Strom leer), in der Sonne verglüht (nach der Explosion), vom Schwarzen Loch zerrissen, Rumpfbruch im Meteoritenhagel. Trümmer und Glut klingen dabei ab. Enden an oder auf Planeten (Absturz, Stranden, Strom am Boden leer) bleiben ohne Auszoom.

## v0.36

- **Startfeuer und Rauch** aus der Startdemo: tropfenförmige Pixel-Flamme in Schichten (orange → gelb → weiß, Kern hellblau) mit Schockdiamanten in Bodennähe, Leuchten auf Boden und Rakete, Zündblitz mit Seitendüsen, weiße Dampfwalzen entlang der Planetenkrümmung, heller Abgasstrahl und Glutfunken. Partikel sind planetenlokal (`G.fx`, Typen dust/jet/trail/ember, höchstens 180) und werden in einen niedrig aufgelösten Puffer gezeichnet und ohne Glättung hochskaliert. Schwerkraft wirkt: niedrige g = große, steigende Wolken, hohe g = flache, bodennahe. Kamera: Nahaufnahme beim Zünden, dann Übergang zur Flugkamera.
- **Spiel läuft weiter** am Boden, solange Forschung oder (im Spiel geöffnet) Flugbuch/Anleitung offen sind; Hinweis „Spiel läuft weiter“. Pause (Esc, Fensterwechsel) hält weiter an. Wird der Strom kritisch oder droht Stranden, schließt sich das Menü mit Warnung.
- **Sprungpose**: in der Luft kein Laufzyklus mehr, sondern eigene Posen (`rise` Beine angezogen, `apex`, `fall` Beine gestreckt, `land` in die Knie, `pl.pose` zum Testen). Horizontaler Schwung bleibt erhalten (`pl.jv`), A/D lenken in der Luft nur leicht; nach der Landung geht es direkt in den Laufzyklus.

## Debug/Test

`window.LF` bietet u. a. `G`, `step`, `manual`, `newGame(seed)`, `tryLaunch`, `placeRig`, `hopNeed`, `reachFor`, `prepOf`, `natSector`, `finSector`, `routeTargets`, `predictCourse`, `onCourse`, `ensureFromHere`, `solarGain`, `routeSolarE`, `gain`, `gainLog`, `talk`, `talkKey`, `talkAnswer`.
