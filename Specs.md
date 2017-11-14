**Plateforme :** mobile (android, v5 min)

**Fonctionnalités :**
* programmer un réveil plus simplement en faisant une demande en langage naturel
* adapter la sonnerie à la météo actuelle du lieu courant.

**Fonctionnalités envisagées :**
* reconnaître les heures de réveil et de coucher habituelles pour suggérer de programmer un réveil pour le lendemain.


### DCP

@startuml
title DCP

class Assistant
class Alarm {
    +time
    +tune
    +volume
}
class Location
enum Weather {
    +SUNNY
    +RAINY
    +CLOUDY
    +...
}
@enduml