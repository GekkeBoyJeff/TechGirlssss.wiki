# Voortgang week 1

## Conceptontwikkeling

We zijn gestart met een gezamenlijke brainstormsessie om ons initiële projectidee verder te verfijnen. De mindmap hieronder visualiseert onze belangrijkste concepten en gebruikersdoelen:

![afbeelding die een mindmap toont voor het matchen](https://private-user-images.githubusercontent.com/118111104/331164889-1648b850-84fa-47d4-b777-54b5d77e3250.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTU4NjEwMzYsIm5iZiI6MTcxNTg2MDczNiwicGF0aCI6Ii8xMTgxMTExMDQvMzMxMTY0ODg5LTE2NDhiODUwLTg0ZmEtNDdkNC1iNzc3LTU0YjVkNzdlMzI1MC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwNTE2JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDUxNlQxMTU4NTZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0zMDFjZTVmOTc5MjY0NDA2MjFjN2VhN2VkODQ5OGJlNzNhN2Q0MjFlNWY2NjNjMzRiYTcxZTMzMzhkYjJhYjQyJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.unDvlQK8_3iTSDZ5OqJ115tHuPc0ud92NTMDjNqIcK0)

Mijn focus lag op het onderzoeken van persoonlijke voorkeuren en profieleigenschappen. Ik heb inspiratie gehaald uit dating apps, aangezien de essentie van matchen daarin centraal staat


***


## Development iteraties

### Basis Website Structuur

Het is van belang dat gebruikers werkelijk een website hebben om door te kunnen navigeren. Daarom ben ik begonnen met het opzetten van een basis van de website.

```app.js
import express from 'express'
import dotenv from 'dotenv'
dotenv.config()

const app = express()
const port = process.env.port

app.set('view engine', 'ejs')
app.use(express.static('public'))

app.get('/', async (req, res) => {
    res.render('pages/index');
});

app.get('/about', async (req, res) => {
    res.render('pages/about');
});

app.listen(port, function () {
    console.log(`Example app listening on port http://localhost:${port}`)
});
```

![Afbeelding waarin je de basisstructuur die hieronder word beschreven word uitgebeeld](https://github.com/GekkeBoyJeff/TechGirlssss/assets/74112414/893626a5-aa01-4f8f-891e-39ffc1a11e40)

Hierboven zie je een basis van de Express structuur die ik heb opgezet. inclusief wat standaard HTMl code in de EJS templating engine. Ik heb partials en pages in mappen onder verdeeld.

De basisstructuur omvat:

* app.js: Hoofdbestand voor configuratie en routes.
* public/: Statische bestanden (CSS, afbeeldingen, etc.).

## layout en router functionaliteit
Hetgene hierboven was echter nog niet goed genoeg omdat het in grote projecten te rommelig en slecht te onderhouden wordt dus heb ik layout en router functionaliteit toegevoegd.

toegevoegde structuur:

* views/pages/: EJS templates voor individuele pagina's.
* views/partials/: Herbruikbare EJS componenten (header, footer, etc.).


in app.js heb ik de volgende wijzigingen toegepast:
![Hierin zie je wijzigingen die ik in app.js heb aangebracht. Met name het toevoegen van de layout en het verplaatsen van de routes naar een ander bestand dat hieronder word laten zien](https://github.com/GekkeBoyJeff/TechGirlssss/assets/74112414/af108851-f895-42b7-8ac4-5f83e62fbee4)

mijn routes heb ik dus verplaatst naar een ander bestand. Verder heb ik het bestand aangevuld met extra routes en een title attribuut die in de head van iedere pagina word geladen.
```routes.js
export default function (app) {
    app.get('/', async (req, res) => {
        res.render('pages/index', { title: 'Home of techGirlsss', layouts: 'default.ejs' },)
    })

    app.get('/login', async (req, res) => {
        res.render('pages/login', { title: 'Login' })
    })

    app.get('/register', async (req, res) => {
        res.render('pages/register', { title: 'Register' })
    })

    app.get('/about', async (req, res) => {
        res.render('pages/about', { title: 'About' })
    }
    )

    app.get('/contact', async (req, res) => {
        res.render('pages/contact', { title: 'Contact' })
    }
    )
}
```

Verder heb ik in het layout bestand de plekken aangegeven waarin de andere templates moeten worden ingeladen.
```default.ejs
<!DOCTYPE html>
<html lang="en">
<head>
    <%- include('../partials/head'); %>
</head>
<body>
    <%- include('../partials/header'); %>
    <main>
        <%- body %>
    </main>
    <%- include('../partials/footer'); %>
</body>
</html>
```

Hierdoor kan mijn index.ejs zo klein zijn als het voorbeeld hieronder en hoef ik niet elke keer hetzelfde opnieuw dezelfde code toe te voegen.
```index.ejs
<section>
    <h1>Home</h1>
</section>
```

### mongoDB, route addon & static css

Ik heb standaard CSS toegevoegd maar dat mag later worden vervangen. Dit maakte ik om te te testen of het stijlbestand goed werd ingeladen.

Verder was ik begonnen met het maken van een database connectie.

Hiervoor heb ik een functie aangemaakt die word uitgevoerd zodra de app start.
```app.js
import connectDB from "./config/db.js"

dotenv.config()

app.listen(port, function () {
    console.log(`De app werkt op http://localhost:${port}`)
    try {
        connectDB();
    } catch (err) {
        console.error(err.message);
    }
});
```

Zoals je ziet heb ik een try-catch methode gebruikt om te zorgen dat de app niet crashed als het fout gaat. 

```db.js
import mongoose from "mongoose"
import dotenv from 'dotenv'

dotenv.config()

export default function connectDB() {
    const url = process.env.mongoURI

    try {
        mongoose.connect(url);
    } catch (err) {
        console.error(err.message);
        process.exit(1);
    }
    const dbConnection = mongoose.connection;
    dbConnection.once("open", (_) => {
        console.log(`Database connected: ${url}`);
    });

    dbConnection.on("error", (err) => {
        console.error(`connection error: ${err}`);
    });
    return;
}

```


***

Ik heb scripts toegevoegd aan iedere route, dit omdat we wellicht scripts zullen moeten inladen voor later en omdat ik wou leren omgaan met het meegeven van parameters

```routes.jsexport default function (app) {
    app.get('/', async (req, res) => {
        res.render('pages/index', { title: 'Home of techGirlsss', layouts: 'default.ejs', script: ['script', 'test'] },)
    })

    app.get('/login', async (req, res) => {
        res.render('pages/login', { title: 'Login', script: null })
    })
    // ... andere routes 
```

In default.ejs zie je hoe dit uiteindelijk werkt:
```default.ejs
</head>
<body>
    <%- include('../partials/header'); %>
    <main>
        <%- body %>
    </main>
    <%- include('../partials/footer'); %>
    <% if (script) { %>
        <% script.forEach(function(scripts) { %>
            <script src="/js/<%= scripts %>.js"></script>
        <% }) %>
    <% } %>
</body>
</html>
```
In de code hierboven zie je hoe ik een forEach functie heb geschreven die elke script inlaadt (als er een script is meegegeven). Dit doe ik expres onderaan mijn body zodat javascript pas inlaadt nadat mijn DOM is geladen.

***

<a id="mongooseProblem1"></a>
Toen ik met mongoose aan de slag ging wou ik het expres stuk laten lopen om de foutafhandeling goed te laten verlopen. Ik kwam erachter dat mongoose.connect een promise returnd en dus niet goed word afgehandeld met behulp van een try-catch (binnenin app.js) dus heb ik dit herschreven. ik heb de try-catch in app.js weg gehaald en heb de mongoDB connectie verbeterd. Ook heb ik een import weg gehaald omdat ik erachter kwam dat ik dotenv al in app.js import en dus in het gehele project kan gebruiken.

```db.js
import mongoose from "mongoose"

export default async function connectDB(url = process.env.mongoURI || null) {
    if (!url) {
        console.log("Geen MONOGO_URI gevonden in .env bestand. Voeg deze toe en probeer opnieuw.");
        return
    }

    const dbConnection = mongoose.connection
    dbConnection.on("error", (err) => {
        console.log(`connection error: ${err}`)
    })

    dbConnection.once("open", (_) => {
        console.log(`Database connected: ${url}`)
    })

    try {
        await mongoose.connect(url);
    } catch (err) {
        console.log(`Error connecting to the database: ${err}`);
    }
}
```

### rework router

Ik heb de router een keer opnieuw bekeken en vond dat de code enorm werd herhaald. Dus wou ik dit versimpelen. Hier heb ik twee iteratieslagen over gemaakt:

#### iteratieslag 1
```js
const routes = [
    { path: '/', view: 'pages/index', title: 'Home of techGirlsss', layouts: 'default.ejs', scripts: ['script', 'test'] },
    { path: '/login', view: 'pages/login', title: 'Login', scripts: null },
    { path: '/register', view: 'pages/register', title: 'Register', scripts: null },
    { path: '/about', view: 'pages/about', title: 'About', scripts: null },
    { path: '/contact', view: 'pages/contact', title: 'Contact', scripts: null }
];

export default function (app) {
    routes.forEach(route => {
        app.get(route.path, (req, res) => {
            res.render(route.view, { title: route.title, layouts: route.layouts, scripts: route.scripts });
        });
    });
}
```

Hierin zie je dat ik een array maak met allemaal objecten, deze objecten omvatten het pad, view, title en scripts.

<a href=#iteratieverslag2></a>
#### iteratieslag 2
```js
const routes = {
    '/' : { view: 'pages/index', title: 'Home of techGirlsss', layouts: 'default.ejs', scripts: ['script', 'test'] },
    '/login' : { view: 'pages/login', title: 'Login', scripts: null },
    '/register' : { view: 'pages/register', title: 'Register', scripts: null },
    '/about' : { view: 'pages/about', title: 'About', scripts: null },
    '/contact' : { view: 'pages/contact', title: 'Contact', scripts: null }
}

export default function (app) {
    for (const [path, route] of Object.entries(routes)) {  // Object.entries() returns an array of a given object's own enumerable string-keyed property [key, value] pairs
        app.get(path, (req, res) => { 
            res.render(route.view, route); // route is an object with view, title, layouts, and scripts properties
        });
    }
}
```

Dus in plaats van een array met objecten vullen heb ik het object gevuld met data, daar ga ik doorheen met een for loop, de magie zit echter achter Object.entries, zoals de omschrijving al zegt returnt de waardes die bij elkaar horen.


***

### 404 middleware

Ik heb een middleware functie toegevoegd, als de pagina niet bestaat, dan word de gebruiker naar een 404 pagina geleidt.

De code ``` app.use(pageNotFoundHandler); ``` staat onderaan mijn routes.js.

in het bestand zelf staat een simpele render.

```js
export default function(req, res, err) {
    res.render('pages/404', { title: '404', scripts: null, title: '404'});
};
```


***

### Codevoorbeeld voor groepsgenoten
één van de eerdere opdrachten omvatte het fetchen van een api, ik heb de opdracht zelf uitgewerkt en in een codevoorbeeld mapje gestopt zodat wij allen terug kunnen kijken naar hoe het fetchen ookalweer moet.


***

### folder structure optimisation.

Ik heb de routes opgedeeld in verschillende bestanden, nu zijn er 3 bestanden, namelijk:
1. getRoutes.js
2. postRoutes.js
3. routes.js

deze heb ik moeten importeren in app.js:
```
import getRoutes from './routes/getRoutes.js'
import postRoutes from './routes/postRoutes.js'
```

get en post routes hebben beide bijna dezelfde code dat lijkt op <a href="#iteratieslag-2">iteratieverslag 2</a>. Verder heeft routes.js de routes als object apart staan in het bestand.

***

### Registratie functionaliteit

Tijdens het toevoegen van de registratiefunctionaliteit kwam ik erachter dat mijn 404 handler (binnen getRoutes.js) werd aangeroepen zodra ik een formulier postte, om dit op te lossen heb ik deze onder de get & post routes in app.js geplaatst. Zodat de 404 pagina als **laatst** word afgehandeld.

Ik heb een controller aangemaakt, namelijk: userController.js . Deze heb ik toegevoegd als functie in de router
```routes.js
import { registerUser } from '../controllers/userController.js';

export const routes = {
    // andere routes....
    '/register' : { view: 'pages/register', title: 'Register', scripts: [], functions: [registerUser]},
    // andere routes....
```

Ik heb een login formulier aangemaakt met als actie post:
```ejs
<section>
    <h1>Register</h1>
    <form action="/register" method="post">
            <label for="email">Email</label>
            <input type="email" id="email" name="email">

            <label for="password">Password</label>
            <input type="password" id="password" name="password">

            <label for="confirmPassword">Confirm Password</label>
            <input type="password" id="confirmPassword" name="confirmPassword">
        <button type="submit">Register</button>
    </form>
</section>
```

ik heb een guide gevolgd om voor Mongoose een model op te zetten. Dit model heb ik gebruikt om een gebruiker aan te maken
```js
import mongoose from 'mongoose'

const userSchema = new mongoose.Schema({
    email: {
        type: String,
        required: true,
        unique: true,
        trim: true
    },
    username: {
        type: String,
        required: true,
        unique: true,
        trim: true
    },
    password: {
        type: String,
        required: true,
        trim: true,
        minlength: 6
    },
    profilePic: {
        type: String,
        default: '',
        required: false
    },
    date: {
        type: Date,
        default: Date.now
    }
}, {
    timestamps: true
})

const User = mongoose.model('User', userSchema)

export default User
```

Dit heb ik in de userController.js geimporteerd en gebruikt:
```userController.js
import User from '../models/userModel.js'

export async function registerUser(req, res) {
    console.log('start registerUser', req.body)

    try {
        const user = await User.findOne({ email: req.body.email });
        if (user) {
            console.log('User already exists')
            return
        } else {
            const newUser = new User({
                email: req.body.email,
                username: req.body.username,
                password: req.body.password
            })
            await newUser.save()
            console.log('User saved', newUser)
        }
    }
    catch (err) {
        console.error(err);
    }

    res.redirect('/')
}
```


***

Voor de code, structuur en technieken die ik deze week heb opgezet heb ik de volgende bronnen gebruikt om goede code standaarden te hanteren en te leren: <a id="bronnen"></a>
- [Express ejs layouts](https://colinmackay.scot/tag/express-ejs-layouts/)
- [Express ejs layouts](https://github.com/soarez/express-ejs-layouts)
- [Express ejs partials & views](https://www.digitalocean.com/community/tutorials/how-to-use-ejs-to-template-your-node-application#step-3-adding-the-ejs-partials-to-views)
- [Express best practices file structure](https://srobbin01.medium.com/node-express-js-project-structure-best-practice-starter-kit-2292364625d3)
- [MongoDB & Mongoose](https://blog.appsignal.com/2023/08/09/how-to-use-mongodb-and-mongoose-for-nodejs.html)
- [MongoDB & Mongoose](https://mongoosejs.com/docs/guide.html)
- [Mongoose user registration](https://soufiane-oucherrou.medium.com/user-registration-with-mongoose-models-81f80d9933b0)
- [ExpressJS tips & Tricks](https://medium.com/@arulvalananto/5-advanced-nodejs-techniques-6ac0b7b024a8)

### Competenties

A. Orienteren & begrijpen
* Het oplossen van <a href="#mongooseProblem1">code problemen</a> en onderbouwd waarom dit veranderd is
* Het kiezen van verantwoorde technische oplossingen door middel van onderzoek. Zie <a href="#bronnen">bronnen</a>

B. **Verbeelden en conceptualiseren**
* Concept opstellen aan de hand van vooronderzoek en een <a href="#Conceptontwikkeling">mindmap</a> 

C. **Prototype en uitwerken**
* Het uitwerken van technisch uitdagende code om kwaliteit te waarborgen. <a href="#iteratieslag-1">iteratieslagen</a> 
* Ik heb een functioneel prototype van de website <a href="#Basis-Website-Structuur">opgezet</a> met behulp van Express, EJS en basis HTML/CSS. 
* De implementatie van layouts, <a href="#layout-en-router-functionaliteit">router</a> functionaliteit en een 404-handler toont aan dat ik best practices toepas om de kwaliteit en gebruikersvriendelijkheid van het prototype te waarborgen.
* De implementatie van <a href="#Registratie-functionaliteit">registratiefunctionaliteit</a> met MongoDB, Mongoose en een gebruikersmodel toont aan dat ik in staat ben om complexe functies te realiseren

***


## Feedbacksessie 1
Tijdens de feedbacksessie in deze week heb ik een actieve rol gespeeld in het beantwoorden van vragen die Sara mij vroeg.
`Ja, ik vind de doelgroep 18-30 duidelijk, echter vind ik het ontwerpen daarvoor lastig vanwege de vele kunststijlen` is wat ik zei. Hieruit hebben wij gehaald dat we niet te veel kunst stijlen moeten uitwerken in ons prototype.

Verder heb ik het gehad over mijn opgezette prototype, echter had ik hier geen vragen over en dus geen feedback bij gekregen helaas.



> Opzet (voorbeeld)


```
Wat heb ik gedaan?
Welke keuzes heb ik gemaakt
Waarom heb ik deze keuzes gemaakt.

* we hebben gebruikersbelangen opgesteld, namelijk: afstand, aantal mensen etc (kijk naar afbeelding)
```

