## Folder structuur
Dit project is opgedeeld volgens een bepaalde structuur, hieronder een kleine uitleg over deze structuur.

### Routes
In de map routes zit de router die gebruikt word, in index.routes kan je dus routes toevoegen aan de app.
Als je een nieuwe route maakt vergeet dan niet de juiste controller mee te geven die de logica afhandelt, meer over controllers hieronder.

### Controllers
In de map controllers is alle logic te vinden die uitgevoerd moet worden op specifieke routes.
In deze map zitten al 4 controllers

#### default.controller
Hierin zit alle logica voor generieke routes, dan moet je denken aan een home page en of about page.

#### account.controller
Hierin zit alle logica die het mogelijk maakt voor gebruikers om in te loggen en te registreren.

#### database/users.controller
Hierin zit alle logica die database operaties voor gebruiker accounts mogelijk maakt (bijvoorbeeld ophalen van een account uit de database, en het verwijderen hiervan)

#### database/users.settings.controller
Hierin zit alle logica die database operatie voor gebruiker profielen mogelijk maakt (bijvoorbeeld updaten van gebruiker naam en of foto)

#### Zelf controllers maken
Wanneer je zelf een controller wilt maken denk eerst goed na over een naam en bepaal of het een database controller is of niet (dit is het wanneer je database operaties gaat uitvoeren).

### models
In deze map zijn de mongoose models te vinden, hierin komen dus alle database schema's te staan.

### source
In deze map zijn verschillende dingen te vinden:

#### components
Hierin zitten alles componenten die gebruikt worden, deze zijn opgedeeld in:
* stylesheet
* template
* javascript

#### views
In deze map is de html structuur voor alle page's te vinden, ook staat hier de standaard layout in.

#### sass
In deze map zijn de verschillende soorten sass styling bestanden te vinden, momenteel zijn die onderverdeeld in de volgende mappen:
* elements
* settings
* tools

#### javascript
In deze map komen generieke scripts die niet perse verbonden zijn aan een component, enige script wat hier nu in staat is om module's te importeren.
