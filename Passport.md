## Inhoud
* [Passport](https://github.com/damianveltkamp/project-tech-team/wiki/passport#passport)
* [Voordelen](https://github.com/damianveltkamp/project-tech-team/wiki/passport#voordelen)
* [Strategies](https://github.com/damianveltkamp/project-tech-team/wiki/passport#Strategies)
* [Gebruik](https://github.com/damianveltkamp/project-tech-team/wiki/passport#Gebruik)
* [Toepassing](https://github.com/damianveltkamp/project-tech-team/wiki/passport#Toepassing)
* [Bronnen](https://github.com/damianveltkamp/project-tech-team/wiki/passport#Bronnen)

***

### Passport
Passport is een authentication middleware voor node.js, het is gemaakt om authenticatie verzoeken te sturen. Het zorgt ervoor dat mensen met bijvoorbeeld hun Google of Facebook profielen kunnen inloggen op andere websites.

### voordelen
* Gebruikers kunnen makkelijk vertrouwd inloggen.
* Developers hebben vrijheid in het bouwen van de app. Zo kan je als developer zelf de database en routes aanmaken.

### Strategies
* **Local strategy** word gebruikt met een username & password op de site zelf in te loggen.
* **OpenID**  maakt het mogelijk voor gebruikers om in te loggen via een derde partij, het is optioneel om daarbij alle informatie uit het profiel over te nemen met toestemming.
* **OAuth** is een standaard protocol dat ervoor zorgt dat gebruikers API toegang tot websites en apps geeft, als er een keer toegang is verleend kan de applicatie in de naam van de gebruiker gebruik maken van onze app.

### Gebruik
Wij maken gebruik van Passport-GitHub2. De auteur van Passport-GitHub voert geen onderhoud aan de module en hebben andere het overgenomen tot een 2e versie.
Passport-GitHub2 maakt gebruik van OAuth 2.0 API om ervoor te zorgen dat een gebruiker via een derde partij op onze website kan inloggen zonder al hun informatie te geven.

**Installation** 
````js
$ npm install passport-github2
````
**Usage**
````js
passport.use(new GitHubStrategy({
    clientID: GITHUB_CLIENT_ID,
    clientSecret: GITHUB_CLIENT_SECRET,
    callbackURL: "http://127.0.0.1:3000/auth/github/callback"
  },
  function(accessToken, refreshToken, profile, done) {
    User.findOrCreate({ githubId: profile.id }, function (err, user) {
      return done(err, user);
    });
  }
));
````
De informative voor GITHUB_CLIENT_ID en GITHUB_CLIENT_SECRET zijn te vinden in de developer settings van je GitHub account, maak een nieuwe OAuth app aan om de gegevens te maken en gebruiken.

````js
app.get('/auth/github',
  passport.authenticate('github', { scope: [ 'user:email' ] }));

app.get('/auth/github/callback', 
  passport.authenticate('github', { failureRedirect: '/login' }),
  function(req, res) {
    // Successful authentication, redirect home.
    res.redirect('/');
  });
````
Gebruik ``passport.authenticate()`` met daarin de 'github' strategy om een verzoek te bemachtigen

Zie http://www.passportjs.org/packages/passport-github2/



### Toepassing
````js
import passport from 'passport';
import GitHubStrategy from 'passport-github2';

export function passportInit() {
  passport.use(
    new GitHubStrategy(
      {
        clientID: process.env.GITHUB_CLIENT_ID,
        clientSecret: process.env.GITHUB_CLIENT_SECRET,
        // TODO verander deze sting
        callbackURL: `http://localhost:3000/auth/github/callback`,
      },
      (accessToken, refreshToken, profile, done) => {
        done(null, profile);
      },
    ),
  );

  passport.serializeUser((user, callback) => {
    callback(null, user.id);
  });

  passport.deserializeUser((id, callback) => {
    callback(null, id);
  });
}
````
We importeren de functie ``passportInit()`` vanuit de controller naar de route door de code ``import { passportInit } from '@controllers/github.controller';`` in de route te zetten.
de ``passportInit()`` bevat het profiel. ``passport.serializeUser`` zorgt ervoor dat we de informatie opslaan in een sessie, en ``passport.deserializeUser`` is om uit te loggen.

````js
router.get('/auth/github', passport.authenticate('github'));
router.get(
  '/auth/github/callback',
  passport.authenticate('github', { failureRedirect: '/login' }),
  async (req, res) => {
    req.session.userID = req.user.id;
    req.session.githubUser = true;
    const userProfile = await userSettings.getUserProfile(req.session.userID);

    if (userProfile) {
      return res.redirect('/overview');
    }

    return res.redirect('/onboarding');
  },
);
````
Als het ergens fout gaat word je terug gestuurd naar de login door ``passport.authenticate('github', { failureRedirect: '/login' }),``.
In de ``async (req, res) => {`` word eerst een GitHub user in onze sessie opgeslagen via ``req.session.userID = req.user.id;``.
``req.session.githubUser = true;`` zorgt ervoor dat we kunnen zien dat het een GitHub user is, die hoeft dan ook niet te verifiëren.
Als de gebruiker een profiel heeft gaat hij door naar de overview page, als dat nog niet zo is dan krijgt hij eerst de onboarding page te zien om een paar gegevens aan te vullen.

````js
export async function onboardingFlow(req, res) {
  const data = {
    layout: 'layout.html',
    title: 'Onboarding page',
  };

  if (req.session.userID === undefined) {
    return res.redirect('/login');
  }

  if (req.session.githubUser === undefined) {
    const loggedInUser = await userController.getUserByID(req.session.userID);

    return loggedInUser.hasSetupAccount === true
      ? res.redirect('/')
      : res.render('pages/onboarding.html', data);
  }

  if (req.session.githubUser === true) {
    return res.render('pages/onboarding.html', data);
  }
}
````
De gebruiker kan pas door als wij een userID ontvangen, gaat dat ergens fout dan gaat de gebruiker terug naar login.
````js
  if (req.session.userID === undefined) {
    return res.redirect('/login');
  }
````
als de githubUser undefined is dan moeten we eerst een user ophalen.
````js
if (req.session.githubUser === undefined) {
    const loggedInUser = await userController.getUserByID(req.session.userID);
````
Hier word het volgende gechecked.
````js
    return loggedInUser.hasSetupAccount === true
      ? res.redirect('/')
      : res.render('pages/onboarding.html', data);
  }
````
de `?` werkt als een if statement en de `:` als else. 
Als de gebruiker een account opgezet heeft dan word hij doorgestuurd, is dit niet het geval dan moet hij eerst gegevens aanvullen in de onboarding.

De volgende functie word gebruikt om bij het maken van een nieuwe userID de gegevens uit een formulier te halen.
````js
export async function postOnboardingFlow(req, res, next) {
  userSettingsController.createNewUserProfile(req.session.userID, req.body);
  next();
}
````

### Bronnen
**filmpjes**
* codedamn. (2018, 24 augustus). Implementing Facebook OAuth login with MongoDB. Geraadpleegd
van https://www.youtube.com/watch?v=CRXAKiXFfuc&ab_channel=codedamn
* Coding Shiksha. (2020, 8 juli). Node.js Passport Facebook Login Authentication Using Express and MongoDB Full Project. Geraadpleegd van https://www.youtube.com/watch?v=4wnjn8XB1xE&ab_channel=CodingShiksha
* Marina Kim. (2020, 10 oktober). HOW TO: Implement Facebook Login OAuth in Web App || Passport-Facebook Npm. Geraadpleegd van https://www.youtube.com/watch?v=KlE9RAOl9KA&ab_channel=MarinaKim
* TechFreak. (2020, 2 oktober). Google OAuth 2.0 in Node.js using Passport.js | Easy Tutorial. Geraadpleegd van https://www.youtube.com/watch?v=Jgc4SP6fDOs&ab_channel=TechFreak
* Vuka. (2020, 4 april). Express (NodeJS) - Google oAuth 2.0 (passportJS). Geraadpleegd van https://www.youtube.com/watch?v=o9e3ex-axzA&ab_channel=Vuka

**websites**
* A Privacy Policy for Facebook Apps: Why and How. (z.d.). Geraadpleegd van https://www.freeprivacypolicy.com/blog/facebook-app-privacy-policy/#How_To_Create_A_Privacy_Policy
* Hanson, J. (2011). Passport-github2. Geraadpleegd van http://www.passportjs.org/packages/passport-github2/
* Npm: passport. (2019, 9 december). Geraadpleegd van https://www.npmjs.com/package/passport
* Npm: passport-facebook. (2019, 22 januari). Geraadpleegd van https://www.npmjs.com/package/passport-facebook
* Passport-google-oauth. (z.d.). Geraadpleegd van http://www.passportjs.org/packages/passport-google-oauth/
* Passport-google-oauth2. (z.d.). Geraadpleegd van http://www.passportjs.org/packages/passport-google-oauth2/

