# Coderings richtlijnen
Dit is misschien wel het belangrijkste om er voor te zorgen dat samenwerken in een team aan code. Het creëert eenheid, overzicht en duidelijkheid. Vandaar dat wij de volgende afspraken gemaakt hebben.

## HTML
* Alle pagina's implementeren een standaard opmaak die opgebouwd is uit verschillende componenten door ```{% extends layout %}```
* Semantische HTML
* Div's alleen voor styling
* Class namen schrijven in BEM (Block. Element. Modifier)

## CSS
* We maken gebruik van de Sass versie SCSS (Met het gebruik van SCSS splitsen we verschillende css bestanden op zodat het overzichtelijker wordt en de mogelijkheid om elementen te rangschikken).

## JS
* Arrow function ``` () => {}```
* camelCase
* ES6
* Eslint
* Prettier

Hier een kleine coding "manual" voor de teamfase.

### ES6
Voor het project gebruiken we uitsluitend ES6, dit houd in dat we op de volgende dingen moeten letten.

### Variabelen
Er wordt geen gebruik meer gemaakt van:
```js
var welcomeMessage = 'hallo'
```

Er wordt uitsluitend gebruik gemaakt van let en const.
```js
const welcomeMessage = 'hallo'
let goodBye = 'doei'

goodBye = 'of toch niet'
```

### Module exports
Om een javascript module te exporteren kan je de volgende methode's gebruiken.

Exporteren van een functies:
```js
export function myFunc() {
  console.log('functie 1')
}

export function myFunc2() {
  console.log('functie 2')
}
```

Exporteren van een default functie wanneer er maar 1 functie is in een module:
```js
export default function() {
  console.log('default function is exported')
}
```

### Module importeren
Om vervolgens je javascript module te importeren kan je het volgende doen.
```js
import {myFunc, myFunc2} from './path/to/module'
```

Wanneer je veel verschillende functies in 1 module hebt kan je die ook op deze manier importeren:
```js
import * as importedMultipleFunctions from './path/to/module'

// Om deze vervolgens te gebruiken kan je dit doen
importedMultipleFunctions.myFunc()
importedMultipleFunctions.myFunc2()
```

Om een default functie te importeren kan je het volgende doen.
```js
import naamVanDefaultFunction from './path/to/module'
```


### Arrow functions
Waar mogelijk worden arrow functions gebruikt, dit zorgt ervoor dat je minder code hoeft te schrijven.
```js
// Voorbeeld van arrow function met meerdere variabelen
app.use('/', (req, res) => {
  // Logic hier
})

// Voorbeeld van arrow function met 1 variabel
fetch('https://api.github.com/users/iemand')
.then(response => {
  // Logic hier
})
```

