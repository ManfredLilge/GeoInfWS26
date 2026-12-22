# Einführung in die Geoinformationssysteme | WS 26/27
Ergebnisse und Reflexion der Methoden

## Projekt A (Datenklassifikation & Kartenlayout)

### EP. 01 | UE 1 | Einführung in QGIS
#### Arbeitsaufgabe
Reproduktion der Karte zum Monitoring der Sozialen Stadtentwicklung in den Berliner LORs. Einführung in die Basisfunktionen von QGIS.

#### Ergebnis
<img width="3496" height="2480" alt="Übung1" src="https://github.com/user-attachments/assets/a24d8dd4-6bc6-4f31-8fe4-8b03e51b00bb" />

#### Reflexion
Eine Karte mit einer klassischen Ampel-Farbgebung in der Klassifizierung. Dies ist kritisch zu betrachten, weil dies eine Wertung suggeriert (grün = gut, rot = schlecht). Hier kann stattdessen mit einer Farbe in unterschiedlichen Sättigungen gearbeitet werden.

Für die LORs ohne Daten wurde eine spezielle Füllung verwendet Ansonsten wären diese mit der Hintergrundfarbe der Karte gefüllt worden. Die Aussage dieser Felder ist damit und durch die Legende deutlich geworden. 


### EP. 01 | UE 2 | Datenklassifikation
#### Arbeitsaufgabe
"Reproduzieren" Sie bitte anhand der Daten und entsprechend der Videotutorials die vorgegebene Karte. Ergänzen Sie außerdem jeweils einen graphischen und einen numerischen Maßstab. Verwenden Sie eine andere Farbrampe.

#### Ergebnis
<img width="3507" height="2480" alt="Uebung02" src="https://github.com/user-attachments/assets/fe0cfe62-d028-422c-9b36-50d79eb80085" />

#### Reflexion
Tatsächlich besteht die Lösung dieser Aufgabe aus vier einzelne Karten, die in der Kategorisierung variieren. Dadurch war es unabdingbar die Layer einer kopierten Karte vor Änderungen zu schützen. Ohne dies wird in QGIS bei einer veränderten Kategorisierung eines weiteren Layers auch die bereits übertragenen Karten ungewünscht aktualisiert. Ich habe mehrere Anläufe benötigt, um dies vollständig zu verstehen und umzusetzen.

Eine Verbesserung der erreichten Lösung wäre es den Maßstab (numerisch und graphisch) nur einmal zu platzieren, da er für alle vier Karten identisch ist.

## Projekt B (Georeferenzierung & Digitalisierung)

### EP. 02 | UE 3 | Georeferenzieren & Digitalisieren
#### Arbeitsaufgabe
Bestimmen Sie bitte die Größe Berlins anno 1833 innerhalb der eingezeichneten Stadtmauer. Geben Sie das erstellte vollständige Shapefile (als .zip-Datei) mit einer Spalte innerhalb der Attributtabelle ab, aus der die Größe abgelesen werden kann.

#### Ergebnis
<img width="861" height="756" alt="image" src="https://github.com/user-attachments/assets/82d54218-98e3-4b21-bd1a-fe2a06fab2de" />
<img width="806" height="150" alt="image" src="https://github.com/user-attachments/assets/ce7fe273-a677-45e3-a1ee-0dac11e345a6" />

#### Reflexion
Die Lösung dieser Aufgabe hat sehr viel Spaß gemacht! Hat man einmal in QGIS die richtigen Tools gefunden, um das Stadtgebiet zu georeferenzieren, sind die weiteren Arbeitsschritte naheliegend. Dabei setzt man sich automatisch mit der historischen Topologie auseinander. Die größte Herausforderung war, die "richtigen" Punkte zu identifizieren oder zumindest möglichst nahe dranzusetzen, um den Fehler niedrig zu halten.

Die eigentliche Berechnung des markierten Stadtgebietes in m2 mit Hilfe eines neuen Feldes, das im Feldkalkulator definiert wird, ist eine Standardfunktion in QGIS. Die Umrechnung nach km2 war nicht gefordert und diente nur der Übung. 

### EP. 02 | UE 4 | Georeferenzieren & Digitalisieren
#### Arbeitsaufgabe
Erstellen Sie ein zumindest 6-teiliges "Datenbankschema" für die Objektkategorie "Kirche". Digitalisieren Sie mind 5 Kirchen entsprechend diesem Schema als Punktgeometrien und geben Sie das dabei erzeugt Shapefile wieder in einer .zip-Datei ab. 

#### Ergebnis
<img width="1257" height="950" alt="image" src="https://github.com/user-attachments/assets/57e414cf-6b7e-4458-a5ba-7c6cf9ecaf73" />
<img width="743" height="182" alt="image" src="https://github.com/user-attachments/assets/f1a2157f-d0c3-466d-bd15-edbfe50029c5" />

#### Reflexion
Diese Aufgabe war überraschend aufwändig. Das Markieren von fünf Kirchen war einfach. Jedoch sechs Attribute zu finden, die für jede der fünf Kirchen mit korrekten Daten zu füllen sind, stellte sich als nicht so einfach heraus. Selbst für die gleiche Kirche hielten unterschiedlichee Datenquellen voneinander abweichende Information bereit. Es bedurfte mehrerer Anläufe, bis eine passende Menge von Attributen gefunden war.

Erst spät habe ich bemerkt, dass das erste Attribut, Name, mit zu wenig Zeichen definiert worden ist. Die vorgesehenen 20 zeichen reichen nicht aus, den kompletten Namen der St.-Hedwigs-Kathedrale aufzunehmen. Bei der Populierung dieser Daten hat QGIS allerdings auch keinen Hinweis hierzu gegeben.

## Projekt C (Geländedaten & Standortanalyse)
### EP. 03 | UE 5 | Standortanalyse
#### Arbeitsaufgabe
Entwickeln Sie auf Grundlage frei verfügbarer Geodaten eine Fragestellung für eine Standortanalyse innerhalb Berlins, und entwickeln Sie zumindest 5 Standortkriterien. 
Geben Sie für jedes Kriterium an, welcher frei verfügbarer Datensatz für die Berechnung verwendet werden kann (Name der Quelle und des Datensatzes).


#### Ergebnis
##### Aufgabenstellung
(1) Ein Investor sucht ein potenzielles Baugrundstück von min 2ha Größe in Berlin zur Errichtung mehrerer Doppelhäuser.

(2) Grundsätzlich bieten sich diese Flächentypen an:
- nicht durchgängig städtische Prägung (Hoffnung auf Baulücken)
- nicht bewässertes Ackerland & Wiesen und Weiden (unbebautes Land)

(3) Um Verkehrslärm zu vermeiden soll der Abstand zu Bundesfernstraßen (Autobahnen und Bundestraßen) mindestens 500m betragen. Bahnlärm wird nicht als störend empfunden und kein Abstand eingehalten.

(4) Die Anbindung an den öffentlichen Nahverkehr ist wichtig. Die nächstgelegende S- oder U-Bahnstation soll in 500m (Luftlinie) liegen.

(5) Um Gentrifizierungs-Konflikte zu vermeiden und den eher hohen Kaufpreis zu rechtfertigen soll der Sozialstatusindex mittel oder hoch sein.

(6) Der Investor ist ein wenig abergläubig und schließt Baufelder in PLZ-Bereichen, deren Quersumme 13 ergibt, aus.

<img width="908" height="694" alt="image" src="https://github.com/user-attachments/assets/18f7c209-b65f-4b92-9588-bedf83acdac3" />

##### Datenquellen
(1) Geoportal Berlin, "ALKIS Berlin Bezirke"

(2) Corine Landcover, Code_18 = 112, 211, 231

(3) OSM, "berlin-latest-free.shp", fclass = motorway, motorway_link, primary, primary_link

(4) OSM, "berlin-latest-free.shp", fclass = railway_station (U-Bahnstation), railway_halt (S-Bahnstation)

(5) Senatsverwaltung für Stadtentwicklung, Bauen und Wohnen und Geoportal Berlin, "Monitoring Soziale Stadtentwicklung (MSS) 2025"

(6) Geoportal Berlin, "Postleitzahlen" // Quersumme über Feldrechner errechnet

#### Reflexion
Eine Standortanalyse ist sehr interessantes Praxisthema. Es war sehr erhellend, ein Gefühl für die Vielzahl an existiernden Datenquellen zu bekommen. Man kann sich darin verlieren! 

Die selbstgewählten Kriterien hätte ich vielleicht noch interessanter wählen können. Jedoch erhält man das Ergebnis einer Analyse erst am Ende und ist dann aufgrund der Vielzahl von Zwischenschritten nicht motiviert, mit neuen Kriterien wieder neu anzufangen. Meine größte Erkenntnis ist, dass man den letzen Schritt, der zuvor zuammengehörigen Features in einzelne Feature zu separieren ("Multipart to Singleparts"), nicht vergessen sollte. Glücklicherweise ist dies der letzte Schritt und über Selektion der Fetures kann dies schnell identifiziert werden.

Ein weiterführender Gedanke zur Standortanalyse ist, ob solche Aufgaben nicht bereits durch KI komplett umsetzbar sind: Identifikation von passenden Datenquellen anhand der vorgegeben Kriterien als auch Durchführung der einzelnen Operationen scheint mir keine Herausforderung mehr zu sein. Möglicherweise ein interessantes Thema für eine Abschlussarbeit?

### EP. 04 | UE 6 | Standortanalyse & DGM
#### Arbeitsaufgabe
Ergänzen Sie bitte die von Ihnen in Arbeitsaufgabe 5 entwickelte Standortanalyse um das Kriterium der Hangneigung und erstellen Sie eine entsprechend aktualisierte Karte zum Ergebnis.

#### Ergebnis
<img width="3499" height="2480" alt="image" src="https://github.com/user-attachments/assets/4887880e-1b27-45ae-8ff2-2e4cd1cc02f6" />


#### Reflexion
Diese Karte stellt nicht nur das Endergebnis sondern auch drei ausgewählte Aspekte der Standortanalyse dar. Hierzu wurde eine große und drei kleine Karten erstellt (siehe Übung 2). Somit ist der angegebene numerische Maßstab nur für die Große Karte gültig. Dies schien mir offensichtlich, so dass ich die kleineren Maßstäbe für die anderen drei Karten nicht angegeben habe.

Alle vier Karten sind gegenüber dem Original im QGIS verkleinert, die unteren drei Karten sehr stark. Dabei fällt auf, dass die Formatierungen der Flächen wie Stärke der Linien oder Dichte von Punktmustern durch QGIS nicht dem verkleinerten Maßstab angepasst werden. So erscheinen die Randlinien unverhältnismäßig dick. In der Karte "PLZ Quersumme 13" sind vereinzelt rote Punkte in den rot umrandeten Flächen zu sehen. Dies sind keine Flächengrenzen sondern Einzelpunkte des gewählten Füllmusters.

Eine Verbesserung hier wäre eine Anpassung dieser Attribute (dünnere/keine Randlinien, Vermeidung von Punktmustern) vor der Erstellung dieser Karten.

## Projekt D (Fernerkundung)
