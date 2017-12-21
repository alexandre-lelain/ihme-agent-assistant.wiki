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
* Description : Crée un nouveau dialogue  et y ajoute une 1ère réplique de l'utilisateur. Retourne l'id du dialogue créé et la réponse de l'agent à cette réplique.
*Réponse : JSON
```json
{
  "sessionId": "l'id de la nouvelle conversation",
  "type": "text",
  "text": "la réponse de l'agent",
  "confirm": true|false,
  "error": true|false
}
```

## /dialog/:id/add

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
```json
{
  "type": "text",
  "text": "la réponse de l'agent",
  "confirm": true|false,
  "error": true|false
}
```


## /dialog/{id}/confirm/{value}

* Méthode : PUT
* Paramètres :
  * sessionId : l'id du dialogue
  * value : "true" ou "false", si on confirme ou non
* Description : Confirme ou non les informations reconnues par l'agent à l'issue du dialogue. Retourne :
  * l'action à effectuer si `value=true`
  * un nouvel id de dialogue (pour recommencer sinon).
* Réponse : JSON
```json
{
  "type": "action",
  "action": {
    "type": "alarm",
    "datetime": "YYYY-MM-dd HH:mm:ss"
  },
  "error": true|false
}
```
OU
```json
{
  "type": "text",
  "sessionId": "l'id de la nouvelle conversation",
  "error": true|false
}
```