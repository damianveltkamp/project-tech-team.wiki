## Inhoud
* [Geen scheldwoorden](https://github.com/damianveltkamp/project-tech-team/wiki/Bad-words#Geen-scheldwoorden)
* [NPM package](https://github.com/damianveltkamp/project-tech-team/wiki/Bad-words#NPM-package)
* [Installatie](https://github.com/damianveltkamp/project-tech-team/wiki/Bad-words#Installatie)
* [Toepassing](https://github.com/damianveltkamp/project-tech-team/wiki/Bad-words#Toepassing)
* [Bronnen](https://github.com/damianveltkamp/project-tech-team/wiki/Bad-words#Bronnen)

***

### Geen scheldwoorden
Omdat onze applicatie zakelijk is, willen we dan ook alleen serieuze gebruikers. Daarom willen wij het niet toestaan dat gebruikers scheldwoorden gebruiken in input velden als het niet nodig is. Het is erg moeilijk om een lijn te trekken tussen wat een scheldwoord is en wat de echte achternaam is van de gebruiker. 

### NPM Package
Uiteindelijk heb ik gekozen voor het NPM pakket 'bad-words'. Dit is naar mijn mening het enige pakketje dat een duidelijke documentatie had en gebruikt kon worden voor onze applicatie. De meeste npm pakketjes die ik tegen kwam waren bedoelt voor discord of was bedoelt voor een andere taal en niet beschikbaar in het engels. Dit maakte het me heel moeilijk om een goed NPM pakketje te vinden. Met 'bad-words' kan je de scheldwoorden vervangen door ***.

### Installatie
```
npm install bad-words --save
```

### Toepassing
In het formulier op de onboarding pagina hebben we een input veld staan voor de naam. Deze kunnen we later aanroepen in de account.controller.js door de ```name="name"``` die we meegeven.
```html
<input class="form__input" name="name" type="text" placeholder="Your full name" required>
```

In de account.controller.js importen we het npm pakketje en in de functie voor de onboarding pagina maken we een scheldwoorden filter aan. Deze filter wordt daarna toegepast op het input veld met de naam "name".
```js
import BadWordsFilter from 'bad-words';

export async function postOnboardingFlow(req, res, next) {
  const filter = new BadWordsFilter({ list: ['kut', 'tering'] });
  req.body.name = filter.clean(req.body.name);
}
```
### Bronnen
Price, M. (2020, 10). bad words. Opgehaald van npmjs: https://www.npmjs.com/package/bad-words


