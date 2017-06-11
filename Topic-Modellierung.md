### Topic Festival
Es gibt eine Liste aller Festivals. Ein User kann ein Festival markieren, zu seiner persönlichen Liste hinzufügen oder davon löschen.
* **Pub:** festival, festival/festival_id
* **Sub:** festival/festival_id/openstreetmap, festival/festival_id/openweathermap


### Topic User
Ein User kann sich registrieren um eine eigene Festivalliste zu erstellen zu der er Festivals hinzufügen kann.
* **Pub:** user/user_id, user/user_id/festival_id
* **Sub:** user/user_id/festival_id


### Topic Wetter
Ein User kann zu dem Zeitraum in dem das Festival stattfindet das dortige Wetter abfragen.
* **Pub:** openweathermap, openweathermap/festival_id


### Topic Weg
Ein User kann sich die Route zu einem Festival berechnen lassen.
* **Pub:** openstreetmap, openstreetmap/festival_id

