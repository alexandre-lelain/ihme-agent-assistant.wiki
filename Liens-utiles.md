Pour simuler une alarme : 
   https://www.npmjs.com/package/react-native-alarm-notification

## API DialogFlow

- Couple login/mdp de l'adresse mail commune

## API OpenWeatherMap

- Se connecter sur le site https://home.openweathermap.org/ (login/mdp de l'adresse mail commune)
- Accéder au profil > <kbd>API Keys</kbd> pour voir la clé unique liée au compte
- Utiliser cette clé en paramètre des requêtes aux *endpoints* de l'API
- Dans la réponse, on a un `weather` avec un `id` : voir https://openweathermap.org/weather-conditions pour le temps correspondant
  - Il faudra mapper tous les codes correspondant à pluie...
- Utiliser `fetch` pour requêter l'API : 
```js
fetch('mon.url').then(function() {
    // ce qu'on fait si ça marche
}).catch(function() {
    // ce qu'on fait en cas d'erreur
})
```