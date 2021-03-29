# MongoDB Atlas
Als database maken wij gebruik van mongoDB Atlas. MongoDB Atlas is een volledig beheerde clouddatabase die is ontwikkeld door dezelfde mensen die MongoDB hebben gebouwd. Atlas behandelt alle complexiteit van het implementeren, beheren en herstellen van uw implementaties bij de cloud service provider van uw keuze. De documenten worden in de vorm van BSON (binair JSON) opgeslagen en de structuur van deze documenten is flexibel.

### Toepassing
De **connectie** met de database hebben we gedaan met de volgende code:
```js
import mongoose from 'mongoose';

const dbUrl = `mongodb+srv://${process.env.DB_USER}:${process.env.DB_PASS}@${process.env.DB_HOST}`;

mongoose.connect(dbUrl, {
  useUnifiedTopology: true,
  useFindAndModify: false,
  useNewUrlParser: true,
});
```
De **inloggegevens** van de gebruiker worden in een mongoose schema gezet:

```js
const schema = mongoose.Schema;
mongoose.set('useCreateIndex', true);

const clusterSchema = new schema({
  email: {
    type: String,
    required: [true, 'Email field is required'],
    unique: [true, 'There is already a account created with this emailadress'],
  },
  password: {
    type: String,
    required: [true, 'Password field is required'],
  },
  emailToken: {
    type: String,
    required: [true, 'Emailtoken generation is required'],
  },
  isVerified: {
    type: Boolean,
    default: false,
  },
  hasSetupAccount: {
    type: Boolean,
    default: false,
  },
  role: {
    type: String,
    default: 'user',
  },
});

export default mongoose.model('users', clusterSchema);
```

Vervolgens wordt in de users.controller.js file verwerkt en verstuurd naar de database met de volgende code:

```js
export default {
  getAll: async () =>
    userModel
      .find({})
      .lean()
      .then((users) => users),
  getUser: async (email) =>
    userModel
      .findOne({ email })
      .lean()
      .then((user) => user),
  getUserByID: async (id) =>
    userModel
      .findOne({ _id: id })
      .lean()
      .then((user) => user),
  createNewUser: async (email, password, emailToken) => {
    const errorObject = {};
    const userAlreadyExists = await userModel
      .findOne({ email })
      .lean()
      .then((user) => user);

    if (userAlreadyExists) {
      errorObject.message = `There is already an account created for ${userAlreadyExists.email}`;
    }

    const newUser = new userModel({
      email,
      password,
      emailToken,
    });

    newUser.save((error) => {
      console.log('saved');
      console.log(error);
      if (!error) {
        verificationEmail(email, emailToken);
      }
    });

    return errorObject;
  },
  resendVerificationEmail: (email, emailToken) => {
    userModel.findOneAndUpdate({ email }, { emailToken }).then(() => {
      verificationEmail(email, emailToken);
    });
  },
  verify: async (emailToken) =>
    userModel
      .findOneAndUpdate(
        { emailToken },
        { $set: { isVerified: true, emailToken: '' } },
      )
      .lean()
      .then((user) => user),
};
```

En dan komt het tot slot zo in de database:

<a href="https://ibb.co/drBfprn"><img src="https://i.ibb.co/xDh2gDV/Schermafbeelding-2021-03-28-om-23-36-27.png" alt="Schermafbeelding-2021-03-28-om-23-36-27" border="0"></a>

We hebben nog een andere database die de overige gegevens van de gebruiker bij houden. Namelijk de opgegeven naam bij de onboarding page en de likes en dislikes.

<a href="https://ibb.co/kGY5Thd"><img src="https://i.ibb.co/hgpLNKq/Schermafbeelding-2021-03-28-om-23-36-13.png" alt="Schermafbeelding-2021-03-28-om-23-36-13" border="0"></a>

### Bronnen
Bonton Connect. (z.d.). MongoDB vs MongoDB Atlas | What are the differences? StackShare. Geraadpleegd op 29 maart 2021, van https://stackshare.io/stackups/mongodb-vs-mongodb-atlas

MongoDB. (z.d.). Get Started with Atlas — MongoDB Atlas. Docs.Atlas.Mongodb. Geraadpleegd op 29 maart 2021, van https://docs.atlas.mongodb.com/getting-started/