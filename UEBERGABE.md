# Übergabe: Grafik, Fahrphysik und FPS

Stand: 30.12.2026. Diese Datei richtet sich an ChatGPT (oder wer sonst am Spiel weiterarbeitet). Sie beschreibt, was in dieser Runde an „Grand Theft Eule“ geändert wurde, warum, und wie es weitergeht.

## 1. Zuerst lesen

- **Geändert wurde nur das fertige Bundle.** Im Repo liegt kein Quellcode, nur die gebaute, minifizierte `spiel.js`. Alle Änderungen sind 126 gezielte Textersetzungen darin. Dazu kommt die neue Prüfsumme in `index.html`.
- **Ein Neubau aus dem alten Quellcode löscht alles wieder.** Wenn Du den Quellcode hast: Übertrage die Änderungen zuerst dorthin (Abschnitt 3 und Anhang), baue dann neu.
- **Shader und deutsche Bezeichner helfen beim Finden.** GLSL-Text wird beim Minifizieren kaum verändert und steht im Quellcode vermutlich fast wörtlich so wie im Feld ALT. Bei JavaScript stimmen Texte, Eigenschaftsnamen und Zahlen, aber nicht die kurzen Variablennamen. Abschnitt 5 ordnet sie zu.
- **Ausgangspunkt** ist Commit `8282fc7`, `spiel.js` mit SHA-256 `34350accd1f274975e319663a116ca16a79ed413b04fac85bfdd163f5c8f15fa`.
- **Neuer Stand:** `spiel.js` mit SHA-256 `4e0737220b5d5fe5c0fe7b8837bef918cead51b7575d5a0e9caea38bd0ac2dd9`.

Auftrag des Nutzers: „Verbessere die Grafik und das Fahrzeughandling, optimiere auch für mehr FPS“ und „Verbessere auch die Fahrphysik“.

## 2. Was der Spieler merkt

| Bereich | Vorher | Nachher |
|---|---|---|
| Bild | Waagerechte Streifen über Straße und Autos | Weg |
| Sommerhimmel | Schiefergrau | Blau mit Wolken, klarere Fernsicht |
| Nacht | Scheinwerfer überstrahlen den Boden weiß | Pflaster und Figuren im Licht erkennbar |
| Schatten | Gestaffelte Kanten, vom Rad abgelöst | Weich und anliegend |
| Reifenspuren | Leiterartige Querstriche | Durchgehend mit weichem Rand |
| Kurven | Autos kleben mit 1,1 bis 5,5 g | Je nach Wagen 1,0 bis 1,9 g |
| Driften | Bei den meisten Wagen kaum haltbar | Handbremse, dann Gas und Gegenlenken |
| Wandkontakt | Wagen klebt fest | Gleitet ab |
| Gelände | Kleine Wagen bleiben fast stehen | Alle Wagen kommen voran |
| Bewegung bei 60 Hz | Abwechselnd 11 und 22 ms je Bild | Jedes Bild 16,7 ms |
| Nachladen | Aussetzer bis über 100 ms | Rechenzeit je Bild höchstens rund 20 ms im Test |
| Auflösung bei „Automatisch“ | Blieb auf 60-Hz-Monitoren nach Einbrüchen unscharf | Erholt sich |

## 3. Was im Einzelnen geändert wurde

Die Namen in Klammern sind die Einträge im Anhang.

### 3.1 Fahrphysik (`fahren`, nur Spielerwagen)

Verkehr und Polizei fahren unverändert.

- **Achsmodell statt gesetzter Gierrate** (`fahrphysik`, Funktion `Fj`): Schräglaufwinkel je Achse, Reifenkennlinie `sin(1.35·atan(2.32·x))` mit Scheitel bei x = 1 und weichem Abfall. Gerechnet wird in Teilschritten von höchstens 1/360 s. Unter 3 m/s ist der Nenner begrenzt, damit der Wagen rein rollt und nicht zittert.
- **Reibkreis:** Antrieb und Bremse nehmen der Achse Seitenkraft. Dadurch entstehen Untersteuern beim Frontantrieb und Übersteuern beim Heckantrieb.
- **Radlasten:** längs und quer aus der Schwerpunkthöhe `0.27 + 0.2·Fahrzeughöhe`, leichter Abtrieb bei Tempo.
- **Antrieb und Bremsen:** Drehmomentverlauf je Gang, Zugkrafteinbruch beim Schalten, Motorbremse, Antriebsregelung, ABS mit Seitenkraftreserve. Die Handbremse blockiert die Hinterräder.
- **Fahrhilfe:** Gierstabilisierung, die mit dem Tempo zunimmt, und Gegenlenkhilfe bei rutschendem Heck. `t.gleiten` (0 bis 1) ist der Driftzustand.
- **Untergrund** (`untergrund`): alle 0,13 s wird der Belag bestimmt, 0 Asphalt, 1 Pflaster, 2 Kies, 3 Gras. Nässe kommt aus der Grafikoption und verlängert den Bremsweg des M3 bei Regen von 31,9 auf 34,5 m. Auf Stufe „spar“ gibt es keine Nässe.
- **Stöße** (`wandstoss`, `wanddelle`, `wagenstoss`): Kraft am Berührpunkt mit Hebelarm und begrenzter Wandreibung. Mit 100 km/h im Winkel von 25° an die Wand bleiben nach 3 s 64 statt 10 km/h.
- **Luft und Landung** (`freierfall`): in der Luft keine Reifenkräfte. Die Landung nimmt kurz Haftung und staucht die Federn, kostet aber kein Tempo.
- **Kamera** (`kamerablick`, `kamerahoehe`, `kameraverdeckung`): blickt anteilig in Bewegungsrichtung, Drehrate begrenzt, Höhe geglättet, nach einer Verdeckung langsam zurück.

**Stellgrößen zum Nachstellen:** `fahrHaftung` (Haftung je Wagentyp, 1,02 bis 1,88) und in `fahrKenn` vor allem `sv`/`sh` (Schräglauf am Haftungsscheitel), `hinten` (Hinterachse griffiger), `ruhe` (Stabilisierung), `brems`, `zug`, `boden` und `matsch` (Gelände).

### 3.2 FPS und Ruckler (`tempo`)

- **Hauptschleife** (`takt`, `schleife-*`): Die Bildzeit wird auf ganze Anzeigetakte gelegt und in gleiche Physikschritte von höchstens 1/90 s zerlegt. Vorher gab es feste 1/90-s-Schritte mit Restkonto, daher das ungleichmäßige Bild. Die Physik muss deshalb für wechselnde Schrittweiten stabil bleiben.
- **Auflösungsautomatik** (`takt`, Funktion `regeln`): regelt nach der Bildzeit mit den Stufen 1 / .92 / .84 / .76 / .68 / .6 und wachsender Wartezeit nach Fehlversuchen. Bringt eine kleinere Fläche nichts, bleibt das Bild scharf.
- **Hochladen in Streifen** (`streifen*`, `boden-*`, `plan-*`, `umfeldlicht-*`, `strassenbild-*`): Große Texturen kommen in 256er Streifen über mehrere Bilder in die Grafikkarte und werden erst fertig gezeigt. Ein Selbsttest beim Start (`streifen-probe`) schaltet auf den alten Weg zurück, wenn der Browser das nicht richtig kann. Im Ortsvergleich („Umsehen“) wird alles sofort fertig geladen.
- **Häuserblöcke in kleineren Scheiben** (`block-*`, `netz-scheiben`), Fahrzeuge werden beim Laden vorgebaut (`wagen-*`), die Minikarte entsteht in vier Streifen (`karte-*`).
- **Weniger Arbeit je Bild** (`programmwahl*`, `reihenfolge`, `matrizen-*`, `verkehr-*`, `geld`, `drehzahl*`, `wuerfel-*`): Three sucht das Shaderprogramm nicht mehr für jedes Objekt neu, gezeichnet wird nach Programmart sortiert, Matrizen werden einmal je Bild berechnet.

### 3.3 Schatten (`schatten`)

- Die ruhende Welt liegt in einem zwischengespeicherten Tiefenblatt. Je Bild wird es kopiert (`blitFramebuffer`), dann kommen nur bewegte Objekte dazu. Neue Blätter entstehen in Scheiben über mehrere Bilder.
- Das ferne Schattenblatt entsteht ebenfalls in Scheiben und enthält geparkte, aber keine fahrenden Wagen.
- Der Shader nutzt `sampler2DShadow` mit weichem Filter: nah 4 statt 9 Zugriffe, fern 1 statt 4.
- Tiefe mit 16 statt 32 Bit, kleinere Abstände gegen abgelöste Schatten.

### 3.4 Bild (`bild`, `spuren`)

- **Streifen:** Der Kontaktschatten rechnet in halber Auflösung. Seine Pixelmitten lagen genau auf den Grenzen der vollen Tiefenkarte und kippten zeilenweise. Jetzt rasten sie auf Texelmitten ein (`kontakt-*`), das Hochrechnen berücksichtigt die Tiefe (`objektiv-*`).
- **Himmel und Licht:** `himmel-tag`, `horizont-tag`, `dunst`, `licht-tag`, `saettigung`.
- **Nacht:** `scheinwerfer`, `ruecklicht`, `lichtpunkt-*`.
- **Material:** `lack`, `laub-*`, `fluss-ton`, `pflaster-ton`, `asphalt-relief`, dazu saubere Ränder an Gehweg, Klinker und Bankett (`saum-*`).
- **Reifenspuren** (`spur-raender`, `spur-naht`): weiche Ränder über ein Alpha je Eckpunkt. Das Alpha wird im Shader auf 0 bis 1 begrenzt, sonst hellen übereinanderliegende Spuren an geglätteten Kanten den Boden bis ins Weiße auf.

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

Fahrwerte:

| Größe | Vorher | Nachher |
|---|---|---|
| Querbeschleunigung bei 60 km/h, Flamingo / M3 / Sprinter | 3,3 / 2,2 / 1,9 g | 1,7 / 1,4 / 1,0 g |
| 0–100 km/h, Flamingo / M3 / Sprinter | 2,3 / 6,0 / 12,0 s | 2,4 / 5,9 / 11,8 s |
| Bremsweg 100–0, Flamingo / M3 / Sprinter | 14,0 / 32,6 / 48,3 m | 15,6 / 32,4 / 47,6 m |
| Endtempo, Flamingo / M3 / SL 65 | 158 / 235 / 320 km/h | gleich |
| Endtempo im Gelände, Stadtfloh / M3 | 19 / 43 km/h | 47 / 77 km/h |

Rennen im fertigen Bau mit einem simulierten Tastaturfahrer, ohne Verkehr, alle im Limit und ohne Unfall: Wall-Sprint 40,1 s, Brückenrunde 67,9 s, A 27 131,8 s, Durch die Geest 115,9 s. Ein zweiter Testfahrer fuhr alle vier Strecken alt gegen neu: Die Zeiten liegen höchstens 0,3 s auseinander.

Im Testbrowser durchgespielt, ohne Fehler:

- alle 7 Aufträge, alle 7 Rennen (3 davon im Flug) und die 3 Krähenduelle
- 7 Spielstände der alten Version geladen und ohne Abweichung wieder gespeichert, dazu „Weiterspielen“ nach Neuladen der Seite
- Fuhrpark mit allen 19 Wagen, Werkstatt, Klau, Fahndung, Festnahme und Flucht
- Tastatur, nachgebildetes Gamepad und nachgebildete Touch-Bedienung im Hochformat
- Dauerlauf über rund 38 Minuten Spielzeit ohne Speicherleck
- alle Qualitätsstufen mit Tag, Abend, Regen und Nacht ohne WebGL-Fehler
- Start direkt aus dem Repo mit aktiver Prüfsumme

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
| `Fj` | Fahrphysik des Spielerwagens |
| `q91`, `Y91` | Getriebe |
| `Gj`, `bk` | Federung und Aufbau |
| `Cu` | Fahrzustand zurücksetzen |
| `fahrHaftung`, `fahrKenn`, `fahrReifen`, `fahrStoss`, `fahrDreh` | neu: Kennwerte, Reifenkennlinie, Stöße |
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
6. **Prüfsumme:** Nach jeder Änderung an `spiel.js` müssen `?v=` (erste 14 Hex-Zeichen des SHA-256) und `integrity` (SHA-256 in Base64) in `index.html` neu gesetzt werden. Sonst verweigert der Browser den Start.

```bash
node -e "const c=require('crypto'),f=require('fs'),h=c.createHash('sha256').update(f.readFileSync('spiel.js'));const d=h.digest();const s=f.readFileSync('index.html','utf8').replace(/spiel\.js\?v=\w+\" integrity=\"sha256-[^\"]+\"/,'spiel.js?v='+d.toString('hex').slice(0,14)+'\" integrity=\"sha256-'+d.toString('base64')+'\"');f.writeFileSync('index.html',s)"
```

## 7. Offen und ungeprüft

**Bitte zuerst auf echter Hardware ansehen**

- **FPS und Grafikkarten:** Auf echter Hardware (Windows, Mac, Handy) lief nichts, ebenso wenig in Firefox oder Safari. Geprüft wurde in Chromium mit Software-WebGL und gegen die WebGL-2-Spezifikation.
- **Fahrgefühl:** Alle Fahrten steuerte ein Programm. Ob sich Lenkung, Drift und Kamera gut anfühlen, muss jemand mit Tastatur und echtem Gamepad beurteilen.
- **Ton:** Motorklang, Reifenquietschen und Rauch wurden nicht nach Gehör oder Gefühl geprüft.
- **Farben:** Himmel, Sättigung und Nachtlicht sind Geschmackssache. Die Einträge dafür stehen in Abschnitt 3.4.

**Bewusste Folgen der neuen Fahrphysik**

- **Bremsweg:** Die Fantasiewagen (Flamingo, Nachtfalke, Phantom, Packesel) bremsen 6 bis 22 % länger als vorher.
- **Nitro:** Das Endtempo mit Nitro ist 8 bis 13 % niedriger. Bei dauerhaftem Nitro lief es vorher auf über 1.000 km/h hinaus.
- **Driftprämie:** Flamingo, Spatz und Phantom bekommen sie nicht mehr allein für Vollgas und Lenken. Frontantriebler halten keinen Drift.
- **Frontalstöße:** Ein versetzter Zusammenstoß mit dem Gegenverkehr dreht den Wagen um 49 bis 59° statt um 7°. Wer mittig auf der Brücke fährt, landet dadurch öfter in der Aller. Alle Aufträge blieben im Test schaffbar.
- **Stürze:** Ein Fall ab etwa 2,3 m Höhe zählt als Sprung, bringt 28 bis 37 € und kann den Unterboden beschädigen.

**Bekannte Grenzen der FPS-Änderungen**

- Jede zusätzlich geladene Bodenkachel braucht bis zu rund 22 MB mehr Grafikspeicher.
- Bei sehr schneller Fahrt warten etwas mehr Häuserblöcke auf ihren Aufbau.
- Auf Anzeigen mit 30 oder 50 Hz probiert die Auflösungsautomatik einige Stufen vergeblich aus.
- Nach einem Ortssprung oder Lichtwechsel kostet der vollständige Neuaufbau der Schatten so viel wie vorher.
- Auf „spar“ und bei schwacher Automatik enden Schatten in Lichtrichtung rund 27 % früher.

**Fehler, die schon vorher da waren und noch bestehen**

- Die Brücken haben kein wirksames Geländer, Wagen fallen seitlich herunter.
- An der Hamburger Straße bei Verden-Nord (etwa x 868, z -4107) liegt mit 4K-Materialien ein Grasstück über der Kreuzung.
- Ein Zug schiebt einen stehenden Wagen nur beiseite, ohne Stoß und Schaden.

## 8. Anhang: alle Ersetzungen

Jeder Block ALT kommt in der alten `spiel.js` genau einmal vor. Die Reihenfolge ist einzuhalten. Dieses Skript wendet den Anhang an und wurde so geprüft: Das Ergebnis ist bytegleich mit der neuen `spiel.js`.

```bash
git show 8282fc7:spiel.js > alt.js
```

```bash
node -e "const f=require('fs');let s=f.readFileSync('alt.js','utf8'),n=0;for(const m of f.readFileSync('UEBERGABE.md','utf8').matchAll(/\n~~~~alt\n([\s\S]*?)\n~~~~\n\n~~~~neu\n([\s\S]*?)\n~~~~\n/g)){const i=s.indexOf(m[1]);if(i<0||s.indexOf(m[1],i+1)>=0)throw Error('nicht eindeutig: '+m[1].slice(0,80));s=s.slice(0,i)+m[2]+s.slice(i+m[1].length);n++}f.writeFileSync('neu.js',s);console.log(n,'Ersetzungen')"
```

### Fahrphysik, Stöße und Kamera (`fahren`)

#### fahrphysik

~~~~alt
function Cu(t){t.gang=1,t.drehzahl=840,t.schalten=0,t.stossDrehung=0,t.gieren=0,t.hub=t.hubV=t.nicken=t.nickenV=t.wanken=t.wankenV=t.schlupf=0,t.radweg=null,t.radeinschlag=t.lenkwinkel=t.lastwechsel=t.knall=t.unwucht=t.stosszug=0,t.schrage=t.gas=0,t.neigung=t.fahrbahn=0,t.blockade=!1,t.stoss=null,t.ramp=!1}function q91(t,e,n,i,r,s,a){let o=Y91(e),l=n/i,c=t.gang>0?t.gang:1;t.schalten>0?t.schalten=at(0,t.schalten-a):l>o.grenzen[c]*.972&&c<o.n?(c++,t.schalten=o.schaltzeit):c>1&&l<o.grenzen[c-1]*(s>.7?.796:.64)&&(c--,t.schalten=o.schaltzeit*.6),t.gang=r?-1:c;let f=r?n/13:l/o.grenzen[c],u=X(.127+f*.88+s*(.17*at(0,1-f*2.35)+t.schlupf*.137),.126,1);return t.drehzahl=G2(t.drehzahl||849,o.drehzahl*u,14,a),t.schalten>0?1-.38*Math.sin(Cj*X(t.schalten/o.schaltzeit)):1}function Fj(t,e,n,i,r,s=0){t.gang||Cu(t);let a=t.schaden,o=!!e.data,l=e.antrieb==="Heck",c=e.antrieb==="Front",f=a?.leistung??1,u=a?.haftung??1,h=X((e.masse-780)/1720),d=X((e.h-1.24)/1.34),p=t.offroad?e.id==="g"?.842:e.klasse==="SUV"?.737:.642:1,m=t.jump>.02,x=Tv(t.a),v=Lu(t.a),b=t.vx*x-t.vz*v,A=t.vx*v+t.vz*x,g=b,M=O7(b),w=Nu(b),k=X(n.go||0,-1,1),y=k*b<-.2,z=!!n.up&&!m,S=y||z?0:O7(k);t.braking=y||z,t.blockade=z,t.gas=S;let E=e.max*(1+.064*s),R=X(M/E),T=q91(t,e,M,E,b<-.45||k<0&&b<=0,S,i),P=1-X(M/18),O=X((e.grip-.82)*.151,.678,1.138)*u,N=O7(t.steer)*R,D=S*P*(l?.476:c?.235:.073)*(1+.63*+!!r)*(1.17-.33*h),L=X(D*(1.18-p*.45)+N*(l?.353:.13)+O7(A)*.042+(z?.81:0));t.schlupf=G2(t.schlupf,L,z?14:7.6,i);let C=o?1.121-.277*R-.32*R**3-.075*P:1-.49*R,F=e.acc*C*(1+.082*s)*f*(o?T:.69+.31*T);F*=o?1-.14*t.schlupf:1-.044*t.schlupf,k<0&&(F*=.69);let I=k*F*Math.pow(p,.66),G=e.bremsen*(o?1.124:2.182)*(a?.bremsen??1)*p;if(y&&(I=k*G),z&&(I=0),r&&!z&&(I+=(o?18.8:26)*(.41+.59*f)),m&&(I*=.061),b+=i*I,z||!k&&!r){let x1=z?(o?8.21:13.7)*p:o?.91+.97*R:2.56;b-=Nu(b)*Du(O7(b),i*x1*(m?.03:1))}let U=E*(r?o?1.238:1.41:1)*(.46+.54*f);b>U&&(b=at(U,b-25*i)),b<-12&&(b=Du(-12,b+20*i));let V=o?.00195+.0069*R:.019;b*=at(0,1-i*(V+(.823*(1-p)+(a?.unwucht||0)*.023)*(m?.12:1))),M>.68&&!m&&(b-=i*(t.neigung||0)*(o?5.55:1.94));let Y=X(n.turn||0,-1,1),Z=!Y||t.steer*Y<0,H=o?(Z?10.7:8.424-2.52*h)*(1-.18*R):10.44;t.steer=G2(t.steer,Y,H,i);let Q=a?a.zug*.096*X(M/7):0,c1=X(t.steer+Q,-1,1),t1=O7(c1),o1=c1*(o?.716+.284*t1:1),r1=Dj(e.radstand*e.turn*.243),j=o?e.winkel*(.982-.279*R):r1,J=o?(13.9+O*7.9-2.46*d-1.12*h)*(1+.217*R):100,a1=(o?Du(e.turn,J/at(1,M),M*Math.tan(j)/e.radstand):e.turn*Du(1,M*.243)*X(1.38-M*.019,.59,1.24))*o1*w*u*(o?Math.sqrt(p):1);z?a1*=o?l?2.36:2.02:1.56:o&&(a1*=1+(l?.127:c?-.084:.023)*t.schlupf,y&&(a1*=.97+.16*R)),m&&(a1*=.36);let p1=o?14.98-h*3.48:46.5;t.gieren=G2(t.gieren,a1,m?3:z?p1*.811:p1,i),t.stossDrehung*=Lj(-i*(z?2.05:4.05));let g1=t.gieren+t.stossDrehung,v1=g1*i;t.a+=v1,t.radeinschlag=X(Dj(e.radstand*t.gieren*w/at(M,1.83))+.076*o1+.112*(z?o1:0)+P**6*o1*.365,-.744,.744);let P1=(z?l?.821:1.112:r?e.grip*.82:e.grip)*u*Math.sqrt(p)*(m?.28:1),M1=o?l?.91:c?.745:.796:.83,Z1=b*b+A*A,q=A;if(A=(A-b*v1*(z?1.066:M1))*Lj(-i*P1),z||o){let x1=Du(O7(b),at(0,-Nu(b)*q*v1)*(z?.768:.287));b-=Nu(b)*x1}let W=b*b+A*A;if(W>Z1&&W>0){let x1=Math.sqrt(Z1/W);b*=x1,A*=x1}A=X(A,-22,22),O7(A)>1.5&&(b*=1-(o?.012:.006)*i*O7(A)),t.side=A,t.vx=Tv(t.a)*b+Lu(t.a)*A,t.vz=-Lu(t.a)*b+Tv(t.a)*A,t.lastwechsel=G2(t.lastwechsel,(b-g)/i,11.86,i),t.x+=t.vx*i,t.z+=t.vz*i;let m1=t.radweg??=Array(4).fill(t.spin||0);for(let x1=0;x1<4;x1++){let I1=x1<2,w1=I1?!l:!c;if(z&&!I1)continue;let n2=e.data?.r[x1][0]??(x1%2?.39:-.39)*e.w,H1=b-g1*n2+(w1?S*D*5.7*Nu(k):0);m1[x1]+=i*H1*(I1?1/at(.843,Lu(t.radeinschlag)):1)}return{fwd:b,abs:M,lat:A,brake:y,hand:z}}function bk(t,e,n,i,r,s,a){let o=2*Cj*s;t[n]+=r*(o*o*(i-t[e])-2*a*o*t[n]),t[e]+=r*t[n]}function Gj(t,e,n,i,r,s){let a=X((e.h-1.22)/1.41),o=X((e.masse-810)/1760),l=t.jump>.02,c=X(t.lastwechsel*.00294,-.062,.047),f=t.ramp?.252:l?X(t.vy*.024,-.193,.284):c*(1+a*.632),u=X(t.gieren*t.speed*.00265,-.073,.073)*(1+.74*a),h=t.schaden?.rad,d=h?Math.max(...h):0,p=d**2*Tv(t.spin*3.26)*.021,m=l?.082:t.offroad?.011*Lu(t.spin*2.97):0;t.knall>0&&(t.hubV-=t.knall*9.94,t.knall=0);let x=2.475-.33*o-.215*a;bk(t,"nicken","nickenV",f,n,x,.65),bk(t,"wanken","wankenV",u,n,x*.92,.618),bk(t,"hub","hubV",m+p-.044*d,n,x+.31,.511),t.neigung=G2(t.neigung,l?0:i,14,n),t.schrage=G2(t.schrage,l?0:r,16,n),t.pitch=t.neigung+t.nicken,t.roll=t.schrage+t.wanken+(h?(h[0]+h[2]-(h[1]+h[3]))*.023:0)}
~~~~

~~~~neu
function Cu(t){t.gang=1,t.drehzahl=840,t.schalten=0,t.stossDrehung=0,t.gieren=0,t.hub=t.hubV=t.nicken=t.nickenV=t.wanken=t.wankenV=t.schlupf=0,t.radweg=null,t.radeinschlag=t.lenkwinkel=t.lastwechsel=t.querzug=t.gleiten=t.landung=t.bodenlauf=t.knall=t.unwucht=t.stosszug=0,t.schrage=t.gas=0,t.neigung=t.fahrbahn=0,t.untergrund=0,t.blockade=!1,t.amSteuer=!1,t.stoss=null,t.ramp=!1}
// Getriebe: Gangwahl, Drehzahl und Zugkraftanteil (Drehmomentverlauf je Gang, Einbruch beim Schalten)
function q91(t,e,n,i,r,s,a){let o=Y91(e),l=n/i,c=t.gang>0?t.gang:1;t.schalten>0?t.schalten=at(0,t.schalten-a):l>o.grenzen[c]*.972&&c<o.n?(c++,t.schalten=o.schaltzeit):c>1&&l<o.grenzen[c-1]*(s>.7?.796:.64)&&(c--,t.schalten=o.schaltzeit*.6),t.gang=r?-1:c;let f=r?n/13:l/o.grenzen[c],u=X(.127+f*.88+s*(.17*at(0,1-f*2.35)+t.schlupf*.137),.126,1);return t.drehzahl=G2(t.drehzahl||849,o.drehzahl*u,14,a),(1.075-.21*(X(f)-.42)**2-.11*X(f))*(t.schalten>0?1-.38*Math.sin(Cj*X(t.schalten/o.schaltzeit)):1)}
// Kennwerte je Wagentyp: Haftung, Schwerpunkt, Achslast, Trägheit
var fahrHaftung={v60:1.42,e30:1.42,tt:1.54,x4:1.24,g:1.05,sl:1.6,q7:1.19,lkw:1.02,klein:1.35,stadt:1.3,kompakt:1.38,"Sportcoupé":1.72,Supersportler:1.88,Limousine:1.56,Kleinwagen:1.46,Transporter:1.15},fahrKennung=new WeakMap;
function fahrKenn(e){
 let k=fahrKennung.get(e);if(k)return k;
 let id=!!e.data,heck=e.antrieb==="Heck",front=e.antrieb==="Front",mu=fahrHaftung[e.id]||fahrHaftung[e.klasse]||1.35,L=e.radstand,vorn=front?.6:heck?e.id==="stadt"?.46:.51:.54,hs=.27+.2*e.h,g=9.81,
 // Zugkraft: auf trockenem Asphalt reicht die Haftung im Stand knapp für die Tabellenbeschleunigung
 ax=e.acc*(id?1.05:1),last=front?vorn-ax*hs/(g*L):heck?1-vorn+ax*hs/(g*L):1;
 k={id,heck,front,mu,L,lv:L*(1-vorn),lh:L*vorn,hs,traeg:(e.l*e.l+e.w*e.w)/12*.8,spur:e.w*.8,
  zug:at(1.15,ax*(id?1.06:1.14)/(mu*g*at(.3,last))),brems:at(id?1.06:1.45,.72*e.bremsen*(id?1.124:2.182)/(mu*g*.94)),bremse:e.bremsen*(id?1.124:2.182),
  anteil:front?1:heck?0:.42,sv:.128,sh:front?.1:.105,hinten:front?1.05:heck?(e.id==="stadt"?1.12:1.03):1.06,koppel:heck?1.15:.88,gasdrift:front?0:heck?.06:.2,abtrieb:e.id==="sl"||e.klasse==="Sportcoupé"||e.klasse==="Supersportler"?7e-4:3e-4,ruhe:L<2?1.5:e.id==="g"?1.25:1,
  boden:e.id==="g"?.5:e.klasse==="SUV"||e.id==="q7"?.65:id?1:1.6,matsch:e.id==="g"?.88:e.klasse==="SUV"||e.id==="q7"?.78:.66};
 return fahrKennung.set(e,k),k}
// Reifenkennlinie: Scheitel 1 bei Schlupf 1, danach weicher Abfall auf .85
function fahrReifen(x){return Math.sin(1.35*Dj(2.32*x))}
// Drehimpuls eines Stoßes (dvx,dvz je Masse) am Hebel lx,lz
function fahrDreh(t,e,dx,dz,lx,lz){t.gieren=X((t.gieren||0)+.62*(lx*dz-lz*dx)/fahrKenn(e).traeg,-2.7,2.7)}
// Kontakt des Spielerwagens mit festem Hindernis: Normalstoß mit Hebelarm, dazu begrenzte Reibung längs der Wand
function fahrStoss(t,nx,nz,px,pz){
 let e=d2[t.type],m=fahrKenn(e).traeg,lx=px-t.x,lz=pz-t.z,r=t.gieren||0,hn=lx*nz-lz*nx,vn=t.vx*nx+t.vz*nz+r*hn;
 if(vn>=0)return 0;
 let j=-vn*(vn<-2.4?1.16:1)/(1+.62*hn*hn/m),tx=-nz,tz=nx,ht=lx*tz-lz*tx,vt=t.vx*tx+t.vz*tz+r*ht,f=-X(vt/(1+.62*ht*ht/m),-.17*j,.17*j),dx=nx*j+tx*f,dz=nz*j+tz*f;
 return t.vx+=dx,t.vz+=dz,fahrDreh(t,e,dx,dz,lx,lz),j/(vn<-2.4?1.16:1)}
function Fj(t,e,n,i,r,s=0){
 t.gang||Cu(t);t.amSteuer=!0;
 let K=fahrKenn(e),a=t.schaden,o=K.id,l=K.heck,c=K.front,f=a?.leistung??1,u=a?.haftung??1,m=t.jump>.02,x=Tv(t.a),v=Lu(t.a),b=t.vx*x-t.vz*v,A=t.vx*v+t.vz*x,M=O7(b),k=X(n.go||0,-1,1),y=k*b<-.2,z=!!n.up&&!m,S=y||z?0:O7(k),E=e.max*(1+.064*s),R=X(M/E),P=1-X(M/18),T=q91(t,e,M,E,b<-.45||k<0&&b<=0,S,i);
 t.braking=y||z,t.blockade=z,t.gas=S;
 // Untergrund: 0 Asphalt, 1 Pflaster, 2 Kies, 3 Gras
 let ug=t.untergrund??(t.offroad?3:0),nass=t.naesse||0,griff=(ug===3?K.matsch*(1-.05*nass):ug===2?.5+.5*K.matsch:ug===1?.96-.1*nass:1-.09*nass)*(1-.38*(t.landung||0)),sumpf=(ug===3?1:ug===2?.22:0)*K.boden,mu=K.mu*u*griff*(1+.06*X((21-M)/8));
 t.landung=at(0,(t.landung||0)-i*2.6);
 // Antrieb, Fahrwiderstand, Motorbremse, Bremse (alles m/s²)
 let grenze=E*(.46+.54*f),Rg=M/grenze,cw=(o?.18:.17)*e.acc/(E*E),roll=.2+sumpf*.5,huelle=e.acc*(o?1.121-.277*R-.32*R**3-.075*P:1-.49*R)*(1+.082*s)*X((1-Rg)*7)*(k<0?X((11.6-M)/2.5):1),
 kraft=y||z||m?0:k*(k<0?.69:1)*f*(huelle*T+S*(roll+cw*M*M)*(Rg<1?1:0)),
 rueck=S||y||m?0:(o?.72+.9*R:1.9+.5*R)*(.8+.4*X((t.drehzahl||840)/6500))*X(M/2.2),
 schub=r&&!z?(o?18.8:26)*(.41+.59*f)*X((E*(o?1.27:1.84)*(.46+.54*f)-b)/3)*(m?.061:1):0,
 bremse=y?O7(k)*K.bremse*griff*(a?.bremsen??1):0,hang=-(t.neigung||0)*7.6;
 // Lenkung: Tastendruck wird zum Einschlag, der zum Tempo passt
 let Y=X(n.turn||0,-1,1),zurueck=!Y||t.steer*Y<0,H=(zurueck?13:11.5)*(1-.55*X((M-14)/34)),zug=a?a.zug*.096*X(M/7):0,nutz=.98-.2*X((M-26)/34),
 voll=Du(e.winkel*(b<0?.92:1),Dj(K.L*mu*9.81*nutz/at(1,M*M)*(b<0?.62:1-.3*X(-(t.lastwechsel||0)/7.5)))+K.sv*(b<0?0:.42-.27*X((M-9)/36))),
 schnell=X((M-27)/26),n9=at(1,Math.ceil(i*360-.01)),h=i/n9,lenkt=1-Lj(-H*h),glaettet=1-Lj(-9*h),g1=(t.gieren||0)+(t.stossDrehung||0),dw=0,D=0,xh=0;
 t.stossDrehung=0;let w=t.gleiten||0,ax=t.lastwechsel||0,ay=t.querzug||0;
 for(let q=0;q<n9;q++){
  t.steer+=(Y-t.steer)*lenkt;
  x=Tv(t.a),v=Lu(t.a),b=t.vx*x-t.vz*v,A=t.vx*v+t.vz*x;
  let B=O7(b),Fx=0,Fy=0,Mz=0,V=Math.hypot(b,A);
  if(!m){
   // Radlasten: Längsverlagerung je Achse, Querverlagerung kostet Haftung, etwas Abtrieb
   let auf=9.81+K.abtrieb*b*b,dl=X(ax*K.hs/K.L,-.3*auf,.3*auf),Nv0=auf*K.lh/K.L-dl,Nh=auf*K.lv/K.L+dl,quer=X(O7(ay)*K.hs/(K.spur*9.81)),wv=mu*Nv0*(1-.1*quer*quer),wh=mu*K.hinten*Nh*(1-.08*quer*quer),sv0=wv+.72*mu*dl,sh0=wh-.72*mu*dl,
   // Schräglauf vorn/hinten; Nenner nach unten begrenzt: im Schritttempo rein rollend
   nenner=at(B,3),phiV=Dj((A+K.lv*g1)/nenner),phiH=(A-K.lh*g1)/nenner,ueb=O7(phiH)/K.sh,kurve=-Nu(phiH),
   fang=b>4?at(w,X((ueb-1.15+.5*schnell)/1.1)):0,lk=X(t.steer+zug,-1,1),del=lk*(.72+.28*O7(lk))*voll,bahn=(ay*b-ax*A)/at(V*V,25),soll=bahn;
   let innen=lk*kurve;
   // Gegenlenken zählt ab der Rollrichtung der Vorderräder, sonst schöbe ein kleiner Einschlag noch in die alte Kurve
   if(innen<0&&b>4)del+=(lk<0?Du(phiV,0):at(phiV,0))*O7(lk)*X(O7(phiH)/.05);
   if(fang>0){
    // Rutscht das Heck, lenkt die Fahrhilfe in Bewegungsrichtung; Tasten verstellen nur noch den Driftwinkel
    let win=O7(phiH),frei=innen>0?innen*1.5*X((.92-win)/.35):innen*(S>.3?.95:1.15),zu=S>.3||z?.06:.9;
    soll=bahn+kurve*h1(X((innen<0?5*innen-3:-3)*(win-(.13-.07*schnell)*(1+Du(0,innen))-.05*at(0,innen)),-1.6,.4),frei-zu*X(win*3),w);
    del+=(X(phiV+kurve*.035+X((soll-g1)*.1,-.16,.16),-e.winkel*1.1,e.winkel*1.1)-del)*fang}
   let cd=Lu(del),sd=Tv(del),vq=(A+K.lv*g1)*cd-b*sd,vl=O7(b*cd+(A+K.lv*g1)*sd),xv=vq/at(vl,3)/K.sv,xhh=phiH/K.sh;
   xh=xhh;
   // Längskräfte je Achse, begrenzt durch Reibkreis (Antriebsschlupfregelung, ABS); ab rund 60 km/h hält die Regelung dem Heck Seitenkraft frei
   let av=O7(xv),ah=O7(xhh),kr=kraft*(1-(.55+.3*schnell)*X((O7(phiH)-.13+.05*schnell)/.09)*X(1-2*w)),an=kr*K.anteil*(l||c?1:1-.75*w),ah2=kr-an,halt=X((M-15)/8)*(1-w),mv=K.zug*wv*Math.sqrt(1-.6*X(av*.9)**2),mh=(K.zug-(K.zug-.8)*X((O7(phiH)-.1)/.3))*wh*Math.sqrt(1-(l?.7+.27*halt-.4*w:.62-.27*w)*X(ah*(l?.9+1.2*halt:.9))**2);
   dw=X((O7(ah2)/at(mh,.1)-.72)*2.4)*(K.anteil<1?1:0)+X((O7(an)/at(mv,.1)-.72)*2.4)*(K.anteil>0?1:0);
   an=X(an,-mv,mv),ah2=X(ah2,-mh,mh);
   let uv=O7(an)/(K.zug*wv),uh=O7(ah2)/(K.zug*wh),br=0;
   if(bremse){br=Du(bremse,(Nv0+Nh)*mu*K.brems*.94)/((Nv0+Nh)*mu*K.brems);let q1=.94-.48*X(av),q2=.88-.36*X(ah);uv=Du(br,q1),uh=Du(br*.95,q2);let sb=Nu(b)*Du(1,B/.25);an=-sb*uv*K.brems*wv,ah2=-sb*uh*K.brems*wh}
   else if(rueck){let sb=Nu(b);an=-sb*rueck*K.anteil,ah2=-sb*rueck*(1-K.anteil),uv=O7(an)/(K.zug*wv),uh=O7(ah2)/(K.zug*wh)}
   let Fv=-Nu(vq)*sv0*fahrReifen(av)*Math.sqrt(at(.12,1-.88*uv*uv)),Fh=-Nu(phiH)*sh0*(1-K.gasdrift*w*S)*fahrReifen(ah)*Math.sqrt(at(.12,1-(kraft?K.koppel:.88)*uh*uh));
   if(z){// blockierte Hinterräder: Gleitreibung gegen die Rutschrichtung
    let vh=A-K.lh*g1,vg=at(1.2,Math.hypot(b,vh)),gl=wh*(.62+.1*X(P));ah2=-gl*b/vg,Fh=-gl*vh/vg}
   let vq1=an*sd*(b<0?.3:1)+Fv*cd;// rückwärts zöge die lenkende Antriebsachse sonst in den Dreher
   Fx=an*cd-Fv*sd+ah2,Fy=vq1+Fh,Mz=(K.lv*vq1-K.lh*Fh)/K.traeg;
   // Stabilisierung: dämpft das Wegdrehen des Aufbaus gegen die Bahn, im Drift kaum
   let weg=g1-h1((Fy*b-Fx*A)/at(V*V,25),soll,fang);Mz-=X(weg*K.ruhe*(1.2+2*X((M-14)/22)+2.4*schnell+2*fang)*(z?.12:1),-3.2,3.2)*X((M-3)/5);
   D=del;
  }else Mz=-.25*g1;
  let Fs=Fx+schub+(!m&&(M>.6||S)?hang:0);
  let bn=b+h*Fs,reib=(roll+cw*b*b+sumpf*(.04*B+.008*b*b)+(a?.unwucht||0)*.023*B+at(0,Rg-1)*24)*(m?.1:1);
  bn-=Nu(bn)*Du(O7(bn),h*(reib+(!k&&!r&&M<.7&&!m?3.2:0)));
  Fs=(bn-b)/h;
  t.vx+=h*(x*Fs+v*Fy),t.vz+=h*(-v*Fs+x*Fy),g1+=h*Mz,t.a+=h*g1,t.x+=h*t.vx,t.z+=h*t.vz;
  ax+=(Fx+schub-ax)*glaettet,ay+=(Fy-ay)*glaettet;
  // Driftzustand: Handbremse oder durchdrehende Hinterräder leiten ein, Gas hält
  let rut=O7(xh)*K.sh,ziel=m||b<5?0:z&&(O7(t.steer)>.3||rut>.12)?1:w>.55&&rut>.09&&S>.3?1:l&&S>.7&&rut>.16?.3*(1-schnell):0;
  w+=(ziel-w)*(1-Lj(-h*(ziel>w?z?11:4:rut>.13?1.4:4.2)))}
 t.gleiten=w,t.lastwechsel=ax,t.querzug=ay,t.gieren=g1;
 x=Tv(t.a),v=Lu(t.a),b=t.vx*x-t.vz*v,A=t.vx*v+t.vz*x;
 // Stillstand: ohne Gas zur Ruhe kommen lassen, kein Kriechen
 if(!m&&(!S||z)&&O7(b)<.12&&O7(A)<.25&&O7(g1)<.2){b=A=0,t.vx=t.vz=0,t.gieren=g1=0}
 t.side=A,t.radeinschlag=X(D,-.744,.744);
 let anfahr=S*P*(l?.3:c?.24:.08)*(1+.5*+!!r)*X(T);
 t.schlupf=G2(t.schlupf,X((z?.81:0)+at(dw*S*.85,anfahr)+.1*at(0,O7(xh)-.7)+(ug>1?.05*S:0)),z?14:8,i);
 let W=t.radweg??=Array(4).fill(t.spin||0);
 for(let q=0;q<4;q++){let I1=q<2,w1=I1?!l:!c;if(z&&!I1)continue;let n2=e.data?.r[q][0]??(q%2?.39:-.39)*e.w,H1=b-g1*n2+(w1?S*(t.schlupf*6+(m?9:0))*Nu(k):0);W[q]+=i*H1*(I1?1/at(.843,Lu(t.radeinschlag)):1)}
 return{fwd:b,abs:M,lat:A,brake:y,hand:z}}
function bk(t,e,n,i,r,s,a){let o=2*Cj*s;t[n]+=r*(o*o*(i-t[e])-2*a*o*t[n]),t[e]+=r*t[n]}
// Aufbau: Nicken und Wanken aus denselben Längs- und Querkräften wie die Reifen
function Gj(t,e,n,i,r,s){let a=X((e.h-1.22)/1.41),o=X((e.masse-810)/1760),l=t.jump>.02,c=X(t.lastwechsel*.0031,-.062,.047),f=t.ramp?.252:l?X(t.vy*.024,-.193,.284):c*(1+a*.632),u=l?0:X((t.querzug||0)*.0031,-.073,.073)*(1+.74*a),h=t.schaden?.rad,d=h?Math.max(...h):0,p=d**2*Tv(t.spin*3.26)*.021,ug=t.untergrund||0,rau=l?0:(ug===3?.011:ug===2?.006:0)*X(O7(t.speed)/5),m=l?.082:rau*(Lu(t.spin*2.97)+.6*Tv(t.spin*1.13));t.knall>0&&(t.hubV-=t.knall*9.94,t.knall=0);
 // Bodenwellen: Änderung der Steiggeschwindigkeit staucht oder entlastet die Federn
 let steig=l||t.ramp?0:i*t.speed,lauf=t.bodenlauf||0;t.bodenlauf=G2(lauf,steig,28,n),l||(t.hubV-=X(t.bodenlauf-lauf,-.5,.5)*.55);
 let x=2.475-.33*o-.215*a;bk(t,"nicken","nickenV",f,n,x,.65),bk(t,"wanken","wankenV",u+(rau?rau*.9*Tv(t.spin*1.71):0),n,x*.92,.618),bk(t,"hub","hubV",m+p-.044*d,n,x+.31,.511),t.neigung=G2(t.neigung,l?0:i,14,n),t.schrage=G2(t.schrage,l?0:r,16,n),t.pitch=t.neigung+t.nicken,t.roll=t.schrage+t.wanken+(h?(h[0]+h[2]-(h[1]+h[3]))*.023:0)}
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
if(t.amSteuer&&(t.stossDrehung=0,fahrDreh(t,i,c*A,f*A,P6(t.a)*u-c*i.w*.47,-R6(t.a)*u-f*i.w*.47)),t.vx+=c*A,t.vz+=f*A,
~~~~

#### untergrund

~~~~alt
let k=t.roads.project(e,"any",14);e.offroad=!k||k.d>k.edge.way.width*.5+2.35}
~~~~

~~~~neu
e.offroad=!0;let k=wf1(t,e);e.offroad=k==="Gras",e.untergrund=k==="Gras"?3:k==="Kies"?2:k==="Pflaster"?1:0,e.naesse=H3?.shader&&H3.quality!=="spar"?X((H3.naesse*.01-.1)/.9):0}
~~~~

#### freierfall

~~~~alt
||e.jump>0?e.jump+=i:e.y-h<.49&&(e.y=h,e.vy=0),e.y<=h&&(
~~~~

~~~~neu
||e.jump>0||e.y-h>=.49?e.jump+=i:(e.y=h,e.vy=0),e.y<=h&&(e.jump>.05&&(e.landung=X((-e.vy-2)/12),e.hubV-=X(-e.vy*.09,0,1.1)),
~~~~

#### kamerablick

~~~~alt
let r1=P.a+b.offset+(G?_:0),j=!b.ready||b.reverse!==G;F=j?r1:F+t3(r1,F)*(1-Math.exp(-E*(O?6.4:N?7.51:V?28:9.75))),b.reverse=G,
~~~~

~~~~neu
let r1=P.a+b.offset+(G?_:0),j=!b.ready||b.reverse!==G;if(O){let w1=P.vx*w3(P.a)-P.vz*k0(P.a),n2=P.vx*k0(P.a)+P.vz*w3(P.a),H1=G?0:X((w1-4)/7);b.blick=j?0:G2(b.blick||0,H1*(.45*X(Math.atan2(n2,Math.max(w1,1)),-.95,.95)+X((O.gieren||0)*.08,-.15,.15)),5,E),r1+=b.blick,t1+=X((O.lastwechsel||0)*.022,-.26,.3),b.py=j||!(Math.abs(P.y-b.py)<4)?P.y:X(G2(b.py,P.y,15,E),P.y-1.1,P.y+1.1)}else b.blick=0,b.py=P.y;F=j?r1:F+(O?X(t3(r1,F)*(1-Math.exp(-E*(5.6+1.4*X(I/34)))),-3.6*E,3.6*E):t3(r1,F)*(1-Math.exp(-E*(N?7.51:V?28:9.75)))),b.reverse=G,
~~~~

#### kamerahoehe

~~~~alt
M1=P.y+b.focus,Z1=Math.atan2(
~~~~

~~~~neu
M1=(O?b.py:P.y)+b.focus,Z1=Math.atan2(
~~~~

#### kameraverdeckung

~~~~alt
if(b.occlude=x1,x1<1){let w1=X(x1-.063,0,1);
~~~~

~~~~neu
if(b.occlude=x1,x1=x1<1?X(x1-.063,0,1):1,b.nah=!O||j||x1<(b.nah??1)?x1:G2(b.nah,x1,3.4,E),b.nah>.998&&(b.nah=1),b.nah<1){let w1=b.nah;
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
let dz=F?Math.min(100,Math.round((F.drehzahl||850)/(d2[F.type].id==="lkw"?44:69))):0;dz!==nY.dreh&&(nY.dreh=dz,F1("tacho").style.setProperty("--dreh",dz+"%"));Q9("tacho",`${q}${n2}${H1}<div class="tempozahl">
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
let n=new n1.MeshBasicMaterial({onBeforeCompile(q){q.fragmentShader=q.fragmentShader.replace("#include <color_fragment>","diffuseColor.a*=clamp(vColor.a,0.,1.);")},vertexColors:!0,color:
~~~~

#### spur-naht

~~~~alt
let S=d.w*.108/z;s.set(S*y,0,k*1.065,A-.5*k,0,1,(M-w.y)*1.065,(w.y+M)*.5,-S*k,0,y*1.065,g-.5*y,0,0,0,1)
~~~~

~~~~neu
let S=d.w*.137/z;s.set(S*y,0,k*1.004,A-.5*k,0,1,(M-w.y)*1.004,(w.y+M)*.5,-S*k,0,y*1.004,g-.5*y,0,0,0,1)
~~~~
