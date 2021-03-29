# MongoDB Atlas
Als database maken wij gebruik van mongoDB Atlas. MongoDB Atlas is een volledig beheerde clouddatabase die is ontwikkeld door dezelfde mensen die MongoDB hebben gebouwd. Atlas behandelt alle complexiteit van het implementeren, beheren en herstellen van uw implementaties bij de cloud service provider van uw keuze. De documenten worden in de vorm van BSON (binair JSON) opgeslagen en de structuur van deze documenten is flexibel.

### Toepassing
De connectie met de database hebben we gedaan met de volgende code:
```js
import mongoose from 'mongoose';

const dbUrl = `mongodb+srv://${process.env.DB_USER}:${process.env.DB_PASS}@${process.env.DB_HOST}`;

mongoose.connect(dbUrl, {
  useUnifiedTopology: true,
  useFindAndModify: false,
  useNewUrlParser: true,
});
```

<a href="https://ibb.co/drBfprn"><img src="https://i.ibb.co/xDh2gDV/Schermafbeelding-2021-03-28-om-23-36-27.png" alt="Schermafbeelding-2021-03-28-om-23-36-27" border="0"></a>
<a href="https://ibb.co/kGY5Thd"><img src="https://i.ibb.co/hgpLNKq/Schermafbeelding-2021-03-28-om-23-36-13.png" alt="Schermafbeelding-2021-03-28-om-23-36-13" border="0"></a>

### Bronnen
https://stackshare.io/stackups/mongodb-vs-mongodb-atlas

https://docs.atlas.mongodb.com/getting-started/