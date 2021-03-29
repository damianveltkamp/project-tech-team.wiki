## Inhoud
* [Rate limiting](https://github.com/damianveltkamp/project-tech-team/wiki/rate-limiter#Rate-limiting)
* [NPM package](https://github.com/damianveltkamp/project-tech-team/wiki/rate-limiter#NPM-package)
* [Voordelen](https://github.com/damianveltkamp/project-tech-team/wiki/rate-limiter#Voordelen)
* [Gebruik](https://github.com/damianveltkamp/project-tech-team/wiki/rate-limiter#Gebruik)
* [Installatie](https://github.com/damianveltkamp/project-tech-team/wiki/rate-limiter#Installatie)
* [Toepassing](https://github.com/damianveltkamp/project-tech-team/wiki/rate-limiter#Toepassing)
* [Bronnen](https://github.com/damianveltkamp/project-tech-team/wiki/rate-limiter#Bronnen)

***

### Rate limiting
Rate limiting is een essentieel onderdeel van internet security. Het voorkomt een **trage presentatie** voor iedereen die de database gebruikt, maar ook gaat het onderander **DoS-aanvallen** tegen. Een denial-of-service-aanval is een cyberaanval waarbij de dader probeert een machine of netwerkbron onbeschikbaar te maken voor de gebruikers door server van een host die met het internet verbonden is te verstoren. Dit doen ze door middel van  de bron te overspoelen met verzoeken, met als doel het systeem te overbelasten. 

Als je geen gebruik maakt van rate limiteren, kan de open toegang de waarde verminderen en zakelijk succes beperken. 

### NPM package
Uit eindelijk heb ik gekozen voor het npm pakket 'Limiter', omdat deze ver uit het meeste was gedownload en de meeste documentatie had. Maar de belangrijkste reden is, omdat je met dit pakketje je de meeste vrijheid had om de rate limiter te verwerken in de applicatie zoals wij dat wilden. 

Ik had namelijk ook nog de npm pakket 'Express Rate Limit'. Maar hierbij kan je de gebruiker alleen maar een bericht sturen (te zien in de afbeelding hieronder). Terwijl wij juist wilde dat de gebruiker op de zelfde pagina blijft, maar niet meer het formulier kan versturen. 

<a href="https://ibb.co/BTvJHqP"><img src="https://i.ibb.co/GCGDfcJ/Schermafbeelding-2021-03-28-om-21-35-35.png" alt="Schermafbeelding-2021-03-28-om-21-35-35" border="0"></a>

### Voordelen
* Aanvullende parameters
* Response customisatie
* Overzichtelijk

### Gebruik
Met Limiter gebruik je twee klassen, RateLimiter en TokenBucket. TokenBucket is voor snelheidsbeperking met een configureerbare burst-snelheid en druppelsnelheid. RateLimiter zit bovenop de tokenBucket en voegt een beperking toe aan het maximale aantal tokens dat per interval kan worden verwijderd om te voldoen aan algemene API-beperkingen.

### Installatie

```
npm install limiter
```

### Toepassing
Met de limiter heb ik het voor mekaar gekregen om de rate limiter toe te passen op de login en de registratie formulieren met de onderstaande code. Als de gebruiker nu meer dan 20 keer het formulier verstuurd zal de gebruiker nog steeds op de zelfde pagina blijven en een bericht krijgen dat de gebruiker het formulier niet meer kan versturen.

Met ```const limiter = new RateLimiter.RateLimiter(20, 20000);``` maken we een rate limiter aan. De ```limiter.tokensThisInterval``` hoevaak het formulier binnen de gegeven interval is verstuurd. Als dit groter of gelijk is aan TokenBucket, wordt er een error element aangemaakt die dan gevuld wordt met een string.

```js
import RateLimiter from 'limiter';

// een limiter aan gemaakt waarbij je maximaal 20 keer het formulier mag versturen binnen 20 seconden
const limiter = new RateLimiter.RateLimiter(20, 20000);

export const rateLimit = (req, res, next) => {
  limiter.removeTokens(1, () => {
    if (limiter.tokensThisInterval >= limiter.tokenBucket.bucketSize) {
      req.errors = {};
      req.errors.limit =
        'You have made too many requests, which is why we no longer make it possible for you to send the form';

      return account.login(req, res);
    }
    return next();
  });
};
```
En om er dan ook voor te zorgen dat de gebruiker het formulier niet meer kan versturen, zal de verstuur knop van de pagina afgehaald worden. Door middel van de if tags om de button in het html formulier. Zodat het voor de gebruiker echt niet mogelijk wordt om de knop te vinden, als de error afgaat. Want dat element bestaat dan niet meer op de pagina.

```njk
{% if not errors.limit %}
  <button class="c-button">Login</button>
{% endif %}
``` 

Als de gebruiker nog het formulier kan versturen:

<a href="https://ibb.co/kgSszK1"><img src="https://i.ibb.co/1fmtBZ6/Schermafbeelding-2021-03-28-om-22-16-26.png" alt="Schermafbeelding-2021-03-28-om-22-16-26" border="0"></a>

Als de gebruiker over het limiet heen is en het formulier niet meer kan versturen:

<a href="https://ibb.co/kqFfQjk"><img src="https://i.ibb.co/gtCpzNH/Schermafbeelding-2021-03-28-om-22-16-47.png" alt="Schermafbeelding-2021-03-28-om-22-16-47" border="0"></a>


### Bronnen
Friedly, N. (2021, 2). express rate limit. Opgehaald van pmjs: https://www.npmjs.com/package/express-rate-limit

Hurliman, J. (2020). limiter. Opgehaald van npmjs: https://www.npmjs.com/package/limiter

Simpson, J. (2019, 4 18). Everything You Need To Know About API Rate Limiting . Opgehaald van nordicapis: https://nordicapis.com/everything-you-need-to-know-about-api-rate-limiting/

Wikipedia. (2021, 3 28). Denial-of-service attack . Opgehaald van Wikipedia: https://en.wikipedia.org/wiki/Denial-of-service_attack#:~:text=In%20computing%2C%20a%20denial%2Dof,host%20connected%20to%20the%20Internet

