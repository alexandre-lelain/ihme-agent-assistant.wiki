Les différents _endpoints_ de notre API sont :

* `/dialog/create`
* `/dialog/{id}/add`
* `/dialog/{id}/confirm/{value}`

## /dialog/create

* Méthode : POST
* Body : JSON
```json
{
  "text": "la 1ère réplique de l'utilisateur",
}
```
* Description : Crée un nouveau dialogue  et y ajoute une 1ère réplique de l'utilisateur. Retourne l'id du dialogue créé et la réponse de l'agent à cette réplique.Si tous les paramètres sont réunis, alors on renvoie : 
```json
{
  "sessionId": "sessionId",
  "text": "la réponse de l'agent",
  "confirm": "true",
  "type": "action",
  "action": {
    "type": "alarm",
    "datetime": "YYYY-MM-dd HH:mm:ss"
  },
  "error": "true|false",
}
```

S'il manque un ou plus parametres :
```json
{
  "sessionId": "sessionId",
  "type": "text",
  "text": "la réponse de l'agent",
  "confirm": "false",
  "error": "true|false",
}
```

## /dialog/{id}/add

* Méthode : PUT
* parametres: "sessionId": "l'id du dialogue"
* Body : JSON
```json
{
  "text": "une nouvelle réplique"
}
```
* Description : Ajoute une nouvelle réplique à un dialogue. Retourne la réponse de l'agent à cette réplique.
* Réponse : JSON

Si tous les paramètres sont réunis, alors on renvoie : 
```json
{
  "sessionId": "sessionId",
  "text": "la réponse de l'agent",
  "confirm": "true",
  "type": "action",
  "action": {
    "type": "alarm",
    "datetime": "YYYY-MM-dd HH:mm:ss"
  },
  "error": "true|false",
}
```

S'il manque un ou plus parametres :
```json
{
  "sessionId": "sessionId",
  "type": "text",
  "text": "la réponse de l'agent",
  "confirm": "false",
  "error": "true|false",
}
```