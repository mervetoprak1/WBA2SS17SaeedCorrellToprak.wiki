# Analyse des Web Service „Open Weather Map API“

### Welche Organisation bietet den Service an?
Extreme Electronics LTD ist der Eigentümer des Services. Er erschien 2012.
  
### Was ist die hauptsächliche Funktionalität des Service?
OpenWeatherMap ist ein Online-Dienst, der eine frei nutzbare Programmierschnittstelle (API) für Wetterdaten, Wettervorhersagen, sowie historische Wetterdaten für die Entwickler von Webanwendungen und mobilen Geräten bereitstellt. Mit OpenStreetMap werden die Wetterkarten dargestellt.


### Was ist der Kern des Projekts?
Für den Zugriff auf freie Wetterdaten, Wettervorhersagen, sowie Wetterkarten mit Informationen über Wolken, Windgeschwindigkeiten und Luftdruck wird eine freie API wird zur Verfügung gestellt. Es werden auch kostenpflichtige Service Level angeboten. Alle Wetterdaten können im JSON-, XML- oder HTML-Format bezogen werden.

### Was sind die wesentlichen Elemente des Domänenmodells?
• Stadtname

• Länderabkürzung

• Temperatur

• Wetterbeschreibung

• Uhrzeit & Datum

• Windgeschwindigkeit

• Bewölktheit

• Luftdruck

• Luftfeuchtigkeit

• Niederschlag

• Windrichtung

• Tagesregenmenge

• Sonnenaufgang & Sonnenuntergang

• Geographische Koordinaten

### Was sind wesentliche Elemente des Vertrages: z.B. Kosten, Datenschutz, Nutzungsrechte?
Im höchsten und teuersten Service Level werden die Daten minütlich aktualisiert und alle zwei Stunden für die kostenlose API.
Die Daten des OpenWeatherMap-Projekts werden unter Creative-Commons-Attribution-ShareAlike-2.0 (CC BY-SA 2.0) lizenziert.


### URIs für Dokumentation und Endpunkt:

Endpunkt:  
http://api.openweathermap.org

Dokumentation:
https://de.wikipedia.org/wiki/OpenWeatherMap#API 

### Detailliertere Beschreibung von einigen zentralen Funktionen des Service:
https://blog.okfn.org/2013/06/18/opening-the-weather-part-1/



**_Benötigter API Key für Openweathermap Zugang:_** 

_API call:_

http://api.openweathermap.org/data/2.5/forecast?id=524901&APPID={APIKEY}

_Parameters:_

APPID {APIKEY} ist eigener API key 


_Beispiel API call:_

http://api.openweathermap.org/data/2.5/forecast?id=524901&APPID=1111111111 
