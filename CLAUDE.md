# Lunar Clean – Arbeitsweise

Deutsches First-Person-Browserspiel (three.js r128, ohne Build-Schritt). Live: https://ericgerandi-hub.github.io/Lunar-Clean-/
Spielplan (alle Entscheidungen des Nutzers): https://claude.ai/artifact/FeVhH9CZQZ79H8XFbVctzt

## Dateien
- `index.html` – Seite, komplettes CSS, HUD und Menüs (HTML).
- `lib/three.min.js` – three.js r128 (global `THREE`).
- `js/` – alles hängt am globalen `LC`. Ladereihenfolge steht unten in `index.html`.
  - `lc-util.js` Zufall, Rauschen, Text-Texturen
  - `lc-world.js` Gelände (`heightAt`), Krater, Boden-Shader (Staub/sauber/Glitzer), Himmel, Erde, Sonne, Felsen, Licht
  - `lc-dust.js` Staubkarten je Krater, 1024² (`suck`, `percentOf`, Speichern als Lauflängen-Kodierung)
  - `lc-base.js` Wrack, Staublager, Werkstatt, Landeplatz, Lampen; `colliders`, `points` (Benutzen mit E)
  - `lc-player.js` Laufen, Springen, Jetpack, Kollision
  - `lc-vacuum.js` Handwerkzeuge (Löffel, Schaufel, Sauger, XL) als Modelle in eigener Szene, Schaufeln/Saugen, Partikel, Zielring
  - `lc-sacks.js` Staubsäcke (Taste G füllen und werfen, E aufheben, max. 2 tragen)
  - `lc-buggy.js` Mondbuggy (fahren, Saugkopf, 1.500 kg Laderaum, Schlauch für den Handsauger) und Fahrzeug-Entladestation
  - `lc-robots.js` Putzroboter (`UP.robot`, bis 4): suchen den nächsten Staub (`D.nearest`), saugen, liefern selbst ab; E einpacken, R absetzen
  - `lc-glider.js` Schwebegleiter (fliegen, Saugrüssel, Laderaum, Mitflieger)
  - `lc-build.js` Bauen mit dem Bau-Hammer (Glasröhre mit Einwurf, Lichtmast, Signalbake)
  - `lc-post.js` HDR, Bloom, Filmkurve (fällt ohne Float-Texturen auf direktes Zeichnen zurück)
  - `lc-audio.js` alle Töne und Musik live erzeugt (keine Audiodateien)
  - `lc-map.js` Minimap (dreht mit), große Karte (Taste M; Maus: verschieben, zoomen, Markierungen), Kanten-Monitore im Buggy
  - `lc-avatar.js` Astronauten-Figur und Emotes (X, dann Zahl); auch für Mitspieler gedacht
  - `lc-globe.js` ganzer Mond als Kugel (zweimal M) und Weltraum-Szene fürs Intro
  - `lc-cutscene.js` Intro (Anflug, Absturz, Blackout, Aufwachen), überspringbar
  - `lc-ui.js` HUD, Werkstatt-Fenster
  - `lc-net.js` Verbindung zwischen den Browsern (PeerJS 1.5.4 von unpkg, Stern-Form; `?net=bc` = BroadcastChannel zum Testen ohne Internet)
  - `lc-mp.js` Mehrspieler: Protokoll, Mitspieler-Figuren, gemeinsamer Buggy, Säcke, Kasse
  - `lc-main.js` Spielstand, Upgrades (`UP`), Preise, Ziele (`GOALS`), Hauptschleife, Speichern

## Nach JEDER Änderung
1. In `js/lc-main.js` `VERSION` hochzählen und in `index.html` bei allen `?v=` dieselbe Nummer eintragen (Browser-Cache).
2. Commit und Push auf `main`. GitHub Pages veröffentlicht automatisch (Branch `main`, Ordner `/`).
3. Dem Nutzer am Ende die neue Version (steht im Hauptmenü unten rechts) und den Spiel-Link mitschicken:
   https://ericgerandi-hub.github.io/Lunar-Clean-/ – und sagen: Seite mit Strg+F5 neu laden.

## Hinweise
- Alles, was der Nutzer sieht, auf Deutsch. Keine ZIP-Dateien schicken, außer er fragt danach.
- Der Nutzer will „richtig gute Grafik“: Änderungen immer mit echten Bildern prüfen.
- Testen: `python3 -m http.server` im Repo, Seite mit `?test=1` öffnen (keine Zeiger-Sperre nötig).
  `LC.debug` hilft: `tp(x, z, yaw, pitch)`, `fire(true)`, `sim(sekunden, fn)`, `money(n)`, `interact()`, `buy(id)`, `info()`.
  Chromium mit `--use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader` macht echte Bilder (langsam, aber korrekt).
- Farben im Boden-Shader sind linear; Helligkeit regeln über `P.exposure` (lc-post.js) und die Sonne (lc-world.js).
- Gelände ändern = `heightAt` ändern; Gitter, Spieler, Zielring und Felsen lesen alle daraus.
- Mehrspieler (seit 0.6.0, bis 4 Spieler, Raum-Code): der Gastgeber besitzt Staubkarte, Geld, Upgrades, Säcke, Buggy und Sektor (gemeinsame Kasse).
  Gäste melden Putz-Bewegungen (`D.suck` ist in lc-mp.js umhüllt), Geld/Ladung als Differenzen (`d`), Käufe/Säcke/Buggy als Anfragen; der Gastgeber schickt 4-mal pro Sekunde `w` (Kasse, Buggy)
  und alle 50 s die ganze Staubkarte. Gäste speichern nie (`MP.guest`/`MP.wasGuest`), nur der Gastgeber fährt durch den Tunnel (alle kommen mit).
  Neues im Spiel deshalb immer so bauen: Zustand in `LC.G`, Staub nur über `LC.Dust.suck`, und in `mpctx` (lc-main.js) bzw. lc-mp.js mit abgleichen.
  Test mit zwei Seiten: Skript `mp.js` (Playwright, `?test=1&net=bc&room=TEST`, `LC.debug.MP.openAs/join`). Echte PeerJS-Verbindung geht in der Sandbox nicht.
- Wunsch des Nutzers: viele verschiedene Putz-Werkzeuge, die man nacheinander kauft (nicht nur einen Sauger upgraden);
  große Fahrzeuge kommen spät und haben eine eigene Entladestation. Werkzeug-Daten: `TOOLS` und `UP` in `lc-main.js`.
- Die Schattenkarte der Sonne steht still (`shadowMap.autoUpdate = false`); bewegte Dinge brauchen `shadowFrames = 2` oder einen eigenen weichen Schatten (Buggy).
- Zustände in `lc-main.js`: menu, cut (Intro), play, map, globe, shop, pause, wait. Tasten: Shift und C schalten um (Sprint/Hocke),
  C in der Luft mit Jetpack = sinken. Neue Ziele am Anfang verschieben `G.stage`: beim Laden über `gv` anpassen.
- Jedes freigeschaltete Teil bekommt eine kleine Anleitung: `help: [...]` am Eintrag in `UP` (Fenster nach dem Kauf, später über „Wie funktioniert das?“).
- Sektor gilt erst ab `DONE_AT` (Anzeige 100 %) als fertig; bis dahin leuchten Reste orange (`uHint`). Unter Bauten liegt kein Staub (`D.clearArea`), der Boden ist dort eben (`W.addFlat`).
- Rest-Finder: ab 98 % (`REST_AT`) zeigen Pfeile, Lichtsäulen und Ringe auf der Karte die letzten Staubflecken (`D.rests`, `updateRests` in lc-main.js, `LC.Map.rests`).
- GANZER MOND (seit 0.18.0, Schritt 1 von mehreren): `W.P` = 24576 m Umfang, die Welt wiederholt sich (`W.wrap`, `W.dx`, `W.dist`).
  `W.openH(x,z)` erzeugt das Gelände überall: gekacheltes fbm (Frequenz `LF(n) = n/W.P`, Periode `n` – nur so bleibt die Naht unsichtbar) plus `craterField` (drei Raster `CF`).
  Die zwei von Hand gebauten Krater liegen als `HOME` darin und werden über `in`/`out` eingeblendet (Gewichte zuerst bestimmen, sonst überschreiben sie sich).
  Statt Sektor-Grenzen jetzt Erkundungs-Lizenzen: `W.LIC` (Radien um die Basis), `W.lic`, `W.limitR`, `W.setLic(i)`; `W.inside`/`W.clamp` sind ein Kreis um (0,0).
  NOCH OFFEN: Gelände-Kacheln, die dem Spieler folgen (derzeit decken nur die zwei alten Gitter das Gebiet ab), Staubkacheln, Lizenzen in der Werkstatt, Standort auf der Kugel, Spielstände/Mehrspieler.
- OFFENE WELT (seit 0.9.0): beide Krater liegen in EINEM Gelände, alles in Welt-Koordinaten. Mittelpunkte `W.C[1] = (0,0)`, `W.C[2] = (60,-260)`;
  dazwischen der Pass `W.PASS` (Schlucht, `a` → `b`, halbe Breite `w`). `W.heightAt` mischt die zwei Krater (`secH`) und schneidet den Pass ein.
  `W.secAt(x,z)` / `W.side(x,z)`: Trennlinie zwischen den Kratern. `W.inside` / `W.clamp(p, rand)`: erlaubtes Gebiet (Krater 1, und wenn `W.open`: Pass + Krater 2).
  Zwei Gelände-Gitter (`W.terrains[n]`, Uniforms `W.tu[n]`), jedes zeichnet nur seine Seite der Trennlinie (discard im Shader). Zwei Staubkarten `D.maps[n]`
  (immer beide aktiv; `D.suck/clearArea/nearest/rests` nehmen Welt-Koordinaten, `D.serialize(n)`, `D.deserialize(n, str)`, `D.percentOf(n)`).
  „Aktueller Sektor“ (`W.sec`, `G.sec`) = der Krater, in dem der Spieler steht (`setSec` in lc-main.js; steuert Anzeige, Karte, Wegweiser, Sonnenschatten).
  Die Karte zeigt den aktuellen Krater (lc-map.js: `OX/OZ`). Das Upgrade `tunnel` heißt jetzt „Pass nach Sektor 2“ und öffnet das Tor (`B.setGate`, `openPass`).
  Alte Spielstände (`gv` < 3) werden beim Laden verschoben (Sektor-2-Koordinaten + `W.C[2]`). Krater-Listen, Flächen (`W.addFlat(…, n)`) sind relativ zum Krater.
- Putzroboter (seit 0.7.0): frei ab Sektor 1 blitzblank (`cond: 'sectorDone'`), arbeiten überall (Abgabe am Lager des Kraters, in dem sie stehen); im Mehrspieler rechnet sie der Gastgeber (`RB.net/netApply` in `w`), nur er packt sie ein.
- Staub ist eine sichtbare Schicht: der Boden-Shader hebt staubige Stellen um `uThick` (0,24 m) an. Start-Animation: `#loading` in index.html (reines CSS).
- Mitfahren im Buggy (Mehrspieler): `riding` in lc-main.js, Merker 16 im Spieler-Zustand.
  Seit 0.16.0 bedient der Beifahrer einen ausfahrbaren **Saugarm** am Mast vorn rechts (`ARM_B` in lc-buggy.js): `BG.setArm(dt, an, zielPunkt, staerke)` dreht ihn (Euler 'YXZ', lokales +Z zeigt zum Ziel)
  und schiebt das Teleskopstueck aus; `BG.armNozzle` = Weltposition der Duese, `BG.ARM_REACH` = 11 m. In lc-main.js: `vcfg.offhand` (Handmodell aus, Saugen laeuft weiter, Flag in lc-vacuum.js),
  `vcfg.nozzle` lenkt die Partikel zur Duese, `vcfg.reach = BG.ARM_REACH`. Mehrspieler: `ctx.armState()` schickt `[x,y,z,staerke]` im Feld `a` der `p`-Nachricht, andere treiben den Arm in `MP.update`.
- Ruckeln beim Mitfahren (behoben in 0.16.0): zwei Ursachen. 1) `BG.remote`/`GD.remote` rechnen zwischen zwei Netz-Meldungen mit Kurs und Tempo weiter (Koppelnavigation), statt nur zum alten Ziel zu lerpen.
  2) Die Kamera wurde gesetzt, bevor sich das Fahrzeug im selben Bild bewegte -> `camRefresh` in lc-main.js zieht sie am Ende von `update()` nach; der Beifahrer sitzt jetzt ueber `BG.seatEye` direkt im Buggy.
- Schwebegleiter (seit 0.10.0, `lc-glider.js`, `UP.glider`): Leertaste/C hoch/runter, Saugrüssel unter `SUCK_ALT` (Stärke `GD.pull()`), Laderaum, Entladen auf Landeplatz/Station. Mitflieger: `riding === 'glider'`.
  Höchstgeschwindigkeit `GD.TOP` (34 m/s seit 0.15.0; begrenzt wird in der Praxis durch Schub/Luftwiderstand in `GD.drive`).
  Mehrspieler wie beim Buggy: `MP.gdrv`, Nachrichten `gin`/`gout`, Lage im Feld `g` der Spieler- und `w`-Nachricht, Merker 32 (fliegt) / 64 (fliegt mit).
- Mitflieger im Gleiter (seit 0.17.0): statt Handgerät ein **Saugschlauch** (`GD.setHose(dt, an, ziel, staerke)` in lc-glider.js, 9 Segmente auf einer Bézier mit Durchhang, `GD.hoseNozzle` für `vcfg.nozzle`),
  dazu **Sprengladungen** auf Taste Q (`GD.dropCharge`, `GD.updateCharges(dt, blast)`; `blast()` in lc-main.js raeumt `GD.CHARGE_R` 7,5 m frei und zahlt `BLAST_KEEP` 70 % des Werts sofort aus, Abklingzeit `GD.CHARGE_CD`).
  Kamera des Mitfliegers über `GD.seatEye(1, out)`, Außenansicht (V) wie beim Buggy.
- 3D-Mond folgt der Tageszeit (seit 0.17.0): `GL.setSun()` in lc-globe.js dreht die Sonne der Kugel in den Tangentenraum des Markers (Ost/Oben/Nord aus `GL.dirs[GL.cur]`) und dimmt Licht und Ambiente mit `W.sunK`.
  Achtung beim Testen: im Film-Modus wird immer die Bodenszene gezeichnet, der Globus nur im normalen Renderpfad.
- Spielstände (seit 0.11.0): 3 Plätze, `slotKey(n)` (Platz 1 = alter Schlüssel), aktiver Platz in `S.slot`, Auswahl-Fenster `#slots` (`openSlots`), `meta` im Spielstand für die Übersicht.
- Tag/Nacht und Mondsturm (seit 0.12.0): `G.clock` (0..1, 0,25 = Mittag), `DAY_LEN` 960 s, `W.setTime` stellt `W.SUN_DIR` (wird überall mitbenutzt), Licht und Schatten; `W.sunK` = Helligkeit. Sturm: `G.stormLeft/stormNext`, `W.setStorm` (Nebel + Staubwand vor dem Himmel). `updateSky` in lc-main.js; im Mehrspieler gibt der Gastgeber Uhr und Sturm vor (`ph`, `st`).
- Bau-Hammer (seit 0.12.0, `lc-build.js`, `UP.hammer`, Taste B): `BD.TYPES` (tube, lamp, beacon), Freischaltungen in `G.bunlock`, Bauten in `BD.list` (gespeichert als `builds`). Glasröhre: Einwurf-Punkt `intake`, `BD.deposit`, Staub kommt über `tubeArrive` als Geld an. Mehrspieler: Gäste schicken `bld`, der Gastgeber führt `buildDo` aus und verteilt die Liste (`bl`, `bu`).
- Roboter-Zonen (seit 0.13.0): nachts (`W.sunK < 0.3`) arbeiten Roboter nur, wenn ihr Absetzpunkt (`r.ax/az`) im Kreis eines Lichtmasts liegt (`BD.LAMP_R`), und dann nur im Licht; liegt er im Kreis einer Signalbake (`BD.BEACON_R`), putzen sie nur dort (`D.nearest(…, only)`). Kreise als Ringe am Boden und auf der Karte. Staubpresse (`press`, seit 0.13.1 ohne Auszahlung): presst mit `PRESS_RATE` kg/s zu Ballen (`BD.BALE` 100 kg) in `b.out`, `BD.ready(b)` = fertige Rohmenge, `BD.takeBales(b, kg)`; beim Mitnehmen wird mit `PRESS_BONUS` (1,5-fach) aufgewertet, verkauft wird am Staublager/an der Station oder über eine Glasröhre. Mehrspieler: Presse und Röhre gehören dem Gastgeber – Gastanfragen `bld` mit `a:'dep'`/`a:'take'` (Helfer `bDeposit`/`bTake` in lc-main.js), Mengen reisen im Feld `bl` (`BD.save()`).
- Buggy-Kabine (seit 0.14.0): geschlossene Druckkabine in `lc-buggy.js` (Maße `Z0/Z1/HW/FY/RY` im `build()`), Glas = `mGlass` (`FrontSide`, `opacity` 0,11, `depthWrite:false` – von innen klare Sicht, von außen eine Scheibe; seit 0.15.0 große Fenster und dünne Säulen),
  Innenlicht `cabinL` (PointLight, an wenn jemand drin sitzt). Höchstgeschwindigkeit `BG.TOP` (18 m/s), bei hohem Tempo weniger Lenkeinschlag.
  Der Beifahrer sitzt bei `BG.pos.y + 0.32` (lc-main.js) bzw. `+ 0.48` für Mitspieler-Figuren (lc-mp.js) – sonst steckt der Kopf im Dach.
- Außenansicht (seit 0.14.0): Taste V, `outView` in lc-main.js, gemeinsamer Helfer `LC.chase(cam, pos, yaw, pitch, dist, lookUp)` in lc-world.js.
  Gilt für Buggy (`BG.applyCamera(cam, outside)`), Gleiter (`GD.applyCamera(cam, outside)`) und zu Fuß (eigene Figur über `AV.walk`); Handwerkzeug wird dann nicht gezeichnet.
- MAUSEMPFINDLICHKEIT (neu geeicht in 0.19.1): Grundwert `LC.SENS` in lc-util.js (Bogenmaß je Mauspunkt bei Regler 1,0), benutzt von lc-player, lc-buggy und lc-glider – nur dort ändern.
  Vorher 0,0022 mit Regler 0,3–2,5: der KLEINSTE Wert entsprach 30 cm je 360° (bei 800 DPI), der Standard 9 cm – viel zu schnell.
  Jetzt 0,0009 mit Regler 0,1–3,0, Standard 0,5: 0,1 = 222 cm, 0,5 = 44 cm, 1,0 = 22 cm, 3,0 = 7 cm je 360°. Der Wert steht als Zahl neben dem Regler (`sens-val`).
  Alte Spielstände werden über `S.sv` einmalig auf 0,5 gesetzt, weil die alten Zahlen auf der neuen Skala etwas anderes bedeuten.
- "ICH DREHE MICH WEITER, OHNE DIE MAUS ZU BEWEGEN" (Nutzer, 7.12.26) ist KEIN Drift im Code: nachgeprueft, es gibt keine Stelle, die yaw/pitch
  fortschreibt, `PL.mdx` wird in jedem Pfad genullt, und die Glaettung war zu dem Zeitpunkt live schon raus. Es ist VERZOEGERUNG:
  bei 20 fps liegen rund 150 ms zwischen Handbewegung und Bild. Einzige Abhilfe ist eine hoehere Bildrate.
  Darum zielt `autoRes` im Schulmodus seit 0.21.0 auf 30-46 fps statt 20-32 und regelt alle 0,8 s statt 1,5 s nach.
  Neue Einstellung `S.ziel` ('fluessig' | 'scharf', Auswahlfeld `set-ziel`): gemessen 33,5 fps bei 0,28 gegen 26,4 fps bei 0,32 Aufloesung.
- DER BODEN-SHADER WAR ALLES (gemessen 14.12.26, Schulmodus, Horizont, SwiftShader). Bei 256x144 Bildpunkten:
  normal 35,8 fps - ohne Himmel 33,8 - Boden mit einfachstem Material 59,3 - leere Szene 60,3.
  Himmel, Dreiecke und Zeichenaufrufe kosten also NICHTS; es war allein der Boden. Bei 576x324:
  Phong + Normal-Map (alt) 15,6 fps | Phong OHNE Normal-Map 17,4 | Basic + eigene Sonne (jetzt) 24,2.
  Also war NICHT die Normal-Map der Hauptposten (nur 1,8 fps), sondern die LICHTER-SCHLEIFE von three.js.
  Darum seit 0.22.0: Schul-Boden = MeshBasicMaterial, Beleuchtung von Hand (ein dot gegen W.SUN_DIR,
  Uniformen uSun/uSunC/uAmb in W.gu, gepflegt in W.setTime). Mit Aufloesungsregelung gemessen:
  vorher 37,5 fps bei 409x230, jetzt 41,4 fps bei 614x345 - gleiche Fluessigkeit bei 2,25-mal so vielen Bildpunkten.
- LICHTER IM SCHUL-BODEN: weil der eigene Shader die three.js-Lichter nicht kennt, sucht `W.nahLichter(camera)`
  (lc-world.js, aus `W.update`) die vier naechsten Lampen mit Wirkung - Helmlampe, Lichtmasten, Basis, Scheinwerfer -
  und gibt sie als uLP/uLC/uLD/uLR weiter. Die Schleife im Shader haengt an `uLAny`; ueber `W.sunK > 0.62` bleibt
  sie tagsueber aus und kostet dann nichts (gemessen: Nacht 25,0 fps gegen Tag 24,6 - kein Unterschied).
  Neue Lampenarten brauchen nichts: sie werden per `scene.traverse` gefunden (alle 20 Bilder neu eingesammelt).
- KOERNUNG OHNE ABLEITUNGEN: `perturbNormal2Arb` braucht dFdx/dFdy und zwingt den Software-Rasterisierer zu
  2x2-Bloecken. Im Schulmodus wird die Normal-Map stattdessen direkt auf die Normale addiert
  (`normalize(vNrm + vec3(bmp.x, 0.0, bmp.y) * ...)`) - der Boden liegt fast waagerecht, das reicht optisch.
  Die Koernung fuer die Farbe kommt aus DERSELBEN Abfrage (`bmp.x`), nicht aus einer zweiten Rausch-Textur.
- DIREKTES ZEICHNEN WAR 1,67-MAL ZU DUNKEL (behoben 0.22.0): der Nachbearbeitungs-Shader rechnet
  `aces(c * exposure / 0.6)`, `P.plan` stellte beim direkten Weg aber nur `exposure` ein. Betraf den Schulmodus
  UND den Notfallweg ohne Float-Texturen. Jetzt `P.exposure / 0.6` - zu Hause (mit Nachbearbeitung) aendert sich nichts,
  nachgemessen: groesste Abweichung 3 von 255.
- WORAN ES WIRKLICH HAENGT (gemessen 7.12.26, Blickrichtung im Schulmodus): Himmel 59 fps, nach oben 49, auf den Boden 29, HORIZONT 23.
  Der Horizont ist der schlimmste Fall, weil dort die gestreckten Fernringe dasselbe Pixel immer wieder fuellen. Shader und Dreiecke sind es NICHT
  (Normal-Map weglassen brachte 3 %). Was half: kein `discard` im Schulmodus (schaltet die fruehe Tiefenpruefung wieder an) und nur das Gitter des
  Kraters zeichnen, in dem man steht (`W.showOnly(n)` aus `setSec`) – zusammen 14,6 auf 16,4 fps, mit der neuen Aufloesungsregelung dann 23.
- MAUS-GLAETTUNG WIEDER RAUS (war 0.20.0, raus in 0.20.1): bei 3 Bildern/s drehte die Ansicht ueber eine Sekunde weiter, nachdem der Nutzer die Maus
  laengst abgesetzt hatte. Der Nutzer beschrieb das als "man dreht sich nach unten statt nach unten zu schauen". Nicht wieder einbauen.
  Die Kamera selbst ist nachgemessen in Ordnung: Ordnung 'YXZ', Verkippung 0 Grad bei jedem Pitch, Blickhoehe = Pitch.
- Namenserkennung allein reicht NICHT: eine eingebaute Intel-Grafik meldet sich nicht als Software, ist aber zu langsam. Darum misst das Spiel
  seit 0.20.1 die ersten 2,5 Sekunden und schaltet unter 15 fps auf Schulmodus – und haengt dabei `schule=1` an die ADRESSE, weil Schul-PCs die
  gespeicherten Einstellungen beim Abmelden oft loeschen.
- GRAFIK WIRD JETZT SELBST ERKANNT (seit 0.20.0): `grafikName()` in lc-main.js liest `WEBGL_debug_renderer_info` aus. Meldet sich die Karte als
  swiftshader/llvmpipe/basic render/software oder fehlt WebGL 2, wird `S.gfx = 'schule'` gesetzt – VOR `W.build`, also ohne Neuladen.
  `S.auto` (Standard true) schaltet das ab, sobald der Nutzer die Stufe selbst waehlt oder `?schule=1` / `?gfx=<stufe>` im Link steht.
- MAUS BEI NIEDRIGER BILDRATE (seit 0.20.0): `mausSchritt(dt)` in lc-main.js, aufgerufen in `frame()` mit der ECHTEN Bildzeit (nicht der des Teilschritts!).
  Ueber 20 Bildern/s ist k = 1, also nichts veraendert; darunter wird der Ruck auf mehrere Bilder verteilt
  (gemessen, von 300 Mauspunkten: 60 fps → 300/0/0, 5 fps → 180/72/29/12, 3 fps → 152/76/38/19).
- TEILSCHRITTE (seit 0.20.0): `frame()` teilt `dt` erst ab 0,09 s und hoechstens dreimal. Frueher war `dt` auf 0,05 gedeckelt → bei 5 Bildern/s lief
  das Spiel in Zeitlupe. ACHTUNG: zu frueh oder zu oft teilen erzeugt eine Rueckkopplung (mehr Rechnen → weniger Bilder → noch mehr Teilen);
  mit `Math.ceil(dt/0.05)` und 6 Schritten fiel die Bildrate messbar von 21 auf 16.
- Die Aufloesungsregelung (`autoRes`) braucht eine ERREICHBARE obere Schwelle, sonst klebt sie am unteren Anschlag: jetzt Band 20–32 fps, Bereich 0,3–0,9.
- WICHTIG beim Messen: die Sandbox bekommt bei jedem Neustart andere Rechenleistung. Zahlen aus verschiedenen Sitzungen NICHT vergleichen,
  immer beide Stufen direkt nacheinander messen (`?gfx=mittel` gegen `?gfx=schule`). Am 7.12.26 gemessen: 0,9 fps gegen 18,2 fps.
- SCHULMODUS (seit 0.19.0, für Rechner ohne Grafikkarte): `S.gfx === 'schule'`, per Link `?schule=1` oder in den Einstellungen; Umschalten lädt die Seite neu (Gelände und Shader werden neu gebaut).
  Gemessen in der Sandbox (SwiftShader, 1280×720): 1,15 FPS normal → rund 25 FPS. Der Engpass ist die Füllrate, NICHT Rechnen oder Dreiecke
  (Profiler: `LC.prof = {rechnen:0,zeichnen:0,n:0}` im Testmodus → beides nur 0,8 ms/Bild). Darum regelt `autoRes` in lc-main.js die Auflösung
  selbst auf ~30 FPS ein (`autoPx` 0,22–0,8; `?px=0.35` setzt sie fest zum Messen).
  Weiteres im Schulmodus: kein Post (P.plan/`P.want`), keine Schatten, `W.low` → grobes Geländegitter (fein nur ±48 m), Phong statt Standard,
  einfacher Boden-Shader, 1100 statt 5200 Sterne, Gelände mit Frustum-Culling.
  ZWEI FALLEN, die beide erst nach Stunden auffielen: (1) `renderer.shadowMap.enabled`, `toneMapping` und `outputEncoding` müssen VOR dem Bauen der Szene
  gesetzt sein – three.js backt das in jeden Shader; danach gesetzt bleibt das Bild fast schwarz. (2) Der vereinfachte `map_fragment`-Block muss
  `lcP`, `lcGlit` und `lcCamD` weiterhin definieren, sonst kompiliert der spätere `emissivemap_fragment`-Block nicht und das Gelände verschwindet ganz
  (Shader-Fehler landen in der Konsole, nicht als Ausnahme – im Test `page.on('console')` mitlesen).
- Trailer: Film-Modus `LC.debug.film` / `LC.debug.step(dt)` (nur `?test=1`); Szenen und Skripte lagen im Scratchpad (nicht im Repo). Rechnen in der Sandbox ist sehr langsam (Software-Grafik).
- Reihenfolge, die der Nutzer will: (Mehrspieler und Putzroboter sind fertig,) Automatisierung (Luftkanäle, Staubpresse, Drohnen), Rakete als echtes Ziel, eigene Gebäude an der Basis bauen.
- Noch nicht gebaut (siehe Spielplan): Gleiter, Raumschiff, Luftkanäle, Staubpresse, Drohnen,
  Händler mit schwankenden Preisen, Hangar/Garage/Solarpark, Rakete als Spielziel, Handy-Steuerung.
