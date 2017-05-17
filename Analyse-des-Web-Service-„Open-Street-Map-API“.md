# Analyse des Web Service „Open Street Map API“

### Welche Organisation bietet den Service an?
OpenStreetMap Foundation ist der Eigentümer des Services. Er erschien im April, 2009.
  
### Was ist die hauptsächliche Funktionalität des Service?
OpenStreetMap (OSM) ist ein freies Projektund dient zur Sammlung frei nutzbarer Geodaten und Nutzung durch jedermann in einer Datenbank vorzuhalten (Open Data). Diese Daten ermöglichen eine Erstellung detaillierter Landkarten, Spezialkarten abzuleiten oder Navigation zu betreiben. Einige solche Karten sind auf der OpenStreetMap-Startseite abrufbar.

### Was ist der Kern des Projekts?
Eine Datenbank mit geographischen Daten, die unter einer freien Lizenz (Open Database License), sowie freier Verwendung stehen; die Nutzung ist kostenlos. Zur Datennutzung ist gemäß Lizenz die Nennung von OpenStreetMap als Datenquelle erforderlich.
Über den Service ist der Abruf und das Ändern der Rohdaten des OSM Kartenwerks möglich.

### Was sind die wesentlichen Elemente des Domänenmodells?
• Ein node (Knoten) repräsentiert einen bestimmten Punkt auf der Erdoberfläche, der durch seine Breite und Länge definiert ist.
Jeder Knoten umfasst mindestens eine ID-Nummer und ein Koordinatenpaar.

• Ein way (Weg) ist eine geordnete Liste von zwischen 2 und 2.000 Knoten, die eine Polylinie definieren. Wege stellen lineare Merkmale wie Flüsse und Straßen dar.

• Eine Beziehung ist eine Mehrzweck-Datenstruktur und dient zur Dokumentation einer Beziehung zwischen zwei oder mehreren Datenelementen (Knoten, Wege und/oder andere Beziehungen). Beispiele:

    - Eine route relation (Streckenrelation): listet die Wege auf, die eine große (nummerierte) Autobahn, eine Radroute oder eine Busroute bilden

    - Eine turn restriction (Umdrehung): sagt, dass man nicht von einem Weg in einen anderen Weg wenden kann

    - Ein Multipolygon: beschreibt Flächen (deren Grenze der "äußere Weg" ist) mit Löchern (die
"Innere Wege")


### Was sind wesentliche Elemente des Vertrages: z.B. Kosten, Datenschutz, Nutzungsrechte?
Solange die Lizenzbedingungen eingehalten werden, ist jegliche Art der Nutzung von OSM-Daten, auch gewerblich, zulässig ist.
ODbL unterscheidet hierbei zwischen der Nutzung der Daten als Datenbank und der Herstellung 
eines Werkes ("Produced Work") aus den Daten, z.B einer auf Papier gedruckten Karte. Abgeleitete 
Datenbanken dürfen hierbei nur unter der ODbL weiter verteilt werden, bei "Produced Works" wird 
nur vorgeschrieben, dass ein entsprechender Quellenhinweis angebracht wird und gegebenenfalls 
eine zur Herstellung verwendete abgeleitete Datenbank in einer geeigneten Form zur Verfügung 
gestellt wird.

### URIs für Dokumentation und Endpunkt:

Endpunkt:  
http://api.openstreetmap.org/
Dokumentation: 
http://wiki.openstreetmap.org/wiki/API_v0.6

### Detailliertere Beschreibung von einigen zentralen Funktionen des Service:
(Quelle: http://wiki.osmfoundation.org/wiki/Main_Page, Letzter Aufruf 7.3.2017) 


**_Abrufen von Kartendaten durch Begrenzung der Box:_** GET /api/0.6/map
Der Befehl gibt aus:
- Alle Knoten in einer gegebenen Begrenzungsbox und alle Beziehungen, die auf sie verweisen.
- Alle Wege, die auf mindestens einen Knoten innerhalb eines gegebenen Bounding-Box verweisen und Beziehungen, die auf die Wege verweisen und alle Knoten außerhalb der Begrenzungsbox, welches die Wege verweisen können
- Alle Beziehungen, die auf einen der Knoten, Wege oder Relationen Bezug nehmen, die aufgrund der obigen Regeln enthalten sind.
(Gilt nicht rekursiv, siehe Erläuterung unten.)

GET /api/0.6/map?bbox=left,bottom,right,top
Z.B. 
http://api.openstreetmap.org/api/0.6/pmap?bbox=-
0.65094,51.312159,0.374908,51.669148
liefert Daten rund um das Schokoladenmuseum in Köln.

**_Abrufen von Notizdaten durch bounding box:_ **GET /api/0.6/notes

Gibt die vorhandenen Notizen in der angegebenen Begrenzungsbox zurück. Die Notizen werden nach Änderungsdatum sortiert, die letzte Änderung wird zuerst sein. Die Liste der Notizen kann in mehreren verschiedene Formen zurückgegeben werden
(z. B. als ausführbares JavaScript, XML, RSS, json und GPX), je nach Datei-Erweiterung. 


URL: http://api.openstreetmap.org/api/0.6/notes?
bbox=left,bottom,right,top (example)

Return type: application/xml 

Z.B. 
http://api.openstreetmap.org/api/0.6/notes?bbox=-
0.65094,51.312159,0.374908,51.669148

**_Update_:** PUT /api/0.6/[node|way|relation]/#id
Aktualisiert Daten aus einem bereits vorhandenen Element. Eine vollständige Darstellung von dem Element, wie es nach dem Update sein sollte, muss bereitgestellt werden.
Alle Tags, Weg-Knoten refs und Beziehungsmitglieder, die unverändert bleiben, müssen auch im Update sein. Eine Versionsnummer muss ebenso zur Verfügung stehen.

Response (Antwort)
Gibt die neue Versionsnummer mit einem Inhaltstyp von Text / Ebene zurück.