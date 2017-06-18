![](http://www.fotos-hochladen.net/uploads/pubsubhtlz6cq7by.jpg)
### Topic Festival
Es können einzelne Festivals und eine Liste aller Festivals angesehen werden. Das Topic Festival aktualisiert immer die Informationen zu Weg und Wetter zu den jeweiligen Festivalstandorten.
* **Pub:** festival, festival/festival_id
* **Sub:** openstreetmap, festival/festival_id/openweathermap

### Topic Genre
Ein User kann Festivals die von einem gewissen Genre sind folgen. Sobald ein neues >Festival von diesem Genre hinzugefügt wird, wird dies dem User mitgeteilt.
* **Pub:** festival/festival_genre
* **Sub:** festival/festival_genre


###Topic News
Subscribed man das Topic News zu einem bestimmten Festival so erhält man Informationen die Festivalbesucher betreffen. z.B. Ausfallen oder Verschieben von Acts, Notfälle, wichtige Hinweise.
* **Pub:** festival/festival_id/news
* **Sub:** festival/festival_id/news 


### Topic User
Ein User kann sich registrieren. Er kann Festivals markieren, eine eigene Festivalliste erstellen zu der er Festivals hinzufügen oder entfernen kann.
* **Pub:** user/user_id, user/user_id/festival_id
* **Sub:** user/user_id/festival_id


### Topic Wetter
Ein User kann zu dem Zeitraum in dem das Festival stattfindet das dortige Wetter abfragen. Openweathermap stellt die gebrauchten Informationen zur Verfügung.
* **Pub:** openweathermap, openweathermap/festival_id


### Topic Weg
Ein User kann sich mit Hilfe von Openstreetmap die Route zu einem Festival berechnen lassen. Außerdem hat er die Möglichkeit sich Festivals ausgeben zu lassen die in einem bestimmten Umkreis um einen Punkt liegen.
* **Pub:** openstreetmap, openstreetmap/festival_id

