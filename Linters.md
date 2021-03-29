## Inhoud

- [Linters](linters)
- [Bronnen](bronnen)

---

### Linters

Om ervoor te zorgen dat de samenwerking tijdens het team gedeelte goed zou verlopen heb ik mij verdiept in linters.
Linters analyseren je geschreven code en zoeken naar problematische patronen aan de hand van een paar gegeven config regels.
Deze regels kan je opstellen in een .eslintrc.json bestand, je kan er ook voor kiezen om een ander format te gebruiken bijvoorbeeld .js.
In dit bestand kan je op de volgende manier "rules" mee geven aan eslint.

```json
{
  "rules": {
    "new-cap": 0
  }
}
```

In bovenstaande stuk json word de regel new-cap meegegeven aan eslint en zeggen we dat er geen kapitalisatie gebruikt hoeft te worden
wanneer je gebruik maakt van het "new" keyword.

Onderstaande word goedgekeurd:

```js
import usersController from './controllers/users.controller';

const user = new usersController();
```

Onderstaande word afgekeurd:

```js
import UsersController from './controllers/users.controller';

const user = new UsersController();
```

#### Config extensies

Je kan dus zelf bepalen waar eslint allemaal op moet controleren, echter zal dit heel veel tijd kosten om een eigen volledige
config te schrijven. Om dit probleem op te lossen kan je ervoor kiezen om een al bestaande config te "extenden".
In deze bestaande config zijn al allemaal rules ingesteld en deze kan je dus overschrijven met je eigen regels mochten
er regels tussen staan die je niet wilt toepassen. Ik heb ervoor gekozen om gebruik te maken van de airbnb eslint config.
De [airbnb eslint config](https://www.npmjs.com/package/eslint-config-airbnb) is een van de meest gebruikte configuraties van eslint en kan makkelijk op de volgende manier ingesteld worden.

```json
{
  "extends": ["airbnb-base"]
}
```

#### Informatie over codebase

Om eslint wat extra informatie te geven over je codebase, bijvoorbeeld of je es6 gebruikt en of je zowel node als frontend javascript gebruikt
kan je het volgende doorgeven in je config:

```json
{
  "env": {
    "browser": true,
    "es2021": true,
    "node": true
  }
}
```

#### Path aliases

Wanneer je gebruik maakt van path aliases kan je aan eslint laten weten welke aliases je hebt opgezet, wanneer je dit niet doet
zal je een error te zien krijgen dat het pad not resolved kan worden.

```json
{
  "settings": {
    "import/resolver": {
      "alias": {
        "map": [
          ["@root", "."],
          ["@controllers", "./controllers"],
          ["@helpers", "./helpers"],
          ["@components", "./source/components"],
          ["@javascript", "./source/javascript"],
          ["@sass", "./source/sass"]
        ],
        "extensions": [".ts", ".js", ".jsx", ".json"]
      }
    }
  }
}
```

#### Fixers implementatie

In ons project gebruiken we ook prettier, dit is een code fixer die je code format wanneer je je document opslaat.
Out of the box kan het zijn dat er conflicten zijn tussen hoe prettier de code format en hoe eslint de code wilt zien.
Dit probleem kan je oplossen door gebruik te maken van de [eslint prettier plugin](https://github.com/prettier/eslint-plugin-prettier).

Deze plugin kan je als volgt instellen in je config file:

```json
{
  "extends": ["airbnb-base", "prettier"],
  "rules": {
    "prettier/prettier": "error"
  },
  "plugins": ["prettier"]
}
```

#### Volledige config file

Onderstaande is de volledige config file, de volgende punten zitten hier in verwerkt:

- Airbnb eslint config
- Path aliases resolving
- Prettier implementation
- Es6 linting voor node en frontend

```json
{
  "env": {
    "browser": true,
    "es2021": true,
    "node": true
  },
  "extends": ["airbnb-base", "prettier"],
  "parserOptions": {
    "ecmaVersion": 12,
    "sourceType": "module"
  },
  "settings": {
    "import/resolver": {
      "alias": {
        "map": [
          ["@root", "."],
          ["@controllers", "./controllers"],
          ["@helpers", "./helpers"],
          ["@components", "./source/components"],
          ["@javascript", "./source/javascript"],
          ["@sass", "./source/sass"]
        ],
        "extensions": [".ts", ".js", ".jsx", ".json"]
      }
    }
  },
  "rules": {
    "new-cap": 0,
    "prettier/prettier": "error"
  },
  "plugins": ["prettier"]
}
```

#### Linter in actie

![linting-errors](https://user-images.githubusercontent.com/19706066/112840696-f2a48480-909f-11eb-9b80-2156e3848ef4.png)

### Bronnen

[P. (z.d.). prettier/eslint-plugin-prettier. GitHub. https://github.com/prettier/eslint-plugin-prettier](https://github.com/prettier/eslint-plugin-prettier)

[npm: eslint-config-airbnb. (z.d.). Npm. https://www.npmjs.com/package/eslint-config-airbnb](https://www.npmjs.com/package/eslint-config-airbnb)
