# Übergabe: Fahrmodell, Grafik und FPS

Stand: 31.12.2026. Diese Datei richtet sich an ChatGPT (oder wer sonst am Spiel weiterarbeitet). Sie beschreibt, was in zwei Runden an „Grand Theft Eule“ geändert wurde, warum, und wie es weitergeht.

- **Runde 1 (30.12.):** Grafik, FPS und eine erste Überarbeitung der Fahrphysik.
- **Runde 2 (31.12.):** Das Fahrmodell ist komplett neu, einschließlich Sprüngen, Kamera, Reifenton und Rauch. Von der Fahrphysik aus Runde 1 ist nichts übrig.

## 1. Zuerst lesen

- **Geändert wurde nur das fertige Bundle.** Im Repo liegt kein Quellcode, nur die gebaute, minifizierte `spiel.js`. Alle Änderungen sind 171 gezielte Textersetzungen darin. Dazu kommt die neue Prüfsumme in `index.html`.
- **Ein Neubau aus dem alten Quellcode löscht alles wieder.** Wenn Du den Quellcode hast: Übertrage die Änderungen zuerst dorthin (Abschnitt 3 und Anhang), baue dann neu.
- **Shader und deutsche Bezeichner helfen beim Finden.** GLSL-Text wird beim Minifizieren kaum verändert und steht im Quellcode vermutlich fast wörtlich so wie im Feld ALT. Bei JavaScript stimmen Texte, Eigenschaftsnamen und Zahlen, aber nicht die kurzen Variablennamen. Abschnitt 5 ordnet sie zu.
- **Ausgangspunkt** ist Commit `8282fc7`, `spiel.js` mit SHA-256 `34350accd1f274975e319663a116ca16a79ed413b04fac85bfdd163f5c8f15fa`.
- **Neuer Stand:** `spiel.js` mit SHA-256 `d21a501ed63c4a776dc24d2683c9df6b37fdf2bcd9943d92d4ff1f1ca1d966ed`.

Aufträge des Nutzers, wörtlich:

- Runde 1: „Verbessere die Grafik und das Fahrzeughandling, optimiere auch für mehr FPS“, „Verbessere auch die Fahrphysik“
- Runde 2: „Überarbeite das ganze fahrmodell, mach es realistisch aber auch noch slightly arcady, Das ist kaum verändert“, „Auch wie sich das fahrzeug bei sprüngen verhält“

**Der Maßstab für das Fahren:** Runde 1 war dem Nutzer zu zahm. Gewicht, Rutschen, Bremswege und Sprünge sollen glaubhaft sein, der Wagen soll aber auf die Tasten hören und sich meist selbst fangen. Wer weiter abstimmt, sollte im Zweifel den Spielspaß mit der Tastatur über Tabellenwerte stellen.

## 2. Was der Spieler merkt

| Bereich | Vorher | Nachher |
|---|---|---|
| Bild | Waagerechte Streifen über Straße und Autos | Weg |
| Sommerhimmel | Schiefergrau | Blau mit Wolken, klarere Fernsicht |
| Nacht | Scheinwerfer überstrahlen den Boden weiß | Pflaster und Figuren im Licht erkennbar |
| Schatten | Gestaffelte Kanten, vom Rad abgelöst | Weich und anliegend |
| Reifenspuren | Leiterartige Querstriche | Durchgehend mit weichem Rand |
| Anfahren | Flamingo in 2,3 s auf 100, dann bei 158 km/h Schluss | 4,0 s, dafür 248 km/h |
| Bremsen | Flamingo steht aus 100 nach 14 m | 32,5 m, die Nase taucht ein, der Wagen federt im Stand zurück |
| Kurven | Autos kleben mit 1,9 bis 4,7 g | 0,8 bis 1,3 g je nach Wagen, der Aufbau legt sich, zu schnell schiebt er |
| Handbremse | Wagen dreht sich kaum | Echte Wende, danach mit Gas als Drift haltbar |
| Sprünge | Rampe mit 90 km/h: 1,0 s und 25 m, starre Landung, danach fast kein Tempo mehr | 1,5 s und 35 m, Nase steuerbar, tiefes Einfedern, Tempo bleibt erhalten, quer gelandet bricht er aus |
| Wagentypen | Fahren sich ähnlich | Frontantrieb schiebt, Heckantrieb kommt quer, Transporter wanken |
| Wandkontakt | Wagen klebt fest | Gleitet ab, Aufbau ruckt mit, orange Unfallfunken sind zum ersten Mal zu sehen |
| Kamera beim Fahren | Starr am Heck | Folgt der Fahrtrichtung, zeigt Einlenken, Querstehen und Landung |
| Bewegung bei 60 Hz | Abwechselnd 11 und 22 ms je Bild | Jedes Bild 16,7 ms |
| Nachladen | Aussetzer bis über 100 ms | Rechenzeit je Bild höchstens rund 20 ms im Test |
| Auflösung bei „Automatisch“ | Blieb auf 60-Hz-Monitoren nach Einbrüchen unscharf | Erholt sich |

## 3. Was im Einzelnen geändert wurde

Die Namen in Klammern sind die Einträge im Anhang.

### 3.1 Fahrmodell (`fahren`, nur Spielerwagen)

Verkehr und Polizei fahren mit ihrer eigenen, unveränderten Bewegung. Die vier Autorennen sind Zeitfahren ohne Gegner, die Duelle sind Krähenkämpfe zu Fuß.

**Aufbau.** `bB` ruft je Physikschritt `fahrSchritt` auf. Darin läuft alles in Teilschritten von rund 1/360 s:

1. Pedale, Getriebe, Belag und Hilfen aus den Tasten bestimmen.
2. Bodenhöhe unter jedem der vier Räder holen (`fahrBoden`: Gelände, Brücken, Sprungrampe).
3. Je Rad Feder, Dämpfer, Anschlagpuffer und Stabilisator, daraus die Radlast.
4. Je Rad Längs- und Querschlupf zusammen in eine Reifenkennlinie (`fahrReifen`, Scheitel bei 1). Gas und Bremse nehmen dem Reifen also Seitenkraft.
5. Antrieb über Gänge, Kupplung und Differenzial, danach Bremse mit ABS. Die Raddrehung wird implizit gerechnet und bleibt deshalb stabil.
6. Kräfte und Momente auf den Aufbau: Lage, Tempo, Gieren, Nicken, Wanken, Höhe.

**Koordinaten:** Meter, Sekunden, Radiant, Kräfte je Wagenmasse in m/s². Vorn ist `(sin a, -cos a)`, rechts `(cos a, sin a)`. Räder 0 und 1 vorn, 2 und 3 hinten, gerade Nummern links. Nicken positiv = Nase hoch, Wanken positiv = rechte Seite hoch.

**Realistisch gerechnet, arcadig geführt.** Diese Hilfen machen das Modell mit Tasten fahrbar:

- Der Wagen folgt der Drehung, die die Tasten verlangen. Kurze Tipper wirken sofort. Erst eine gehaltene Taste schlägt über die Haftungsgrenze hinaus ein, dann schiebt der Wagen.
- Beim Rutschen lenken die Vorderräder von selbst mit, große Winkel fängt die Gierhilfe ab. Die Handbremse schaltet das fast ab.
- Handbremse, danach Gas und Lenktaste: ein gewollter Drift, dessen Winkel gehalten wird. Gegenlenken, Loslassen oder Gaswegnehmen beendet ihn.
- In der Stadt unter 41 km/h gibt es 15 % mehr Seitenhaftung.
- In der Luft ist die Fallbeschleunigung mit 9,8 etwas kleiner als am Boden (11). Gas hebt die Nase, Bremse senkt sie, Lenken dreht den Wagen. Ohne Taste richtet er sich auf den Landehang aus.
- Der Wagen kippt nie um.

**Zustand am Fahrzeug `t`:** `t.fahr` (innerer Zustand), `t.rad[0..3]` mit `weg` (Einfedern in m), `last` (1 = Ruhelast), `rutsch` (1 = Haftungsgrenze), `laengs` und `boden`, dazu `t.aufprall` und `t.aufprallZeit` (letzte Landung) und `t.absprung`. `Cu(t)` setzt alles zurück. Nichts davon steht im Spielstand.

**Stellschrauben.** Alle stehen mit Kommentar im Objekt `fahrHilfe`, die Kennwerte je Wagen in der Tabelle `fahrWerte` (Reihenfolge der Spalten im Kommentar darüber):

| Wenn das stört | Dann hier drehen |
|---|---|
| Lenkung zu träge oder zu nervös | `lenkzeit`, `lenkzeitStadt`, `lenkBiss`, `folg` |
| Wagen schiebt bei gehaltener Taste zu stark | `ueberlenk`, `ueberlenkLand`, `vorlaufHalt` |
| Wagen dreht sich zu leicht oder gar nicht | `fangwinkel`, `fangkraft`, `gierruhe`, Spalte `fang` |
| Drift zu kurz oder zu lang | `driftFreiHeck`, `driftLang`, `gegenHand`, `driftwinkel` |
| Sprünge zu lang oder zu kurz | `schwereLuft`, `schwereKante` |
| Landung zu hart oder zu weich | `landZug`, `landSchwing`, Spalte `hz` |
| Aufbau wankt oder nickt zu viel | Spalte `wank`, `nickBrems`, `nickGas` |
| Haftung, Bremsweg, Beschleunigung eines Wagens | Spalten `mu`, `mx` und `P` in `fahrWerte` |

Das musst Du dabei wissen:

- **Tabellenwerte ohne Wirkung:** `acc`, `bremsen`, `grip` und `turn` in der Fahrzeugtabelle `d2` haben auf den Spielerwagen keinen Einfluss mehr. Es zählen `max`, `winkel`, `radstand`, `masse`, `w`, `l`, `h` und die Radlagen in `data.r`.
- **`mu` und `mx` sind Rechenwerte,** keine g-Werte: Der Flamingo hat `mu` 1,27 und erreicht 1,11 bis 1,14 g.
- **`fahrKenn` rechnet je Wagen nur einmal.** Änderungen an `fahrWerte`, `kippsicher`, `nickBrems`, `nickGas`, `wankZaeh` und `schwere` gelten erst nach dem Neuladen.
- **Nachmessen:** Haftung und Bremsweg hängen auch an Reifenkennlinie, Schwerpunkt und Wanken. Nach Änderungen daran `mu`, `mx` und `P` neu einstellen. Das Messprogramm in Abschnitt 8 zeigt dafür ohne Browser 0–100, Bremsweg, Querkraft, Wanken und Flugzeit aller Wagen.
- **Rampen:** Die Seite einer Sprungrampe hebt ein Rad höchstens mit `rampeHub` an und gibt kein Steigtempo weiter. Ohne diese Grenze schleuderte eine schräge Anfahrt den Wagen in 2 bis 5 % der Fälle bis 29 m hoch, je mehr Bilder je Sekunde, desto höher.

**Was sonst dazugehört:**

- **Fahrzeugdaten** (`wagen0` bis `wagen5`, `spitze_*`): höhere Spitze für die fünf erfundenen Wagen und für Sprinter, Stadtfloh und Fink. Ohne sie reicht ihnen das Zeitlimit im A-27-Rennen nicht.
- **Stöße** (`wandstoss`, `wanddelle`, `wagenstoss`): Kraft am Berührpunkt mit Hebelarm und begrenzter Wandreibung, der Aufbau nickt und wankt mit.
- **Böschungen:** Abseits der Rampen ist das Steigtempo begrenzt (`steigMax`, `steigMaxWeg`, `boeschungZug`), sonst schleudern Bahndamm und Ufer den Wagen in den Himmel. Auf Kies und Wiese hilft `steighilfe` bergauf, damit man vom Autobahndamm wieder hochkommt.
- **Schaden** (`blechschaden`, `landSchaden`, `restLeistung`): Zusammenstöße mit Wagen schaden dem Spielerwagen ein Viertel weniger, und mindestens 50 % der Motorleistung bleiben. Harte Landungen ab rund 100 km/h beschädigen den Unterboden.
- **Abstellen** (`abstellen`, Funktion `fahrAbstellen`): Der verlassene Wagen liegt mit der Neigung des Hangs statt waagerecht darin.
- **Polizei** (`festnahme`, `streifenabstand`): Wer Gas gibt, wird später festgenommen (4,8 statt 3,2 s). Über 108 km/h tauchen Streifen voraus nur noch mit mindestens 2,2 s Abstand auf.
- **Driftgeld** (`driftweg`, `driftgeld`): Bezahlt wird jetzt der zurückgelegte Weg, und am selben Ort halbiert es sich mit jedem Drift. Sonst brachte eine Minute Kreisfahren über 800 €.
- **Touch-Stick** (`touchstick`): beginnt am Rand der Totzone bei 0 statt mit einem Sprung.

### 3.1b Kamera, Ton und Rauch beim Fahren (`gefuehl`, `spuren`)

- **Kamera** (`helfer`, Funktion `fahrKamera`): folgt der Bewegungsrichtung mit Verzug statt dem Heck. In der Stadt zieht sie schneller nach und schaut bei gehaltener Lenkung um die Ecke. Beim Bremsen geht sie mit hinunter, beim Aufsetzen staucht sie kurz. Die Einstellung für weniger Bewegung schaltet Zittern, Stauchen und Horizontneigung ab.
- **Räder** (`rad-*`, `fahrRad`): stehen auf dem Boden, hängen in der Luft aus und federn einzeln ein.
- **Rauch und Staub** (`qualm*`, `fahrQualm`): je Rad nach Rutschen und Last, bei der Landung eine Wolke je Rad. Der Qualm liegt über Spuren und Schatten und läuft am Boden weich aus. Dafür wurde der gemeinsame Partikelshader geändert.
- **Ton** (`ton-*`, `fahrTon`): Vorderreifen pfeifen hell, Hinterreifen schreien tief, ABS rattert, das Fahrwerk poltert, die Landung schlägt nach Stärke.
- **Unfallfunken** (`funken-seite`): Ihr Viereck lag spiegelverkehrt und wurde nie gezeichnet.
- **Drehzahlanzeige** (`drehzahl-wert` in `tempo`): teilt durch die Höchstdrehzahl des jeweiligen Wagens aus `fahrKenn`.
- **Vibration** (`fahrVibration`), Schatten unter dem Wagen (`aufstand-*`) und die Sprungweite in der Prämie (`sprungweite`).
- **Reifenspuren** hängen jetzt am einzelnen Rad (`spur-raeder`, `spur-staerke`).

### 3.2 FPS und Ruckler (`tempo`, Runde 1)

- **Hauptschleife** (`takt`, `schleife-*`): Die Bildzeit wird auf ganze Anzeigetakte gelegt und in gleiche Physikschritte von höchstens 1/90 s zerlegt. Vorher gab es feste 1/90-s-Schritte mit Restkonto, daher das ungleichmäßige Bild. Die Physik muss deshalb für wechselnde Schrittweiten stabil bleiben.
- **Auflösungsautomatik** (`takt`, Funktion `regeln`): regelt nach der Bildzeit mit den Stufen 1 / .92 / .84 / .76 / .68 / .6 und wachsender Wartezeit nach Fehlversuchen. Bringt eine kleinere Fläche nichts, bleibt das Bild scharf.
- **Hochladen in Streifen** (`streifen*`, `boden-*`, `plan-*`, `umfeldlicht-*`, `strassenbild-*`): Große Texturen kommen in 256er Streifen über mehrere Bilder in die Grafikkarte und werden erst fertig gezeigt. Ein Selbsttest beim Start (`streifen-probe`) schaltet auf den alten Weg zurück, wenn der Browser das nicht richtig kann. Im Ortsvergleich („Umsehen“) wird alles sofort fertig geladen.
- **Häuserblöcke in kleineren Scheiben** (`block-*`, `netz-scheiben`), Fahrzeuge werden beim Laden vorgebaut (`wagen-*`), die Minikarte entsteht in vier Streifen (`karte-*`).
- **Weniger Arbeit je Bild** (`programmwahl*`, `reihenfolge`, `matrizen-*`, `verkehr-*`, `geld`, `drehzahl*`, `wuerfel-*`): Three sucht das Shaderprogramm nicht mehr für jedes Objekt neu, gezeichnet wird nach Programmart sortiert, Matrizen werden einmal je Bild berechnet.

### 3.3 Schatten (`schatten`, Runde 1)

- Die ruhende Welt liegt in einem zwischengespeicherten Tiefenblatt. Je Bild wird es kopiert (`blitFramebuffer`), dann kommen nur bewegte Objekte dazu. Neue Blätter entstehen in Scheiben über mehrere Bilder.
- Das ferne Schattenblatt entsteht ebenfalls in Scheiben und enthält geparkte, aber keine fahrenden Wagen.
- Der Shader nutzt `sampler2DShadow` mit weichem Filter: nah 4 statt 9 Zugriffe, fern 1 statt 4.
- Tiefe mit 16 statt 32 Bit, kleinere Abstände gegen abgelöste Schatten.

### 3.4 Bild (`bild`, Runde 1)

- **Streifen:** Der Kontaktschatten rechnet in halber Auflösung. Seine Pixelmitten lagen genau auf den Grenzen der vollen Tiefenkarte und kippten zeilenweise. Jetzt rasten sie auf Texelmitten ein (`kontakt-*`), das Hochrechnen berücksichtigt die Tiefe (`objektiv-*`).
- **Himmel und Licht:** `himmel-tag`, `horizont-tag`, `dunst`, `licht-tag`, `saettigung`.
- **Nacht:** `scheinwerfer`, `ruecklicht`, `lichtpunkt-*`.
- **Material:** `lack`, `laub-*`, `fluss-ton`, `pflaster-ton`, `asphalt-relief`, dazu saubere Ränder an Gehweg, Klinker und Bankett (`saum-*`).
- **Reifenspuren** (`spur-raender`, `spur-naht` in `spuren`): weiche Ränder über ein Alpha je Eckpunkt. Das Alpha wird im Shader auf 0 bis 1 begrenzt, sonst hellen übereinanderliegende Spuren an geglätteten Kanten den Boden bis ins Weiße auf.

## 4. Messwerte

Alles lief in einem Browser ohne echte Grafikkarte (Software-WebGL). **Echte FPS auf einem Spielerrechner sind nicht gemessen.** Die Zeiten unten sind reine Prozessorzeit je Bild mit abgeklemmter Grafik, alt und neu abwechselnd, je 1.200 Bilder.

| Strecke | Größe | Vorher (2 Läufe) | Nachher (2 Läufe) |
|---|---|---|---|
| Stadt, 17 m/s | Mittel | 5,4 / 6,0 ms | 4,2 / 4,9 ms |
| Stadt | 99 % der Bilder unter | 26,0 / 20,2 ms | 9,5 / 9,6 ms |
| Stadt | Längstes Bild | 116 / 160 ms | 19 / 17 ms |
| A 27, 52 m/s | Mittel | 4,8 / 5,6 ms | 3,3 / 3,8 ms |
| A 27 | 99 % der Bilder unter | 45,5 / 46,7 ms | 8,3 / 8,4 ms |
| A 27 | Längstes Bild | 77 / 114 ms | 12 / 14 ms |

Dreiecke je Bild im Schattenpass (Mittel, in Klammern Spitze):

| Strecke | Vorher | Nachher |
|---|---|---|
| Rathaus | 549.000 (1.347.000) | 182.000 (314.000) |
| Allerpark, 200 km/h | 477.000 (1.227.000) | 221.000 (455.000) |
| A 27 | 149.000 (334.000) | 78.000 (156.000) |

Diese Zeiten stammen aus Runde 1. Das neue Fahrmodell kostet im Mittel rund 10 µs je Physikschritt (Runde 1: 8 µs), das ist im Bild nicht messbar.

Fahrwerte aus Runde 2, Vorher = Ausgangsstand `8282fc7`:

| Größe | Vorher | Nachher |
|---|---|---|
| Querbeschleunigung, Flamingo / M3 / Sprinter | 3,7 / 2,3 / 1,9 g | 1,1 / 1,0 / 0,8 g |
| 0–100 km/h, Flamingo / M3 / Sprinter | 2,3 / 6,0 / 12,0 s | 4,0 / 6,0 / 9,5 s |
| Bremsweg 100–0, Flamingo / M3 / Sprinter | 14,0 / 32,6 / 48,3 m | 32,5 / 37,1 / 45,1 m |
| Endtempo, Flamingo / M3 / SL 65 | 158 / 235 / 320 km/h | 248 / 232 / 316 km/h |
| Wanken je g Querkraft, Flamingo / M3 / Sprinter | 1,5 / 1,7 / 2,7° | 4,2 / 6,2 / 6,5° |
| Rampe mit 60 km/h, Flamingo | 0,92 s, 15 m, danach 15 km/h | 1,12 s, 18 m, danach 45 km/h |
| Rampe mit 90 km/h, Flamingo | 1,02 s, 25 m, danach 21 km/h | 1,47 s, 35 m, danach 70 km/h |

Verglichen mit üblichen Werten echter Autos lagen vorher 77 von 152 Kennwerten außerhalb des glaubhaften Bereichs, jetzt keiner (77 real, 75 mit leichtem Arcade-Zuschlag). Die Richtwerte sind allgemeines Fachwissen, keine nachgeschlagenen Testberichte.

Autorennen mit einem simulierten Tastaturfahrer ohne Verkehr, Zeit in Sekunden:

| Rennen (Limit) | Vorher, Flamingo / Spatz / M3 / Sprinter | Nachher |
|---|---|---|
| A 27 (208 s) | verpasst / verpasst / 151 / 176 | 154 / 168 / 160 / 176 |
| Brückenrunde (177 s) | 103 / 128 / 94 / 98 | 94 / 97 / 94 / 98 |
| Durch die Geest (255 s) | 202 / verpasst / 139 / 158 | 141 / 152 / 148 / 160 |
| Wall-Sprint (101 s) | 65 / 83 / 60 / 63 | 59 / 62 / 60 / 61 |

Mit Verkehr kommen die langsamen Wagen auf der A 27 nur mit 10 bis 13 % Reserve ins Ziel. Wer die Limits ändert, sollte das einrechnen.

Im Testbrowser mit dem fertigen Stand durchgespielt:

- alle 7 Aufträge dreimal hintereinander, mit Verkehr und Polizei
- 96 Autorennen mit Verkehr: 95 im Ziel, das eine gescheitert, weil der Testfahrer einen Prüfpunkt verfehlte
- 108 Verfolgungsjagden: Entkommen gelingt mit 3 Sternen in 67 % der Fälle (Runde 1: 63 %)
- 600 schräge und versetzte Rampenanfahrten ohne Hochschleudern
- 36 Minuten Zufallsfahrt und 42.000 Schritte Zufallsspiel mit Wagenwechsel, ohne ungültige Werte und ohne Durchfallen
- echte Tastenereignisse, nachgebildetes Gamepad und Touch, alle vier Qualitätsstufen, kompakte Texturen, ohne Konsolen- oder WebGL-Fehler
- Start aus dem Repo mit aktiver Prüfsumme

Am Zwischenstand kurz davor geprüft und mit dem fertigen Stand nicht wiederholt: die 3 Flugrennen, die 3 Krähenduelle, die Werkstatt, Spielstände aus Runde 1 in beide Richtungen, die Kamera mit allen 19 Wagen und der berechnete Ton.

## 5. Namen im minifizierten Bundle

Sie gelten nur für diesen Build.

| Name | Bedeutung |
|---|---|
| `bK` | Hauptschleife |
| `BILDTAKT` | neu: Anzeigetakt und Auflösungsautomatik |
| `T1`, `H3` | Spielzustand, Optionen |
| `ir` | aktuelle Auflösungsstufe |
| `IX` | Renderer und Welt |
| `Mb` | Licht- und Materialklasse mit `setShadow`, `shadow`, `day` |
| `uU` | Nachbearbeitung (Kontaktschatten, Lichtschein, Objektiv) |
| `IZ` | Szene und Kamera |
| `bB` | Physikschritt des Spielerwagens: Belag, Rampe, `fahrSchritt`, Hindernisse |
| `fahrSchritt`, `fahrBeginn` | neu: das Fahrmodell und sein Anfangszustand |
| `fahrHilfe`, `fahrWerte`, `fahrGrund` | neu: Stellschrauben, Kennwerte je Wagen, Beläge |
| `fahrKenn`, `fahrMoment`, `fahrReifen` | neu: abgeleitete Wagenwerte, Motorkurven, Reifenkennlinie |
| `fahrBoden`, `fahrRampenwand`, `fahrAbstellen` | neu: Bodenhöhe je Rad, Rampenkörper, Lage beim Aussteigen |
| `fahrStoss`, `fahrStossRuck`, `fahrDreh` | neu: Stöße |
| `fahrKamera`, `fahrRad`, `fahrSchatten`, `fahrQualm`, `fahrTon`, `fahrVibration`, `fahrWeite`, `fahrAufsetzen`, `fahrFedern` | neu: Darstellung |
| `Cu` | Fahrzustand zurücksetzen |
| `N7`, `R7`, `vj` | Hindernisse, Blechschaden, Landeschaden |
| `O1`, `wf1`, `J1` | Bodenhöhe, Belag, „kein Wasser“ |
| `P6`/`Tv`, `R6`/`Lu` | Sinus, Kosinus |
| `d2` | Fahrzeugtabelle |
| `M2` | Rennen |
| `SU` | Lader der Bodenkacheln |
| `Ts1` | Reifenspuren |
| `X`, `G2`, `h1` | Begrenzen, exponentielles Annähern, Mischen |
| `n1` | Three.js r180 |

## 6. Worauf Du beim Weiterbauen achten musst

1. **Sampler-Grenze:** Der Hauptshader nutzt schon 16 von 16 Textureinheiten. Eine weitere Textur bricht das Spiel auf Geräten mit genau 16 Einheiten.
2. **Three.js-Update:** `programmwahl*`, `streifen` und `kopiere` greifen auf Interna von r180 zu (`__webglTexture`, `__webglFramebuffer`, Programmwahl). Nach einem Update zuerst diese Stellen prüfen.
3. **Schatten:** Neue große, ruhende `InstancedMesh`-Reihen auf Ebene 0 gelten als bewegt und werden jedes Bild gezeichnet. `setShadow(0)` erzeugt einen GL-Fehler, das Spiel ruft es nicht auf.
4. **`offroad` heißt jetzt Gras** und nicht mehr „weiter als 2,35 m neben der Straße“.
5. **Neue Namen auf oberster Ebene:** Das Bundle hat tausende kurze globale Namen. Ein neues `var TG` hat zwischendurch die Hosenfarbe der Spielfigur überschrieben und sie schwarz gemacht. Nimm lange, sprechende Namen und suche vorher im Bundle danach.
6. **Abhängigkeit:** Die Drehzahlanzeige (`drehzahl-wert`) ruft `fahrKenn` aus dem Fahrmodell auf. Wer die Funktion umbenennt oder nur einen Teil der Änderungen übernimmt, muss die Anzeige anpassen, sonst bricht sie beim Fahren ab.
7. **Schrittweite:** Das Fahrmodell teilt jeden Physikschritt selbst weiter auf. Eine Schrittweite von 0 erzeugt ungültige Werte, die Hauptschleife lässt sie nicht zu.
8. **Prüfsumme:** Nach jeder Änderung an `spiel.js` müssen `?v=` (erste 14 Hex-Zeichen des SHA-256) und `integrity` (SHA-256 in Base64) in `index.html` neu gesetzt werden. Sonst verweigert der Browser den Start.

```bash
node -e "const c=require('crypto'),f=require('fs'),h=c.createHash('sha256').update(f.readFileSync('spiel.js'));const d=h.digest();const s=f.readFileSync('index.html','utf8').replace(/spiel\.js\?v=\w+\" integrity=\"sha256-[^\"]+\"/,'spiel.js?v='+d.toString('hex').slice(0,14)+'\" integrity=\"sha256-'+d.toString('base64')+'\"');f.writeFileSync('index.html',s)"
```

## 7. Offen und ungeprüft

**Bitte zuerst auf echter Hardware ansehen**

- **Fahrgefühl:** Alle Fahrten steuerte ein Programm. Ob sich Lenkung, Drift, Sprünge und Kamera gut anfühlen, muss ein Mensch mit Tastatur, echtem Gamepad und Handy beurteilen.
- **FPS und Grafikkarten:** Auf echter Hardware (Windows, Mac, Handy) lief nichts, ebenso wenig in Firefox oder Safari. Geprüft wurde in Chromium mit Software-WebGL. Neu in Runde 2 ist der geänderte Partikelshader für den Reifenqualm.
- **Ton:** Motor, Reifen, ABS und Fahrwerkspoltern wurden nur berechnet, nicht gehört. Schalten und Fahrwerk sind in der Stadt mehr als doppelt so oft zu hören wie in Runde 1. Wenn das stört: `ton-poltern`.
- **Farben:** Himmel, Sättigung und Nachtlicht sind Geschmackssache. Die Einträge dafür stehen in Abschnitt 3.4.

**Bewusste Folgen des neuen Fahrmodells**

- **Mehr Unfälle im Verkehr:** Der Flamingo bremst jetzt wie ein echtes Auto. Der Testfahrer prallt im dichten Verkehr rund ein Drittel öfter hart auf als in Runde 1 und dreht sich mehr als doppelt so oft. Früheres Bremsen gleicht das weitgehend aus. Wer es entschärfen will, hebt `mx` in `fahrWerte` an.
- **Spatz gegen die Polizei:** Aus dem Stand wird er bei drei Sternen meist gestellt (14 von 18 Fällen, Runde 1: 7 von 19).
- **Lenkung in der Stadt:** Eine Spur versetzen dauert bei 60 km/h 0,9 statt 0,7 s, und es braucht mehr kleine Lenkkorrekturen als am Zwischenstand davor.
- **Drift:** Der M3 hält ihn aus 50 km/h über 4 s, aus 80 km/h nur gut 2 s. Frontantriebler halten keinen Drift.
- **Normales Geradeausfahren** sieht fast aus wie vorher. Dort merkt man vor allem Beschleunigung, Bremsweg und Endtempo.

**Kleine Schwächen des neuen Modells**

- Halb neben der Rampe angefahren, neigt sich der Wagen um 36 bis 50°, bei extremem Tempo bis 76°. Er landet immer auf den Rädern.
- Im Schritttempo über die Rampenkante kippt die Nase bis 56° ab. Mit Gas kommt jeder Wagen weg, rückwärts bleiben 3 bis 8 der 19 Wagen hängen.
- An einzelnen Stützmauern hüpft der Wagen mit gehaltenem Gas auf der Stelle.
- Ein voll gezogener Bremstrigger am Gamepad bremst etwas schlechter als ein zu 80 % gezogener (30,8 statt 28,5 m). Tasten sind nicht betroffen.
- Die Kuppe in Neddernhude: Die Räder tauchen bei 60 bis 80 km/h bis 15 cm in die Straße.
- Der Bahndamm wirft den Wagen mit 110 km/h noch knapp 10 m hoch.

**Bekannte Grenzen der FPS-Änderungen aus Runde 1**

- Jede zusätzlich geladene Bodenkachel braucht bis zu rund 22 MB mehr Grafikspeicher.
- Bei sehr schneller Fahrt warten etwas mehr Häuserblöcke auf ihren Aufbau.
- Auf Anzeigen mit 30 oder 50 Hz probiert die Auflösungsautomatik einige Stufen vergeblich aus.
- Nach einem Ortssprung oder Lichtwechsel kostet der vollständige Neuaufbau der Schatten so viel wie vorher.
- Auf „spar“ und bei schwacher Automatik enden Schatten in Lichtrichtung rund 27 % früher.

**Fehler, die schon vorher da waren und noch bestehen**

- Die Brücken haben kein wirksames Geländer, Wagen fallen seitlich herunter.
- An der Hamburger Straße bei Verden-Nord (etwa x 868, z -4107) liegt mit 4K-Materialien ein Grasstück über der Kreuzung.
- Ein Zug schiebt einen stehenden Wagen nur beiseite, ohne Stoß und Schaden.
- Streifenwagen fahren durch den abgestellten Spielerwagen hindurch.
- Unter Dächern und in engen Durchfahrten ist die Kamera oft verdeckt oder sehr nah. Der Sichtstrahl der Kamera hält die Decke über dem Wagen für ein Hindernis.
- Bremsschaden (`schaden.bremsen`) wird berechnet, wirkt aber nicht.
- Die Sprungrampe mit Index 2 in `ramps` steht zugebaut und lässt sich kaum anfahren.
- In der Stufe „spar“ ist der Himmel am Tag rosa wie am Abend.

## 8. Fahrwerte ohne Browser nachmessen

Das Programm schneidet das Fahrmodell aus der `spiel.js` und misst alle 19 Wagen in wenigen Sekunden. Es braucht nur Node. Die Fahrzeugmaße darin sind eine Kopie der Tabelle `d2`; wer sie im Spiel ändert, muss sie hier nachziehen.

```bash
node -e "const f=require('fs');f.writeFileSync('messen.mjs',f.readFileSync('UEBERGABE.md','utf8').match(/\n~~~~messen\n([\s\S]*?)\n~~~~\n/)[1])"
```

```bash
node messen.mjs spiel.js
```

~~~~messen
// Misst das Fahrmodell des Spielerwagens ohne Spiel und Browser: 0-100, Bremsweg, Querkraft, Sprung.
//   node messen.mjs spiel.js              alle Wagen
//   node messen.mjs spiel.js alt.js       zwei Stände nebeneinander
// Der Code wird aus dem Bündel herausgeschnitten (function Cu ... bis Ende von fahrRampenwand), Werte aus fahrWerte und
// fahrHilfe wirken also sofort. Die Fahrzeugmaße unten sind eine Kopie aus der Tabelle d2 (max in m/s = angezeigte Spitze):
// wer sie im Spiel ändert, muss sie hier nachziehen. Ziele: Querkraft über mu, Bremsweg und Anfahren über mx, 0-100 über P.
import fs from 'fs';import vm from 'vm';
const D=[{name:"Flamingo GT",klasse:"Sportcoupé",masse:1420,radstand:2.79,winkel:0.625,max:69.4,w:2.08,l:4.7,h:1.28},
 {name:"Spatz",klasse:"Kleinwagen",masse:1010,radstand:2.228,winkel:0.676,max:50,w:1.8,l:3.58,h:1.501},
 {name:"Nachtfalke",klasse:"Limousine",masse:1730,radstand:2.898,winkel:0.607,max:69.4,w:2.03,l:4.84,h:1.395},
 {name:"Packesel",klasse:"Transporter",masse:2220,radstand:3.184,winkel:0.58,max:46.4,w:2.18,l:5.15,h:2.185},
 {name:"Polizei · Streifenkombi",id:"v60",klasse:"Polizei",masse:1834,radstand:2.7852,winkel:0.65,max:69.4,w:1.927,l:4.6762,h:1.4941,data:{r:[[-0.7908,0.319,-1.3769,0.319],[0.7908,0.319,-1.3769,0.319],[-0.7908,0.319,1.4083,0.319],[0.7908,0.319,1.4083,0.319]]}},
 {name:"Phantom V12",klasse:"Supersportler",masse:1505,radstand:2.87,winkel:0.564,max:88.9,w:2.18,l:4.92,h:1.24},
 {name:"BMW M3 E30",id:"e30",klasse:"Klassiker",masse:1240,radstand:2.5912,winkel:0.588,max:65.28,w:1.8063,l:4.36,h:1.3506,data:{r:[[-0.6972,0.3107,-1.4093,0.3116],[0.6972,0.3107,-1.4093,0.3116],[-0.7094,0.3107,1.1819,0.3116],[0.7094,0.3107,1.1819,0.3116]]}},
 {name:"Audi TT Roadster",id:"tt",klasse:"Roadster",masse:1395,radstand:2.5077,winkel:0.7,max:69.4,w:1.896,l:4.178,h:1.3279,data:{r:[[-0.7918,0.3299,-1.2053,0.3299],[0.7918,0.3299,-1.2053,0.3299],[-0.7918,0.3299,1.3024,0.3299],[0.7918,0.3299,1.3024,0.3299]]}},
 {name:"BMW X4",id:"x4",klasse:"SUV",masse:1735,radstand:2.8601,winkel:0.6,max:64.4,w:1.9535,l:4.749,h:1.6448,data:{r:[[-0.7712,0.3697,-1.4841,0.3697],[0.7713,0.3697,-1.4841,0.3697],[-0.7712,0.3697,1.376,0.3697],[0.7713,0.3697,1.376,0.3697]]}},
 {name:"Mercedes G-Klasse",id:"g",klasse:"Geländewagen",masse:2455,radstand:2.8496,winkel:0.45,max:58.3,w:1.822,l:4.703,h:1.9495,data:{r:[[-0.7391,0.3876,-1.5624,0.3876],[0.7391,0.3876,-1.5624,0.3876],[-0.7391,0.3876,1.2872,0.3876],[0.7391,0.3876,1.2872,0.3876]]}},
 {name:"Mercedes SL 65 AMG",id:"sl",klasse:"Sportwagen",masse:1870,radstand:2.5604,winkel:0.7,max:88.9,w:2.1095,l:4.6442,h:1.2928,data:{r:[[-0.8413,0.3427,-1.2932,0.3427],[0.8413,0.3427,-1.2932,0.3427],[-0.8413,0.3427,1.2672,0.3427],[0.8413,0.3427,1.2672,0.3427]]}},
 {name:"Audi Q7",id:"q7",klasse:"SUV",masse:2070,radstand:2.9926,winkel:0.6,max:65,w:2.0368,l:5.0384,h:1.7475,data:{r:[[-0.824,0.3934,-1.5542,0.3934],[0.824,0.3934,-1.5542,0.3934],[-0.824,0.3934,1.4384,0.3934],[0.824,0.3934,1.4384,0.3934]]}},
 {name:"Mercedes Sprinter",id:"lkw",klasse:"Transporter",masse:2100,radstand:3.6651,winkel:0.56,max:49.2,w:2.0638,l:6.0794,h:2.593,data:{r:[[-0.8473,0.3716,-2.0419,0.3716],[0.8473,0.3716,-2.0419,0.3716],[-0.8473,0.3716,1.6232,0.3716],[0.8473,0.3716,1.6232,0.3716]]}},
 {name:"Fink 1.4",id:"klein",klasse:"Kleinwagen",masse:1150,radstand:2.405,winkel:0.6,max:54.4,w:1.7133,l:3.8434,h:1.4453,data:{r:[[-0.7051,0.2987,-1.1023,0.2977],[0.7046,0.2978,-1.1023,0.2978],[-0.7051,0.2987,1.3027,0.2977],[0.7046,0.2978,1.3027,0.2978]]}},
 {name:"Volvo V60 Polestar",id:"v60",klasse:"Kombi",masse:1834,radstand:2.7852,winkel:0.65,max:69.4,w:1.927,l:4.6762,h:1.4941,data:{r:[[-0.7908,0.319,-1.3769,0.319],[0.7908,0.319,-1.3769,0.319],[-0.7908,0.319,1.4083,0.319],[0.7908,0.319,1.4083,0.319]]}},
 {name:"Stadtfloh",id:"stadt",klasse:"Zweisitzer",masse:780,radstand:1.8612,winkel:0.6,max:46.1,w:1.5898,l:2.696,h:1.5284,data:{r:[[-0.6042,0.2818,-0.9129,0.2818],[0.604,0.2818,-0.9129,0.2818],[-0.6545,0.2818,0.9483,0.2818],[0.654,0.2818,0.9483,0.2818]]}},
 {name:"Hanse 2.0",id:"kompakt",klasse:"Kompaktklasse",masse:1300,radstand:2.5584,winkel:0.6,max:58.3,w:1.834,l:4.3256,h:1.3799,data:{r:[[-0.7448,0.3218,-1.3136,0.3218],[0.7471,0.3218,-1.3136,0.3218],[-0.7448,0.3218,1.2448,0.3218],[0.7471,0.3218,1.2448,0.3218]]}},
 {name:"Polizei · Audi Q7",id:"q7",klasse:"Polizei",masse:2070,radstand:2.9926,winkel:0.6,max:65,w:2.0368,l:5.0384,h:1.7475,data:{r:[[-0.824,0.3934,-1.5542,0.3934],[0.824,0.3934,-1.5542,0.3934],[-0.824,0.3934,1.4384,0.3934],[0.824,0.3934,1.4384,0.3934]]}},
 {name:"Polizei · Sprinter",id:"lkw",klasse:"Polizei",masse:2100,radstand:3.6651,winkel:0.56,max:49.2,w:2.0638,l:6.0794,h:2.593,data:{r:[[-0.8473,0.3716,-2.0419,0.3716],[0.8473,0.3716,-2.0419,0.3716],[-0.8473,0.3716,1.6232,0.3716],[0.8473,0.3716,1.6232,0.3716]]}}];
const GR=180/Math.PI;
export function lade(datei){
 const s=fs.readFileSync(datei,'utf8'),a=s.indexOf('function Cu(t){t.gang=1'),c=s.indexOf('function fahrRampenwand(',a);
 if(a<0||c<0)throw Error(datei+': Fahrmodell nicht gefunden');
 let i=s.indexOf('{',c),t=0,e=i;for(;e<s.length;e++){if(s[e]==='{')t++;else if(s[e]==='}'&&--t===0)break}
 const kopf='var X=(t,e=0,n=1)=>Math.min(n,Math.max(e,t)),h1=(t,e,n)=>t+(e-t)*n,G2=(t,e,n,i)=>h1(t,e,1-Math.exp(-i*n)),{sin:Tv,cos:Lu,abs:O7,sign:Nu,atan:Dj,min:Du,max:at,exp:Lj,PI:Cj}=Math,P6=Math.sin,R6=Math.cos,O1=()=>0,J1=()=>!0,vj=()=>{},R7=()=>{};';
 return vm.runInThisContext('(function(d2){'+kopf+s.slice(a,e+1)+'\n;return{fahrSchritt,Cu}})')(D)}
export function wagen(k,typ,kmh=0,rampe=null,z=0){
 const c={type:typ,x:0,y:0,z,a:0,vx:0,vz:-kmh/3.6,vy:0,speed:kmh/3.6,steer:0,side:0,roll:0,pitch:0,spin:0,jump:0};k.Cu(c);
 return{c,t:0,tick(e={},dt=1/120){const m=k.fahrSchritt(c,D[typ],{go:0,turn:0,up:0,...e},dt,!1,0,rampe);this.t+=dt;return m},get v(){return Math.hypot(c.vx,c.vz)}}}
export function messung(k,typ){
 let w=wagen(k,typ);while(w.v<100/3.6&&w.t<40)w.tick({go:1});const null100=w.t;
 const v0=Math.min(100,D[typ].max*3.6*.93)/3.6;w=wagen(k,typ,v0*3.6);while(w.t<1)w.tick({go:w.v<v0-.05?1:0});const v=w.v;let s=0;while(w.v>.25&&w.t<20){w.tick({go:-1});s+=w.v/120}const brems=s*(100/3.6/v)**2;
 w=wagen(k,typ,60);let g=0,wank=0;while(w.t<5){w.tick({go:w.v<60/3.6?.6:0,turn:Math.min(1,w.t*.4)});if(w.t>1)g=Math.max(g,Math.abs(w.c.querzug)/9.81);wank=Math.max(wank,Math.abs(w.c.roll)*GR)}
 w=wagen(k,typ,90,{x:0,y:0,z:0,a:0},14);let luft=0;while(w.t<5)luft=Math.max(luft,w.tick({go:w.v<25?1:0}));
 return[null100.toFixed(1),brems.toFixed(1),g.toFixed(2),wank.toFixed(1),luft.toFixed(2)]}
const L=process.argv.slice(2);if(L.length){const K=L.map(lade);console.log('Wagen'.padEnd(26)+L.map(f=>f.split('/').pop().slice(0,20).padEnd(38)).join(''));console.log(''.padEnd(26)+L.map(()=>'0-100 s  100-0 m  quer g  Wank  Flug90 s').join(' '));
 for(let t=0;t<D.length;t++)console.log(D[t].name.slice(0,25).padEnd(26)+K.map(k=>{const m=messung(k,t);return m[0].padStart(7)+m[1].padStart(9)+m[2].padStart(8)+m[3].padStart(6)+m[4].padStart(8)+'  '}).join(''))}
~~~~

## 9. Anhang: alle Ersetzungen

Jeder Block ALT kommt in der alten `spiel.js` genau einmal vor. Die Reihenfolge ist einzuhalten. Dieses Skript wendet den Anhang an und wurde so geprüft: Das Ergebnis ist bytegleich mit der neuen `spiel.js`.

```bash
git show 8282fc7:spiel.js > alt.js
```

```bash
node -e "const f=require('fs');let s=f.readFileSync('alt.js','utf8'),n=0;for(const m of f.readFileSync('UEBERGABE.md','utf8').matchAll(/\n~~~~alt\n([\s\S]*?)\n~~~~\n\n~~~~neu\n([\s\S]*?)\n~~~~\n/g)){const i=s.indexOf(m[1]);if(i<0||s.indexOf(m[1],i+1)>=0)throw Error('nicht eindeutig: '+m[1].slice(0,80));s=s.slice(0,i)+m[2]+s.slice(i+m[1].length);n++}f.writeFileSync('neu.js',s);console.log(n,'Ersetzungen')"
```

### Fahrmodell, Sprünge und Stöße (`fahren`)

#### fahrmodell

~~~~alt
function Cu(t){t.gang=1,t.drehzahl=840,t.schalten=0,t.stossDrehung=0,t.gieren=0,t.hub=t.hubV=t.nicken=t.nickenV=t.wanken=t.wankenV=t.schlupf=0,t.radweg=null,t.radeinschlag=t.lenkwinkel=t.lastwechsel=t.knall=t.unwucht=t.stosszug=0,t.schrage=t.gas=0,t.neigung=t.fahrbahn=0,t.blockade=!1,t.stoss=null,t.ramp=!1}function q91(t,e,n,i,r,s,a){let o=Y91(e),l=n/i,c=t.gang>0?t.gang:1;t.schalten>0?t.schalten=at(0,t.schalten-a):l>o.grenzen[c]*.972&&c<o.n?(c++,t.schalten=o.schaltzeit):c>1&&l<o.grenzen[c-1]*(s>.7?.796:.64)&&(c--,t.schalten=o.schaltzeit*.6),t.gang=r?-1:c;let f=r?n/13:l/o.grenzen[c],u=X(.127+f*.88+s*(.17*at(0,1-f*2.35)+t.schlupf*.137),.126,1);return t.drehzahl=G2(t.drehzahl||849,o.drehzahl*u,14,a),t.schalten>0?1-.38*Math.sin(Cj*X(t.schalten/o.schaltzeit)):1}function Fj(t,e,n,i,r,s=0){t.gang||Cu(t);let a=t.schaden,o=!!e.data,l=e.antrieb==="Heck",c=e.antrieb==="Front",f=a?.leistung??1,u=a?.haftung??1,h=X((e.masse-780)/1720),d=X((e.h-1.24)/1.34),p=t.offroad?e.id==="g"?.842:e.klasse==="SUV"?.737:.642:1,m=t.jump>.02,x=Tv(t.a),v=Lu(t.a),b=t.vx*x-t.vz*v,A=t.vx*v+t.vz*x,g=b,M=O7(b),w=Nu(b),k=X(n.go||0,-1,1),y=k*b<-.2,z=!!n.up&&!m,S=y||z?0:O7(k);t.braking=y||z,t.blockade=z,t.gas=S;let E=e.max*(1+.064*s),R=X(M/E),T=q91(t,e,M,E,b<-.45||k<0&&b<=0,S,i),P=1-X(M/18),O=X((e.grip-.82)*.151,.678,1.138)*u,N=O7(t.steer)*R,D=S*P*(l?.476:c?.235:.073)*(1+.63*+!!r)*(1.17-.33*h),L=X(D*(1.18-p*.45)+N*(l?.353:.13)+O7(A)*.042+(z?.81:0));t.schlupf=G2(t.schlupf,L,z?14:7.6,i);let C=o?1.121-.277*R-.32*R**3-.075*P:1-.49*R,F=e.acc*C*(1+.082*s)*f*(o?T:.69+.31*T);F*=o?1-.14*t.schlupf:1-.044*t.schlupf,k<0&&(F*=.69);let I=k*F*Math.pow(p,.66),G=e.bremsen*(o?1.124:2.182)*(a?.bremsen??1)*p;if(y&&(I=k*G),z&&(I=0),r&&!z&&(I+=(o?18.8:26)*(.41+.59*f)),m&&(I*=.061),b+=i*I,z||!k&&!r){let x1=z?(o?8.21:13.7)*p:o?.91+.97*R:2.56;b-=Nu(b)*Du(O7(b),i*x1*(m?.03:1))}let U=E*(r?o?1.238:1.41:1)*(.46+.54*f);b>U&&(b=at(U,b-25*i)),b<-12&&(b=Du(-12,b+20*i));let V=o?.00195+.0069*R:.019;b*=at(0,1-i*(V+(.823*(1-p)+(a?.unwucht||0)*.023)*(m?.12:1))),M>.68&&!m&&(b-=i*(t.neigung||0)*(o?5.55:1.94));let Y=X(n.turn||0,-1,1),Z=!Y||t.steer*Y<0,H=o?(Z?10.7:8.424-2.52*h)*(1-.18*R):10.44;t.steer=G2(t.steer,Y,H,i);let Q=a?a.zug*.096*X(M/7):0,c1=X(t.steer+Q,-1,1),t1=O7(c1),o1=c1*(o?.716+.284*t1:1),r1=Dj(e.radstand*e.turn*.243),j=o?e.winkel*(.982-.279*R):r1,J=o?(13.9+O*7.9-2.46*d-1.12*h)*(1+.217*R):100,a1=(o?Du(e.turn,J/at(1,M),M*Math.tan(j)/e.radstand):e.turn*Du(1,M*.243)*X(1.38-M*.019,.59,1.24))*o1*w*u*(o?Math.sqrt(p):1);z?a1*=o?l?2.36:2.02:1.56:o&&(a1*=1+(l?.127:c?-.084:.023)*t.schlupf,y&&(a1*=.97+.16*R)),m&&(a1*=.36);let p1=o?14.98-h*3.48:46.5;t.gieren=G2(t.gieren,a1,m?3:z?p1*.811:p1,i),t.stossDrehung*=Lj(-i*(z?2.05:4.05));let g1=t.gieren+t.stossDrehung,v1=g1*i;t.a+=v1,t.radeinschlag=X(Dj(e.radstand*t.gieren*w/at(M,1.83))+.076*o1+.112*(z?o1:0)+P**6*o1*.365,-.744,.744);let P1=(z?l?.821:1.112:r?e.grip*.82:e.grip)*u*Math.sqrt(p)*(m?.28:1),M1=o?l?.91:c?.745:.796:.83,Z1=b*b+A*A,q=A;if(A=(A-b*v1*(z?1.066:M1))*Lj(-i*P1),z||o){let x1=Du(O7(b),at(0,-Nu(b)*q*v1)*(z?.768:.287));b-=Nu(b)*x1}let W=b*b+A*A;if(W>Z1&&W>0){let x1=Math.sqrt(Z1/W);b*=x1,A*=x1}A=X(A,-22,22),O7(A)>1.5&&(b*=1-(o?.012:.006)*i*O7(A)),t.side=A,t.vx=Tv(t.a)*b+Lu(t.a)*A,t.vz=-Lu(t.a)*b+Tv(t.a)*A,t.lastwechsel=G2(t.lastwechsel,(b-g)/i,11.86,i),t.x+=t.vx*i,t.z+=t.vz*i;let m1=t.radweg??=Array(4).fill(t.spin||0);for(let x1=0;x1<4;x1++){let I1=x1<2,w1=I1?!l:!c;if(z&&!I1)continue;let n2=e.data?.r[x1][0]??(x1%2?.39:-.39)*e.w,H1=b-g1*n2+(w1?S*D*5.7*Nu(k):0);m1[x1]+=i*H1*(I1?1/at(.843,Lu(t.radeinschlag)):1)}return{fwd:b,abs:M,lat:A,brake:y,hand:z}}function bk(t,e,n,i,r,s,a){let o=2*Cj*s;t[n]+=r*(o*o*(i-t[e])-2*a*o*t[n]),t[e]+=r*t[n]}function Gj(t,e,n,i,r,s){let a=X((e.h-1.22)/1.41),o=X((e.masse-810)/1760),l=t.jump>.02,c=X(t.lastwechsel*.00294,-.062,.047),f=t.ramp?.252:l?X(t.vy*.024,-.193,.284):c*(1+a*.632),u=X(t.gieren*t.speed*.00265,-.073,.073)*(1+.74*a),h=t.schaden?.rad,d=h?Math.max(...h):0,p=d**2*Tv(t.spin*3.26)*.021,m=l?.082:t.offroad?.011*Lu(t.spin*2.97):0;t.knall>0&&(t.hubV-=t.knall*9.94,t.knall=0);let x=2.475-.33*o-.215*a;bk(t,"nicken","nickenV",f,n,x,.65),bk(t,"wanken","wankenV",u,n,x*.92,.618),bk(t,"hub","hubV",m+p-.044*d,n,x+.31,.511),t.neigung=G2(t.neigung,l?0:i,14,n),t.schrage=G2(t.schrage,l?0:r,16,n),t.pitch=t.neigung+t.nicken,t.roll=t.schrage+t.wanken+(h?(h[0]+h[2]-(h[1]+h[3]))*.023:0)}
~~~~

~~~~neu
function Cu(t){t.gang=1,t.drehzahl=840,t.schalten=0,t.stossDrehung=0,t.gieren=0,t.hub=t.hubV=t.nicken=t.nickenV=t.wanken=t.wankenV=t.schlupf=0,t.radweg=t.rad=t.fahr=null,t.radeinschlag=t.lenkwinkel=t.lastwechsel=t.querzug=t.schwimm=t.gleiten=t.landung=t.aufprall=t.knall=t.unwucht=t.stosszug=0,t.schrage=t.gas=0,t.neigung=t.fahrbahn=0,t.untergrund=0,t.blockade=!1,t.amSteuer=!1,t.stoss=null,t.ramp=!1}
// ===== Fahrmodell: räumlicher Wagen auf vier einzeln gefederten Rädern =====
// Einheiten m, s, rad; Kräfte je Wagenmasse in m/s². Vorn = (sin a, -cos a), rechts = (cos a, sin a).
// Räder 0,1 vorn, 2,3 hinten, gerade Nummer links. Nicken + = Nase hoch, Wanken + = rechte Seite hoch.
// Rechenkürzel: Tv/P6 = sin, Lu/R6 = cos, O7 = Betrag, Nu = Vorzeichen, Dj = atan, Du = min, at = max, Lj = exp, Cj = Pi; X(t,e,n) klemmt t auf e..n (sonst 0..1),
// h1(a,b,t) mischt a und b, G2(a,b,k,dt) nähert a mit k/s an b an. O1(x,z,y) = Bodenhöhe, J1 = kein Wasser, wf1 = Belag, vj/R7 = Schaden durch Landung/Stoß.
// Ablauf je Spielschritt: bB (Belag, Rampe suchen) -> fahrSchritt (Kräfte in Teilschritten zu 1/360 s) -> N7/fahrStoss (Hindernisse) -> fahrRampenwand.
// Wagen einstellen: fahrWerte (je Wagen) und fahrHilfe (für alle). Aus der Fahrzeugtabelle d2 zählen hier max, winkel, radstand, masse, w, l, h und data.r;
// acc, bremsen, grip und turn dort haben auf den Spielerwagen keine Wirkung mehr. fahrKenn rechnet je Wagen nur einmal: Änderungen an fahrWerte, kippsicher,
// nickBrems, nickGas, wankZaeh oder schwere gelten erst nach dem Neuladen. schaden.bremsen wirkt nicht eigens, Achsschäden verlängern den Bremsweg über schaden.haftung.
var fahrHilfe={
 schwere:11,          // Fallbeschleunigung im Spiel am Boden (Reifenlast rechnet mit 9,81)
 schwereLuft:9.8,     // ... in der Luft
 schwereKante:4,      // ... während an der Rampenkante nur noch die Hinterräder tragen: das Steigtempo bleibt erhalten
 lenkzeit:.2,         // s bis zum vollen Einschlag per Taste (Stand), bei Tempo länger
 lenkzeitStadt:.038,  // s Zuschlag bei 50 km/h
 lenkzeitSchnell:-.045,// s Zuschlag ab 100 km/h: der Einschlag ist dort kleiner und schneller erreicht
 lenkBiss:2.2,        // die ersten 45 % des Einschlags laufen so viel schneller: kurze Tipper wirken sofort
 lenkRueck:.15,       // s bis zur Mitte beim Loslassen
 lenkGegen:2.5,       // so viel schneller läuft die Lenkung beim Umlegen zur Mitte
 lenkForm:.8,         // gerader Anteil der Lenkkennlinie: kleine Einschläge wirken sofort
 einlauf:.3,          // m Rollweg, bis die Vorderreifen ihre Seitenkraft aufbauen (hinten .42)
 ueberStart:.1,       // Einschlag gleich nach dem Tastendruck: am Scheitel (Anteil von ueberlenk)
 ueberZeit:.7,        // s mit gehaltener Taste, bis der volle Übereinschlag erreicht ist
 stickHalt:3.4,       // Stick und Touch: der Übereinschlag wächst ab 70 % Ausschlag stetig, Tasten bekommen ihn nach ueberZeit ganz
 lenkMass:8.4,        // m/s², voller Einschlag passt zum Bogen mit so viel Querkraft (mal Haftung)
 sanft:.16,           // in der Stadt gleich nach dem Tastendruck so viel weniger Einschlag: die Reifen rollen, statt zu reiben
 vorlauf:.96,         // größter Schräglauf der Vorderräder gleich nach dem Tastendruck (Vielfaches des Scheitels)
 vorlaufHalt:1,       // ... so viel mehr mit gehaltener Taste
 drehStart:.7,        // rad/s, so schnell dreht der Wagen bei Schritttempo höchstens gleich nach dem Tastendruck
 driftMax:.54,        // rad, größter Driftwinkel, den die Hilfe hält
 folg:3.4,            // 1/s, der Wagen folgt der Drehung, die die Tasten verlangen
 folgRueck:5,         // ... beim Loslassen und Gegenlenken
 ueberlenk:.5,        // Einschlag über den Haftungsscheitel hinaus (Anteil des Scheitelwinkels) in der Stadt
 ueberlenkLand:.4,    // dasselbe bei 110 km/h
 ueberlenkSchnell:.18,// dasselbe ab 230 km/h
 gegenlenk:.5,        // Vorderräder folgen einem Rutscher von selbst: Anteil bei gehaltener Taste
 gegenlenkFrei:.9,    // ... bei losgelassener Lenkung
 gegenlenkGas:.08,    // ... so viel weniger mit Gas: der Drift steht dann fast von allein
 drifthilfe:.8,       // so stark halten die Vorderräder einen gewollten Drift unter Gas, mal Eignung des Wagens
 driftFrei:.5,        // s ohne Lenktaste, danach läuft der Drift aus
 driftFreiHeck:.85,   // ... beim Heckantrieb mit Kraft
 driftLang:.45,       // ... dort klingt die Absicht so viel langsamer ab
 driftdreh:3.2,       // 1/s, zusätzliche Drehhilfe dabei
 driftwinkel:.37,     // rad, Winkel ohne Lenktaste; hineinlenken vergrößert ihn, gegenlenken beendet den Drift
 gierruhe:.8,         // Dämpfung des Wegdrehens gegen die Bahn, 1/s
 gierruheSchnell:2.4, // ... zusätzlich bei hohem Tempo
 heckruhe:.075,       // so viel mehr Haftung hinten ab rund 100 km/h (Heck bleibt auf der Autobahn ruhig)
 driftruhe:.45,       // Anteil der Dämpfung, der beim Driften mit Gas bleibt
 fangwinkel:.62,      // rad Schwimmwinkel, ab dem die Hilfe gegen den Dreher arbeitet
 fangkraft:9,         // Stärke dieser Hilfe
 stufengriff:.05,     // so viel mehr Vortrieb bringt jede Motorstufe auf die Straße (sonst merkt man sie beim Anfahren starker Wagen nicht)
 griff:.86,           // so viel der Haftung nutzt die Traktionshilfe im Alltag; nach dem Anfahren aus dem Stand gilt der Wert je Wagen
 lupfdreh:2.5,        // rad/s², so dreht der Heckantrieb dabei in die Kurve ein
 frontschub:.22,      // Frontantrieb: so viel Seitenkraft kostet Gas in der Kurve (er schiebt, beim Lupfen zieht er herein)
 lastwechsel:.18,     // so viel Haftung verliert das Heck kurz beim Gaswegnehmen in der Kurve (Heckantrieb)
 gasZeit:.9,          // 1/s, so schnell gilt Gas mit voller Lenkung als gewollt
 kurvenzug:4.5,       // m/s² Schub bei vollem Einschlag, solange kein Drift gewollt ist
 kurvenzugEnde:1.5,   // ... wenn die Reifen in der Kurve schon voll arbeiten (Wagen ohne Driftneigung)
 gasdrift:.9,         // Gas und volle Lenkung länger gehalten: so weit gibt die Hilfe beim Heckantrieb nach
 stadtgriff:.15,      // so viel mehr Seitenhaftung unter 41 km/h, ab 58 km/h nichts mehr
 schrubb:1.4,         // m/s² Verzögerung bei vollem Einschlag ohne Gas
 gasDriftAb:2.6,       // s mit Gas quer und Taste hinein: danach gilt der Drift als gewollt wie nach der Handbremse
 gegenAus:.08,         // s Gegenlenken, danach endet ein Rutscher, der nur vom Gas kam
 gegenHand:.8,        // ... nach gezogener Handbremse: dort hält Gegenlenken den Drift erst einmal
 driftschlupf:.7,     // so viel mehr Kraft lässt die Traktionskontrolle im Drift durch
 handHaftung:.72,     // Restgriff der blockierten Hinterräder bei gezogener Handbremse
 nickBrems:.74,       // Nicken bei Vollbremsung im Verhältnis zum größten Wanken
 nickGas:.7,          // ... beim Beschleunigen (bezogen auf dieselbe Längskraft)
 kippsicher:.72,      // größter Hebel fürs Wanken (Anteil der Kippgrenze): innen bleibt immer Last auf den Rädern
 wankZaeh:2.5,        // 1/s, hohe Wagen wanken zäher: kein Nachpendeln beim Umlegen
 steighilfe:.6,       // Anteil der Hangkraft, den Kies und Wiese bergauf mit Gas unter 43 km/h erlassen (Böschungen bleiben befahrbar)
 hangzug:7,           // Vielfache des Gewichts, bis zu denen die Hangkraft mit dem Raddruck wächst
 rampeHub:12,         // m/s, so schnell hebt die Seite der Sprungrampe ein Rad auf ihre Fläche
 steigMax:6,          // m/s, größtes Steigtempo abseits der Rampen auf Pflaster, Kies und Wiese
 steigMaxWeg:8,       // ... auf Asphalt
 boeschungZug:5,      // m/s² zusätzliche Fallbeschleunigung hoch über dem Boden nach einem Flug ohne Rampe
 absatz:1.5,          // m/s, so schnell steigt ein Rad über kurze Absätze der Straße (dazu die Steigung auf 7 m)
 absatzNach:14,       // 1/s, so schnell folgt das Rad dem Rest über 10 cm: es taucht nicht in die Straße
 absatzTief:.09,      // m, so tief taucht ein Rad dabei ab rund 95 km/h höchstens in die Straße (unter 50 km/h .3: kurze Absätze werfen den Wagen nicht hoch)
 kuppen:8,            // m/s² zusätzliche Fallbeschleunigung dicht über der Straße ab rund 80 km/h
 landSchaden:1.2,     // harte Landungen beschädigen den Unterboden: die Schwelle im Spiel (11,38 m/s) stammt aus der Zeit mit doppelter Fallbeschleunigung
 landZug:4,           // nach harter Landung federt der Aufbau so viel zäher aus
 landGerade:6,        // 1/s, gerade gelandet bleibt der Wagen gerade (nur ohne Lenktaste)
 landSchwing:.45,     // ... und schwingt danach so viel freier nach
 luftNase:.6,         // rad/s² Nicken in der Luft durch Gas
 luftBremse:.42,       // ... durch Bremse
 luftDreh:.7,         // rad/s² Drehen in der Luft durch Lenken
 luftRicht:3.2,       // Aufrichten auf den Landehang, 1/s²
 luftRoll:16,         // Ausgleich der Rollage in der Luft, 1/s²
 luftGerade:2.5,      // 1/s, ohne Lenktaste richtet sich der Wagen in der Luft auf die Flugrichtung aus (nur kleine Winkel)
 luftRuhe:1.5,        // Dämpfung der Drehung in der Luft, 1/s
 restLeistung:.5,     // so viel Motorleistung bleibt auch mit schwerem Schaden: man kommt noch zur Werkstatt oder ins Ziel
 nitro:5              // m/s² Schub
};
// Untergrund: Haftung, Schlupf bis zum Scheitel, Rollwiderstand, Rauheit (m) für Asphalt, Pflaster, Kies, Gras
var fahrGrund=[[1,1,0,0],[.9,1.05,.03,.0032],[.72,1.5,.35,.006],[.64,1.6,.6,.011]];
// fahrWerte, eine Zeile je Wagen (Schlüssel = d2.id, bei den fünf erfundenen Wagen gt, spatz, falke, pack, phantom), Spalten:
//  0 mu Querhaftung der Reifen (Rechenwert: gemessen erreicht der Wagen rund 0,1-0,2 g weniger, gt 1,27 -> 1,11 g) · 1 vorn Anteil der Vorderachse am Gewicht · 2 hs Schwerpunkthöhe m
//  3 hz Federfrequenz · 4 wank Grad Schräglage bei voller Querkraft · 5 wv Anteil des Stabilisators vorn (mehr = untersteuert) · 6 heck Haftung hinten gegen vorn (mehr = ruhigeres Heck)
//  7 anteil Antrieb vorn (0 Heck, 1 Front, dazwischen Allrad) · 8 sperreH, 9 sperreV Differenzialsperre · 10 upm Höchstdrehzahl · 11 leer Leerlauf · 12 n Zahl der Gänge
//  13 v1 m/s am Ende des 1. Gangs · 14 kurve 0 Sauger, 1 Turbo, 2 Diesel · 15 schalt Schaltzeit s · 16 tk erlaubter Antriebsschlupf (über 1 drehen die Räder durch)
//  17 lz Lenkzeit (mehr = träger) · 18 esp Gasrücknahme in Kurven 0..1 · 19 fang rad Schwimmwinkel, ab dem die Hilfe eingreift · 20 P Leistung W/kg · 21 mx Längshaftung (Bremsweg und Anfahren)
// Beispiel gt: 204 W/kg und mx 1,42 ergeben 0-100 km/h in 3,9 s und 100-0 in 33 m.
var fahrWerte={gt:[1.2674,.49,.47,1.56,5.5,.56,1.02,0,.45,0,7100,820,6,18,0,.15,1.12,.95,.34,.2,204.2,1.4232],spatz:[1.1306,.61,.55,1.4,5.8,.52,1.02,1,0,.1,6500,860,5,13.5,0,.2,1.05,1.12,.8,.16,115.9,1.3118],falke:[1.1524,.52,.5,1.32,6.5,.56,1.03,0,.25,0,6700,780,6,17,1,.17,1,1.05,.72,.17,160.4,1.3068],pack:[.9155,.5,.82,1.3,7,.6,1.05,0,0,0,4600,780,5,11.5,2,.27,.95,1.2,.96,.14,67.9,1.0944],v60:[1.1266,.55,.53,1.42,6,.55,1.04,.48,.15,.1,6500,780,6,16,1,.15,1,1,.88,.14,135.9,1.3164],phantom:[1.5428,.45,.52,2.15,4.8,.55,1.06,.34,.35,.2,8300,950,7,20,0,.1,1.02,.9,.72,.13,298.5,1.5706],e30:[1.0899,.52,.48,1.42,6.6,.54,1,0,.35,0,7300,860,5,15.5,0,.22,1.07,.95,.3,.26,133.3,1.2281],tt:[1.1654,.57,.48,1.52,5.6,.54,1.04,.45,.15,.1,6900,820,6,16,1,.12,1,.95,.88,.15,115.7,1.3194],x4:[1.0565,.5,.63,1.42,6.5,.56,1.05,.42,.1,.1,6500,760,8,14,1,.13,1,1.05,.9,.14,113.6,1.3111],g:[.9114,.53,.8,1.26,6.5,.58,1.07,.5,.3,.3,5800,720,7,14,1,.2,1,1.2,.88,.15,107.3,1.1094],sl:[1.1436,.52,.46,1.48,5.6,.57,1.04,0,.4,0,6000,700,5,20,1,.17,1.16,1,.42,.21,194.2,1.2985],q7:[1.051,.52,.68,1.34,6.3,.57,1.05,.42,.1,.1,5200,740,8,13,2,.15,1,1.1,.9,.14,101.6,1.2688],lkw:[.885,.54,.92,1.36,7.5,.62,1.06,0,0,0,4400,760,6,10,2,.28,.95,1.25,.96,.13,68.2,1.0112],klein:[1.0578,.62,.55,1.36,5.8,.52,1.04,1,0,.1,6300,820,5,13,0,.21,1.04,1,.8,.15,84.5,1.2201],stadt:[.9494,.45,.57,1.56,6.3,.62,1.06,0,0,0,6200,900,5,11.5,0,.24,.98,1.2,.92,.15,72.3,1.1384],kompakt:[1.0976,.61,.51,1.42,6.4,.52,1.02,1,0,.2,6400,800,6,14,1,.18,1.03,1,.8,.15,83,1.2974]},fahrKennung=new WeakMap;
function fahrMoment(k,x){return k===2?X(1.5-.62*x-1.1*at(0,.32-x),.2,1.3):k===1?X(1.42-.42*x-2.4*at(0,.27-x)-1.1*at(0,x-.9),.2,1.3):.86+.62*x-.47*x*x-1.2*at(0,x-.93)}
function fahrKenn(e){
 let k=fahrKennung.get(e);if(k)return k;
 let w=fahrWerte[e.id]||fahrWerte[{"Sportcoupé":"gt",Kleinwagen:"spatz",Limousine:"falke",Transporter:"pack",Supersportler:"phantom"}[e.klasse]]||fahrWerte.kompakt,
 [mu,vorn,hs,hz,wank,wv,heck,anteil,sperreH,sperreV,upm,leer,n,v1,kurve,schalt,tk,lz,esp,fang,P,mx]=w,L=e.radstand,r=e.data?.r,G=fahrHilfe.schwere,
 vf=r?-r[0][2]:L*.5,hf=r?-r[2][2]:-L*.5,cz=hf+vorn*L,lv=vf-cz,lh=cz-hf,o=2*Cj*hz,feder=o*o,
 b=r?r[1][0]:.39*e.w,bh=r?r[3][0]:b,hw=Du(hs,(fahrHilfe.kippsicher+.1*X((.54-hs)*17)+.2*X((hz-1.7)*3))*b/(1.15*mu)),soll=mu*9.81*hw/(wank*Cj/180),stab=at(0,soll-feder*(vorn*b*b+(1-vorn)*bh*bh)),
 v=[0],vn=e.max/.93;
 for(let g=1;g<=n;g++)v[g]=v1*Math.pow(vn/v1,Math.pow((g-1)/(n-1),.92));
 // größte Leistung der Kurve auf 1 normieren; Luftwiderstand aus dem Endtempo
 let gip=0;for(let x=.3;x<=1;x+=.02)gip=at(gip,fahrMoment(kurve,x)*x);
 let nickw=hs*mx*9.81*.96/(feder*(vorn*lv*lv+(1-vorn)*lh*lh)),roll=.13,cw=Du((P*fahrMoment(kurve,.93)/gip/vn-roll)/(e.max*e.max),5.5e-4),up=upm*Cj/30;
 k={mu,mx,L,hs,hw,lv,lh,cz,feder,haengt:Du(G/feder,.15),daempf:2*.31*o,puffer:.095,pk:5200,pd:2*.42*79,wh:heck,anteil,v,n,kurve,schalt,tk,lz,leer,upm,zugh:anteil===0?1:.96,sh:L<2?1.17:anteil===0?1.38:anteil<1?1.32:1.22,
  P:P/gip,cw,roll,traeg:(e.l*e.l+e.w*e.w)/12*.94,nickT:(e.l*e.l+e.h*e.h)/12*.82,wankT:(e.w*e.w+e.h*e.h)/12*1.12,
  fw:new Float64Array([vf,vf,hf,hf]),lx:new Float64Array([lv,lv,-lh,-lh,e.l*.48-cz,e.l*.48-cz]),ly:new Float64Array([...(r?[r[0][0],r[1][0],r[2][0],r[3][0]]:[-b,b,-b,b]),-.36*e.w,.36*e.w]),
  last:new Float64Array([vorn*.5,vorn*.5,(1-vorn)*.5,(1-vorn)*.5]),stabV:stab*wv/(4*b*b),stabH:stab*(1-wv)/(4*bh*bh),wankD:fahrHilfe.wankZaeh*X((hs-.5)*5)*(e.w*e.w+e.h*e.h)/12*1.12,
  sperreH,sperreV,radm:.018+4/e.masse,esp,fang,motor:(.1+.05*(e.masse*P/2e5))*up*up/e.masse,
  nickB:X(wank*Cj/180*fahrHilfe.nickBrems/nickw,1,2.2),nickG:X(wank*Cj/180*fahrHilfe.nickGas/nickw,1.3,2.6),drift:anteil===0?X((P-62)/45):anteil<1?(1-.4*anteil)*(e.id==="g"?.5:1):0,gelaende:e.id==="g"?1.32:e.klasse==="SUV"||e.id==="q7"?1.18:1,ruhe:L<2?1.5:1,stoss:(e.l*e.l+e.w*e.w)/12*.8};
 return fahrKennung.set(e,k),k}
// Reifenkennlinie: weich ansteigend zum Scheitel 1 bei Schlupf 1, danach gutmütiger Abfall bis .78
function fahrReifen(x){if(x<1)return x*(2-x);x=(x-1)*(x-1)*.5;return 1-.22*x/(1+x)}
// Drehimpuls eines Stoßes (dvx,dvz je Masse) am Hebel lx,lz
function fahrDreh(t,e,dx,dz,lx,lz){t.gieren=X((t.gieren||0)+.62*(lx*dz-lz*dx)/fahrKenn(e).stoss,-2.7,2.7)}
// der Aufbau nickt und wankt mit dem Stoß
function fahrStossRuck(t,dx,dz){let sa=P6(t.a),ca=R6(t.a);t.nickenV=X((t.nickenV||0)+X((dx*sa-dz*ca)*.125,-1.8,.8),-2.4,2.4);t.wankenV=X((t.wankenV||0)+X((dx*ca+dz*sa)*.06,-.8,.8),-1.6,1.6)}
// Kontakt des Spielerwagens mit festem Hindernis: Normalstoß mit Hebelarm, dazu begrenzte Reibung längs der Wand
function fahrStoss(t,nx,nz,px,pz){
 let e=d2[t.type],m=fahrKenn(e).stoss,lx=px-t.x,lz=pz-t.z,r=t.gieren||0,hn=lx*nz-lz*nx,vn=t.vx*nx+t.vz*nz+r*hn;
 if(vn>=0)return 0;
 let j=-vn*(vn<-2.4?1.16:1)/(1+.62*hn*hn/m),tx=-nz,tz=nx,ht=lx*tz-lz*tx,vt=t.vx*tx+t.vz*tz+r*ht,f=-X(vt/(1+.62*ht*ht/m),-.17*j,.17*j),dx=nx*j+tx*f,dz=nz*j+tz*f;
 // Merker für das Freidrehen an der Wand
 fahrStossRuck(t,dx,dz);t.fahr&&(t.fahr.wand=.3);
 return t.vx+=dx,t.vz+=dz,fahrDreh(t,e,dx,dz,lx,lz),j/(vn<-2.4?1.16:1)}
// Bodenhöhe unter einem Rad: Gelände, Brücken, Sprungrampe (nur wenn das Rad schon hoch genug ist; steht der Wagen bereits darauf, steigen auch die übrigen Räder mit hinauf)
function fahrBoden(x,z,y,wasser,R){
 let h=O1(x,z,y)-wasser;
 if(R){let p=x-R.x,q=z-R.z,S=p*P6(R.a)-q*R6(R.a),E=p*R6(R.a)+q*P6(R.a);
  if(E<2.47&&E>-2.47&&S>-4.7&&S<4.64){let r=R.y+at(0,(S+4.55)*.253);r>=h&&y>r-fahrRampeTief&&(h=r,fahrRampeAn=fahrRadRampe=!0)}}
 return h}
var fahrRampeAn=!1,fahrRadRampe=!1,fahrRampeTief=.34;
// Zustand anlegen: Wagen steht auf der Ebene seiner vier Aufstandspunkte, Räder rollen mit
// Felder je Rad: w Umfangstempo, q Schräglauf, abs Bremsdruck, b0/b1 Bodenhöhe vor/nach dem Schritt, weg Einfederung, last Last gegen Ruhelast, kap Reifensteife, vl Rolltempo, fy Seitenkraft, rho Schlupf (1 = Scheitel), rate Steigtempo des Bodens, sx Längsschlupf
// Pedale und Tasten: gas, bremse 0..1 geglättet; hz s mit voll gehaltener Lenkung; hand s, so lange gilt ein Drift noch als gewollt; hb 1 = kam von der Handbremse; geg s Gegenlenken; lang s Gas quer; ohne s ohne Lenktaste
// Hilfen: wild 0..1 Gas mit voller Lenkung; halt 0..1 Drift wird gehalten; winkel rad Zielwinkel dabei; lupf Lastwechsel nach Gaswegnehmen; start 1 = Anfahren; tk Schlupf der Antriebsräder; bahn 1/s Drehung der Bahn; delta rad Radeinschlag
// Boden und Luft: neig/schr Fahrbahnneigung, hang Steigung, luft s ohne Last, frei s Flug, gipfel m Flughöhe, vonRampe, land s seit der Landung, weich/hart 0..1 Härte der Landung, wand s seit Wandkontakt, mu/mx/rau geglätteter Belag, schief Schräglage durch Achsschaden
function fahrBeginn(t,e,K,wasser,R){
 let sa=Tv(t.a),ca=Lu(t.a),f={w:new Float64Array(4),q:new Float64Array(4),abs:new Float64Array(4).fill(1),b0:new Float64Array(4),b1:new Float64Array(4),weg:new Float64Array(4),last:new Float64Array(4),kap:new Float64Array(4),vl:new Float64Array(4),fy:new Float64Array(4),rho:new Float64Array(4),rate:new Float64Array(4),sx:new Float64Array(4),
  gas:0,bremse:0,tk:0,hz:0,wild:0,lupf:0,imGang:9,zug:1,start:0,ohne:0,halt:0,mu:0,mx:0,rau:0,land:9,weich:0,hart:0,gerade:0,wand:0,hang:0,vonRampe:!1,flugLenk:!1,neu:.2,hand:0,hb:0,geg:0,lang:0,bahn:0,winkel:.4,gipfel:0,luft:0,frei:0,schief:0,neig:0,schr:0,delta:0,az:0,nah:0,ax0:0,az0:0,av0:0,anteil:K.anteil},b=t.vx*sa-t.vz*ca,B=f.b0;
 // Aufstellen an einer Brückenkante oder Mauer: ein Rad über dem Abgrund oder auf der Krone darf den Wagen nicht schief oder tief einsetzen
 // Steht er auf der Sprungrampe, gilt deren Fläche, auch wenn seine Höhe noch die des Geländes darunter ist
 fahrRampeTief=3;fahrRadRampe=!1;
 let mitte=fahrBoden(t.x,t.z,t.y,wasser,R);fahrRampeTief=fahrRadRampe?3:.34;for(let i=0;i<4;i++){let q=fahrBoden(t.x+sa*K.fw[i]+ca*K.ly[i],t.z-ca*K.fw[i]+sa*K.ly[i],t.y,wasser,R);B[i]=q>mitte+1?mitte:X(q,mitte-.75,mitte+.75),f.w[i]=b,f.weg[i]=0,f.last[i]=1}
 let v=(B[0]+B[1])*.5,h=(B[2]+B[3])*.5;f.neig=X((v-h)/K.L,-.42,.42),f.schr=X((B[1]-B[0]+B[3]-B[2])*.5/(K.ly[1]-K.ly[0]),-.25,.25);
 t.pitch=f.neig,t.roll=f.schr,t.neigung=f.neig,t.schrage=f.schr,t.nickenV=t.wankenV=0,t.y=v-f.neig*K.fw[0],t.hub=0,
 t.rad=[0,1,2,3].map(i=>({weg:0,last:1,rutsch:0,laengs:0,boden:B[i]})),t.radweg||=[0,0,0,0].fill(t.spin||0),t.aufprallZeit||=0,t.absprung||={v:0,x:t.x,z:t.z};
 return t.fahr=f}
// Abgestellter Wagen: liegt mit allen vier Rädern auf Hang oder Rampe, statt waagerecht im Boden zu stecken
function fahrAbstellen(t,rampen){
 let e=d2[t.type],R=null;for(let k of rampen)if(Math.abs(k.x-t.x)<11&&Math.abs(k.z-t.z)<11){R=k;break}
 fahrBeginn(t,e,fahrKenn(e),0,R);t.fahr=t.rad=null;t.neigung=t.schrage=0}
// Ein Spielschritt des Spielerwagens; gibt die Luftzeit beim Aufsetzen zurück, sonst 0
function fahrSchritt(t,e,n,i,schub,stufe,R){
 let H=fahrHilfe,K=fahrKenn(e),wasser=J1(t.x,t.z,t.y)?0:4.6;fahrRampeAn=!1;fahrRampeTief=t.ramp?1.4:.34;
 t.gang||Cu(t);let f=t.fahr&&t.rad?t.fahr:fahrBeginn(t,e,K,wasser,R),W=t.radweg,s=t.schaden,leist=s?at(H.restLeistung,s.leistung):1,haft=s?.haftung??1,delle=s?Math.max(...s.rad):0,
  G=H.schwere,go=X(n.go||0,-1,1),turn=X(n.turn||0,-1,1),sa=Tv(t.a),ca=Lu(t.a),vx=t.vx,vz=t.vz,vy=t.vy,b=vx*sa-vz*ca,A=vx*ca+vz*sa,V=Math.hypot(b,A),
  g1=X((t.gieren||0)+(t.stossDrehung||0),-6,6),th=t.pitch,ph=t.roll-f.schief,thV=t.nickenV,phV=t.wankenV,x=t.x,z=t.z,a=t.a,yk=t.y+t.hub+K.cz*th,{lx,ly,last:ruh}=K;
 t.amSteuer=!0,t.stossDrehung=0;t.knall>0&&(vy-=t.knall*3,t.knall=0);
 // Pedale: gegen die Fahrtrichtung bremst, im Stand wird daraus Anfahren
 let bremst=go*b<-.2,hand=!!n.up,rueck=b<-.45||go<0&&b<=.2,S=bremst||hand&&K.anteil<1?0:O7(go);
 f.gas+=X(S*(rueck?.55:1)-f.gas,-i*14,i*(rueck?2:7));f.bremse+=X((bremst?O7(go):0)-f.bremse,-i*14,i*(7.5-3.5*X(O7(t.querzug||0)/6)));S||(f.gas=Du(f.gas,.3));
 t.braking=bremst||hand,t.blockade=hand&&f.luft===0,t.gas=S;
 // Getriebe: ein Schritt Gangwahl, Drehzahl aus den Antriebsrädern, schleifende Kupplung beim Anfahren
 let w=f.w,wv=(w[0]+w[1])*.5,wh=(w[2]+w[3])*.5,wm=O7(wv*K.anteil+wh*(1-K.anteil)),spitze=e.max*(1+.064*stufe)*(.46+.54*leist),faktor=1+.064*stufe,c=t.gang>0?t.gang:1,tempo=hand||bremst?O7(b):Du(wm,O7(b)*1.08+1);
 if(rueck)c=-1,t.schalten=0;
 else if(t.gang<0)c=1,t.schalten=0;
 else if(t.schalten>0)t.schalten=at(0,t.schalten-i);
 else if(f.luft===0){
  let q=tempo/(K.v[c]*faktor);
  f.imGang+=i;
  if(c<K.n&&(S>.5?q>.965+.05*X(O7(t.querzug||0)-4):!bremst&&q>.74&&f.imGang>.5)){c++,t.schalten=K.schalt,f.imGang=0}
  else if(c>1&&tempo<K.v[c-1]*faktor*(S>.7?.64:bremst?.6:.4)&&(f.imGang>.5||bremst)){c--,t.schalten=K.schalt*.6,f.imGang=0}}
 t.gang=c;
 let vg=(c<0?at(9,K.v[1]*.72):K.v[c])*faktor,dreh=wm/vg,schleif=.3+.26*f.gas*X(1-(t.schalten||0)*9),kupplung=dreh>=schleif&&!(t.schalten>0),xm=at(dreh,schleif*X(.4+f.gas)),
  schalt=f.zug+=X((t.schalten>0?h1(.3,.62,X(O7(t.querzug||0)/5)):1)-f.zug,-i*9,i*7),zug=K.P*(1+.082*stufe)*(.25+.75*leist)*fahrMoment(K.kurve,Du(xm,1.05))/vg*f.gas*schalt*X((1.035-dreh)*22)*X(((c<0?Du(spitze,10.6):spitze)+.5-V)/1.1)*(c<0?-1:1),
  motorbremse=f.gas<.08&&!hand&&t.schalten<=0?1.9*(.25+.75*Du(dreh,1))*Math.pow(17/vg,.8)*X(wm/2):0,J=kupplung?K.motor/(vg*vg):0;
 t.drehzahl=G2(t.drehzahl||K.leer,at(K.leer,K.upm*Du(1.02,t.schalten>0?dreh:at(dreh*(1+f.gas*X(f.luft*4-.2,0,.3)),schleif*f.gas))),t.schalten>0?16:26,i);
 // Untergrund und Hilfen
 let ug=t.untergrund||0,gr=fahrGrund[ug],na=t.naesse||0,mu=K.mu*haft*(ug<2?1+H.stadtgriff*X((16-V)/4.5):1)*(ug===3?Du(.92,gr[0]*K.gelaende)*(1-.06*na):ug===2?Du(.95,gr[0]*K.gelaende):gr[0]*(1-.1*na)),mx=mu*K.mx/K.mu/(ug<2?1+H.stadtgriff*X((16-V)/4.5):1)*(ug>1?.7+.5*X(1-V/9):1),sy0=.12*gr[1],syh=sy0*(K.sh-(K.sh-1)*X((V-20)/18)),sx0=.085*gr[1],zaeh=gr[2]/K.gelaende*X(.4+V/12),
  rau=gr[3]*X(V/4),ruecklauf=b<-1;
 // Belagwechsel wirkt über rund 0,2 s statt schlagartig auf alle Räder
 mu=f.mu=f.mu?G2(f.mu,mu,12,i):mu,mx=f.mx=f.mx?G2(f.mx,mx,12,i):mx,rau=f.rau=G2(f.rau,rau,12,i);
 // Lenkung: Tasten laufen mit begrenzter Drehrate, Stick und Touch direkter; Einschlag darf über den Haftungsscheitel
 let taste=turn===0||O7(turn)===1,rate=!turn?1/H.lenkRueck:t.steer*turn<0?H.lenkGegen/H.lenkRueck:h1(H.lenkBiss,.8,X((O7(t.steer)-.35)*5))/((H.lenkzeit+h1(H.lenkzeitStadt*X(V/14),H.lenkzeitSchnell,X((V-17)/11)))*K.lz);
 taste?t.steer+=X(turn-t.steer,-rate*i,rate*i):t.steer=G2(t.steer,turn,13,i);
 let st=t.steer,form=st*(H.lenkForm+(1-H.lenkForm)*O7(st)),gehalten=X(((f.hz=st*Nu(turn)>(taste&&!f.hz?.98:.7)?Du(f.hz+i,9):0)-.12)/H.ueberZeit)*(taste?1:X((O7(st)-.7)*H.stickHalt)),drueber=h1(H.ueberStart,1,gehalten)*h1(h1(H.ueberlenk,H.ueberlenkLand,X((V-12)/20)),H.ueberlenkSchnell,X((V-34)/30)),drehmax=h1(H.drehStart+.14*at(0,V-4.5),3,gehalten),voll=Du(e.winkel*(ruecklauf?.95:1),Dj(drehmax*K.L/at(V,.5))+.02,Dj(K.L*mu*H.lenkMass*(1-H.sanft*(1-gehalten)*X((16-V)/4))/at(1,V*V)*(ruecklauf?.5:1))+(ruecklauf?.03:sy0*drueber)),zieh=s?s.zug*.1*voll*X(V/7):0,delta=f.delta;
 // Nase an der Wand: mit Gas und Lenktaste dreht sich der Wagen langsam frei
 if(f.wand>0){f.wand-=i;if(S>.5&&turn&&V<3&&f.luft===0){let q=turn*(rueck?-1:1)*.75;g1+=X(q-g1,-7*i,7*i)}}
 // Teilschritte
 f.land+=i;let ta=.22-.16*f.hart,tief=f.land<ta?f.weich:0,zugst=tief*H.landZug,ruecks=.12-.09*tief+(f.land<.3?.07*f.hart:0),schwing=f.land<1&&f.land>=ta?1-H.landSchwing*f.weich:1;
 let nn=at(1,Math.ceil(i*360-.05)),h=i/nn,ex=i*sa*b+i*ca*A,ez=-i*ca*b+i*sa*A,ae=a+g1*i,se=Tv(ae),ce=Lu(ae),B0=f.b0,B1=f.b1,stufig=!1,rt=f.rate,hang=-1;
 for(let k=0;k<4;k++){
  let q=(fahrRadRampe=!1,fahrBoden(x+ex+se*K.fw[k]+ce*ly[k],z+ez-ce*K.fw[k]+se*ly[k],at(B0[k],yk+lx[k]*th+ly[k]*ph-.1),wasser,R))-.044*delle;
  // steht ein Rad schon außerhalb von Tunnel oder Trog, gilt der Boden unter der Wagenmitte statt der Geländehöhe darüber
  if(q-B0[k]>.5&&!fahrRadRampe){let an=fahrRampeAn,m=fahrBoden(x+ex,z+ez,yk-.1,wasser,R);fahrRampeAn=an;fahrRadRampe=!1;q>m+.75&&(q=Du(q,at(B0[k],m)))}
  if(rau)q+=rau*(Tv(W[k]*1.9+k*2.1)+.6*Tv(W[k]*4.3+k));
  // Bordsteine rollt der Reifen weich hoch, echte Stufen (Brückenkante) heben den Wagen ohne Stoß
  let d=q-B0[k],steig=fahrRadRampe?1:at(2.5+.07*V,rt[k]+45*i)*i;
  // kurzer Absatz auf der Straße (dahinter geht es eben weiter): der Federweg schluckt ihn, statt den Wagen hochzuwerfen
  if(d>1.4*i&&!fahrRadRampe&&ug<2&&V>6){hang<0&&(hang=at(0,O1(x+vx/V*7,z+vz/V*7,q+1)-wasser-B0[k])/7);let schnell=X((V-14)/12);steig=Du(steig,at((H.absatz+hang*V+H.absatzNach*at(0,d-.11))*i,rt[k]*i*.96*schnell,d-h1(.3,H.absatzTief,schnell)))}
  // kommt ein Rad über die Flanke auf die Rampe, hebt sie den Wagen zügig an, ohne ihm Steigtempo zu geben
  fahrRadRampe&&d>.05+.3*V*i?(B0[k]+=Du(d-.25*V*i,H.rampeHub*i),q=Du(q,B0[k]+.25*V*i),stufig=!0):d>.5+.6*V*i?(B0[k]=q,stufig=!0):d>steig&&(q=B0[k]+steig);B1[k]=q;rt[k]=at(0,(q-B0[k])/i)}
 if(stufig)for(let r=0,tg=at(.45,O7(th)),pg=at(.32,O7(ph));r<12;r++){let dy=0,dt=0,dp=0;for(let k=0;k<4;k++){let q=B1[k]-yk-lx[k]*th-ly[k]*ph-.05;if(q>0){let p1=lx[k]/K.nickT,p2=ly[k]/K.wankT,q1=.5*q/(1+lx[k]*p1+ly[k]*p2);dy+=q1;dt+=q1*p1;dp+=q1*p2}}if(dy===0)break;yk+=dy;th=X(th+dt,-tg,tg);ph=X(ph+dp,-pg,pg)}
 {let v=(B1[0]+B1[1])*.5,q=(B1[2]+B1[3])*.5;
  f.hang=X((v-q)/K.L,-.8,.8);(f.luft>0||f.last[0]+f.last[1]>0&&f.last[2]+f.last[3]>0)&&(f.neig=X((v-q)/K.L,-.34,.34),f.schr=G2(f.schr,X((B1[1]-B1[0]+B1[3]-B1[2])/(ly[1]-ly[0]+ly[3]-ly[2]),-.25,.25),20,i))}
 let {q:qs,kap,vl,fy,last,weg,rho,sx,abs}=f,FxM=0,FyM=0,traf=0,sink=0,tkS=0,warLuft=f.luft,relax=1,rutschH=0;
 // Absicht aus den Tasten: wer beim Rutschen weiter in die Kurve hält oder loslässt, bekommt die Hilfen, wer die Handbremse zieht und dann Gas gibt, darf driften
 // Gegenlenken beendet den Rutscher; ohne Handbremse genügt auch das Loslassen der Lenktaste
 let phi0=Math.atan2(A-K.lh*g1,at(O7(b),1));f.geg=turn*phi0>.05&&!hand?f.geg+i:0;f.hb=hand?1:f.hand>0?f.hb:0;
 f.lang=f.hand>0?turn*phi0<-.2?f.lang+i:f.lang:0;f.lang>H.gasDriftAb&&(f.hb=1);
 let raus=f.geg>(f.hb?H.gegenHand:H.gegenAus),ruhig=!turn&&!f.hb,heckdrift=f.hb&&K.anteil===0&&K.drift>.5;f.hand=hand?1.1:at(0,f.hand-i*(raus?f.hb?6:20:ruhig?20:!turn&&heckdrift?H.driftLang:1));
 let wild=f.wild+=X((!raus&&(f.hand>0||S>.5&&O7(st)>.9&&turn)?1:0)-f.wild,-i*(raus?12:ruhig?12:3),i*H.gasZeit),hinein=X(-st*Nu(phi0)*1.3)*(f.hand>0?.25:1),driftet=X((O7(phi0)-.19)*8)*X((V-5)/4)*(1-hinein)*(f.hand>0?turn?1:X(.3+f.hand*1.4):.3),los=X(1-3*O7(st))*X(1-f.hand*1.4),zahm=X((V-15)/12),fangab=h1(h1(H.fangwinkel,K.fang*(1-.55*zahm),hinein),.1,los)+(K.anteil===0?.3*f.gas*hinein*K.drift*wild*(1-zahm):0),fangk=H.fangkraft*(1-.6*los),schub1=K.anteil===0?wild*f.gas*K.drift*(1-zahm):0,lupf=f.lupf=S>.5||hand?(S>.5&&O7(st)>.5&&V>8?1:0):at(0,f.lupf-i*1.8),wechsel=S<.1&&K.anteil===0?lupf*X(O7(st)*2-.6)*(.35+.65*K.drift)*(1-.5*zahm)*X((.32-O7(phi0))*8):0,anfahr=f.start=V<1.5&&!rueck?1:S>.5?at(0,f.start-i*(V>K.v[1]*.62||f.tk<1.05&&V>4?3:0)):0,heckH=K.wh+H.heckruhe*zahm-H.lastwechsel*wechsel;
 driftet>.4&&S>.5&&f.hand>0&&turn&&!raus&&(f.hand=at(f.hand,.8));
 // Heckantrieb mit Kraft kommt auch über Gas oder Lastwechsel quer, geführt wie nach der Handbremse
 K.anteil===0&&K.drift>.5&&S>.5&&!hand&&V>4&&V<32&&O7(phi0)>.15&&wild>.45+.5*K.esp&&turn*phi0<0&&(f.hand=at(f.hand,.4));
 f.ohne=turn?0:f.ohne+i;let bahn=f.bahn||0,hin=-st*Nu(phi0),weiter=f.hand>0&&S>.5&&turn&&hin>.3&&O7(phi0)>.05?X(K.drift*1.5-.5):0,halt=at(driftet,weiter*.7)*X(f.hand*4)*f.gas*(hand?0:1)*H.drifthilfe*K.drift;weiter>.3&&(f.hand=at(f.hand,.6));halt=f.halt=Du(halt,f.halt+i*2.5);
 f.anteil=K.anteil<1?K.anteil*(1-.6*driftet):1;// Allrad schickt im Drift mehr Kraft nach hinten
 // Zielwinkel des Drifts: Hineinlenken zieht ihn auf, Gegenlenken baut ihn ab, ohne Taste pendelt er sich ein
 f.winkel=halt>0?X(f.winkel+i*(O7(hin)>.25?hin*(hin>0?.55:.5):f.ohne<(heckdrift?H.driftFreiHeck:H.driftFrei)?Du(0,H.driftwinkel-f.winkel)*1.5:heckdrift?-.45:-.5),.03,H.driftMax):X(O7(phi0),.3,.5);
 // wer voll einlenkt, bekommt nicht den ganzen Schub: der Wagen zieht um die Ecke, statt geradeaus davonzuschießen
 {let q=st*st*X(V/5)*(1-at(K.anteil===0?X(wild*2-1)*(1-zahm)*X(K.drift*4-1):0,driftet,f.hand>0?1:0));if(q>0){let g=h1(16,h1(H.kurvenzug,H.kurvenzugEnde,X((at(f.rho[0],f.rho[1])-.75)*4)*(1-K.drift)),q);zug=X(zug,-g,g)}}
 let halten=!S&&V<.8&&f.luft===0,bremsdruck=at(f.bremse,halten?.5:0);
 if(warLuft>0){// Landehang voraus: Neigung des Geländes am erwarteten Aufsetzpunkt
  let hoch=at(0,yk-(B1[0]+B1[1]+B1[2]+B1[3])*.25),q=Du(3,(vy+Math.sqrt(at(0,vy*vy+20*hoch)))/10),mx1=x+vx*q,mz1=z+vz*q,v=at(V,.1),dx=V>3?vx/v:sa,dz=V>3?vz/v:-ca;
  f.az=X((O1(mx1+dx*1.4,mz1+dz*1.4,yk-1)-O1(mx1-dx*1.4,mz1-dz*1.4,yk-1))/2.8,-.26,.26)*(V>3?X(b/v,-1,1):1);f.nah=X(1-q*2.2)}
 for(let k=0;k<nn;k++){
  let teil=(k+1)/nn;sa=Tv(a),ca=Lu(a),b=vx*sa-vz*ca,A=vx*ca+vz*sa;V=Math.hypot(b,A);
  let B=O7(b),gwill=form*Du(Math.tan(e.winkel)*V/K.L,drehmax,mu*9*(1-.35*f.bremse)/at(V,2))*(ruecklauf?-1:1),phV1=Dj((A+K.lv*g1)/at(B,3)),phH=Dj((A-K.lh*g1)/at(B,3)),beta=Dj(A/at(B,2.5)),ziel=form*voll+zieh,gsoll=0;
  // Beim Einlenken laufen die Vorderräder dem Wagen nur so weit voraus, wie der Reifen Kraft bringt; mit gehaltener Taste schieben sie darüber hinaus
  if(!ruecklauf&&b>2){let q=sy0*(H.vorlauf+gehalten*H.vorlaufHalt)+X((5-b)/3)*.5;ziel=X(ziel,Du(0,phV1)-q,at(0,phV1)+q);
   // hält der Fahrer voll und hat das Heck noch Reserve, lenken die Vorderräder bis an ihren Scheitel
   let v1=Nu(st)*phV1,voller=X(O7(st)*5-4)*X((.95-O7(phH)/syh)*4)*(hand?0:gehalten);voller>0&&v1>0&&(q=v1+sy0*H.vorlauf,q>Nu(st)*ziel&&(ziel+=(Nu(st)*q-ziel)*voller))}
  // Gegenlenkhilfe: rutscht das Heck, laufen die Vorderräder von selbst in Bewegungsrichtung
  if(b>3&&phV1*phH>0){let rut=X((O7(phH)/syh-.95)/.8)*X((b-3)/4),kg=st*phV1>0?1:h1(H.gegenlenkFrei-H.gegenlenkGas*f.gas*driftet*(1-K.anteil),H.gegenlenk,O7(st));ziel=ziel*(st*phV1>0?1-.5*rut:1)+phV1*kg*rut*(hand?.3:1)}
  // Gewollter Drift mit Gas: die Vorderräder halten den Winkel, Tasten machen ihn größer oder kleiner
  if(halt>0&&b>4){let w1=-X(phH*20,-1,1),soll=-w1*f.winkel,g2=bahn+2.6*(beta-soll);gsoll=(g2-g1)*halt;ziel=h1(ziel,phV1+w1*.045+X((g2-g1)*.2,-.2,.2),halt)}
  ziel=X(ziel,-e.winkel*1.06,e.winkel*1.06);{let q=h*h1(7,3.4,X(f.hand*3)*(hand?0:1));delta+=X(ziel-delta,-q,q)}
  let cd=Lu(delta),sd=Tv(delta),Fx=0,Fy=0,Mz=0,Zs=0,Mn=0,Mw=0;sink=0;
  for(let o=0;o<2;o++){
   let l=o*2,r=l+1,vorn=o===0,arm=vorn?K.lv:-K.lh,hk=yk+arm*th,hkV=vy+arm*thV,
    b0=B0[l]+(B1[l]-B0[l])*teil,b1=B0[r]+(B1[r]-B0[r])*teil,wl=b0-hk-ly[l]*ph,wr=b1-hk-ly[r]*ph,vlr=(B1[l]-B0[l])/i-hkV-ly[l]*phV,vrr=(B1[r]-B0[r])/i-hkV-ly[r]*phV,
    // Feder, degressiver Dämpfer, Anschlagpuffer (schluckt beim Ausfedern das meiste), Stabilisator
    Zl=wl<=-K.haengt?0:at(0,ruh[l]*(K.feder*wl+G+K.daempf*(vlr<0?schwing*(1+X(wl*14,0,1.3))+zugst:schwing)*vlr/(1+O7(vlr)*.45)+(wl>K.puffer?vlr>0?K.pk*(wl-K.puffer)+K.pd*vlr:ruecks*K.pk*(wl-K.puffer):0))),
    Zr=wr<=-K.haengt?0:at(0,ruh[r]*(K.feder*wr+G+K.daempf*(vrr<0?schwing*(1+X(wr*14,0,1.3))+zugst:schwing)*vrr/(1+O7(vrr)*.45)+(wr>K.puffer?vrr>0?K.pk*(wr-K.puffer)+K.pd*vrr:ruecks*K.pk*(wr-K.puffer):0))),stab=vorn?K.stabV:K.stabH;
   if(Zl>0||Zr>0){let q=stab*(at(wr,-K.haengt)-at(wl,-K.haengt));Zl=at(0,Zl-q),Zr=at(0,Zr+q)}
   weg[l]=wl,weg[r]=wr;
   if(warLuft>0)sink=at(sink,Zl>0?vlr:0,Zr>0?vrr:0);
   Zs+=Zl+Zr,Mn+=arm*(Zl+Zr),Mw+=ly[l]*Zl+ly[r]*Zr;
   last[l]=Zl/(ruh[l]*G),last[r]=Zr/(ruh[r]*G);
   // Reifen: kombinierter Schlupf je Rad
   let vy1=A+arm*g1,c1=1,s1n=0,ant=vorn?f.anteil:1-f.anteil,ml=hand&&!vorn?mx*H.handHaftung:ant>0&&f.gas>.1&&!bremst?mx*K.zugh*(1+H.stufengriff*stufe):mx;
   for(let j=l;j<=r;j++){
    if(vorn){let q=sd*sd*ly[j]/K.L;c1=cd-q*sd,s1n=sd+q*cd}// kurveninneres Rad schlägt weiter ein
    let vx1=b-g1*ly[j],v1=vx1*c1+vy1*s1n,q1=vy1*c1-vx1*s1n,w1=w[j],den=at(O7(v1),O7(w1),3),N=Du(last[j],2.6),
     muN=mu*(vorn?1:heckH)*X(1-.1*(N-1),.72,1.12)*N*ruh[j]*9.81;
    relax=X(h*at(den/(vorn?H.einlauf:.42),560/den));qs[j]+=(-q1/den-qs[j])*relax;
    let ql=(w1-v1)/den,sl=ql/sx0,sq=qs[j]/(vorn?sy0:syh),ro=Math.sqrt(sl*sl+sq*sq),ff=ro>1e-3?fahrReifen(ro)/ro:2;
    vl[j]=v1,sx[j]=sl*Nu(v1||1),rho[j]=ro,kap[j]=muN*ml/mu*ff/(sx0*den),fy[j]=muN*ff*sq*(hand&&!vorn?H.handHaftung:vorn&&K.anteil===1?1-H.frontschub*f.gas*X(O7(sl)*2.5):1)}
   // Raddrehung implizit: Antrieb über Differenzial, Motor als Schwungmasse, dann Bremse
   // Traktionskontrolle: begrenzt die Kraft auf ein Vielfaches der gerade vorhandenen Haftung (über 1 drehen die Räder durch), mit wachsendem Schlupf weniger
   let T=warLuft>0&&O7(vorn?wv:wh)>B*1.08+1.5?0:zug*ant;
   if(T){let N=(last[l]*ruh[l]+last[r]*ruh[r])*9.81,q=X((O7(qs[l])+O7(qs[r]))*.6/(vorn?sy0:syh)),gr1=ml*N*(vorn?1:heckH)*(h1(H.griff,K.tk,anfahr)-at(0,K.tk-1)*zahm*anfahr+H.driftschlupf*at(driftet,schub1*H.gasdrift)-(.16-.1*driftet)*at(0,f.tk-1))*Math.sqrt(at(vorn?.015:.06,1-h1(h1(.96,K.esp+(at(.92,K.esp)-K.esp)*zahm,K.anteil===0||f.hand>0?wild:0),.25,driftet)*q*q))*h1(X(1.75-.75*f.tk,.12,1),1,at(K.anteil===0?wild:0,driftet,anfahr,f.hand>0?1:0))+(warLuft>0?.3:.15);T=X(T,-gr1,gr1)}
   T-=Nu(vorn?wv:wh)*motorbremse*ant;
   let m=K.radm,Jq=J*ant*.25,sp=ant>0?(vorn?K.sperreV:K.sperreH)*(.1+1.4*f.gas)+(Du(last[l],last[r])<.3?3*f.gas:0):0,kl=kap[l],kr=kap[r],a11=m+Jq+h*(kl+sp),a22=m+Jq+h*(kr+sp),a12=Jq-h*sp,
    r1=m*w[l]+Jq*(w[l]+w[r])+h*(kl*vl[l]+T*.5),r2=m*w[r]+Jq*(w[l]+w[r])+h*(kr*vl[r]+T*.5),det=a11*a22-a12*a12,wL=(r1*a22-r2*a12)/det,wR=(r2*a11-r1*a12)/det;
   let qA=(O7(qs[l])+O7(qs[r]))*.5/(vorn?sy0:syh);
   for(let j=l;j<=r;j++){
    let w1=j===l?wL:wR,kq=kap[j],N=last[j]*ruh[j],br=bremsdruck>0?bremsdruck*abs[j]*mx*9.81*1.32*at((N+(last[l]*ruh[l]+last[r]*ruh[r])*.5)*.5,.04)*(vorn?1.02:.9)*Math.sqrt(at(.12,1-Du(1,qA*qA*1.6))):0;
    if(hand&&!vorn)br=at(br,mx*9.81*2.2*ruh[j]);
    if(br>0){let q=h*br/(m+h*kq);w1=O7(w1)<=q?0:w1-Nu(w1)*q}
    let F1=kq*(w1-vl[j]),lim=Math.sqrt(at(.02,1-(fy[j]/at(1e-3,mu*1.12*N*9.81*(vorn?1:heckH)))**2))*ml*1.02*Du(N,2.6*ruh[j])*9.81;
    if(O7(F1)>lim){let ue=F1-Nu(F1)*lim,w2=w1+h*ue/(m+Jq);F1-=ue;w1=br>0&&w2*vl[j]<0?0:w2}
    w[j]=w1;W[j]+=h*w1;
    // ABS: Druck fällt über dem Scheitel, baut sich danach wieder auf
    if(bremsdruck>0&&B>2.5&&!(hand&&!vorn)){let q=sx[j]<-.35?Du(rho[j],-sx[j]+.6):0;abs[j]=X(abs[j]+h*X((1.3-q)*10,-10,5),.2,1)}else abs[j]=1;
    if(ant>0&&N>0){let q=vorn?O7(sx[j]):rho[j]*X(last[j]*1.7);tkS=at(tkS,q)}
    if(vorn){let q=sd*sd*ly[j]/K.L;c1=cd-q*sd,s1n=sd+q*cd}
    let Fq=fy[j],Fbx=F1*c1-Fq*s1n,Fby=F1*s1n+Fq*c1;Fx+=Fbx,Fy+=Fby,Mz+=arm*Fby-ly[j]*Fbx}
   {let q=vorn?(abs[0]+abs[1])*.5:Du(abs[2],abs[3]);abs[l]=abs[r]=q}
   if(!vorn){rutschH=at(rho[2]*X(last[2]*3),rho[3]*X(last[3]*3))}}
  f.tk+=(Du(tkS,8)-f.tk)*(1-Lj(-22*h));tkS=0;
  let boden=Zs>0,Fr=Fx,Fq=Fy,wind=K.cw/(faktor*faktor*faktor)*b*V+(boden?(K.roll+zaeh*(1+.05*V)+(s?.unwucht||0)*.023*V)*X(b*2,-1,1):0);
  // Hangabtrieb; am steilen Hang kostet der ganze Raddruck Tempo, sonst gäbe eine Böschung beim Hochfedern Energie dazu
  if(boden){let q=Du(Zs/G,1.5);f.vonRampe=fahrRampeAn;fahrRampeAn||(Fr-=G*X(Zs/G-1.5,0,H.hangzug)*f.hang*X((O7(f.hang)-.05)*20));Fr-=G*q*f.neig*(S>.5&&ug>1&&f.neig*(rueck?-1:1)>0?1-H.steighilfe*X((O7(f.neig)-.15)*6)*X((12-V)/5):1)+H.schrubb*st*st*(1-f.gas)*X(b/4,-1,1)*X((24-V)/6);Fq-=G*q*f.schr;
   // Gierhilfe: beruhigt das Wegdrehen gegen die Bahn und fängt Dreher, die Handbremse schaltet sie fast ab
   bahn=(Fy*b-Fx*A)/at(V*V,30);let frei=hand?.08:g1*beta>0?1+driftet:1-driftet*f.gas*(1-H.driftruhe),q2=(H.gierruhe*K.ruhe+H.gierruheSchnell*X((V-16)/34))*X((V-3)/6)*frei*(ruecklauf?2.2:1),q3=hand?0:(gwill*g1<0||O7(gwill)<O7(g1)*.8?H.folgRueck:H.folg*(1+1.6*X((9-V)/5))*X(1.7-O7(phH)/syh))*X((V-.7)/3)*(1-driftet)*(1-schub1*H.gasdrift)*(1-.8*wechsel)*(f.hand>0?turn?.15:h1(.15,1,X(1.6-f.hand*2)):1);
   Mz+=X(gsoll*H.driftdreh-(g1-bahn)*q2+(gwill-g1)*q3+st*wechsel*H.lupfdreh,-6,6)*K.traeg;
   if(b>3&&!hand&&O7(beta)>fangab)Mz+=(fangk*(O7(beta)-fangab)*Nu(beta)-1.4*g1*X((O7(beta)-fangab)*6))*K.traeg*X((V-3)/5);
   f.frei=0;
   {let g=Fx*b>0,q=(g?last[0]+last[1]:last[2]+last[3])*.5;Mn+=K.hs*(1+((g?K.nickG:K.nickB)-1)*X(q*3.4-.7))*Fx}Mn-=(V<1.2&&bremsdruck>0?-1:0)*K.daempf*.3*K.nickT*thV,Mw+=K.hw*Fy-K.wankD*phV-(f.land<.4?3*X(K.hs*1.8-.9):0)*phV*K.wankT;if(f.land<1.1){let q=f.gerade*X((1.1-f.land)*3)*X(1-6*O7(st))*(hand?0:1)*X((V-4)/6);q>0&&(Mz+=X((bahn-g1)*H.landGerade*q+beta*8*q,-6,6)*K.traeg)}f.luft=0;f.flugLenk=!1}
  else{// Luft: Drall bleibt, Gas hebt die Nase, Bremse senkt sie, Lenken dreht, dazu sanftes Ausrichten
   if(turn||hand)f.flugLenk=!0;f.luft+=h,f.frei+=h;let q=X(f.frei*4);
   Mn=(q*((f.az-.1-th)*H.luftRicht*(1+3*f.nah)+f.gas*Nu(go||1)*H.luftNase-at(f.bremse,hand?1:0)*H.luftBremse)-H.luftRuhe*(1+2*f.nah)*thV)*K.nickT;
   Mw=(q*(-.1*st-ph)*H.luftRoll-(2.2+2.8*q)*phV)*K.wankT;Mz=(q*st*H.luftDreh-.35*g1+(!f.flugLenk&&O7(st)<.05&&!hand&&b>4?X(beta*4,-.5,.5)*X(2-O7(beta)*14)-H.luftGerade*g1*X(1.5-O7(g1)*2):0))*K.traeg}
  schub&&!hand&&(Fr+=H.nitro*(.4+.6*leist)*X((spitze*1.13-b)/6)*(boden?1:.45));
  Fr-=wind;
  // Nick- und Wankgrenze: der Wagen kippt nie um
  if(O7(th)>.4)Mn-=(75*(th-Nu(th)*.4)+7*thV)*K.nickT;
  if(O7(ph)>.27)Mw-=(110*(ph-Nu(ph)*.27)+9*phV)*K.wankT;
  vx+=h*(sa*Fr+ca*Fq),vz+=h*(-ca*Fr+sa*Fq),g1+=h*Mz/K.traeg,a+=h*g1,x+=h*vx,z+=h*vz;
  // Straßennähe bei hohem Tempo: kleine Kuppen heben den Wagen nur kurz, richtige Sprünge bleiben unberührt
  let hoch=-(weg[0]+weg[1]+weg[2]+weg[3])*.25-K.haengt;f.gipfel=boden?0:at(f.gipfel,hoch);
  let kleb=Zs<G*.6&&f.gipfel<.75?H.kuppen*X((V-22)/25)*X(1.5-hoch*2.4):0;
  // Flug ohne Rampe: hoch über dem Boden fällt der Wagen schneller, und beim Abheben ist das Steigtempo begrenzt
  boden||f.vonRampe||(kleb+=H.boeschungZug*X((hoch-1)/2));
  if(!boden&&f.luft<.2&&!f.vonRampe){let q=ug>0?H.steigMax:H.steigMaxWeg;vy>q&&(vy-=h*25*(vy-q))}
  vy+=h*(Zs-(boden?fahrRampeAn&&last[0]+last[1]===0?h1(G,H.schwereKante,X((V-6)/3)):G:H.schwereLuft)-kleb),thV+=h*Mn/K.nickT,phV+=h*Mw/K.wankT,yk+=h*vy,th+=h*thV,ph+=h*phV;
  // Notanschlag: zu tief eingetauchte Räder schieben den Aufbau heraus, ohne Tempo zu erzeugen
  let dy=0,d1=0,d2w=0,e0=0,e1=0,e2=0;
  for(let j=0;j<6;j++){let bo;if(j<4)bo=B0[j]+(B1[j]-B0[j])*teil;else{// Bugunterkante: Boden aus den Radaufstandspunkten nach vorn verlängert
    if(th>-.05)break;bo=B1[j-4]+X((B1[j-4]-B1[j-2])/K.L,-.27,.27)*(lx[j]-K.lv)}
   let q=bo-yk-lx[j]*th-ly[j]*ph-(j<4?.2:.19);
   if(q>0){let p1=lx[j]/K.nickT,p2=ly[j]/K.wankT,q0=.5/(1+lx[j]*p1+ly[j]*p2),q1=q*q0,v1=vy+lx[j]*thV+ly[j]*phV-(j<4?(B1[j]-B0[j])/i:0);dy+=q1,d1+=q1*p1,d2w+=q1*p2;if(v1<0){let q3=-v1*q0;e0+=q3,e1+=q3*p1,e2+=q3*p2}}}
  yk+=dy,th+=d1,ph+=d2w,vy+=e0,thV+=e1,phV+=e2;f.neu>0&&(f.neu-=h,vy=Du(vy,2));
  FxM+=Fx/nn,FyM+=Fy/nn;if(boden&&warLuft>0&&!traf)traf=at(.01,sink),f.land=0,f.weich=X((sink-2.5)/4),f.hart=X((sink-8.6)/2.6),f.gerade=X(2-O7(beta)*14)}
 // Zustand zurückschreiben
 sa=Tv(a),ca=Lu(a),b=vx*sa-vz*ca,A=vx*ca+vz*sa,V=Math.hypot(b,A);
 if(f.luft===0&&!S&&V<.16&&O7(g1)<.12&&(O7(f.neig)<.12||bremsdruck>0)){x=t.x,z=t.z,a=t.a,vx=vz=g1=b=A=0;for(let k=0;k<4;k++)w[k]=0}
 let m=0,luft=f.luft;
 if(luft>0){if(!f.ab){f.ab=!0;f.ax0=x;f.az0=z;f.av0=V}if(luft>.07&&warLuft<=.07){let q=t.absprung;q.v=f.av0;q.x=f.ax0;q.z=f.az0}}
 else{if(warLuft>.07){t.aufprall=at(0,traf);t.aufprallZeit++;t.landung=at(t.landung||0,X((traf-1.6)/6.5));if(warLuft>.24){m=warLuft;vj(t,e,traf*H.landSchaden)}}f.ab=!1}
 t.landung=at(0,(t.landung||0)-i*2.4);t.jump=luft;t.ramp=fahrRampeAn;
 for(let k=0;k<4;k++){B0[k]=B1[k];
  let q=t.rad[k],la=last[k];q.weg=X(weg[k],-K.haengt,.2);q.last=la;q.boden=B1[k];q.rutsch=G2(q.rutsch,la>0?Du(rho[k],3)*X(la*1.7)*X(V/1.5+O7(w[k])/3):0,24,i);q.laengs=G2(q.laengs,la>0?X(sx[k],-2,2)*X(V/1.5+O7(w[k])/3):0,24,i)}
 let bv=(B1[0]+B1[1])*.5,bh=(B1[2]+B1[3])*.5,Yb=yk-K.cz*th,ref=bv+(bh-bv)*K.fw[0]/K.L;
 t.x=x;t.z=z;t.a=a;t.vx=vx;t.vz=vz;t.vy=vy;t.gieren=g1;t.y=at(ref,Yb-K.haengt);t.hub=Yb-t.y;t.hubV=vy;t.pitch=th;t.nickenV=thV;t.wankenV=phV;
 f.schief=s?(s.rad[0]+s.rad[2]-(s.rad[1]+s.rad[3]))*.023:0;t.roll=ph+f.schief;
 // Fahrbahnanteil und Aufbauanteil trennen; in der Luft hängt alles am Aufbau
 if(luft>.05)t.nicken*=Lj(-7*i),t.wanken*=Lj(-7*i),t.neigung=th-t.nicken,t.schrage=ph-t.wanken;
 else t.neigung=G2(t.neigung,f.neig,20,i),t.schrage=G2(t.schrage,f.schr,20,i),t.nicken=th-t.neigung,t.wanken=ph-t.schrage;
 f.delta=delta;f.bahn=bahn;t.side=A;t.radeinschlag=X(delta,-.744,.744);t.lastwechsel=G2(t.lastwechsel,FxM,16,i);t.querzug=G2(t.querzug||0,FyM,16,i);
 t.schwimm=V>1.5?Math.atan2(A,O7(b)):0;
 let gl=luft>0||V<3?0:at(X((rutschH-.95)/1.1),X((O7(t.schwimm)-.11)/.3));t.gleiten=G2(t.gleiten||0,gl,gl>(t.gleiten||0)?14:6,i);
 let ro=0;for(let k=0;k<4;k++)ro=at(ro,t.rad[k].rutsch);t.schlupf=G2(t.schlupf,X((ro-.8)*.62),12,i);t.spin+=b*i;t.speed=b;
 return m}
// Seiten und Rücken der Sprungrampe sind fest: Kreise des Wagens gegen das Rechteck, soweit es höher als der Wagen steht
function fahrRampenwand(t,e,R){
 if(t.ramp||!R||R.y-t.y>2.5)return 0;
 let r=e.w*.498,s=e.l*.472-r,sa=P6(t.a),ca=R6(t.a),ra=P6(R.a),rc=R6(R.a),hit=0;
 for(let o=-1;o<2;o++){
  let cx=t.x+sa*s*o,cz=t.z-ca*s*o,p=cx-R.x,q=cz-R.z,S=p*ra-q*rc,E=p*rc+q*ra,s0=at(-4.55,-4.55+(t.y+t.pitch*s*o-R.y+.36)/.253);
  if(s0>4.5)continue;
  let S1=X(S,s0,4.62),E1=X(E,-2.45,2.45),ds=S-S1,de=E-E1,d=Math.hypot(ds,de);
  if(d>=r)continue;
  if(d<.01){let u=2.45-O7(E),v=4.62-S;u<v?(ds=0,de=Nu(E||1),d=-u):(ds=1,de=0,d=-v)}else ds/=d,de/=d;
  let nx=ds*ra+de*rc,nz=-ds*rc+de*ra,m=Du(r-d,.07);t.x+=nx*m;t.z+=nz*m;let j=fahrStoss(t,nx,nz,cx-nx*r,cz-nz*r);j>3.32&&(R7(t,e,j,nx,nz,s*o,.9),t.stossDrehung=0);hit=at(hit,j)}
 return hit}
~~~~

#### fahrschritt

~~~~alt
function bB(t,e,n,i,r,s){let a=d2[e.type];if((e.groundTick=(e.groundTick||0)-i)<=0){e.groundTick=.13;let k=t.roads.project(e,"any",14);e.offroad=!k||k.d>k.edge.way.width*.5+2.35}let{fwd:o,abs:l,lat:c,brake:f,hand:u}=Fj(e,a,n,i,r,s),h=O1(e.x,e.z,e.y),d=null,p=h;J1(e.x,e.z,e.y)||(h-=4.6);for(let k of t.ramps){if(Math.abs(k.x-e.x)>6||Math.abs(k.z-e.z)>6)continue;let y=e.x-k.x,z=e.z-k.z,S=y*P6(k.a)-z*R6(k.a),E=y*R6(k.a)+z*P6(k.a);if(Math.abs(E)<2.47&&S>=-4.55&&S<=4.64){d=k,p=k.y+(S+4.55)*.253;break}}let m=0;d&&e.vy<=0&&e.y<p+.42?(e.y=p,e.ramp=!0,e.vy=0,e.jump=0):(e.ramp&&e.y>h+1.74&&(e.vy=3.72+l*.208,e.jump=.001),e.ramp=!1,e.vy-=22*i,e.y+=e.vy*i,e.y>h+.11&&e.vy>0||e.jump>0?e.jump+=i:e.y-h<.49&&(e.y=h,e.vy=0),e.y<=h&&(e.jump>.24&&(m=e.jump,vj(e,a,-e.vy)),e.jump=0,e.vy=0,e.y=h)),e.spin+=o*i;let x=a.radstand*.5,v=a.w*.397,b=P6(e.a),A=R6(e.a),g=X((O1(e.x+x*b,e.z-x*A,e.y)-O1(e.x-x*b,e.z+x*A,e.y))/(2*x),-.255,.255),M=X((O1(e.x+v*A,e.z+v*b,e.y)-O1(e.x-v*A,e.z-v*b,e.y))/(2*v),-.162,.162);Gj(e,a,i,g,M,r);let w=N7(t,e,!0);return e.speed=e.vx*P6(e.a)-e.vz*R6(e.a),{force:w,impact:m,drift:Math.abs(c)>3.96&&Math.hypot(o,c)>8.6&&e.jump===0}}
~~~~

~~~~neu
function bB(t,e,n,i,r,s){
 let a=d2[e.type];
 if((e.groundTick=(e.groundTick||0)-i)<=0){e.groundTick=.13;e.offroad=!0;let k=wf1(t,e);e.offroad=k==="Gras";e.untergrund=k==="Gras"?3:k==="Kies"?2:k==="Pflaster"?1:0;e.naesse=H3?.shader&&H3.quality!=="spar"?X((H3.naesse*.01-.1)/.9):0}
 let R=null;for(let k of t.ramps)if(Math.abs(k.x-e.x)<11&&Math.abs(k.z-e.z)<11){R=k;break}
 let m=fahrSchritt(e,a,n,i,r,s,R),w=N7(t,e,!0);
 if(R)w=Math.max(w,fahrRampenwand(e,a,R));
 e.speed=e.vx*P6(e.a)-e.vz*R6(e.a);
 return{force:w,impact:m,drift:e.jump===0&&Math.abs(e.schwimm)>.2&&Math.hypot(e.vx,e.vz)>8.3&&e.speed>3}}
~~~~

#### wandstoss

~~~~alt
let x=e.vx*h+e.vz*d;if(x<0){let v=u?1:1.184;e.vx-=x*h*v,e.vz-=x*d*v,
~~~~

~~~~neu
let x=e.vx*h+e.vz*d,w=e.amSteuer?fahrStoss(e,h,d,n-h*r,i-d*r):0;if(x<0||w>0){let v=u?1:1.184;e.amSteuer?x=-w:(e.vx-=x*h*v,e.vz-=x*d*v),
~~~~

#### wanddelle

~~~~alt
l=Math.max(l,f.hit),f.hit>3.32&&R7(e,i,f.hit,f.nx,f.nz,c,f.breite)}return l}
~~~~

~~~~neu
l=Math.max(l,f.hit);if(f.hit>3.32){let u=e.stossDrehung;R7(e,i,f.hit,f.nx,f.nz,c,f.breite),e.amSteuer&&(e.stossDrehung=u)}}return l}
~~~~

#### wagenstoss

~~~~alt
if(t.vx+=c*A,t.vz+=f*A,
~~~~

~~~~neu
if(t.amSteuer&&(t.stossDrehung=0,fahrDreh(t,i,c*A,f*A,P6(t.a)*u-c*i.w*.47,-R6(t.a)*u-f*i.w*.47),fahrStossRuck(t,c*A,f*A)),t.vx+=c*A,t.vz+=f*A,
~~~~

#### blechschaden

~~~~alt
R7(t,i,m*x*1.41,c,f,u,.577)
~~~~

~~~~neu
R7(t,i,m*x*(t.amSteuer?1.06:1.41),c,f,u,.577)
~~~~

#### festnahme

~~~~alt
s&&this.stun<=0?e/3.22:
~~~~

~~~~neu
s&&this.stun<=0?e/(i.gas>.4?4.8:3.22):
~~~~

#### streifenabstand

~~~~alt
if(d<28||e.traffic.list.some(
~~~~

~~~~neu
if(d<28||Math.hypot(n.vx,n.vz)>30&&d<2.2*Math.hypot(n.vx,n.vz)&&(h.x-n.x)*ma(n.a)>(h.z-n.z)*xa(n.a)||e.traffic.list.some(
~~~~

#### abstellen

~~~~alt
n.vx=n.vz=n.vy=n.speed=n.roll=n.pitch=n.steer=0,n.side=0,n.braking=!1,n.y=O1(n.x,n.z,n.y),n.jump=0,n.ramp=!1
~~~~

~~~~neu
n.vx=n.vz=n.vy=n.speed=n.roll=n.pitch=n.steer=0,n.side=0,n.braking=!1,n.y=O1(n.x,n.z,n.y),n.jump=0,n.ramp=!1,fahrAbstellen(n,this.world.ramps)
~~~~

#### driftweg

~~~~alt
this.isDrift=u,u)this.driftTime+=e;
~~~~

~~~~neu
this.isDrift=u,u)this.driftTime||(this.driftX=r.x,this.driftZ=r.z,this.driftWeg=0),this.driftTime+=e,this.driftWeg=Math.max(this.driftWeg,Math.hypot(r.x-this.driftX,r.z-this.driftZ));
~~~~

#### driftgeld

~~~~alt
Math.floor(this.driftTime*28)
~~~~

~~~~neu
Math.floor(Math.min(this.driftTime,.5+this.driftWeg/6)*28*(this.driftFaktor=Math.hypot(this.driftX-(this.driftX0??1e9),this.driftZ-(this.driftZ0??1e9))<80?Math.max(.125,this.driftFaktor*.5):1)),q=(this.driftX0=this.driftX,this.driftZ0=this.driftZ)
~~~~

#### touchstick

~~~~alt
s.u=Math.abs(A)<.122?0:X(A,-1,1),s.v=Math.abs(g)<.12?0:X(-g,-1,1)
~~~~

~~~~neu
s.u=Math.sign(A)*X((Math.abs(A)-.12)/.88),s.v=-Math.sign(g)*X((Math.abs(g)-.12)/.88)
~~~~

#### wagen0

~~~~alt
bremsen:12.3,max:44,acc:15,
~~~~

~~~~neu
bremsen:12.1,max:69.4,acc:7,
~~~~

#### wagen1

~~~~alt
bremsen:10.1,max:31,acc:12.5,
~~~~

~~~~neu
bremsen:11,max:50,acc:3.6,
~~~~

#### wagen2

~~~~alt
bremsen:11.2,max:39,acc:14.5,
~~~~

~~~~neu
bremsen:11,max:69.4,acc:5.8,
~~~~

#### wagen3

~~~~alt
bremsen:9.1,max:29,acc:9.5,
~~~~

~~~~neu
bremsen:9.2,max:46.4,acc:2.9,
~~~~

#### wagen5

~~~~alt
bremsen:13.6,max:54,acc:18,
~~~~

~~~~neu
bremsen:12.7,max:88.9,acc:9,
~~~~

#### spitze_lkw

~~~~alt
maxSpeed:43.1,
~~~~

~~~~neu
maxSpeed:49.2,
~~~~

#### spitze_stadt

~~~~alt
maxSpeed:40.3,
~~~~

~~~~neu
maxSpeed:46.1,
~~~~

#### spitze_klein

~~~~alt
maxSpeed:48.6,
~~~~

~~~~neu
maxSpeed:54.4,
~~~~

### Kamera, Räder, Rauch, Ton und Vibration beim Fahren (`gefuehl`)

#### helfer

~~~~alt
function IZ(t,e){let{scene:n,camera:i,
~~~~

~~~~neu
// Aufsetzen nach Luftfahrt: liefert die Sinkgeschwindigkeit in m/s, sonst 0. m merkt sich den Stand je Zuhörer.
function fahrAufsetzen(m,t){
 let luft=t.jump||0,auf=0;
 if(m.wagen!==t)m.wagen=t,m.zahl=t.aufprallZeit,m.luft=luft,m.sink=0;
 if(t.aufprallZeit!==void 0)t.aufprallZeit!==m.zahl&&(m.zahl=t.aufprallZeit,auf=t.aufprall||0);
 else if(m.luft>.09&&luft<.02)auf=Math.min(9,m.sink);
 m.luft=luft;m.sink=luft>.02?Math.max(0,-(t.vy||0)):0;
 return auf;
}
// Federarbeit: schnellste Radbewegung gegen den Aufbau in m/s, für Räder am Boden
function fahrFedern(m,t,E){
 let W=t.rad,h=0,p=m.weg??=new Float32Array(4);if(!W)return 0;
 if(E<.002)return m.tempo||0;
 for(let q=0;q<4;q++)h=Math.max(h,Math.abs(W[q].weg-p[q])/E*(W[q].last>.02?1:.25)),p[q]=W[q].weg;
 if(m.traeger!==t)m.traeger=t,h=0;
 return m.tempo=h;
}
var fahrGlatt=t=>(t=X(t),t*t*(3-2*t));
// Verfolgerkamera: Sie folgt der Fahrtrichtung mit Verzug, nicht dem Heck. So sieht man den Wagen
// einlenken, querstehen und springen. b ist der Kamerazustand, das Ergebnis liegt in b.fahrt.
function fahrKamera(b,t,E,hinten,wackelt,D){
 let f=b.fahrt??={wagen:null,kurs:0,dreh:0,um:0,py:0,wy:0,mit:0,ny:0,nv:0,stoss:0,luft:0,ax:0,av:0,ay:0,neig:0,fein:0,m:{},yaw:0,zug:0,quer:0,hoch:0,kipp:0,ecke:0,schau:0,vor:0,blick:0,zx:0,zy:0},
 x=Math.sin(t.a),z=Math.cos(t.a),vf=t.vx*x-t.vz*z,vs=t.vx*z+t.vz*x,v=Math.hypot(vf,vs),inLuft=t.jump>.04,
 // Bewegungsrichtung an der Hinterachse: rollt sie sauber, ist der Winkel null
 quer=v>.6?Math.atan2(vs-(inLuft?0:(t.gieren||0)*d2[t.type].radstand*.5),vf):0,
 folgt=fahrGlatt((v-3)/5)*(1-fahrGlatt((Math.abs(quer)-1.8)/.8)),ziel=t.a+folgt*.86*X(quer,-1.35,1.35),auf=fahrAufsetzen(f.m,t);
 if(!b.ready||f.wagen!==t||Math.abs(t.y-f.py)>7){
  // Frisch gesetzt: sofort richtig. Gerade eingestiegen: vom bisherigen Blick weiter.
  let da=b.ready&&f.wagen!==t;f.wagen=t;
  f.um=b.offset;f.kurs=da?b.yaw-b.offset-(b.reverse?_:0):ziel;f.dreh=f.ny=f.nv=f.stoss=f.luft=f.mit=f.ax=f.av=f.ay=f.neig=f.fein=f.ecke=f.schau=0;f.py=f.wy=t.y;auf=0;
 }
 // Gieren: ab rund 60 km/h deutlicher Verzug (Gewicht), in der Stadt flinker, damit die Zielstraße ins Bild kommt; je größer der Winkel, desto kräftiger
 let d=t3(ziel,f.kurs),stadt=X((16.4-v)/5)*(1-X((Math.abs(quer)-.35)*4)),zieht=1.8+3.15*stadt+2*X((v-26)/28)+(vf<-1?1.5:0)+(12+5*stadt)*d*d;
 f.dreh=G2(f.dreh,X(d*zieht+(vf>1?.46*stadt*folgt*(t.gieren||0):0),-2.9,2.9),13,E);
 let schritt=f.dreh*E;if(schritt*d>0&&Math.abs(schritt)>Math.abs(d))schritt=d,f.dreh*=.5;
 f.kurs+=schritt;f.um=G2(f.um,b.offset,9,E);f.yaw=f.kurs+f.um+(hinten?_:0);
 // Um die Ecke schauen: bei gehaltener Lenkung schwenkt nur der Blick voraus, der Wagen bleibt von der Seite zu sehen. Kurze Tipper zählen nicht.
 let st=X(t.steer||0,-1,1),eck=vf>1.5&&!hinten&&st*(t.gieren||0)>0?st*Math.abs(st)*X((v-2)/5)*X((16-v)/5)*(1-X((Math.abs(quer)-.35)*4)):0;
 f.ecke=G2(f.ecke,eck,8,E);f.schau=G2(f.schau,1.5*f.ecke,6.5,E);
 // Höhe: am Boden dicht dran. Im Steigflug träge, der Wagen steigt im Bild. Im Fall fällt die Kamera mit und steht
 // beim Aufsetzen still, so sieht man ihn einsinken statt hochhüpfen.
 f.luft=G2(f.luft,inLuft?1:0,inLuft?9:3.4,E);f.mit=G2(f.mit,inLuft?X(-(t.vy||0)/2.2):0,inLuft?16:7,E);
 f.py+=f.mit*(t.y-f.wy);f.wy=t.y;
 let h=t.y-f.py;f.py=G2(f.py,t.y,h1(13,h>0?2.1+3.1*f.mit:5,f.luft)+2.1*h*h*(1-f.mit),E);
 // Landung staucht die Kamera kurz nach dem Wagen, eine gedämpfte Feder fängt sie ab
 auf>1.2&&wackelt&&(f.stoss=X((auf-1)*.3,0,2.4));
 let druck=f.stoss*(1-Math.exp(-E*15));f.stoss-=druck;f.nv-=druck;
 for(let q=Math.ceil(E*90-.01),s=E/Math.max(1,q);q-->0;)f.nv-=s*(118*f.ny+12.6*f.nv),f.ny=X(f.ny+s*f.nv,-.62,.24);
 // Gewicht: Gas zieht den Wagen weg, Bremsen holt ihn heran, beides federt nach. Die Kamera geht beim Bremsen mit hinunter und
 // blickt nicht nach, sonst verschluckt sie das Nicken. Kurven tragen den Wagen nach außen.
 for(let q=Math.ceil(E*90-.01),s=E/Math.max(1,q),z=X(t.lastwechsel||0,-13,9);q-->0;)f.av+=s*(64*(z-f.ax)-9.6*f.av),f.ax+=s*f.av;
 f.ay=G2(f.ay,X(t.querzug||0,-13,13),4.2,E);
 f.neig=G2(f.neig,((t.schrage||0)*.3+(t.wanken||0)*.34)*(1-f.luft),9,E);
 let g=X((v-5)/50.5);
 f.zug=wackelt?X(f.ax*.058,-.55,.6)-.95*X((v-14)/44)+1.2*f.luft:0;f.hoch=wackelt?X(f.ax*(f.ax<0?.065:.045),-.55,.3)*(1-f.luft)-1.15*f.luft:0;f.kipp=wackelt?X(f.ax*-.006,-.04,.05)*(1-f.luft):0;f.quer=wackelt?X(f.ay*.06,-.6,.6):0;
 f.blick=14.5*g**1.12+(t.boosting?8:0)+X(f.ax*.24,-2.4,2)+2.6*f.luft;
 // Fahrbahn spüren: feines Zittern nach Tempo, Belag und Federarbeit
 let u=t.untergrund||0,rau=(u===3?.017:u===2?.012:u===1?.0062:.0016)*X(v/13)+.0062*X((v-22)/36)**2+X((fahrFedern(f.m,t,E)-.12)*.016,0,.016);
 f.fein=G2(f.fein,wackelt?rau*(1-f.luft):0,7,E);
 f.zx=f.fein*(Math.sin(D*67)+.7*Math.sin(D*109+1.3));f.zy=f.fein*(Math.sin(D*83+.6)+.7*Math.sin(D*121));
 return f;
}
// Lage der Schattenfläche unter dem Wagen: durch die vier Bodenpunkte unter den Rädern, am Boden wie in der Luft, sonst
// schneidet sie Kuppe und Hang mit harter Kante. In der Luft etwas höher. Liegen die Punkte weit auseinander (Rampenkante),
// gilt am Boden die Neigung der Fahrbahn und in der Luft flach der tiefste Punkt.
var fahrFlaeche={x:0,nk:0,wk:0};
function fahrSchatten(p,m){
 let R=p.rad,F=fahrFlaeche,a=R[0].boden,b=R[1].boden,c=R[2].boden,d=R[3].boden,luft=p.jump>.02,tief=Math.min(a,b,c,d),x=(a+b+c+d)*.25;
 if(Math.max(a,b,c,d)-tief<1.3)F.x=x+X((p.y-x)*.15,0,.1),F.nk=Math.atan((a+b-c-d)*.5/m.radstand),F.wk=Math.atan((b+d-a-c)*.5/(m.w*.8));
 else F.x=luft?tief:x,F.nk=luft?0:p.neigung||0,F.wk=luft?0:p.schrage||0;
 return F;
}
// Radmitte über ihrer Ruhelage im Wagen: Steht das Rad auf, endet der Reifen genau auf dem Boden darunter
// (auch auf Bordstein und Rampe), sonst gilt der Federweg. fuss ist die Höhe des Wagennullpunkts.
function fahrRad(t,q,k,r,fuss){
 let w=t.rad[q],s=w.weg||0,p=t.pitch||0,o=t.roll||0,
 a=((((w.boden??-1e9)+.018+r-fuss+k[2]*Math.sin(p))/Math.cos(p))-k[0]*Math.sin(o))/Math.cos(o)-k[1];
 if(w.last>.02&&Math.abs(a-s)<.3)s=a;else if(a>s&&a-s<.3)s=a;
 // Beim SL liegt die Haube knapp über dem Reifen
 return X(s,-.16,t.type===10?.088:.145);
}
// Qualm, Staub und Erde je Rad nach Schlupf und Belag. neu(x,y,z,vx,vy,vz,groesse,zeit,art,farbe,deckkraft,boden)
var FAHR_KIES=[.62,.575,.49],FAHR_ERDE=[.4,.345,.25],FAHR_STAUB=[.56,.48,.35],FAHR_RAUCH=[.74,.73,.72],FAHR_KRUME=[.115,.083,.05],FAHR_GRUEN=[.12,.19,.06];
function fahrQualm(t,e,g,E,neu,zufall){
 let m=g.rad??={voll:new Float32Array(4),m:{}},v=Math.hypot(t.vx,t.vz),s=Math.sin(t.a),c=Math.cos(t.a),u=t.untergrund||0,nass=t.naesse||0,spar=H3.quality==="spar",auf=fahrAufsetzen(m.m,t),r=()=>2*zufall()-1;
 // Aufsetzen: Jedes Rad wirft einmal, sobald es wirklich trägt
 if(auf>1.8)m.wucht=X((auf-1)/6.5),m.offen=15,m.frist=.45;
 m.frist=(m.frist||0)-E;
 for(let q=0;q<4;q++){
  let w=t.rad[q];if(w.last<.06){m.voll[q]=0;continue}
  if(m.offen&1<<q&&w.last>.3){m.offen&=~(1<<q);if(m.frist>0)fahrAufschlag(t,e,q,m.wucht,u,nass,spar,neu,zufall)}
  let L=w.laengs||0,S=w.rutsch||0,schnell=v+(L>.25?11*X(L):0),kraft,menge;
  if(u<2)kraft=X((S-1.08)/.85)*X((schnell-4)/9)*X(.3+.7*w.last)*(1-.75*nass),menge=kraft*(spar?13:33);
  else kraft=X(.42*X((v-4)/20)+X((S-.75)/1.05)*X((schnell-2)/9))*(1-.8*nass),menge=kraft*(spar?9:u===2?24:19);
  m.voll[q]=Math.min(4,m.voll[q]+menge*E);
  if(m.voll[q]<1)continue;
  let k=e.data?.r[q],a=k?k[0]:(q%2?.414:-.414)*e.w,b=k?k[2]:(q<2?-.5:.5)*e.radstand,x=t.x+c*a-s*b,z=t.z+s*a+c*b,y=w.boden??t.y,
  // Durchdrehende Räder werfen nach hinten
  wurf=-(L>.1?1.2+3.4*X(L):.5)*(u<2?.45:1);
  for(;m.voll[q]>=1;m.voll[q]--){
   let px=x+r()*.13,pz=z+r()*.13;
   if(u<2){
    let h=.735+r()*.04;
    neu(px,y+.13,pz,t.vx*.14+s*wurf+.23+r()*.45,.32+zufall()*.65,t.vz*.14-c*wurf+r()*.45,.33+.42*kraft+zufall()*.26,.8+zufall()*(.45+.55*kraft),0,[h+.025,h+.018,h+.011],.14+.27*kraft,y);
   }else{
    let f=u===2?FAHR_KIES:FAHR_ERDE,h=.9+zufall()*.2;
    neu(px,y+.11,pz,t.vx*.2+s*wurf+.23+r()*.6,.45+zufall()*.8,t.vz*.2-c*wurf+r()*.6,.36+.5*kraft+zufall()*.3,.7+zufall()*.8,0,[f[0]*h,f[1]*h,f[2]*h],.1+.23*kraft,y);
    // Krumen und Steinchen fliegen mit, wenn das Rad wirklich gräbt
    if(S>.95&&zufall()<(spar?.35:.7))neu(px,y+.08,pz,t.vx*.35+s*wurf*1.9+r()*1.5,1.4+zufall()*2.7*kraft,t.vz*.35-c*wurf*1.9+r()*1.5,.018+zufall()*.036,.9+zufall()*.8,2,u===2?FAHR_KIES:zufall()<.4?FAHR_GRUEN:FAHR_KRUME,1,y);
   }
  }
 }
}
// Landung: Wolke und Brocken je Rad. Sie fliegen mit und zur Seite weg, sonst wären sie sofort hinter der Kamera.
function fahrAufschlag(t,e,q,wucht,u,nass,spar,neu,zufall){
 let s=Math.sin(t.a),c=Math.cos(t.a),k=e.data?.r[q],a=k?k[0]:(q%2?.414:-.414)*e.w,b=k?k[2]:(q<2?-.5:.5)*e.radstand,seite=a>0?1:-1,x=t.x+c*a-s*b,z=t.z+s*a+c*b,y=t.rad[q].boden??t.y,
 weich=u>1,f=u===2?FAHR_KIES:u===3?FAHR_STAUB:FAHR_RAUCH,r=()=>2*zufall()-1,staub=(1-.75*nass)*(spar?1.5:1),n=spar?1+Math.round(1.6*wucht):Math.round((weich?4:2)+(weich?8:4)*wucht);
 for(let i=0;i<n;i++){
  let quer=seite*(.7+zufall()*2.2)*(.55+.6*wucht),mit=.42+zufall()*.3,h=.9+zufall()*.2,g=(weich?.62:.5)+zufall()*(weich?.62:.35)*(.5+wucht);
  neu(x+c*seite*.16+r()*.2,y+.16+zufall()*.12,z+s*seite*.16+r()*.2,t.vx*mit+c*quer+r()*.5,(.35+zufall()*1.5)*(.4+.7*wucht),t.vz*mit+s*quer+r()*.5,g,(weich?1.05:.8)+zufall()*.75,0,[f[0]*h,f[1]*h,f[2]*h],(weich?.24+.27*wucht:.16+.2*wucht)*staub,y);
 }
 if(weich)for(let i=spar?1:Math.round(3+5*wucht);i-->0;){
  let quer=seite*(.4+zufall()*2.6),mit=.6+zufall()*.35;
  neu(x+r()*.15,y+.09,z+r()*.15,t.vx*mit+c*quer+r()*.8,1.3+zufall()*3.4*(.3+wucht),t.vz*mit+s*quer+r()*.8,.025+zufall()*.05,1.1+zufall()*.9,2,u===2?FAHR_KIES:zufall()<.45?FAHR_GRUEN:FAHR_KRUME,1,y);
 }
}
// Vibration: Gamepad bei Landung, Aufprall, ABS, Rutschen und Kanten; Handy nur bei harten Schlägen.
var fahrRuck={wagen:null,crash:0,frist:0,m:{}};
function fahrVibration(g,E,ein,opt){
 let V=fahrRuck,t=g.car;V.frist-=E;
 if(!t){V.wagen=null;return}
 let auf=fahrAufsetzen(V.m,t),hub=fahrFedern(V.m,t,E);
 if(V.wagen!==t)V.wagen=t,V.crash=g.lastCrash;
 let schlag=auf>1.8?X((auf-1.2)/7.5):0;
 if(g.lastCrash!==V.crash)V.crash=g.lastCrash,schlag=Math.max(schlag,.8);
 if(!opt.motion||!(ein.pad||ein.touch))return;
 try{
  if(ein.pad){
   let st=0,sw=0,dauer=0;
   if(schlag>.04)st=.3+.7*schlag,sw=.25+.5*schlag,dauer=80+150*schlag,V.frist=.14;
   else if(V.frist<=0&&t.rad){
    let R=t.rad,v=Math.hypot(t.vx,t.vz),vo=Math.max(R[0].rutsch,R[1].rutsch),hi=Math.max(R[2].rutsch,R[3].rutsch),u=t.untergrund||0;
    if(t.jump>.03||v<1&&!(t.gas>.3))return;
    sw=(t.braking&&!t.blockade&&vo>.85&&v>3?.42:0)+.24*X((Math.max(vo,hi)-1)/1.1)+(u>1?.05*X(v/14):0);
    st=X((hub-.45)/1.5)*.55+.16*X((hi-1.1)/.8);dauer=115;V.frist=.1;
    if(st+sw<.07)return;
   }else return;
   let pad=navigator.getGamepads?.().find(q=>q?.connected),m=pad?.vibrationActuator;
   m?.playEffect?.("dual-rumble",{startDelay:0,duration:dauer,strongMagnitude:X(st),weakMagnitude:X(sw)})?.catch?.(()=>{});
  }else if(schlag>.42)navigator.vibrate?.(Math.round(18+42*schlag));
 }catch{}
}
// Sprungweite für die Meldung, sofern das Fahrmodell den Absprungpunkt kennt
function fahrWeite(t){let a=t?.absprung,w=a?Math.hypot(t.x-a.x,t.z-a.z):0;return w>1&&w<400?" · "+w.toLocaleString("de-DE",{maximumFractionDigits:w<10?1:0})+" m":""}
function IZ(t,e){let{scene:n,camera:i,
~~~~

#### kamera-blick

~~~~alt
let r1=P.a+b.offset+(G?_:0),j=!b.ready||b.reverse!==G;F=j?r1:F+t3(r1,F)*(1-Math.exp(-E*(O?6.4:N?7.51:V?28:9.75))),b.reverse=G,
~~~~

~~~~neu
let r1=P.a+b.offset+(G?_:0),j=!b.ready||b.reverse!==G,fk=O?fahrKamera(b,O,E,G,T.motion,D):null;
if(fk)F=fk.yaw,t1+=fk.zug,c1+=fk.hoch,Q+=fk.quer;else F=j?r1:F+t3(r1,F)*(1-Math.exp(-E*(N?7.51:V?28:9.75))),b.fahrt&&(b.fahrt.wagen=null);
b.reverse=G,
~~~~

#### kamera-hoehe

~~~~alt
M1=P.y+b.focus,Z1=Math.atan2(
~~~~

~~~~neu
M1=(fk?fk.py+fk.ny:P.y)+b.focus,Z1=Math.atan2(
~~~~

#### kamera-verdeckung

~~~~alt
if(b.occlude=x1,x1<1){let w1=X(x1-.063,0,1);
~~~~

~~~~neu
if(b.occlude=x1,x1=x1<1?X(x1-.063,0,1):1,b.nah=!O||j||x1<(b.nah??1)?x1:G2(b.nah,x1,3.4,E),b.nah>.998&&(b.nah=1),b.nah<1){let w1=b.nah;
~~~~

#### kamera-zittern

~~~~alt
i.position.y+=a1*w3(D*107),
~~~~

~~~~neu
i.position.y+=a1*w3(D*107),fk&&(i.position.x+=fk.zx,i.position.y+=fk.zy,A.y+=fk.kipp,fk.vor=fk.schau*b.nah-fk.quer*(1-b.nah),A.x+=fk.vor*p1,A.z+=fk.vor*g1),
~~~~

#### kamera-blickfeld

~~~~alt
+X(I/46)*7+(P.boosting&&T.motion?6:0);
~~~~

~~~~neu
+(fk&&T.motion?fk.blick:X(I/46)*7+(P.boosting&&T.motion?6:0));
~~~~

#### kamera-neigung

~~~~alt
i.rotateZ(X((O?O.roll:0)*.322+(N?P.bank:0)*.046,-.075,.075))
~~~~

~~~~neu
i.rotateZ(X(fk?fk.neig:N?P.bank*.046:0,-.075,.075))
~~~~

#### rad-hoehe

~~~~alt
L=k[1]+X(-M+D*k[2]-N*k[0],-.106,.114)-P*.067,C=k[0]-T*P*.097,
~~~~

~~~~neu
fs=b.rad?fahrRad(b,R,k,O,i.position.y):0,L=k[1]+(b.rad?fs:X(-M+D*k[2]-N*k[0],-.106,.114))-P*.067,C=k[0]-T*(P*.097+.45*X(fs-.03,0,.12)),
~~~~

#### rad-sturz

~~~~alt
+.03*P*to((b.spin||0)*2.87)-N*.77,
~~~~

~~~~neu
+.03*P*to((b.spin||0)*2.87)-N*.77*(b.rad?X(b.rad[R].last*2):1)+T*.32*fs,
~~~~

#### fahrer

~~~~alt
c.children[0].rotation.set(-.018+(b.nicken||0)*.62,-(b.steer||0)*.366,(b.roll||0)*-.51,"YXZ")
~~~~

~~~~neu
c.position.y=fs1[r.id][1]+X((b.hub||0)*-.22,-.02,.022),c.children[0].rotation.set(-.018+X((b.lastwechsel||0)*.0105,-.13,.1),-(b.steer||0)*.366,X((b.querzug||0)*.011,-.13,.13)-(b.schrage||0)*.4,"YXZ")
~~~~

#### qualm

~~~~alt
if(A===m.car&&A.jump===0&&(m.isDrift||
~~~~

~~~~neu
if(A===m.car&&A.rad)fahrQualm(A,M,g,x,u,i);else if(A===m.car&&A.jump===0&&(m.isDrift||
~~~~

#### qualm-lage

~~~~alt
return r.count=0,r.layers.set(2),r.instanceMatrix.setUsage(
~~~~

~~~~neu
// Qualm liegt über Reifenspuren (0) und Bodenschatten (1), aber unter dem Leuchten (4, 5)
r.renderOrder=n.transparent?2:0;return r.count=0,r.layers.set(2),r.instanceMatrix.setUsage(
~~~~

#### qualm-boden

~~~~alt
c.fromArray([g.art,M,g.w,g.vz,
~~~~

~~~~neu
c.fromArray([g.art,M,g.w,g.art?g.vz:g.grund??-1e3,
~~~~

#### qualm-hoehe

~~~~alt
varying vec3 info;
   void main(){
      vec4 v=instanceMatrix[0]
~~~~

~~~~neu
varying vec3 info;
   varying float hoch;
   void main(){
      hoch=1.;
      vec4 v=instanceMatrix[0]
~~~~

#### qualm-lot

~~~~alt
mitte.xy+=mat2(cos(a),sin(a),-sin(a),cos(a))*(k*weg);
~~~~

~~~~neu
vec2 e=mat2(cos(a),sin(a),-sin(a),cos(a))*(k*weg);
         mitte.xy+=e;
         hoch=(p.y+dot(e,viewMatrix[1].xy)-v.w)/(.45*weg.y);
~~~~

#### qualm-weich

~~~~alt
varying vec3 info;
   float zufall(vec2 v){
~~~~

~~~~neu
varying vec3 info;
   varying float hoch;
   float zufall(vec2 v){
~~~~

#### funken-seite

~~~~alt
vec2 e=vec2(dir.y,-dir.x);
~~~~

~~~~neu
vec2 e=vec2(-dir.y,dir.x);
~~~~

#### qualm-saum

~~~~alt
farbe.a*rand*zart
~~~~

~~~~neu
farbe.a*rand*zart*smoothstep(.05,1.,hoch)
~~~~

#### ton-werte

~~~~alt
var ig=class{constructor(e,n,i,r){
~~~~

~~~~neu
// Reifen, ABS, Fahrwerk und Landung für den Fahrton. S ist der Klang, das Ergebnis liegt in S.fahr.
function fahrTon(S,t,v,E,zeit){
 let f=S.fahr??={vorn:0,hinten:0,abs:0,takt:0,arbeit:0,weg:new Float32Array(4),sperre:[0,0],m:{},wagen:null};
 f.auf=0;
 if(!t?.rad){f.vorn=f.hinten=f.abs=f.takt=f.arbeit=0;f.wagen=null;return f}
 let R=t.rad,neu=f.wagen!==t;f.wagen=t;f.auf=fahrAufsetzen(f.m,t);
 // Quietschen: ab .9 der Haftungsgrenze leise, darüber zügig lauter; das stärkere Rad der Achse zählt.
 // Laut wird es erst mit Tempo: beim Abbiegen in der Stadt nur ein Zirpen, durchdrehende und blockierte Räder schreien immer
 let achse=a=>{let s=0;for(let q=a;q<a+2;q++){let w=R[q],rollt=v+(w.laengs>.25?11*X(w.laengs):0)+(t.blockade&&a?6:0);s=Math.max(s,X((w.rutsch-.9)/.8)**1.3*X(w.last*1.5)*X((rollt-3)/13)*(1-.36*X((w.laengs||0)/Math.max(.6,w.rutsch))))}return s},
 sv=achse(0),sh=achse(2),nah=(a,b)=>G2(a,b,b>a?15:9,E);
 f.vorn=nah(f.vorn,sv);f.hinten=nah(f.hinten,sh);
 // ABS rattert, solange die Bremse an der Grenze regelt
 f.abs=G2(f.abs,t.braking&&!t.blockade&&v>3&&Math.min(R[0].laengs,R[1].laengs)<-.45&&Math.max(R[0].rutsch,R[1].rutsch)>.82?1:0,18,E);
 f.takt=f.abs>.04?Math.max(0,Math.sin(zeit*82)):0;
 // Fahrwerk: schnelles Einfedern poltert, Vorder- und Hinterachse nacheinander
 let summe=0;
 for(let a=0;a<2;a++){let h=0;for(let q=2*a;q<2*a+2;q++){let g=neu||E<=0?0:(R[q].weg-f.weg[q])/Math.max(E,.004);f.weg[q]=R[q].weg;h=Math.max(h,g*X(R[q].last*2));summe+=Math.abs(g)*.25}
  if(h>.72&&v>1&&!f.auf&&zeit>f.sperre[a]){f.sperre[a]=zeit+.12;let l=X((h-.62)/2.3);S.impuls(196-14*a,58,.125,.05+.27*l,.95),h>1&&S.impuls(905,410,.062,.09*l,1.2,.004)}}
 f.arbeit=G2(f.arbeit,neu?0:X(summe/1.1),10,E);
 return f;
}
var ig=class{constructor(e,n,i,r){
~~~~

#### ton-schlupf

~~~~alt
this.schlupf=G2(this.schlupf,b*o*X(n/4),12.8,i);let A=this.schlupf,g=r?.schaden?.unwucht||0;this.luft&&!a&&r&&n>2.3&&(this.impuls(311,59,.296,.409,.674),this.impuls(1101,506,.167,.197,1.119,.041)),this.luft=a;
~~~~

~~~~neu
let ft=fahrTon(this,r,n,i,s),fr=!!r?.rad;
this.schlupf=fr?Math.max(ft.vorn,ft.hinten):G2(this.schlupf,b*o*X(n/4),12.8,i);let A=this.schlupf,g=r?.schaden?.unwucht||0;
if(fr){if(ft.auf>1.3){let q=X((ft.auf-1)/8);this.impuls(311-90*q,59,.24+.12*q,.1+.42*q,.674),this.impuls(1101,506,.167,.05+.2*q,1.119,.041),q>.35&&this.impuls(92,41,.2,.34*q,1.2,.012)}}
else this.luft&&!a&&r&&n>2.3&&(this.impuls(311,59,.296,.409,.674),this.impuls(1101,506,.167,.197,1.119,.041));this.luft=a;
~~~~

#### ton-poltern

~~~~alt
+.524*k)*(1+.19*x),.03)
~~~~

~~~~neu
+.524*k+.42*ft.arbeit)*(1+.19*x),.03)
~~~~

#### ton-reibung

~~~~alt
+A*(p?.102:.071)+.04*v*g)*(1+.156*x))
~~~~

~~~~neu
+A*(p?.102:.071)*(1-.55*ft.abs*ft.takt)+.04*v*g)*(1+.156*x))
~~~~

#### ton-abs

~~~~alt
this.stelle(this.ruetteln.pegel,o*g*(.015+.028*k),.021),this.stelle(this.ruetteln.hz,tr(27,w*5),.041);
~~~~

~~~~neu
this.stelle(this.ruetteln.pegel,o*(g*(.015+.028*k)+.03*ft.abs*ft.takt),ft.abs>.04?.009:.021),this.stelle(this.ruetteln.hz,ft.abs>.2?64:tr(27,w*5),.041);
~~~~

#### ton-quietschen

~~~~alt
this.stelle(this.quietsch.hz,y,.029),this.stelle(this.pfeifen.hz,1.49*y+129*F3(s*24.6),.023),this.stelle(this.quietsch.pegel,1.384*A*m*(1+.152*x),.038),this.stelle(this.pfeifen.pegel,.816*A*m*(1-.121*x),.041);
~~~~

~~~~neu
// Vorn pfeift es hell, hinten schreit es tief. Nasse Straße schluckt das meiste.
if(fr){let q=m*(1-.62*(r.naesse||0)),V=ft.vorn*(1-.6*ft.abs*ft.takt),K=ft.hinten;
this.stelle(this.quietsch.hz,612+365*K+129*c+x*150,.029),this.stelle(this.pfeifen.hz,1235+560*V+205*c+118*F3(s*24.6),.023),
this.stelle(this.quietsch.pegel,(1.27*K+.16*V)*q*(1+.152*x),.036),this.stelle(this.pfeifen.pegel,(.79*V+.13*K)*q*(1-.121*x),.036)}
else this.stelle(this.quietsch.hz,y,.029),this.stelle(this.pfeifen.hz,1.49*y+129*F3(s*24.6),.023),this.stelle(this.quietsch.pegel,1.384*A*m*(1+.152*x),.038),this.stelle(this.pfeifen.pegel,.816*A*m*(1-.121*x),.041);
~~~~

#### ton-last

~~~~alt
M=X(h*.82+tr(0,e.lastwechsel||0)*.021+
~~~~

~~~~neu
M=X(h*(e.rad&&e.jump>.03?.5:.84)+tr(0,e.lastwechsel||0)*(e.rad?.03:.021)+
~~~~

#### ton-schalten

~~~~alt
this.impuls(369,72,.19,.207+.127*this.gas,1.04),this.impuls(961,395,.116,.089,1.28,.032)
~~~~

~~~~neu
this.impuls(369,72,.19,e.rad?.085+.23*this.gas:.207+.127*this.gas,1.04),this.impuls(961,395,.116,e.rad?.04+.05*this.gas:.089,1.28,.032)
~~~~

#### vibration

~~~~alt
b.night=L,w(S,E,R,T),
~~~~

~~~~neu
b.night=L,w(S,E,R,T),fahrVibration(S,E,R,T),
~~~~

#### sprungweite

~~~~alt
this.give(Math.round(f*43),"Sprung")
~~~~

~~~~neu
this.give(Math.round(f*43),"Sprung"+fahrWeite(r))
~~~~

#### aufstand-lage

~~~~alt
function o(c,f,u,h,d,p,m){if(r.count>=256)return;s.position.set(c,f+.053,u),s.rotation.y=-h,
~~~~

~~~~neu
s.rotation.order="YXZ";function o(c,f,u,h,d,p,m,nk=0,wk=0){if(r.count>=256)return;s.position.set(c,f+.053,u),s.rotation.set(nk,-h,wk),
~~~~

#### aufstand-hoehe

~~~~alt
x=e.top(p.x,p.z,.16,p.y+.22),v=.73-X((p.y-x)*.23,0,.67);if(o(p.x,x,p.z,p.a,m.w*1.35,m.l*1.14,v),
~~~~

~~~~neu
rd=p.rad,fl=rd?fahrSchatten(p,m):null,nk=fl?fl.nk:0,wk=fl?fl.wk:0,x=fl?fl.x:e.top(p.x,p.z,.16,p.y+.22),v=.73-X((p.y-x)*(rd?.34:.23),0,.67);if(o(p.x,x,p.z,p.a,m.w*1.35,m.l*1.14,v,nk,wk),
~~~~

#### aufstand-raeder

~~~~alt
o(p.x+g*Math.cos(p.a)-M*Math.sin(p.a),x,p.z+g*Math.sin(p.a)+M*Math.cos(p.a),p.a,.62,.86,v*.71)
~~~~

~~~~neu
let rw=rd?.[(A>0?2:0)+(b>0?1:0)];o(p.x+g*Math.cos(p.a)-M*Math.sin(p.a),rw?rw.boden:x,p.z+g*Math.sin(p.a)+M*Math.cos(p.a),p.a,.62,.86,v*.71*(!rw||rw.last>.02?1:X(.8-(p.y-rw.boden)*1.6)),nk,wk)
~~~~

### FPS und Ruckler (`tempo`)

#### takt

~~~~alt
function bK(t){
~~~~

~~~~neu
// Anzeigetakt schätzen, Zeitstempel glätten und bei "auto" die Auflösung nach der Bildzeit wählen.
var BILDTAKT=(()=>{
 let P=0,vor=0,rest=0,ruhig=[],lauf=[],anders=0,zeiten=[],summe=0,ruhe=3,uhr=0,lahm=0,gut=0,fremd=0,frei=0,vorher=null,sperre=0,sperrzeit=60,sperrM=0;
 const ST=[1,.92,.84,.76,.68,.6],F6=50/3,warte=ST.map(()=>6),hoch=ST.map(()=>-1e3);
 let mittel=(l,m,w=.25)=>{let s=0,n=0;for(let d of l)Math.abs(d-m)<w*m&&(s+=d,n++);return n?s/n:m},
 // Langsamer als 60 Hz zählt nur, was im Menü gemessen wurde, und höchstens 20,5 ms. Sonst bremst eher die Grafikkarte.
 takt=()=>Math.min(P||F6,Math.max(F6*1.02,Math.min(frei,20.5))),
 // Bis .84 zählt der Anzeigetakt, darunter wird nur noch für 60 Bilder verkleinert.
 ziel=i=>ST[i]>=.84?takt():Math.max(takt(),F6);
 function leeren(){zeiten.length=summe=lahm=0;vorher=null}
 return{
  // Im Menü ist die Grafikkarte frei, dort zeigt sich der wahre Takt.
  leerlauf(t){
   let d=t-vor;vor=t;ruhe=Math.max(ruhe,1.5);zeiten.length&&leeren();
   if(!(d>2&&d<45)){ruhig.length=0;return}
   if(ruhig.push(d)<50)return;
   ruhig.sort((a,b)=>a-b);let m=ruhig[20];
   if(ruhig[40]<m*1.3){let q=mittel(ruhig,m);!P||q<P*1.12||++anders>1?(P=frei=q,anders=0):0}
   ruhig.length=0;
  },
  neu(){vor=rest=lauf.length=0;ruhe=Math.max(ruhe,1.5);leeren()},
  // Schwankende Zeitstempel auf ganze Takte legen; der Rest fließt langsam nach oder geht ins nächste unrunde Bild, damit keine Zeit verloren geht.
  glatt(e){
   let d=e*1e3,m=P?Math.round(d/P):0;
   if(d<45&&lauf.push(d)>47){
    lauf.sort((a,b)=>a-b);let q=lauf[6],h=lauf[24];
    if(!P||q<P*.93&&lauf[2]>q*.8)P=P?mittel(lauf,q,.12):Math.min(mittel(lauf,q,.12),F6*1.02);
    // Anderer Bildschirm: gleichmäßige Zeiten, die kein Vielfaches des alten Takts sind.
    fremd=q>1.16*P&&lauf[42]<1.2*q&&Math.abs(h/P-Math.round(h/P))>.12?fremd+1:0;fremd>1&&(P=Math.min(mittel(lauf,h),Math.max(P,F6*1.02)),fremd=0);
    lauf.length=0;
   }
   if(m<1||m>6||Math.abs(d-m*P)>Math.min(.16*P,2.4)){let z=Math.max(rest,-.5*d);rest-=z;return e+z*.001}
   P+=(d/m-P)*.04;rest=X(rest+d-m*P,-1.5*P,1.5*P);let z=X(rest*.05,-.01*P,.01*P);rest-=z;return(m*P+z)*.001;
  },
  // Liefert die neue Stufe oder 0.
  regeln(e,jetzt){
   let d=e*1e3;uhr+=e;if(d>250){ruhe=Math.max(ruhe,.8);leeren();return 0}
   if(ruhe>0){ruhe-=e;return 0}
   zeiten.push(d);summe+=d;if(summe<900||zeiten.length<18)return 0;
   zeiten.sort((a,b)=>a-b);let n=zeiten.length,med=zeiten[n>>1];
   // Einzelne Aussetzer gehören dem Nachladen, nicht der Auflösung. Häufen sie sich, zählen sie mit.
   let s=0,k=0,spaet=0,i=0;for(let z of zeiten)z<2.5*med&&(s+=z,k++);let M=k<.9*n?summe/n:s/k;
   for(let j=1;j<ST.length;j++)Math.abs(ST[j]-jetzt)<Math.abs(ST[i]-jetzt)&&(i=j);
   for(let z of zeiten)z>1.5*ziel(i)&&spaet++;spaet/=n;let dauer=summe*.001;zeiten.length=summe=0;
   if(vorher){
    // Brachte die kleinere Fläche nichts, kann das am ganzzahligen Bildtakt liegen: einmal ganz klein versuchen.
    // Hilft auch das nicht, bremst nicht die Grafikkarte: zurück und eine Weile ruhen lassen.
    let v=vorher,tief=M>1.12*F6?ST.length-1:2;vorher=null;
    if(M>v.M*(1-.25*(1-(ST[i]/v.s)**2))){lahm=gut=0;ruhe=.6;
     if(i<tief){vorher=v;return ST[tief]}
     sperre=uhr+sperrzeit;sperrM=M;sperrzeit=Math.min(600,sperrzeit*2);return v.s}
    sperrzeit=60;
   }
   let zuviel=j=>M>1.12*ziel(j)||M>1.04*ziel(j)&&spaet>.1,ab=Math.min(i+1,ST.length-1);
   if(zuviel(i)&&(zuviel(ab)||uhr-hoch[i]<9)){
    gut=0;if(ab===i||uhr<sperre&&M<1.3*sperrM||++lahm<2&&M<1.6*ziel(i)&&uhr-hoch[i]>9)return 0;
    lahm=0;uhr-hoch[i]<45?warte[i]=Math.min(300,warte[i]*2.5):warte[i]=Math.max(6,warte[i]*.5);
    uhr-hoch[i]>9&&M*(ST[ab]/ST[i])**2>1.05*ziel(ab)&&ab<ST.length-1&&ziel(ab+1)*1.12<M&&ab++;
    vorher={M,s:ST[i]};ruhe=.6;return ST[ab];
   }
   lahm=0;
   // Wieder schärfer, sobald der Takt länger gehalten wird. Scheitert der Versuch, wächst die Wartezeit.
   if(!i||spaet>.04||M>1.05*takt()&&M*(ST[i-1]/ST[i])**2>ziel(i-1)){gut=0;return 0}
   if((gut+=dauer)<warte[i-1])return 0;
   gut=0;hoch[i-1]=uhr;ruhe=.6;return ST[i-1];
  }
 }
})();
function bK(t){
~~~~

#### schleife-menue

~~~~alt
if(T1.mode!=="game"){navigator.getGamepads?.().some(a=>a?.connected)&&T1.input.poll(1/60);return}let e=og?Math.max(1e-4,(t-og)*.001):.01667,n=X(e,1e-4,.12);og=t;
~~~~

~~~~neu
if(T1.mode!=="game"){T1.mode==="loading"||T1.mode==="vergleich"?BILDTAKT.neu():BILDTAKT.leerlauf(t),navigator.getGamepads?.().some(a=>a?.connected)&&T1.input.poll(1/60);return}let e=og?Math.max(1e-4,(t-og)*.001):.01667,n=X(BILDTAKT.glatt(e)+lg,1e-4,.12);og=t;if(n<1/420){lg=n;return}lg=0;
~~~~

#### schleife-schritte

~~~~alt
let r=T1.game;lg+=n;let s=1/90;for(;lg>=s&&T1.mode==="game";)r.step(s,i),lg-=s;if(T1.mode==="game"&&(T1.scene.render
~~~~

~~~~neu
let r=T1.game,s=Math.max(1,Math.ceil(n*90-.04));
// Die Bildzeit in gleiche Teile von höchstens 1/90 s zerlegen: Jedes Bild zeigt genau seine eigene Dauer.
for(let a=s;a--&&T1.mode==="game";)r.step(n/s,i);
if(H3.quality==="auto"&&T1.mode==="game"){let a=BILDTAKT.regeln(e,ir);a&&a!==ir&&(ir=a,T1.view.resize(a),T1.view.fast=a<.78);let o=ir<.78?1024:1536;T1.view.light.size!==o&&T1.view.light.setShadow(o)}
if(T1.mode==="game"&&(T1.scene.render
~~~~

#### schleife-altregler

~~~~alt
if(F1("bilder").hidden=!H3.fps,F1("bilder").textContent=a+" FPS",H3.quality==="auto"){let o=X(ir+(a<50?-.085:a>66?.039:0),.6,1);Math.abs(o-ir)>.014&&(T1.view.resize(o),ir=o),T1.view.fast=ir<.78;let l=ir<.78?1024:1536;T1.view.light.size!==l&&T1.view.light.setShadow(l)}cd=0,cg=0}
~~~~

~~~~neu
F1("bilder").hidden=!H3.fps,F1("bilder").textContent=a+" FPS",cd=0,cg=0}
~~~~

#### programmwahl

~~~~alt
let N1=v1.get(K),A1=v.state.lights,K1=v.state.shadowsArray,u2=A1.state.version,v2=x1.getParameters(K,A1.state,K1,b1,R1)
~~~~

~~~~neu
let N1=v1.get(K),A1=v.state.lights,K1=v.state.shadowsArray,u2=A1.state.version,
// Sonderfälle (Knochen, Morphs, Umgebung, Licht) gehen weiter den vollen Weg.
zw=R1.geometry&&!R1.isSkinnedMesh&&!R1.isBatchedMesh&&!R1.isPoints&&!R1.morphTexture&&!R1.geometry.morphAttributes.position&&!R1.geometry.morphAttributes.normal&&!R1.geometry.morphAttributes.color&&!R1.geometry.attributes.tangent&&!R1.geometry.attributes.color&&!K.envMap&&!K.isMeshStandardMaterial&&K.clipping!==!0&&H1.numPlanes===0?R1.isInstancedMesh?R1.instanceColor!==null?2:1:0:-1,
zr=y===null?g.outputColorSpace:y.isXRRenderTarget===!0?y.texture.colorSpace:ze,zt=K.toneMapped&&(y===null||y.isXRRenderTarget===!0)?g.toneMapping:m9,zm=zw<0?null:N1.zweige?.[zw];
if(zm&&zm.version===K.version&&zm.licht===u2&&zm.werfer===K1.length&&zm.nebel===b1.fog&&zm.umgebung===b1.environment&&zm.raum===zr&&zm.ton===zt&&zm.seite===K.side&&zm.uniforms===N1.uniforms&&N1.needsLights===!1)
return N1.lightsStateVersion=u2,N1.zweig=zm,N1.uniformsList=zm.liste,N1.currentProgram=zm.programm,OT(K,zm.werte),zm.programm;
let v2=x1.getParameters(K,A1.state,K1,b1,R1)
~~~~

#### programmwahl-merken

~~~~alt
N1.currentProgram=L2,N1.uniformsList=null,L2}function RT(K){if(K.uniformsList===null){let b1=K.currentProgram.getUniforms();K.uniformsList=Ds.seqWithValue(b1.seq,K.uniforms)}
~~~~

~~~~neu
N1.currentProgram=L2,N1.uniformsList=null,N1.zweig=zw<0?null:(N1.zweige??=[])[zw]={version:K.version,licht:u2,werfer:K1.length,nebel:b1.fog,umgebung:b1.environment,raum:zr,ton:zt,seite:K.side,uniforms:N1.uniforms,programm:L2,werte:v2,liste:null},L2}function RT(K){if(K.uniformsList===null){let b1=K.currentProgram.getUniforms();K.uniformsList=Ds.seqWithValue(b1.seq,K.uniforms),K.zweig&&(K.zweig.liste=K.uniformsList)}
~~~~

#### reihenfolge

~~~~alt
o.outputColorSpace=n1.LinearSRGBColorSpace,o.autoClear=!0,o.info.autoReset=!1;
~~~~

~~~~neu
o.outputColorSpace=n1.LinearSRGBColorSpace,o.autoClear=!0,o.info.autoReset=!1;
// Gleiche Programmart zusammen zeichnen, darin weiter von vorn nach hinten: große Bauten zuerst, dann die Reihen.
let art=t1=>t1.isInstancedMesh?t1.instanceColor?2:1:0;
o.setOpaqueSort((t1,o1)=>t1.groupOrder-o1.groupOrder||t1.renderOrder-o1.renderOrder||t1.material.id-o1.material.id||art(t1.object)-art(o1.object)||t1.z-o1.z||t1.id-o1.id);
~~~~

#### matrizen-einmal

~~~~alt
d.u.sichtziel.value.set(t1.x,t1.y+1.23,t1.z),d.day(o1,r1,j),
~~~~

~~~~neu
d.u.sichtziel.value.set(t1.x,t1.y+1.23,t1.z),d.day(o1,r1,j),
// Weltmatrizen einmal je Bild, nicht erneut für Schatten, Spiegelung und Hauptbild.
l.updateMatrixWorld(),l.matrixWorldAutoUpdate=!1,
~~~~

#### matrizen-frei

~~~~alt
I.zeichnen(i,G.fast)};function Q()
~~~~

~~~~neu
I.zeichnen(i,G.fast),l.matrixWorldAutoUpdate=!0};function Q()
~~~~

#### streifen

~~~~alt
function SU(t,e){let n=document.getElementById("bild-ortsboden");
~~~~

~~~~neu
// Große Bilder streifenweise in die Grafikkarte laden, damit kein Bild auf eine ganze Textur wartet.
// STREIFEN: geprüft für [entpacktes Bild, Leinwand]; sonst bleibt es beim Laden am Stück.
var STREIFEN=[!1,!1];STREIFEN.o=null;
function leertextur(t,e,n,i,s){let r=new n1.Texture({width:e,height:n});return r.isFramebufferTexture=!0,r.generateMipmaps=r.flipY=!1,s&&(r.minFilter=n1.LinearFilter),r.anisotropy=i,r.needsUpdate=!0,t.initTexture(r),r}
function streifen(t,e,n,i,r,s){
 let a=t.getContext();t.state.bindTexture(a.TEXTURE_2D,t.properties.get(e).__webglTexture);
 a.pixelStorei(a.UNPACK_FLIP_Y_WEBGL,s),a.pixelStorei(a.UNPACK_PREMULTIPLY_ALPHA_WEBGL,!1),a.pixelStorei(a.UNPACK_COLORSPACE_CONVERSION_WEBGL,a.NONE),a.pixelStorei(a.UNPACK_SKIP_ROWS,i);
 a.texSubImage2D(a.TEXTURE_2D,0,0,i,e.image.width,r,a.RGBA,a.UNSIGNED_BYTE,n),a.pixelStorei(a.UNPACK_SKIP_ROWS,0);
}
function verkleinern(t,e){let n=t.getContext();t.state.bindTexture(n.TEXTURE_2D,t.properties.get(e).__webglTexture),n.generateMipmap(n.TEXTURE_2D)}
async function streifenprobe(t){
 STREIFEN.o=t;let e=t.getContext(),n=document.createElement("canvas"),i=n.getContext("2d",{alpha:!1});n.width=n.height=256;
 for(let s=0;s<4;s++)i.fillStyle="rgb("+(40+60*s)+",0,0)",i.fillRect(0,64*s,256,64);
 let r=(s,a)=>{
  let o=leertextur(t,256,256,1),l=e.createFramebuffer(),c=new Uint8Array(1024);e.getError();
  for(let f=0;f<256;f+=64)streifen(t,o,s,f,64,a);
  t.state.bindFramebuffer(e.FRAMEBUFFER,l),e.framebufferTexture2D(e.FRAMEBUFFER,e.COLOR_ATTACHMENT0,e.TEXTURE_2D,t.properties.get(o).__webglTexture,0),e.readPixels(9,0,1,256,e.RGBA,e.UNSIGNED_BYTE,c),t.state.bindFramebuffer(e.FRAMEBUFFER,null),e.deleteFramebuffer(l),o.dispose();
  return e.getError()===0&&[0,1,2,3].every(f=>Math.abs(c[(f*64+32)*4]-220+60*f)<4);
 };
 try{STREIFEN[1]=r(n,!0)}catch{}
 try{let s=await createImageBitmap(n,{imageOrientation:"flipY",premultiplyAlpha:"none"});STREIFEN[0]=r(s,!1),s.close()}catch{}
}
function SU(t,e,gk){let n=document.getElementById("bild-ortsboden");
~~~~

#### streifen-probe

~~~~alt
t.ortsboden=SU(d.u,n)
~~~~

~~~~neu
await streifenprobe(o),t.ortsboden=SU(d.u,n,o)
~~~~

#### boden-aufraeumen

~~~~alt
g=e?768:2048;function M(){for(let[P,O]of l)u.has(P)||(O.dispose(),l.delete(P));for(let P of c.keys())!u.has(P)&&!h.has(P)&&c.delete(P)}
~~~~

~~~~neu
g=e?768:2048,strom=!e&&STREIFEN[0],B=new Map;
function M(){for(let[P,O]of l)u.has(P)||(O.dispose(),l.delete(P));for(let[P,O]of B)u.has(P)||(O.b.close(),O.t?.dispose(),B.delete(P));for(let P of c.keys())(strom||!u.has(P))&&!h.has(P)&&c.delete(P)}
// Je Bild ein Streifen, unter dem Spieler vier. Erst die fertige Kachel wird gezeigt.
function nach(P,alles){
 if(!B.size)return;
 let O=B.get(P),nah=!!O;O||([P,O]=B.entries().next().value);
 let N=O.b,D=alles?99:nah?4:1;
 if(!O.t&&(O.t=leertextur(gk,N.width,N.height,4),!alles))return;
 for(;D--&&O.y<N.height;O.y+=256)streifen(gk,O.t,N,O.y,Math.min(256,N.height-O.y),!1);
 O.y>=N.height&&(verkleinern(gk,O.t),N.close(),B.delete(P),l.set(P,O.t));
}
~~~~

#### boden-laden

~~~~alt
fL(P).then(I=>j7("ortsboden",g,I)).then(I=>{(u.has(P)||h.has(P))&&(c.set(P,I),v++)}).catch(
~~~~

~~~~neu
fL(P).then(async I=>{
 // Für den Boden außerhalb der Hauptschleife entpacken, für die Karte wie bisher als Bild halten.
 // Kommt der andere Bedarf erst während des Ladens dazu, gleich mit erledigen.
 for(;;){
  if(strom&&u.has(P)&&!l.has(P)&&!B.has(P)){
   let G=await j7("ortsboden",g,I,"gpu");
   if(!u.has(P))G.close?.();else if(G.close)B.set(P,{b:G,t:null,y:0});else{let U=new n1.Texture(G);U.anisotropy=4,U.needsUpdate=!0,l.set(P,U)}
  }else if((h.has(P)||!strom&&u.has(P))&&!c.has(P)){let G=await j7("ortsboden",g,I);(u.has(P)||h.has(P))&&(c.set(P,G),v++)}
  else return;
 }
}).catch(
~~~~

#### boden-anfordern

~~~~alt
function k(P){if(!(P<0||f.has(P)||c.has(P)))return
~~~~

~~~~neu
function k(P,plan){if(!(P<0||f.has(P)||(plan||!strom?c.has(P):l.has(P)||B.has(P))))return
~~~~

#### boden-umfeld

~~~~alt
function y(P){let N=Math.max(e?546:756,
~~~~

~~~~neu
function y(P){
// Der Ortsvergleich zeichnet nur auf Anforderung, dort alles auf einmal fertigstellen.
if(B.size)if(T1.mode==="vergleich")for(;B.size;)nach(-1,!0);else nach(Da(P.x,P.z));
let N=Math.max(e?546:756,
~~~~

#### boden-binden

~~~~alt
function z(P){if(!u.has(P)||!c.has(P))return!1;let O=l.get(P);O||(
~~~~

~~~~neu
function z(P){if(!u.has(P))return!1;let O=l.get(P);if(!O&&(strom||!c.has(P)))return!1;O||(
~~~~

#### boden-plan

~~~~alt
h.add(Z);let H=k(Z);H&&I.push(H)
~~~~

~~~~neu
h.add(Z);let H=k(Z,!0);H&&I.push(H)
~~~~

#### boden-bereit

~~~~alt
function T(){return Promise.all([...u].map(P=>s[P].laedt))}
~~~~

~~~~neu
function T(){return Promise.all([...u].map(P=>s[P].laedt)).then(()=>{for(;B.size;)nach(-1,!0)})}
~~~~

#### boden-stand

~~~~alt
zentrum:c.get(Da(p,m))?.width||0
~~~~

~~~~neu
zentrum:(l.get(Da(p,m))?.image||c.get(Da(p,m)))?.width||0
~~~~

#### netz-scheiben

~~~~alt
mesh(e){return new B3(this.geometry(),e)}};function TD(t){
~~~~

~~~~neu
mesh(e){return new B3(this.geometry(),e)}
// Wie mesh(), gibt aber nach jedem Feld die Kontrolle ab.
*netz(e){
 let n=new F2;n.setAttribute("position",new h2(this.p,3)),yield,n.setAttribute("normal",new h2(this.n,3)),yield,n.setAttribute("tint",new Jr(this.co,3,!0)),yield;
 let i=new h2(this.t,3);if(this.fenster)for(let r=0;r<this.fenster.length;r+=2){let s=this.fenster[r],a=this.fenster[r+1]/1024;for(let o=0;o<12;o+=3)i.array[s+o]+=a}
 n.setAttribute("detail",i),yield,n.setIndex(this.idx),yield;
 let r=n.attributes.position.array,s=[1/0,1/0,1/0],a=[-1/0,-1/0,-1/0],o=0;for(let l=0;l<r.length;l++){let c=l%3,f=r[l];f<s[c]&&(s[c]=f),f>a[c]&&(a[c]=f)}
 let[l,c,f]=s.map((u,h)=>(u+a[h])*.5);for(let u=0;u<r.length;u+=3)o=Math.max(o,(r[u]-l)**2+(r[u+1]-c)**2+(r[u+2]-f)**2);
 return n.boundingSphere=new n1.Sphere(new n1.Vector3(l,c,f),Math.sqrt(o)),new B3(n,e);
}};function TD(t){
~~~~

#### block-netz-a

~~~~alt
let r1=G.count?G.mesh(n):null;
~~~~

~~~~neu
let r1=G.count?yield*G.netz(n):null;
~~~~

#### block-netz-fern

~~~~alt
yield;let J=G.count?G.mesh(n):null;J&&(J.layers.set(2)
~~~~

~~~~neu
yield;let J=G.count?yield*G.netz(n):null;J&&(J.layers.set(2)
~~~~

#### block-netz-b

~~~~alt
let a1=c1[$].mesh(n);c1[$]=null
~~~~

~~~~neu
let a1=yield*c1[$].netz(n);c1[$]=null
~~~~

#### block-netz-c

~~~~alt
let j=o1.count?o1.mesh(n):null;if(o1=null,yield,N.ground||(N.ground=DV(L,C,n,e),t.add(N.ground.mesh)),N.ground.change(I?r?1024:1792:F?512:144),S(N.m),S(N.f),r1)
~~~~

~~~~neu
let j=o1.count?yield*o1.netz(n):null;if(o1=null,yield,N.ground||(N.ground=DV(L,C,n,e),N.ground.mesh.visible=!1,t.add(N.ground.mesh)),yield,yield*N.ground.change(I?r?1024:1792:F?512:144),S(N.m),r1)
~~~~

#### plan-scheiben

~~~~alt
function m(b){if(h!==b){if(x(),h=b,c=vt(new n1.CanvasTexture(NV(t,e,b,i))),c.anisotropy=b>=768?4:1,b>=512){let A=b>=768?3:2,g=_0*A,M=OV(i.geo,t,e,T2,Q2,A);M&&(f=vt(new n1.DataTexture(M,g,g)),f.minFilter=f.magFilter=n1.LinearFilter,f.needsUpdate=!0)}if(b>=768){let A=NV(t,e,T2,i,!0),g=A.getContext("2d");
~~~~

~~~~neu
function*m(b){if(h!==b){
// Alles Neue erst fertig bauen, dann in einem Zug tauschen. Bis dahin bleibt der alte Grund stehen.
let P=yield*NV(t,e,b,i),K=null,B=null,u2=null,da=!1;
try{
 if(b>=512){let A=b>=768?3:2,g=_0*A,M=yield*OV(i.geo,t,e,T2,Q2,A);M&&(B=vt(new n1.DataTexture(M,g,g)),B.minFilter=B.magFilter=n1.LinearFilter,B.needsUpdate=!0)}
 if(b>=768&&STREIFEN[1]){
  yield!0,K=leertextur(STREIFEN.o,b,b,4),yield;
  for(let A=0;A<b;A+=256)streifen(STREIFEN.o,K,P,A,Math.min(256,b-A),!0),yield;
  verkleinern(STREIFEN.o,K),P===STREIFEN.blatt||(P.width=P.height=1),yield;
 }else K=vt(new n1.CanvasTexture(P)),K.anisotropy=b>=768?4:1;
if(b>=768){let u,A=yield*NV(t,e,T2,i,!0),g=A.getContext("2d");yield;
~~~~

#### plan-lesen

~~~~alt
let w=g.getImageData(0,0,T2,T2).data;u=new Uint16Array(T2*T2);
~~~~

~~~~neu
yield;let w=g.getImageData(0,0,T2,T2).data;u=new Uint16Array(T2*T2);
~~~~

#### plan-tausch

~~~~alt
i.ohneFeldsaum||AV(i.geo,t,e,T2,u),A.width=A.height=1}else u=null}}function x(){
~~~~

~~~~neu
i.ohneFeldsaum||AV(i.geo,t,e,T2,u),A.width=A.height=1,u2=u,yield}x(),h=b,c=K,f=B,u=u2,da=!0}finally{da||(K?.dispose(),B?.dispose())}}}function x(){
~~~~

#### strassenbild-scheiben

~~~~alt
function OV(t,e,n,i,r,s,a,o=!0){
~~~~

~~~~neu
function*OV(t,e,n,i,r,s,a,o=!0){
~~~~

#### strassenbild-pause

~~~~alt
for(let v of d){let b=v.decke,A=$S(v)
~~~~

~~~~neu
for(let v of d){yield;let b=v.decke,A=$S(v)
~~~~

#### plan-malen

~~~~alt
function NV(t,e,n,i,r=!1){
~~~~

~~~~neu
function*NV(t,e,n,i,r=!1){
~~~~

#### plan-malen-a

~~~~alt
for(let y of c)y.kind==="service"&&y.wegprofil
~~~~

~~~~neu
yield;for(let y of c)y.kind==="service"&&y.wegprofil
~~~~

#### plan-malen-b

~~~~alt
for(let y of h)x(y,3.98,"#660000")
~~~~

~~~~neu
yield;for(let y of h)x(y,3.98,"#660000")
~~~~

#### plan-malen-c

~~~~alt
for(let y of u)Fb(l,y,a,!1,r);
~~~~

~~~~neu
yield;for(let y of u)Fb(l,y,a,!1,r);
~~~~

#### plan-malen-d

~~~~alt
return iW(l,u,r,a),FU(l,
~~~~

~~~~neu
yield;return iW(l,u,r,a),FU(l,
~~~~

#### block-behalten

~~~~alt
g=[],M=null,z=D;let C=w?D+35:r?917:1534;
~~~~

~~~~neu
let vor=M;g=[],M=null,z=D;let C=w?D+35:r?917:1534;
~~~~

#### block-weiter

~~~~alt
for(let F of p.values())F.seen!==L&&R(F);g.sort(
~~~~

~~~~neu
if(vor){let F=g.findIndex(I=>I.key===vor.ziel.key&&I.level===vor.ziel.level);F<0?vor.return():(g.splice(F,1),M=vor)}for(let F of p.values())F.seen!==L&&R(F);g.sort(
~~~~

#### block-schleife

~~~~alt
M=E(G,I.level),G.seen=A}if(M.next().done&&(M=null),!L&&performance.now()-F>2.16)break}
~~~~

~~~~neu
M=E(G,I.level),M.ziel=I,G.seen=A}let I=M.next();if(I.done&&(M=null),!L&&(I.value||performance.now()-F>2.16))break}
~~~~

#### wagen-vorbau

~~~~alt
return{update:h,sets:r,hi:i,doppelt:c,taxen:a}}var{sin:ds1
~~~~

~~~~neu
return{update:h,sets:r,hi:i,doppelt:c,taxen:a,vorbau(d){if(!i.has(d)){let p=us1(d,e,n);p.group.visible=!1,i.set(d,p),t.add(p.group)}}}}var{sin:ds1
~~~~

#### wagen-zugriff

~~~~alt
l=EZ(n,a,s),c=HX(n,e)
~~~~

~~~~neu
l=t.fuhrpark=EZ(n,a,s),c=HX(n,e)
~~~~

#### wagen-laden

~~~~alt
T1.scene=IZ(T1.view,T1.world)}if(await i(.86,"Die Crew ist bereit …")
~~~~

~~~~neu
T1.scene=IZ(T1.view,T1.world);if(H3.hires)for(let r=0;r<d2.length;r++)r%4||await i(.855,"Wagen werden poliert …"),T1.view.fuhrpark.vorbau(r)}if(await i(.86,"Die Crew ist bereit …")
~~~~

#### karte-vorrat

~~~~alt
n.height=1024;let i=null,r=null,s={x:0,z:0,height:2700}
~~~~

~~~~neu
n.height=1024;let bau=null,hinten=null,i=null,r=null,s={x:0,z:0,height:2700}
~~~~

#### karte-streifen

~~~~alt
else(!i||i.factor!==F||z1(E,i)*F>147)&&(KZ(n.getContext("2d"),t,T,P,n.width,n.height,F,!1,null),i={x:T,z:P,factor:F}),y.save(),y.translate(N,D),y.rotate(-O),y.drawImage(n,(i.x-T)*F-512,(i.z-P)*F-512),y.restore();
~~~~

~~~~neu
else{
 let q=i?F/i.factor:0;
 // Sofort neu, sobald der alte Grund das Kartenrund nicht mehr ganz füllt.
 if(!i||q>2.3||512*q-z1(E,i)*F<Math.min(z*.5+2,365))KZ(n.getContext("2d"),t,T,P,1024,1024,F,!1,null),i={x:T,z:P,factor:F},bau=null,q=1;
 else{
  // Den nächsten Kartengrund im Hintergrund malen, je Kartenbild ein Viertel. So lange gilt der alte.
  bau?.factor!==F&&(bau=i.factor!==F||z1(E,i)*F>147?{x:T,z:P,factor:F,y:0}:null);
  if(bau){
   hinten||(hinten=document.createElement("canvas"),hinten.width=hinten.height=1024);
   let t1=hinten.getContext("2d");t1.save(),t1.beginPath(),t1.rect(0,bau.y,1024,256),t1.clip(),t1.translate(0,bau.y-32),KZ(t1,t,bau.x,bau.z+(bau.y-384)/F,1024,320,F,!1,null),t1.restore();
   (bau.y+=256)>=1024&&([n,hinten]=[hinten,n],i=bau,bau=null,q=1);
  }
 }
 y.save(),y.translate(N,D),y.rotate(-O),y.drawImage(n,(i.x-T)*F-512*q,(i.z-P)*F-512*q,1024*q,1024*q),y.restore();
}
~~~~

#### block-tausch

~~~~alt
t.add(r1)}j&&t.add(j),N.m=r1,N.f=j,N.lod=D,N.ground.mesh.visible=!0
~~~~

~~~~neu
t.add(r1)}N.m=r1,N.ground.mesh.visible=!0;yield!0;S(N.f),j&&t.add(j),N.f=j,N.lod=D
~~~~

#### umfeldlicht-takt

~~~~alt
let f=new n1.Vector2(-99990,-99990);function u(h){if(Math.max(Math.abs(h.x-f.x),Math.abs(h.z-f.y))<95)return;f.set(Math.round(h.x/10)*10,Math.round(h.z/10)*10),l.setTransform(
~~~~

~~~~neu
let mitte=new n1.Vector2(-99990,-99990),vorn=c,hinten=null,bau=null,zuletzt=0;
// Das nächste Blatt entsteht über viele Bilder verteilt und wird dann im Ganzen getauscht. Nach Sprüngen und im Ortsvergleich sofort.
function u(h){
 let b=Math.max(Math.abs(h.x-mitte.x),Math.abs(h.z-mitte.y)),A=performance.now(),g=b>190||A-zuletzt>300||T1.mode==="vergleich";zuletzt=A;
 if(!bau&&b<84)return;
 (!bau||b>190)&&(bau=malen(h));
 do bau.next().done&&(bau=null);while(g&&bau);
}
function*malen(h){let f=new n1.Vector2(Math.round(h.x/10)*10,Math.round(h.z/10)*10);l.setTransform(
~~~~

#### umfeldlicht-pfade

~~~~alt
let d=new Path2D,p=new Path2D,m=new Path2D;if(Math.abs(f.x-636)<302
~~~~

~~~~neu
let d=new Path2D,p=new Path2D,m=new Path2D;d.closePath=p.closePath=m.closePath=()=>{};if(Math.abs(f.x-636)<302
~~~~

#### umfeldlicht-a

~~~~alt
for(let b of t.solar){if(Math.abs(b.x-f.x)>332
~~~~

~~~~neu
yield;for(let b of t.solar){if(Math.abs(b.x-f.x)>332
~~~~

#### umfeldlicht-b

~~~~alt
t.trees.scan(f.x,f.y,259,x),Pa(t).scan(f.x,f.y,259,x),e.scan(f.x,f.y,262,
~~~~

~~~~neu
yield;t.trees.scan(f.x,f.y,259,x),Pa(t).scan(f.x,f.y,259,x);yield;e.scan(f.x,f.y,262,
~~~~

#### umfeldlicht-c

~~~~alt
v(p,"#800000bd",6),v(d,"#210000ac",6),v(d,"#380000b9",1.64),GB(m,f.x,f.y)
~~~~

~~~~neu
yield;v(p,"#800000bd",6);yield;v(d,"#210000ac",6);yield;v(d,"#380000b9",1.64);yield;GB(m,f.x,f.y)
~~~~

#### umfeldlicht-d

~~~~alt
ZB(m,f.x,f.y),v(m,"#220000be",1.09);
~~~~

~~~~neu
ZB(m,f.x,f.y);yield;v(m,"#220000be",1.09);yield;
~~~~

#### umfeldlicht-tausch

~~~~alt
i(l,n,f.x,f.y),l.filter="none",c.needsUpdate=!0}return{tex:c,center:f,update:u}}
~~~~

~~~~neu
i(l,n,f.x,f.y),l.filter="none";yield;
 if(STREIFEN[1]){
  hinten??=leertextur(STREIFEN.o,1024,1024,1,!0);
  for(let b=0;b<1024;b+=256)streifen(STREIFEN.o,hinten,s,b,256,!0),yield;
  [vorn,hinten]=[hinten,vorn],hinten===c&&(hinten=null);
 }else c.needsUpdate=!0;
 mitte.copy(f);
}return{get tex(){return vorn},center:mitte,update:u}}
~~~~

#### umfeldlicht-binden

~~~~alt
S(t1,o1),D.update(t1),dU(d.u,i)
~~~~

~~~~neu
S(t1,o1),D.update(t1),d.u.ortslicht.value=D.tex,dU(d.u,i)
~~~~

#### block-takt-a

~~~~alt
++Z>=4&&(Z=0,yield)
~~~~

~~~~neu
++Z>=2&&(Z=0,yield)
~~~~

#### block-takt-b

~~~~alt
++Z>=(I?4:F?9:30)&&(Z=0,yield)
~~~~

~~~~neu
++Z>=(I?1:F?4:16)&&(Z=0,yield)
~~~~

#### block-takt-c

~~~~alt
++Z>=8&&(Z=0,yield)
~~~~

~~~~neu
++Z>=3&&(Z=0,yield)
~~~~

#### block-takt-d

~~~~alt
++Z>=16&&(Z=0,yield)
~~~~

~~~~neu
++Z>=6&&(Z=0,yield)
~~~~

#### block-takt-e

~~~~alt
++Z>=96&&(Z=0,yield)
~~~~

~~~~neu
++Z>=32&&(Z=0,yield)
~~~~

#### block-takt-f

~~~~alt
++Z>=13&&(Z=0,yield)
~~~~

~~~~neu
++Z>=4&&(Z=0,yield)
~~~~

#### block-takt-g

~~~~alt
++Z>=(I?26:F?62:420)&&(Z=0,yield)
~~~~

~~~~neu
++Z>=(I?8:F?24:160)&&(Z=0,yield)
~~~~

#### block-takt-h

~~~~alt
++Z>=(I?41:F?85:249)&&(Z=0,yield)
~~~~

~~~~neu
++Z>=(I?14:F?32:96)&&(Z=0,yield)
~~~~

#### block-takt-i

~~~~alt
++Z>=(I?34:73)&&(Z=0,yield)
~~~~

~~~~neu
++Z>=(I?12:28)&&(Z=0,yield)
~~~~

#### plan-leinwand

~~~~alt
let s=document.createElement("canvas"),a=r?1:n/_0,o=r?0:Q2;s.width=s.height=n;let l=s.getContext("2d",{alpha:!1,willReadFrequently:r||n<768});
~~~~

~~~~neu
let s=n>=768&&STREIFEN[1]?STREIFEN.blatt??=document.createElement("canvas"):document.createElement("canvas"),a=r?1:n/_0,o=r?0:Q2;s.width===n&&s.getContext("2d").reset?s.getContext("2d").reset():s.width=s.height=n;let l=s.getContext("2d",{alpha:!1,willReadFrequently:r||n<768});
~~~~

#### geld

~~~~alt
var u8=t=>Math.floor(t).toLocaleString("de-DE")+" €"
~~~~

~~~~neu
var GELD=new Intl.NumberFormat("de-DE"),u8=t=>GELD.format(Math.floor(t))+" €"
~~~~

#### drehzahl

~~~~alt
<span class="gang" style="--dreh:${Math.min(100,Math.round((F.drehzahl||850)/(d2[F.type].id==="lkw"?44:69)))}%">${W}</span>
~~~~

~~~~neu
<span class="gang">${W}</span>
~~~~

#### drehzahl-wert

~~~~alt
Q9("tacho",`${q}${n2}${H1}<div class="tempozahl">
~~~~

~~~~neu
let dz=F?Math.min(100,Math.round((F.drehzahl||850)/fahrKenn(d2[F.type]).upm*100)):0;dz!==nY.dreh&&(nY.dreh=dz,F1("tacho").style.setProperty("--dreh",dz+"%"));Q9("tacho",`${q}${n2}${H1}<div class="tempozahl">
~~~~

#### wuerfel-ort

~~~~alt
F=new n1.Vector3(-1e3,0,0),I=uU(
~~~~

~~~~neu
F=new n1.Vector3(-1e3,0,0),VO=F.clone(),I=uU(
~~~~

#### wuerfel-sprung

~~~~alt
let J=j>=38||Math.abs(o1-V)>.46;
~~~~

~~~~neu
let J=F.x>9e7||VO.distanceTo(C.position)>=60||Math.abs(o1-V)>.46;VO.copy(C.position);
~~~~

#### verkehr-lagen

~~~~alt
let r=this.list;ej(this);for(let s=0;s<r.length;s++){let a=r[s];if(a.dellenSperre>0
~~~~

~~~~neu
let r=this.list;ej(this);
let zahl=r.length;this.lageX?.length>=zahl||(this.lageX=new Float64Array(zahl+99),this.lageZ=new Float64Array(zahl+99));let lx=this.lageX,lz=this.lageZ;for(let s=0;s<zahl;s++)lx[s]=r[s].x,lz[s]=r[s].z;
for(let s=0;s<r.length;s++){let a=r[s];if(a.dellenSperre>0
~~~~

#### verkehr-paare

~~~~alt
for(let p=0;p<r.length&&!d;p++){if(p===s)continue;let m=r[p],x=m.x-a.x,v=m.z-a.z;
~~~~

~~~~neu
for(let p=0,ax=a.x,az=a.z;p<r.length&&!d;p++){if(p===s||p<zahl&&(Math.abs(lx[p]-ax)>33||Math.abs(lz[p]-az)>33))continue;let m=r[p],x=m.x-a.x,v=m.z-a.z;
~~~~

### Schatten (`schatten`)

#### vertex-varying

~~~~alt
varying vec4 vShadow;
uniform mat4 shadowMatrix;

~~~~

~~~~neu

~~~~

#### vertex-lage

~~~~alt
 vShadow=shadowMatrix*vec4(vPos+vNorm*.045,1.);

~~~~

~~~~neu

~~~~

#### fragment-varying

~~~~alt
varying vec4 vShadow;
uniform sampler2D schilder;
~~~~

~~~~neu
uniform mat4 shadowMatrix;
uniform sampler2D schilder;
~~~~

#### fragment-sampler

~~~~alt
uniform sampler2D tiefe;
uniform float schatten;
~~~~

~~~~neu
uniform highp sampler2DShadow tiefe;
uniform float schatten;
~~~~

#### shader-filter

~~~~alt
float fernSchatten(){
 if(breite<=aufloesung)return 1.;
 vec3 p=(weiteSchatten*vec4(vPos+normalize(vNorm)*.171,1.)).xyz*.5+.5;
 float m=max(abs(p.x-.5),abs(p.y-.5));
 if(m>.49||p.z<.0||p.z>1.)return 1.;
 float w=breite-aufloesung;
 vec2 xy=vec2(aufloesung,0.)+p.xy*w-.5,low=floor(xy),f=fract(xy);
 vec2 uv=(low+.5)/vec2(breite,aufloesung);
 vec2 q=1./vec2(breite,aufloesung);
 float d=p.z-.000276;
 float v1=step(d,textureLod(tiefe,uv,0.).x);
 float v2=step(d,textureLod(tiefe,uv+vec2(q.x,0.),0.).x);
 float v3=step(d,textureLod(tiefe,uv+vec2(0.,q.y),0.).x);
 float v4=step(d,textureLod(tiefe,uv+q,0.).x);
 float v=mix(mix(v1,v2,f.x),mix(v3,v4,f.x),f.y);
 return mix(.123+.877*v,1.,smoothstep(.388,.49,m));
}
float sunShadow(){
 vec3 st=vShadow.xyz*.5+.5;
 if(schatten<.5)return 1.;
 float m=max(abs(st.x-.5),abs(st.y-.5));
 if(m>.491||st.z>=1.||st.z<=0.)return fernSchatten();
 float fade=smoothstep(.367,.487,m);
 float compare=st.z-.000452;
 vec2 q=vec2(1./breite,1./aufloesung);
 st.x*=aufloesung/breite;
 float v=0.;
 for(int i=-1;i<=1;i++)for(int j=-1;j<=1;j++){
  float d=textureLod(tiefe,st.xy+q*vec2(float(i),float(j))*.76,0.).x;
  v+=step(compare,d);
 }
 return fade>0.?mix(v/9.,fernSchatten(),fade):v/9.;
}

~~~~

~~~~neu
float fernSchatten(vec3 n){
 float w=breite-aufloesung;
 if(w<1.)return 1.;
 vec3 p=(weiteSchatten*vec4(vPos+n*.12,1.)).xyz*.5+.5;
 float m=max(abs(p.x-.5),abs(p.y-.5));
 if(m>.49||p.z<.0||p.z>1.)return 1.;
 float v=textureLod(tiefe,vec3((vec2(aufloesung,0.)+p.xy*w)/vec2(breite,aufloesung),p.z-.0001),0.);
 return mix(.123+.877*v,1.,smoothstep(.388,.49,m));
}
// Zeltfilter über 3x3 Texel aus vier bilinearen Hardwarevergleichen.
// steil ist der Tiefenanstieg der beschienenen Fläche je Texel.
float weichSchatten(vec2 xy,float d,vec2 steil){
 vec2 g=floor(xy+.5),f=xy+.5-g,w0=3.-2.*f,w1=1.+2.*f;
 vec2 a=g-1.5+(2.-f)/w0,b=g+.5+f/w1,k=1./vec2(breite,aufloesung);
 vec2 s=(a-xy)*steil,t=(b-xy)*steil;
 return .0625*(w0.y*(w0.x*textureLod(tiefe,vec3(a*k,d+s.x+s.y),0.)
  +w1.x*textureLod(tiefe,vec3(vec2(b.x,a.y)*k,d+t.x+s.y),0.))
  +w1.y*(w0.x*textureLod(tiefe,vec3(vec2(a.x,b.y)*k,d+s.x+t.y),0.)
  +w1.x*textureLod(tiefe,vec3(b*k,d+t.x+t.y),0.)));
}
float sunShadow(){
 if(schatten<.5)return 1.;
 vec3 n=normalize(vNorm),q=mat3(shadowMatrix)*n;
 if(q.z>0.){n=-n;q=-q;}
 vec3 st=(shadowMatrix*vec4(vPos+n*.018,1.)).xyz*.5+.5;
 float m=max(abs(st.x-.5),abs(st.y-.5));
 if(m>.487||st.z>=1.||st.z<=0.)return fernSchatten(n);
 float fade=smoothstep(.367,.487,m);
 vec2 steil=clamp(q.xy/max(-q.z,.00001)*vec2(.11179,.05913),-.6,.6)/aufloesung;
 float v=weichSchatten(st.xy*aufloesung,st.z-.00006,steil);
 return fade>0.?mix(v,fernSchatten(n),fade):v;
}

~~~~

#### aufbau

~~~~alt
this.depthMat=new n1.MeshDepthMaterial({side:n1.DoubleSide}),
~~~~

~~~~neu
this.depthMat=new n1.MeshDepthMaterial({side:n1.DoubleSide,colorWrite:!1,polygonOffset:!0}),
~~~~

#### kameras

~~~~alt
this.cam=new n1.OrthographicCamera(-55,55,55,-55,1,280),this.cam.layers.set(0),this.distant=new n1.OrthographicCamera(-331,331,331,-331,1,1520),this.distant.layers.set(0),this.old=new n1.Vector3(2e3,0,0),this.setShadow(1536)}
~~~~

~~~~neu
this.depthMat.allowOverride=!1;
 // Ohne Laubabfrage, damit die Grafikkarte verdeckte Teile früh verwirft.
 [this.glatt,this.reihe]=[0,1].map(()=>{let l=new n1.MeshDepthMaterial({side:n1.DoubleSide,colorWrite:!1,polygonOffset:!0});return l.allowOverride=!1,l});
 // In Lichtrichtung ist der Boden gestaucht, dort genügt ein schmaleres Blatt.
 this.cam=new n1.OrthographicCamera(-55,55,40,-40,1,330);this.vorrat=this.cam.clone();this.distant=new n1.OrthographicCamera(-331,331,200,-200,1,1520);
 this.werfer=new n1.Scene;this.werfer.matrixWorldAutoUpdate=!1;this.werfer.overrideMaterial=this.reihe;
 this.achsen=[0,1,2].map(()=>new n1.Vector3);this.koerper=new Map;this.parker=new Map;this.bild=0;this.tempo=[0,0];
 this.old=new n1.Vector3(2e3,0,0);this.setShadow(1536)}
~~~~

#### setShadow

~~~~alt
if(this.size===e||(this.size=e,this.target?.dispose(),this.target=null,this.u.tiefe.value=null,this.u.schatten.value=0,!e))return;this.wide=e>=3072?1536:e>=1536?1280:0;let n=e+this.wide;this.old.set(1e8,1e8,1e8),this.target=new n1.WebGLRenderTarget(n,e,{depthTexture:new n1.DepthTexture(n,e),format:n1.RGBAFormat}),this.target.scissorTest=!0,this.u.breite.value=n,this.target.depthTexture.type=n1.UnsignedIntType,this.u.aufloesung.value=e,this.u.tiefe.value=this.target.depthTexture,this.u.schatten.value=1}
~~~~

~~~~neu
if(this.size===e)return;this.size=e;for(let l of[this.target,this.lager?.[0].ziel,this.lager?.[1].ziel,this.fernbau])l?.dispose();
 this.target=this.lager=this.fernbau=this.da=this.job=this.fern=null;this.u.tiefe.value=null;this.u.schatten.value=0;if(!e)return;
 this.wide=e>=3072?1536:e>=1536?1280:0;let n=e+this.wide,i=(l,c)=>{let f=new n1.WebGLRenderTarget(l,c,{depthTexture:new n1.DepthTexture(l,c,n1.UnsignedShortType),format:n1.RedFormat,minFilter:n1.NearestFilter,magFilter:n1.NearestFilter});return f.scissorTest=!0,f};
 this.old.set(1e8,1e8,1e8);this.target=i(n,e);let r=this.target.depthTexture;r.compareFunction=n1.LessEqualCompare;r.minFilter=r.magFilter=n1.LinearFilter;
 // Das ruhende Blatt ist ringsum ein Zehntel größer; zwei Stück, damit das nächste in Ruhe entstehen kann.
 let s=this.rand=Math.round(e*.1),a=1+2*s/e,o=this.vorrat;this.lager=[0,1].map(l=>({nr:l,ziel:i(e+2*s,e+2*s),x:0,y:0,z:0}));
 o.left=-55*a;o.right=55*a;o.top=40*a;o.bottom=-40*a;o.updateProjectionMatrix();this.fernbau=this.wide?i(this.wide,this.wide):null;
 this.u.breite.value=n;this.u.aufloesung.value=e;this.u.tiefe.value=r;this.u.schatten.value=1}
~~~~

#### shadow

~~~~alt
shadow(e,n){if(!this.target)return;let i=this.scene,r=this.target,s=(a,o,l,c,f,u,h)=>{let d=2*c/l;a.position.copy(this.u.licht.value).multiplyScalar(h),a.lookAt(0,0,0);let p=a.quaternion.clone();f.applyQuaternion(p.clone().invert()),f.x=Math.round(f.x/d)*d,f.y=Math.round(f.y/d)*d,f.applyQuaternion(p),a.position.add(f),a.updateMatrixWorld(!0),u.multiplyMatrices(a.projectionMatrix,a.matrixWorldInverse),r.viewport.set(o,0,l,l),r.scissor.copy(r.viewport),e.setRenderTarget(r),e.render(i,a),e.setRenderTarget(null)};i.overrideMaterial=this.depthMat,this.wide&&Math.max(Math.abs(this.old.x-n.x),Math.abs(this.old.z-n.z))>36&&(this.old.set(n.x,s1(n.x,n.z)+7,n.z),s(this.distant,this.size,this.wide,331,this.old.clone(),this.u.weiteSchatten.value,760)),s(this.cam,0,this.size,55,new n1.Vector3(n.x,n.y+3,n.z),this.u.shadowMatrix.value,148),i.overrideMaterial=null}
~~~~

~~~~neu

// Schattenwerfer eines Bildes erfassen. Der Stellvertreter teilt Geometrie und Matrix mit dem Original.
merken(o){
 let b=this.bild,t=this.koerper,k=t.get(o),g=o.geometry,m=o.matrixWorld,e=m.elements,p=g.attributes.position;
 if(!k){
  let v=o.isInstancedMesh?new n1.InstancedMesh(g,this.reihe,0):new n1.Mesh(g,this.glatt);
  v.matrixAutoUpdate=v.matrixWorldAutoUpdate=v.frustumCulled=!1;v.matrixWorld=m;
  k={o,v,m:new Float64Array(16),stand:0,ruhe:0,alter:0,unruhe:0,in:[0,0],fern:!1,licht:0,welt:!0};t.set(o,k);
 }
 k.bild=b;k.alter++;
 if(o.isInstancedMesh){this.reihen.push(k);return}
 let a=k.m,neu=k.g!==g||k.p!==p.version;
 for(let i=0;i<16;i++)if(a[i]!==e[i]){neu=!0;break}
 if(neu){
  if(k.g!==g){k.v.geometry=g;k.v.material=this.hatLaub(g)?this.depthMat:this.glatt;k.tri=(g.index||p).count/3}
  k.stand?k.welt=!1:(k.x0=e[12],k.y0=e[13],k.z0=e[14]);
  if(k.stand&&k.ruhe>89)k.unruhe++;
  for(let i=0;i<16;i++)a[i]=e[i];
  k.starr=!0;for(let i=0;i<16;i++)if(a[i]!==(i%5?0:1)){k.starr=k.welt=!1;break}
  k.wandert||=Math.abs(e[12]-k.x0)+Math.abs(e[13]-k.y0)+Math.abs(e[14]-k.z0)>.6;
  k.g=g;k.p=p.version;k.stand++;k.ruhe=0;k.licht=0;
 }else k.ruhe++;
 if(k.licht!==this.lichtnr){
  k.licht=this.lichtnr;g.boundingSphere||g.computeBoundingSphere();
  let s=g.boundingSphere,c=this.hilf.copy(s.center).applyMatrix4(m),[X,Y,Z]=this.achsen;
  k.lx=c.dot(X);k.ly=c.dot(Y);k.lz=c.dot(Z);k.lr=s.radius*m.getMaxScaleOnAxis();
 }
 // Fest ist die gebaute Welt; geänderte Weltteile (Bahnhofsuhr) nach einer Ruhezeit wieder.
 // Eigens gestellte Körper nie: Abgestellte Wagen ließen beim Losfahren sonst einen zweiten Schatten zurück.
 k.fest=k.welt||k.starr&&k.ruhe>89*(1+k.unruhe);k.weitfest=k.fest||k.alter>89&&!k.wandert;this.feste.push(k);
}
hatLaub(g){
 let d=g.attributes.detail;if(!d)return!1;
 for(let i=2,a=d.array,s=d.itemSize;i<a.length;i+=s)if(Math.abs(a[i]-19)<.1||Math.abs(a[i]-47)<.1)return!0;
 return!1;
}
stelle(c,x,y,z,h){let[X,Y,Z]=this.achsen;c.position.set(0,0,0).addScaledVector(X,x).addScaledVector(Y,y).addScaledVector(Z,z+h);c.updateMatrixWorld(!0)}
werfen(e,ziel,cam,liste,leeren,x=0,w=ziel.width){
 if(!liste.length&&!leeren)return;
 let s=this.werfer,a=e.autoClear;ziel.viewport.set(x,0,w,w);ziel.scissor.copy(ziel.viewport);e.setRenderTarget(ziel);e.autoClear=!1;
 leeren&&e.clear(!1,!0,!1);
 for(let m of[this.depthMat,this.glatt,this.reihe])m.polygonOffsetFactor=cam===this.distant?1:1.1,m.polygonOffsetUnits=1;
 if(liste.length){s.children=liste;e.render(s,cam);s.children=[]}
 e.autoClear=a;e.setRenderTarget(null);
}
// Unmittelbar statt über copyTextureToTexture: Das verrechnet sich bei Teilflächen der Tiefe.
kopiere(e,von,x,y,w,nach){
 let g=e.getContext(),s=e.state,r=g.READ_FRAMEBUFFER,d=g.DRAW_FRAMEBUFFER,z=t=>(e.initRenderTarget(t),e.properties.get(t).__webglFramebuffer),q=z(von),t=z(this.target);
 e.setRenderTarget(null);s.setScissorTest(!1);s.bindFramebuffer(r,q);s.bindFramebuffer(d,t);
 g.blitFramebuffer(x,y,x+w,y+w,nach,0,nach+w,w,g.DEPTH_BUFFER_BIT,g.NEAREST);s.bindFramebuffer(r,null);s.bindFramebuffer(d,null);
}
// Neues ruhendes Blatt beginnen; es entsteht in Scheiben über mehrere Bilder.
beginnen(x,y,z){
 let k=this.lager[this.da===this.lager[0]?1:0],S=this.size,g=1+2*this.rand/S,l=[],rest=0;
 k.x=x;k.y=y;k.z=z;k.bild=this.bild;x*=110/S;y*=80/S;
 for(let f of this.koerper.values())f.in[k.nr]=0;
 for(let f of this.feste)if(f.fest){
  if(Math.abs(f.lx-x)<55*g+f.lr&&Math.abs(f.ly-y)<40*g+f.lr)l.push(f),rest+=f.tri;else f.in[k.nr]=f.stand;
 }
 return{k,art:'fest',liste:l,i:0,rest};
}
scheibe(j,menge,tu){
 let l=[];while(j.i<j.liste.length&&menge>0){let f=j.liste[j.i++];j.rest-=f.tri;if(f.bild===this.bild&&f[j.art]){menge-=f.tri;tu(f);l.push(f.v)}}
 return l;
}
nahbau(e,j,menge){
 let k=j.k,c=this.vorrat,neu=!j.i;this.stelle(c,k.x*110/this.size,k.y*80/this.size,k.z,175);
 this.werfen(e,k.ziel,c,this.scheibe(j,menge,f=>f.in[k.nr]=f.stand),neu);
 return j.i>=j.liste.length;
}
// Abgestellte Wagen gehören ins ferne Blatt, fahrende nicht: Ihr Schatten bliebe sonst stehen.
geparkte(x,y){
 let l=[],[X,Y]=this.achsen;
 for(let{o}of this.reihen){
  if(!o.ruht)continue;let a=o.instanceMatrix.array,v=this.parker.get(o),n=0;
  for(let i=0;i<o.count;i++){
   let q=i*16,h=a[q+12],t=a[q+13],w=a[q+14];
   if(!o.ruht[i]||Math.abs(h*X.x+t*X.y+w*X.z-x)>331||Math.abs(h*Y.x+t*Y.y+w*Y.z-y)>this.tief)continue;
   v||(v=new n1.InstancedMesh(o.geometry,this.reihe,o.instanceMatrix.count),v.matrixAutoUpdate=v.matrixWorldAutoUpdate=v.frustumCulled=!1,this.parker.set(o,v));
   for(let d=0;d<16;d++)v.instanceMatrix.array[n*16+d]=a[q+d];n++;
  }
  n&&(v.geometry=o.geometry,v.count=n,v.instanceMatrix.needsUpdate=!0,l.push(v));
 }
 return l;
}
// Ruhendes, das im fernen Blatt noch fehlt, als Arbeitsliste eintragen.
fehlend(j){
 let l=j.liste=[];j.i=j.rest=0;
 for(let f of this.feste)f.weitfest&&!f.fern&&Math.abs(f.lx-j.x)<331+f.lr&&Math.abs(f.ly-j.y)<this.tief+f.lr&&(l.push(f),j.rest+=f.tri);
 return j;
}
fernbauen(e,n,ganz){
 let u=this.u,W=this.wide,j=this.fern,[X,Y,Z]=this.achsen,p=this.hilf;
 if(ganz||!j){
  this.old.set(n.x,s1(n.x,n.z)+7,n.z);p.copy(this.old);
  let dx=662/W,dy=2*this.tief/W,x=Math.round(p.dot(X)/dx)*dx,y=Math.round(p.dot(Y)/dy)*dy;
  this.stelle(this.distant,x,y,p.dot(Z),760);
  for(let f of this.koerper.values())f.fern=!1;
  j=this.fern=this.fehlend({art:'weitfest',x,y,parker:this.geparkte(x,y),neu:!0,runde:0});this.fernzahl=0;
 }
 let l=this.scheibe(j,ganz?1/0:Math.max(45e3,j.rest/24),f=>f.fern=!0);
 j.neu&&l.push(...j.parker);this.werfen(e,this.fernbau,this.distant,l,j.neu);j.neu=!1;
 // Vor der Übernahme nachtragen, was während des Aufbaus geladen wurde oder die Detailstufe gewechselt hat.
 if(j.i<j.liste.length||!ganz&&j.runde++<8&&this.fehlend(j).liste.length)return;
 this.kopiere(e,this.fernbau,0,0,W,this.size);u.weiteSchatten.value.multiplyMatrices(this.distant.projectionMatrix,this.distant.matrixWorldInverse);
 this.weit=j;this.fern=null;
}
shadow(e,n,cam){
 if(!this.target)return;
 let u=this.u,S=this.size,G=this.rand,b=++this.bild,sofort=this.old.x>1e7,k=this.cam,p=this.hilf||=new n1.Vector3,A=this.achsen,[X,Y,Z]=A,t=this.tempo;
 if(sofort){
  k.position.copy(u.licht.value);k.lookAt(0,0,0);this.vorrat.quaternion.copy(k.quaternion);this.distant.quaternion.copy(k.quaternion);
  A.forEach((a,i)=>a.set(+!i,+(i===1),+(i===2)).applyQuaternion(k.quaternion));this.lichtnr=(this.lichtnr||0)+1;this.da=this.job=this.fern=null;
  // Das ferne Blatt reicht in Lichtrichtung bis 530 m, so weit fragt der Shader Schatten ab.
  let c=this.distant,h=this.tief=530*u.licht.value.y;c.top=h;c.bottom=-h;c.updateProjectionMatrix();
 }
 this.scene.matrixWorldAutoUpdate&&this.scene.updateMatrixWorld();this.feste=[];this.reihen=[];
 let geh=o=>{if(!o.visible)return;o.isMesh&&o.layers.mask&1&&this.merken(o);for(let c of o.children)geh(c)};
 for(let o of this.scene.children)geh(o);
 // Mitte des nahen Blatts: etwas in Blickrichtung, im Flug zum Boden hin, immer auf ganze Texel.
 let dx=110/S,dy=80/S,blick=cam?-14*(cam.matrixWorld.elements[8]*X.x+cam.matrixWorld.elements[10]*X.z):0;
 this.vor=sofort||this.vor===void 0?blick:this.vor+(blick-this.vor)*.05;
 p.set(n.x,n.y+6-.8*Math.max(0,n.y-s1(n.x,n.z)-9),n.z);
 let x=Math.round((p.dot(X)+this.vor)/dx),y=Math.round(p.dot(Y)/dy),z=p.dot(Z),wx=x-this.tx,wy=y-this.ty;
 if(sofort||!(Math.abs(wx)<G&&Math.abs(wy)<G))t[0]=t[1]=0;else t[0]+=(wx-t[0])*.3,t[1]+=(wy-t[1])*.3;
 this.tx=x;this.ty=y;
 let passt=f=>Math.abs(x-f.x)<=G&&Math.abs(y-f.y)<=G&&Math.abs(z-f.z)<25;
 if(this.da&&!passt(this.da))this.da=null;
 if(!this.da){
  if(this.job&&!passt(this.job.k))this.job=null;
  let j=this.job||this.beginnen(x,y,z);this.nahbau(e,j,1/0);this.da=j.k;this.job=null;
 }else{
  let d=this.da,j=this.job,f=99,eng=!1,ox=[x-d.x,y-d.y],vorn=[0,0];
  for(let i=0;i<2;i++){
   let v=Math.abs(t[i])/G,o=ox[i]/G*(Math.sign(t[i])||1);
   v>.001&&(f=Math.min(f,(1-o)/v-1));eng||=o>1-Math.min(.8,.08+v*10)||Math.abs(o)>.94;
   vorn[i]=Math.round(Math.max(-.75,Math.min(.75,t[i]*25/G))*G);
  }
  if(!j){
   // Veraltet ist das Blatt, wenn Ruhendes fehlt, sich bewegt hat oder dazugekommen ist.
   // Verschwundenes (Wechsel der Detailstufe) wirft noch Schatten, darum dann sofort.
   let c=0,weg=!1,q=d.x*dx,r=d.y*dy;
   for(let o of this.koerper.values()){
    let s=o.in[d.nr],hier=o.bild===b;
    (hier?s?s!==o.stand:o.fest:s)&&Math.abs(o.lx-q)<62+o.lr&&Math.abs(o.ly-r)<46+o.lr&&(c++,weg||=!hier);
   }
   c!==this.nahzahl&&(this.nahzahl=c,this.nahseit=b);
   if(eng||Math.abs(z-d.z)>15||b-d.bild>1500||c&&(weg||b-this.nahseit>8||b-d.bild>60))j=this.job=this.beginnen(x+vorn[0],y+vorn[1],z);
  }
  if(j&&this.nahbau(e,j,Math.max(3e4,j.rest/Math.max(1,Math.min(8-(b-j.k.bild),Math.floor(f))))))passt(j.k)&&(this.da=j.k),this.job=null;
 }
 let d=this.da;
 if(this.wide){
  let o=Math.max(Math.abs(this.old.x-n.x),Math.abs(this.old.z-n.z)),w=this.weit,c=0;
  if(!this.fern&&w){
   for(let f of this.koerper.values())f.fern&&!(f.bild===b&&f.weitfest)&&c++;
   c!==this.fernzahl&&(this.fernzahl=c,this.fernseit=b);
   // Neu Geladenes kommt gleich dazu, ein neues Blatt gibt es erst für Verschwundenes.
   if(o<=36){let j=this.fehlend({...w,runde:0});j.liste.length&&(this.fern=j)}
  }
  (this.fern||o>36||c&&b-this.fernseit>60)&&this.fernbauen(e,n,sofort||o>90);
 }
 sofort&&!this.wide&&this.old.set(n.x,0,n.z);
 this.kopiere(e,d.ziel,G+x-d.x,G+y-d.y,S,0);
 this.stelle(k,x*dx,y*dy,d.z,175);u.shadowMatrix.value.multiplyMatrices(k.projectionMatrix,k.matrixWorldInverse);
 // Alles, was nicht im ruhenden Blatt steht, kommt jedes Bild frisch dazu.
 let l=[],h=this.hilfsmatrix||=new n1.Matrix4,m=h.elements;x*=dx;y*=dy;
 for(let f of this.feste)f.in[d.nr]!==f.stand&&Math.abs(f.lx-x)<55+f.lr&&Math.abs(f.ly-y)<40+f.lr&&l.push(f.v);
 for(let{o,v}of this.reihen){
  // Die Karosserie des eigenen Wagens ist eine Reihe mit einem Stück in einer bewegten Gruppe.
  h.multiplyMatrices(u.shadowMatrix.value,o.matrixWorld);
  let a=o.instanceMatrix.array,g=o.geometry;g.boundingSphere||g.computeBoundingSphere();
  let r=g.boundingSphere.radius+g.boundingSphere.center.length();
  for(let i=0,q=0;i<o.count;i++,q+=16){
   let X=a[q+12],Y=a[q+13],Z=a[q+14],w=r*Math.max(Math.hypot(a[q],a[q+1],a[q+2]),Math.hypot(a[q+4],a[q+5],a[q+6]),Math.hypot(a[q+8],a[q+9],a[q+10]));
   if(w>0&&Math.abs(m[0]*X+m[4]*Y+m[8]*Z+m[12])<1+w/55&&Math.abs(m[1]*X+m[5]*Y+m[9]*Z+m[13])<1+w/40){v.geometry=g;v.instanceMatrix=o.instanceMatrix;v.count=o.count;l.push(v);break}
  }
 }
 this.werfen(e,this.target,k,l,!1,0,S);
 if(b%64===0)for(let[o,f]of this.koerper)b-f.bild>64&&!f.fern&&!f.in[d.nr]&&!(this.job&&f.in[this.job.k.nr])&&this.koerper.delete(o);
}
~~~~

#### blickrichtung

~~~~alt
d.shadow(o,t1)
~~~~

~~~~neu
d.shadow(o,t1,c)
~~~~

#### parker

~~~~alt
x.parkstand?.taxi&&l(x,s,b)
~~~~

~~~~neu
(A.ruht??=new Uint8Array(A.instanceMatrix.count))[g]=x.parkstand?1:0,x.parkstand?.taxi&&l(x,s,b)
~~~~

### Bild (`bild`)

#### kontakt-raster

~~~~alt
uniform float spiegeln,zeit;
uniform sampler2D korn;

~~~~

~~~~neu
uniform float spiegeln,zeit;
uniform sampler2D korn;
// Mitte des zugehörigen Texels der vollen Tiefenkarte. Die Pixelmitten der
// kleineren Karte liegen sonst genau auf Texelgrenzen (waagerechte Streifen).
vec2 mitte;

~~~~

#### kontakt-muster

~~~~alt
float zufall(vec2 pos){
 return fract(52.98209*fract(dot(pos,vec2(.06711056,.00583715))));
}
float z(vec2 uv){
~~~~

~~~~neu
// Geordnetes 4x4-Muster. Das Objektiv mittelt genau eine Periode davon.
float muster(ivec2 q){
 int g=q.x^q.y;
 return (float(((g&1)<<3)|((q.y&1)<<2)|(g&2)|((q.y>>1)&1))+.5)*.0625;
}
float z(vec2 uv){
~~~~

#### kontakt-normale

~~~~alt
vec3 a=punkt(vUv+x)-p,b=p-punkt(vUv-x);
 vec3 c=punkt(vUv+y)-p,d=p-punkt(vUv-y);
~~~~

~~~~neu
vec3 a=punkt(mitte+x)-p,b=p-punkt(mitte-x);
 vec3 c=punkt(mitte+y)-p,d=p-punkt(mitte-y);
~~~~

#### kontakt-proben

~~~~alt
for(int i=0;i<14;i++){
   float t=(float(i)+1.+.66*r)/14.;
   vec2 offset=round(v*max(2.,s*t*t));
   vec2 uv=vUv+pixel*offset;
~~~~

~~~~neu
float streu=fract(r*5.+.21875);
 for(int i=0;i<8;i++){
   float t=(float(i)+.42+.84*streu)*.125;
   vec2 offset=round(v*max(2.,s*t*t));
   vec2 uv=mitte+pixel*offset;
~~~~

#### kontakt-mittel

~~~~alt
return min(.62,(occ/14.)*staerke*2.7)
~~~~

~~~~neu
return min(.62,occ*.125*staerke*2.7)
~~~~

#### spiegel-schwelle

~~~~alt
if(spiegel<.015||spiegeln<0.
~~~~

~~~~neu
if(spiegel<.035||spiegeln<0.
~~~~

#### spiegel-mitte

~~~~alt
textureLod(farbe,vUv,0.).rgb)*m*spiegel;
~~~~

~~~~neu
textureLod(farbe,mitte,0.).rgb)*m*spiegel*smoothstep(.035,.07,spiegel);
~~~~

#### kontakt-haupt

~~~~alt
 float d=z(vUv);
 vec3 p=ort(vUv,d);
 float r=zufall(gl_FragCoord.xy);
~~~~

~~~~neu
 mitte=(floor(vUv/pixel-.5)+.5)*pixel;
 float d=z(mitte);
 vec3 p=ort(mitte,d);
 float r=muster(ivec2(gl_FragCoord.xy));
~~~~

#### kontakt-maske

~~~~alt
float spiegel=1.-texture2D(farbe,vUv).a;
~~~~

~~~~neu
float spiegel=1.-textureLod(farbe,mitte,0.).a;
~~~~

#### objektiv-sammel

~~~~alt
vec4 sammel(vec2 v,float z, inout float gewicht){
 vec2 st=vUv+v*filterPixel;
 float diff=abs(z-f(st));
 float w=max(.006,1.-diff/(z*.06+.000003));
 gewicht+=w;
 return texture2D(kontaktbild,st)*w;
}
~~~~

~~~~neu
// Zwei gegenüberliegende Felder. Der Kehrwert der Tiefe ist auf jeder Ebene
// linear, deshalb zählt nur die Abweichung von der flacheren der beiden Seiten.
vec4 sammel(vec2 v,vec2 ecke,float z,inout float gewicht){
 float a=f(vUv+2.*v*pixel)-z,b=f(vUv-2.*v*pixel)-z;
 float g=abs(a)<abs(b)?a:-b;
 vec2 w=max(vec2(0.),1.-abs(vec2(a-g,b+g))/(z*.05+.000003))*(1.-smoothstep(.2,.5,abs(g)/z));
 gewicht+=w.x+w.y;
 return textureLod(kontaktbild,(ecke+v)*filterPixel,0.)*w.x+textureLod(kontaktbild,(ecke-v)*filterPixel,0.)*w.y;
}
~~~~

#### objektiv-mitteln

~~~~alt
   float w=1.285;
   licht=texture2D(kontaktbild,vUv)*w;
   licht+=sammel(vec2(.673,.572),z,w);
   licht+=sammel(vec2(-.572,.673),z,w);
   licht+=sammel(vec2(.572,-.673),z,w);
   licht+=sammel(vec2(-.673,-.572),z,w);
   licht/=w;
~~~~

~~~~neu
   float w=.03;
   vec2 ecke=floor(vUv/filterPixel+.5);
   licht=textureLod(kontaktbild,vUv,0.)*w;
   licht+=sammel(vec2(1.),ecke,z,w);
   licht+=sammel(vec2(1.,-1.),ecke,z,w);
   licht/=w;
~~~~

#### objektiv-himmel

~~~~alt
 if(schaerfe>.001){

~~~~

~~~~neu
 if(schaerfe>.001&&(lotrecht||z>ebene.x/3000.)){

~~~~

#### spiegel-sparen

~~~~alt
vec3 spiegel(vec3 dir,float lod){
 vec3 env=himmel(dir);
~~~~

~~~~neu
vec3 spiegel(vec3 dir,float lod){
 if(reflektieren>.5)return textureLod(umgebung,dir,lod).rgb;
 vec3 env=himmel(dir);
~~~~

#### spiegel-rest

~~~~alt
smoothstep(-.05,.51,-dir.y));
 if(reflektieren>.5)env=textureLod(umgebung,dir,lod).rgb;
~~~~

~~~~neu
smoothstep(-.05,.51,-dir.y));
~~~~

#### saum-gehweg

~~~~alt
bool grau=streetMask.r<.025&&abs(streetMask.g-.53725)<.018&&streetMask.b<.032;
~~~~

~~~~neu
bool grau=streetMask.b<.032&&streetMask.g>.2&&streetMask.g<.5553&&streetMask.r<1.06-1.9*streetMask.g;
~~~~

#### saum-klinker

~~~~alt
vec3(.78,.483,.414),smoothstep(.16,.42,streetMask.r));
~~~~

~~~~neu
vec3(.78,.483,.414),smoothstep(.16,.42,streetMask.r)*max(smoothstep(.0,.09,streetMask.g+1.075*streetMask.r-1.),1.-smoothstep(.012,.03,abs(streetMask.r-.361)+abs(streetMask.g-.635))));
~~~~

#### pflaster-ton

~~~~alt
col*=stones*(alt?vec3(1.057,1.006,1.056):vec3(1.49,1.53,1.58));
~~~~

~~~~neu
col*=stones*(alt?vec3(1.057,1.006,1.056):vec3(1.23,1.273,1.35));
~~~~

#### saum-bankett

~~~~alt
if(typ==35)streetMask=texture2D(plan,uv).rgb;
~~~~

~~~~neu
if(typ==35){
   streetMask=texture2D(plan,uv).rgb;
   vec2 fuss=fwidth(uv); // vor der Abfrage je Pixel, dahinter ist die Ableitung undefiniert
   // Am Übergang von Asphalt zu Gras läuft der Rotkanal durch den Sandcode und
   // zeichnet helle Zacken. Liegt links und rechts kein Sand, gilt nur Straße oder Gras.
   if(streetMask.r>.1&&streetMask.r<.66&&streetMask.g<.05&&streetMask.b<.04){
     vec2 px=vec2(textureSize(plan,0));
     vec2 o=max(1.3/px,fuss*.75);
     float stufe=log2(max(1.,max(fuss.x,fuss.y)*px.x));
     vec4 k=vec4(textureLod(plan,uv+vec2(o.x,0.),stufe).r,textureLod(plan,uv-vec2(o.x,0.),stufe).r,
                 textureLod(plan,uv+vec2(0.,o.y),stufe).r,textureLod(plan,uv-vec2(0.,o.y),stufe).r);
     float tief=min(min(k.x,k.y),min(k.z,k.w)),hoch=max(max(k.x,k.y),max(k.z,k.w));
     if(tief<.14&&hoch>.7)streetMask=vec3(streetMask.r>.44?.9294:0.,0.,0.);
   }
 }
~~~~

#### asphalt-relief

~~~~alt
       vec2 direkt=texture2D(spur,p).xy*2.-1.;
       vec2 b2=(texture2D(spur,versetzt).xy*2.-1.)*schraeg;
       vec2 bump=mix(direkt,b2,wechsel);
~~~~

~~~~neu
       vec2 bump=vec2(0.);
       if(d<130.){
         vec2 direkt=texture2D(spur,p).xy*2.-1.;
         vec2 b2=(texture2D(spur,versetzt).xy*2.-1.)*schraeg;
         bump=mix(direkt,b2,wechsel)*(1.-smoothstep(60.,130.,d));
       }
~~~~

#### licht-tag

~~~~alt
     ambient+=vec3(.036,.054,.072)*nd;
     direkte=mix(vec3(.863,.756,.606),direkte,nacht);
~~~~

~~~~neu
     // Weniger Streulicht, dafür kräftigere warme Sonne: Körper bekommen Tiefe.
     ambient=mix(ambient*vec3(1.,.99,.975)+vec3(-.004,.008,.024)*n.y+vec3(.034,.026,.008)*max(0.,-n.y),ambient,nacht);
     direkte=mix(vec3(1.02,.875,.665),direkte,nacht);
~~~~

#### scheinwerfer

~~~~alt
res+=vec3(.462,.414,.332)*cone*lichtAn*lampe.x;
~~~~

~~~~neu
// Das Licht trifft auf die Oberfläche: Belag und Markierung bleiben lesbar.
     vec3 antwort=col/(col+.24);
     res+=antwort*vec3(.72,.65,.53)*cone*lichtAn*lampe.x;
~~~~

#### ruecklicht

~~~~alt
res+=hinten*lampe.y*lichtAn*hintergrund;
~~~~

~~~~neu
res+=hinten*(.2+1.35*antwort)*lampe.y*lichtAn*hintergrund;
~~~~

#### fluss-ton

~~~~alt
vec3 farbe=mix(grund,bild*vec3(.878,.937,.947),.194+.627*fres);
~~~~

~~~~neu
// Moorwasser: das Sommerblau spiegelt sich gedämpft, das Abendrot bleibt.
 if(wetter==1.)bild=mix(bild,vec3(dot(bild,vec3(.3,.58,.12))),.34*(1.-nacht));
 vec3 farbe=mix(grund,bild*vec3(.878,.937,.947),.194+.627*fres);
~~~~

#### lack

~~~~alt
       float topCoat=.228+.339*pow(rim,2.);
       vec3 flake=pow(max(env,vec3(0.)),vec3(1.7));
       res=col*beleuchtung*.737+col*env*.243+flake*topCoat;
       res*=.98;
       res+=vec3(.115,.049,.036)*step(.97,noise(vPos.xz*261.))*sun;
~~~~

~~~~neu
       // Klarlack über der Farbe: was er spiegelt, fehlt darunter.
       float klarlack=.075+.62*pow(rim,3.6);
       res=mix(col*(beleuchtung*.85+env*.17),env*(.92+.2*env),klarlack);
~~~~

#### laub-licht

~~~~alt
if(typ==19)beleuchtung+=vec3(.47,.35,.17)*abs(dot(n,licht))*(.5+light*.5)*nd;
~~~~

~~~~neu
// Durchscheinende Blätter: Licht auch von der abgewandten Seite.
   if(typ==19)beleuchtung+=(vec3(.40,.33,.15)*abs(dot(n,licht))*(.45+light*.55)+vec3(.235,.25,.16)*(.72+light*.28))*nd;
~~~~

#### laub-farbe

~~~~alt
col*=leaf.rgb*vec3(.966,.967,1.036);
~~~~

~~~~neu
col*=leaf.rgb*vec3(1.,.965,1.04);
     col=mix(vec3(dot(col,vec3(.26,.64,.1))),col,.9);
~~~~

#### dunst

~~~~alt
float fog=1.-exp(-.000685*d-.00000031*d*d);
~~~~

~~~~neu
float fog=1.-exp(-mix(.00043,.000685,nacht)*d-.00000033*d*d);
 // Nahe Luftschichten sind dünner und blauer als der helle Horizont. Was an der
 // Sichtgrenze ausblendet, muss genau in dessen Farbe verschwinden.
 sky*=mix(vec3(1.),vec3(.8,.9,1.03),nd*(1.-smoothstep(.12,.8,max(fog,fern))));
~~~~

#### himmel-tag

~~~~alt
c=c*vec3(.98,1.,1.053)+vec3(.16,.131,.096)*pow(a,34.);
~~~~

~~~~neu
// Das Schieferblau der Aufnahme in Sommerblau heben, Wolken bleiben neutral.
   float blau=smoothstep(.015,.19,c.b-c.r);
   c=mix(c*vec3(1.075,1.07,1.07),c*vec3(.86,1.09,1.36)+vec3(-.01,.008,.03),blau)+vec3(.16,.131,.096)*pow(a,34.);
~~~~

#### horizont-tag

~~~~alt
if(wetter==1.)band=vec3(.751,.827,.885)
~~~~

~~~~neu
if(wetter==1.)band=vec3(.715,.81,.892)
~~~~

#### saettigung

~~~~alt
c=mix(vec3(hell(c)),c,1.-ton*(.061+.021*nass)+.023*nacht);
~~~~

~~~~neu
// Blasse Töne etwas kräftiger, satte bleiben.
 float satt=max(c.r,max(c.g,c.b))-min(c.r,min(c.g,c.b));
 c=mix(vec3(hell(c)),c,1.+ton*(.10*(1.-smoothstep(.05,.42,satt))-.045-.02*nass)+.023*nacht);
~~~~

#### lichtpunkt-kamera

~~~~alt
Es1(e,S,P,u.add,L)
~~~~

~~~~neu
Es1(e,S,P,u.add,L,i.position)
~~~~

#### lichtpunkt-kopf

~~~~alt
function Es1(t,e,n,i,r){
~~~~

~~~~neu
function Es1(t,e,n,i,r,kam){
~~~~

#### lichtpunkt-richtung

~~~~alt
m=w3(o.a),x=-k0(o.a),[v,b]=d?.lichter||
~~~~

~~~~neu
m=w3(o.a),x=-k0(o.a),vorn=1.25*((kam.x-o.x)*m+(kam.z-o.z)*x)/(z1(kam,o)+.1),[v,b]=d?.lichter||
~~~~

#### lichtpunkt-rot

~~~~alt
.859,.638,GZ,z)
~~~~

~~~~neu
.859,.638,GZ,z*X(.45-vorn,.08,1))
~~~~

#### lichtpunkt-tag

~~~~alt
(o.braking?.734:.183)
~~~~

~~~~neu
(o.braking?.734:.07)
~~~~

#### lichtpunkt-weiss

~~~~alt
.801,.561,[1,.864,.717],.477+.472*r)
~~~~

~~~~neu
.801,.561,[1,.864,.717],(.477+.472*r)*X(.45+vorn,.05,1))
~~~~

### Reifenspuren (`spuren`)

#### spur-raender

~~~~alt
function Ts1(t){let e=new n1.PlaneGeometry(1,1);e.rotateX(-_/2);let n=new n1.MeshBasicMaterial({color:
~~~~

~~~~neu
function Ts1(t){let e=new n1.PlaneGeometry(1,1,4,1);e.setAttribute("color",new n1.Float32BufferAttribute([0,1,1,1,0,0,1,1,1,0].flatMap(q=>[1,1,1,q]),4));e.rotateX(-_/2);
// Am Rand rechnet die Kantenglättung das Alpha über die Fläche hinaus. Negativ würde es
// den Boden im Gleitkommabild aufhellen, bei vielen Lagen bis ins Weiße.
// Der Rotanteil der Farbe je Teilstück ist die Stärke der Spur.
let n=new n1.MeshBasicMaterial({onBeforeCompile(q){q.fragmentShader=q.fragmentShader.replace("#include <color_fragment>","diffuseColor.a*=clamp(vColor.a,0.,1.)*clamp(vColor.r,0.,1.);")},vertexColors:!0,color:
~~~~

#### spur-staerke

~~~~alt
t.add(i);let r=0,s=new n1.Matrix4,a=[],o=null;return l=>{let c=l.car;if(!c||!l.isDrift&&!c.blockade||c.jump>.02){a.length=0;return}c!==o
~~~~

~~~~neu
t.add(i);
let staerke=i.instanceColor=new n1.InstancedBufferAttribute(new Float32Array(3180).fill(1),3);staerke.setUsage(n1.DynamicDrawUsage);
let r=0,s=new n1.Matrix4,a=[],o=null;return l=>{let c=l.car;if(!c||!c.rad&&(!l.isDrift&&!c.blockade||c.jump>.02)){a.length=0;return}c!==o
~~~~

#### spur-raeder

~~~~alt
x=!1;for(let v=0;v<2;v++){let b=v?1:-1,A=c.x-u*p-b*m*h,g=c.z-h*p+b*m*u,M=O1(A,g,c.y)+.052,w=a[v];if(w){
~~~~

~~~~neu
x=!1;for(let v=0;v<4;v++){let rad=c.rad?.[v],kraft=rad?X((rad.rutsch-1.02)/.62)*X(rad.last*1.6)*X((Math.hypot(c.vx,c.vz)+(rad.laengs>.25?11:0)+(c.blockade?5:0)-4)/9)*(c.untergrund===1?.75:1)*(1-.6*(c.naesse||0)):v>1?1:0;
if(kraft<.04){a[v]=null;continue}
let b=v%2?1:-1,vorn=v<2?-1:1,rv=d.data?.r[v][2],A=c.x-u*(rv??vorn*p)-b*m*h,g=c.z-h*(rv??vorn*p)+b*m*u,M=(rad?.boden??O1(A,g,c.y))+.052,w=a[v];if(w){
~~~~

#### spur-naht

~~~~alt
let S=d.w*.108/z;s.set(S*y,0,k*1.065,A-.5*k,0,1,(M-w.y)*1.065,(w.y+M)*.5,-S*k,0,y*1.065,g-.5*y,0,0,0,1)
~~~~

~~~~neu
let S=d.w*.137/z;staerke.setX(r,.5*(kraft+(w.k??kraft))),staerke.needsUpdate=!0,s.set(S*y,0,k*1.004,A-.5*k,0,1,(M-w.y)*1.004,(w.y+M)*.5,-S*k,0,y*1.004,g-.5*y,0,0,0,1)
~~~~

#### spur-merken

~~~~alt
a[v]={x:A,z:g,y:M}}x&&(i.instanceMatrix
~~~~

~~~~neu
a[v]={x:A,z:g,y:M,k:kraft}}x&&(i.instanceMatrix
~~~~
