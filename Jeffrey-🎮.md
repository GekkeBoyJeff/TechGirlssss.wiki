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

# Voortgang week 2

## password hashing

Deze week ben ik bezig geweest met B-crypt. Ik heb een guide gevolgd om mijn data te encrypten. 

*userController.js*
```js
import User from '../models/userModel.js'
import bcrypt from 'bcrypt'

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

export async function encryptPassword(req, res) {
    try {
        const salt = await bcrypt.genSalt(10);
        const hashedPassword = await bcrypt.hash(req.body.password, salt);
        console.log('hashedPassword', hashedPassword);
        return hashedPassword;
    } catch (err) {
        console.error(err);
    }
}
```

Dit heb ik echter direct omgegooid door het op te splitsen in 2 bestanden. Dit vooral omdat ik de code zo veel mogelijk wou scheiden.

*userController.js*
```js
import User from '../models/userModel.js'
import { encryptPassword } from '../utils/encryptPassword.js'

export async function registerUser(req, res) {
    try {
        const user = await User.findOne({ email: req.body.email });
        if (user) {
            console.log('User already exists')
            return
        }
        const hash = encryptPassword(req.body.password)
        const newUser = new User({
            email: req.body.email,
            username: req.body.username,
            password: hash,
        })
        await newUser.save()
        console.log('User saved', newUser)
    }
    catch (err) {
        console.error(err);
    }
    res.redirect('/')
}
```

*utils/encryptPassword.js*
```js
import bcrypt from 'bcrypt'

export function encryptPassword(password) {
    const saltRounds = 10;

    if (!password) {
        console.log('No password provided')
        return
    }

    const hash = bcrypt.hashSync(password, saltRounds);
    console.log('hash', hash)
    return hash;
}
```

## login functionaliteit
Tijdens de les werd er uitgelegd hoe je kon inloggen, hier heb ik aandachtig opgelet en heb de logica erachter gebruikt om zelf zoiets te bouwen.

*userController.js*

```js
export async function loginUser(req, res) {
    try {
        const user = await User.findOne({ email: req.body.email });
        if (!user) {
            console.log('User not found')
            return
        }
        const isMatch = decryptPassword(req.body.password, user.password )
        if (!isMatch) {
            console.log('Incorrect password')
            return
        }

        console.log('User logged in', user)
    }
    catch (err) {
        console.error(err);
    }
    res.redirect('/')
}
```

Zoals je hier ziet kijk ik eerst of er iemand met het email bestaat, zoniet, dan return ik de functie alvast omdat de functie niet verder hoeft te gaan.

Om te kijken of het wachtwoord klopt heb ik een nieuwe functie geschreven voor in mijn utils folder.

*decryptPassword.js*

```js
import bcrypt from 'bcrypt'

export function decryptPassword(password, encryptPassword) {
    return bcrypt.compareSync(password, encryptPassword);
}
```

## server-side validatie
Om te zorgen dat de gebruikers een bericht terug krijgen waarin staat wat er fout is gegaan bij het aanmelden heb ik server-side validatie extra nauwkeurig toegepast

Hiervoor heb ik 3 dingen gedaan:
1. views/partials/components/errors.ejs aangemaakt die ik inlaadt op de pagina's waar een fout op komt.
```ejs
<% if (errors) {%>
    <ul>
        <% errors.forEach(function(error) { %>
        <li><%= error.msg %></li>
        <% }) %>
    </ul>
<% } %>
```
2. inputValidatie functie gemaakt (validatorJS).
```js
import { validate } from '../utils/inputValidation.js'

function renderError(res, route, errors) {
    res.render(`pages${route}`, { 
        errors,
        title: route.title,
        scripts: route.scripts,
        functions: route.functions  
    })
}

export async function registerUser(req, res) {
    const validationErrors = validate(req.body, req.route)
    if (validationErrors) {
        renderError(res, req.path, validationErrors)
        return
    }
    try {
        const user = await User.findOne({ email: req.body.email })
        if (user) {
            renderError(res, req.url, [{ msg: 'User already exists' }])
            return
        } // ...
```

3. in mijn router heb ik een lege error array mee gegeven zodat als deze gevuld is, het word geladen in een pagina.
```js
    '/login': { view: 'pages/login', title: 'Login', scripts: [], functions: [loginUser], errors: [] },
    '/register': { view: 'pages/register', title: 'Register', scripts: [], functions: [registerUser], errors: []},
```
```ejs
<section>
    <h1>Register</h1>
    <%- include('../partials/components/errors') %> 
    .......
```
Echter heb ik bij error.ejs de if statement moeten veranderen naar `<% if (errors.length > 0) {%>` omdat deze anders alsnog probeert in te laden. Dit komt omdat de array errors wel bestaat maar die leeg is. Dus heb ik de if statement zo aangepast dat deze alleen wat inlaadt als errors hoger is dan 0.

______
Ik heb een form error handler toegevoegd om mijn code verder op te kunnen splitsen. Dus in plaats van deze vaak te herhalen in mijn code include ik deze nu. Ik heb hier verder ook een middleware van gemaakt zodat deze bij elke pagina kan worden gebruikt.

*middlewares/formErrorHandler.js*

```js
import { validate } from '../utils/inputValidation.js';

export function errorReporter(req, res) {
    const errors = validate(req.body, req.route);
    if (errors) {
        return res.render(`pages${req.path}`, { 
            errors: errors,
            title: req.route.title,
            scripts: req.route.scripts,
            functions: req.route.functions  
        })
    }
    else {
        return
    }
}
```
Hiervoor moest ik ook weer de router aanpassen. De formErrorHandler werd geimporteerd en errorReporter heb ik toegevoegd aan de route un een function array die ik heb gemaakt.

```js
    '/login': { view: 'pages/login', title: 'Login', scripts: [], functions: [loginUser, errorReporter], errors: [] },
    '/register': { view: 'pages/register', title: 'Register', scripts: [], functions: [registerUser, errorReporter], errors: []},
    ......
```
Verder is mijn userController een stuk kleiner geworden door het opsplitsen van de code. 
![alt text](image.png)

______

Ik heb oude code weg gehaald en heb de formErrorHandler verplaatst naar controllers omdat het niet thuis hoort in middleware. 

*controllers/formErrorHandler.js*

```js
import { validate } from '../utils/inputValidation.js';

export function errorReporter(req, res, errors, skipValidation = false) {
    if(skipValidation) {
        errors = validate(req.body, req.route);
    }
    if (errors) {
        return res.render(`pages${req.path}`, { 
            errors: errors,
            title: req.route.title,
            scripts: req.route.scripts,
            functions: req.route.functions  
        })
    }
}
```

____ 

## sessies

Ik ben begonnen met het maken van sessies om ingelogd te kunnen zijn en weer uit te loggen.

Hiervoor heb ik een middleware gemaakt die bij iedere route kijkt of er een user object is met de juiste data.

*middlewares/fetchUserData.js*

```js
import User from '../models/userModel.js'

export default async function fetchUserData(req, res, next){
    if(req.session.userId){
        try{
            const user = await User.findById(req.session.userId)
            res.locals.user = {
                id: user._id,
                username: user.username,
                email: user.email
            }
        }
        catch (error){
            console.log(error)
            res.locals.user = null;
        }
    }
    else{
        res.locals.user = null;
    }
    next();
}
```

*middlewares/session.js*

```js
import session from 'express-session'

export default function sessionMiddleware(app) {
    app.use(session({
        secret: process.env.SESSION_SECRET,
        resave: false,
        saveUninitialized: false,
        cookie: { secure: false,
            maxAge: 1000 * 60 * 60 * 24 * 7,
            httpOnly: true
         }
    }))
}
```

Hiervoor heb ik mijn router moeten aanpassen en mijn getRoutes.js (wat al mijn get methods handled)
![alt text](image-1.png)

_____

om aan de login state te kunnen werken heb ik een deel van de front-end code moeten maken (ejs)

```ejs
            <li>
                <% if (user) { %>
                    <form action="/logout" method="post">
                        <button type="submit">Logout</button>
                    </form>
                <% } else { %>
                    <a href="/login">Login</a>
                <% } %>
            </li>
                </ul>
    </nav>
    <% if (user) { %>
        <p>Welkom terug, <%= user.username %>!</p> 
    <% } %>
</header>
```

## login
Ik heb de login functionaliteit helemaal afgemaakt. Ik kijk of het gedecrypte wachtwoord en email overeen komen, als dit klopt zet ik ik de user._id  in de request onder `req.session.userId`
```js
export const loginUser = async (req, res) => {
    console.log('hey' + req)
    if(!req.body.email || !req.body.password) {
        try {
            const errors = validate(req.body, req.route)
            if (errors) {
                errorReporter(req, res, errors)
                return
            }
            const user = await User.findOne({ email: req.body.email })
            if (!user) {
                errorReporter(req, res, [{ msg: 'User does not exist' }, true])
                return
            }
            const isMatch = decryptPassword(req.body.password, user.password )
            if (!isMatch) {
                errorReporter(req, res, [{ msg: 'Incorrect password' }, true])
                return
            }

            console.log('User logged in', user)
            console.log('User id', user._id)
            req.session.userId = user._id
            res.redirect('/')
        }
        catch (err) {
            console.error(err)
            errorReporter(req, res, [{ msg: 'An error occurred while logging in' }, true])
        }
```

____

## XSS

We kregen les over veiligheid dus heb ik nog een extra laag toegevoegd aan zowel mijn get als post routes.

*middlewares/xssMiddleware.js*

```js
import xss from 'xss'

export default function xssMiddleware(req, res, next) {
    console.log('xssMiddleware')
    if (req.body) {
        for (let key in req.body) {
            req.body[key] = xss(req.body[key])
        }
    }
    next()
}
```
## welcomeForm na registratie

Het concept was nog in volle maak maar er moest een welkomstformulier worden gemaakt en die data moest worden opgeslagen naar de database dus hier ben ik mee begonnen.

*userModel.js*

```js
   completedWelcome:{
        type: Boolean,
        default: false
    },
```

Hiermee wou ik gaan checken of de gebruiker de welkomsformulier al had doorlopen.

## eslint

Ik heb de linter toegevoegd.

`eslint.config.js`

```js
import globals from "globals";
import pluginJs from "@eslint/js";


export default [
  {languageOptions: { globals: globals.browser }},
  pluginJs.configs.recommended,
  {
      "env": {
        "node": true,
        "commonjs": true,
        "es2021": true,
        "jest": true
      },
      "extends": "eslint:recommended",
      "parserOptions": {
        "ecmaVersion": 12
      },
      "rules": {
        "no-console": "warn",
        //* Avoid Bugs
        "no-undef": "error",
        "semi": "error",
        "semi-spacing": "error",
        //* Best Practices
        "eqeqeq": "warn",
        "no-invalid-this": "error",
        "no-return-assign": "error",
        "no-unused-expressions": ["error", { "allowTernary": true }],
        "no-useless-concat": "error",
        "no-useless-return": "error",
        "no-constant-condition": "warn",
        "no-unused-vars": ["warn", { "argsIgnorePattern": "req|res|next|__" }],
        //* Enhance Readability
        "indent": ["error", 2, { "SwitchCase": 1 }],
        "no-mixed-spaces-and-tabs": "warn",
        "space-before-blocks": "error",
        "space-in-parens": "error",
        "space-infix-ops": "error",
        "space-unary-ops": "error",
        "quotes": ["error", "single"],
        //
        "max-len": ["error", { "code": 200 }],
        "max-lines": ["error", { "max": 500 }],
        "keyword-spacing": "error",
        "multiline-ternary": ["error", "never"],
        "no-mixed-operators": "error",
        //
        "no-multiple-empty-lines": ["error", { "max": 2, "maxEOF": 1 }],
        "no-whitespace-before-property": "error",
        "nonblock-statement-body-position": "error",
        "object-property-newline": [
          "error",
          { "allowAllPropertiesOnSameLine": true }
        ],
        //* ES6
        "arrow-spacing": "error",
        "no-confusing-arrow": "error",
        "no-duplicate-imports": "error",
        "no-var": "error",
        "object-shorthand": "off",
        "prefer-const": "error",
        "prefer-template": "warn"
      }
  }
]
```

## competenties

## Bronnen:
- [bCrypt](https://medium.com/@vuongtran/using-node-js-bcrypt-module-to-hash-password-5343a2aa2342)
- [express-session](https://medium.com/@anandam00/understanding-session-based-authentication-in-nodejs-bc2a7b9e5a0b)
- [eslint](https://medium.com/geekculture/eslint-with-node-js-in-simple-words-cee0a0cf9167)


# 

Op de competentie “vertaal het belang van eindgebruikers naar ideeën en concepten” heb ik de volgende dingen gedaan:
1. Ideeën opgebracht bij mijn teamleden
    1. Geolocation API voor als gebruiker onderweg is naar een evenement
    2. Google maps api voor het genereren van een route voor de gebruiker als zij onderweg zijn
    3. Openweather api voor het genereren van een weather forecast
2. Het registreren en inloggen gemaakt en geoptimaliseerd.
    1. De gebruiker moet kunnen registreren en duidelijke errors krijgen.
    2. De input moet worden gevalideerd zodat dat niet fout kan gaan.
3. Het opzetten van de user Requirement List heb ik samen met Tessa gedaan. Hiermee hebben we duidelijk in kaart gebracht wat de gebruiker moet kunnen op de website. Dit hebben we onderverdeeld in de volgende delen:
    1. The user
    2. Design
    3. Context
    4. Technical aspect
4. Hieruit heb ik samen met Tessa een Moscow opgesteld en zelf vormgegeven voor een duidelijke lijst van verrijzen.
    1. Samen met het team ben ik begonnen met het maken van de sitemap, hierbij heb ik mijn ideeën gedeeld over hoe die in elkaar had kunnen zitten. 

Dit zijn 3 API’s die de front-enders zou kunnen kunnen toepassen op de client-side.

Hierbij heb ik ze de volgende bronnen laten zien:
1. https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API
2. https://developers.google.com/maps/documentation
3. https://openweathermap.org/api

Ookal was dit kort en vluchtig heb ik ze laten zien dat verschillende fetches mogelijk waren die zij ook op de front-end kunnen uitvoeren.

3. De concepten:
    1. Geolocation API: Zodra een gebruiker heeft aangegeven dat hij/zij naar een evenement toe wilt mag je ervanuit gaan dat de gebruiker ook heen gaat. Dus als de datum van het evenement hetzelfde is als de datum van de dag kan je een andere pagina laden met daarop data als: 
        1. De route / knop naar google maps 
        2. De start-tijd van het evenement
        3. Informatie over het evenement
        4. Veel plezier wensen
        5. De weersvoorspelling
    2. Over het algemeen kan op de detailpagina de openweather API worden aangeroepen om het weer van die dag te laten zien als de datum binnen een x aantal dagen is.
    3. Ze kunnen de route genereren via de google maps API, dan heb ik begrepen dat dat best lastig kan zijn dus heb ik ze verteld dat je dit ook kan doen door middel van het dynamisch aanvullen van een google maps URL. 

## setup account

Ik ben verder gegaan met de techniek achter het opzetten van een account. hiervoor heb ik `controllers/userController.js` aangevuld.

```js
const newUser = new User({
            email: req.body.email,
            name: req.body.name,
            password: hash,
            completedWelcome: false,
            currentStep: 0
        })
```

Het gaat hier om completedWelcome en currentStep.

### bug

Ik kwam erachter dat /favicon vaak een aparte request is en hierdoor kreeg ik errors en dubbele resultaten. dit heb ik opgelost door in mijn middleWare een if statement toe te voegen die kijkt naar het pad en die te excluden.

```js
import User from '../models/userModel.js'

export default async function fetchUserData(req, res, next){
    if(req.session.userId && req.originalUrl !== '/favicon.ico'){
        console.log("fetchUserData middleware triggered for:", req.originalUrl); 
        try{
            const user = await User.findById(req.session.userId)
            res.locals.user = {
                id: user._id,
                name: user.name,
                email: user.email,
                introduction: user.completedWelcome,
                currentStep: user.currentStep
            }

            if(!user.introduction){
                console.log('introduction not completed yet')
                if(req.originalUrl !== '/Welcome'){
                    return res.redirect('/Welcome')
                }
            }
        }
```

Verder zoals je ziet kijk ik of de gebruiker de introductie al heeft afgerond, als dat niet zo is word de gebruiker naar /welcome gestuurd.

Eerder had ik `models/welcomeModel.js` gemaakt. Deze heb ik aangevuld met extra data.

```js
import mongoose from 'mongoose'

const welcomeSchema = new mongoose.Schema({
    completedWelcome:{
        type: Boolean,
        default: false
    },
    currentStep:{
        type: Number,
        default: 0
    },
    date: {
        type: Date,
        default: Date.now
    }
}, {
    timestamps: true
})
```

Verder heb ik `views/pages/welcome.ejs` gemaakt die die alle vragen bevat.

```js
<section>
  <% if (user.currentStep === 0) { %>
    <h1>We want to get to know you!</h1>
    <p>Lorem, ipsum dolor sit amet consectetur adipisicing elit. Magnam cumque quaerat similique voluptate vero totam sit rerum alias? Labore dolores natus quo, dolorum exercitationem dicta.</p>
    <form action="/Welcome" method="post">
        <button type="submit">Set up your account</button>
    <% } %>
  <% if (user.currentStep === 1) { %>
    <h1>Welcome <%= user.name %></h1>
    <form action="/Welcome" method="post">
        <fieldset>
            <label for="age">Hi, my name is <span><% user.name %></span>, I'm </label>
            <input type="number" id="age" name="age">
            <label for="age">years old.</label>
        </fieldset>
        <fieldset>
            <label for="country">I live in</label>
            <input type="text" id="country" name="country">
            <label for="language">and I speak</label>
            <input type="text" id="language" name="language">
        </fieldset>
        <button type="submit">Next</button>
    </form>
    <% } %>
  <% if (user.currentStep === 2) { %>  //....
```

## sessie

Ik ben verder gegaan met sessies.

Ik heb de fetchUser functionaliteit uitgeschakeld voor de logout pagina.

`middlewares/fetchUserData.js`

```js
export default async function fetchUserData(req, res, next){
    if(req.session.userId && req.originalUrl !== '/favicon.ico' && req.originalUrl !== '/logout'){
```

Verder moesten er pagina's komen waar je niet naartoe kon als je niet was ingelogd dus ben ik daarmee aan de slag gegaan.

`middlewares/isAuthenticated.js`

```js
export default async function isAuthenticated(req,res,next){
    console.log('[isAuthenticated] userID ' + req.session.userId)
    if(req.session.userId){
        return next()
    } else{
        return res.redirect("/")
    }
  }
```

## bug 2

Ookal had een gebruiker de introductie op true kreeg de gebruiker nog steeds het formulier te zien. Dat heb ik opgelost door in `middlewares/fetchUserData.js` de if statement aan te passen

```js
//van
if(!user.introduction){
//naar
if(user.introduction == false){
```

## teamoverleg
We hadden een teamoverleg en mijn team vond het wat verwarrend dat de statische pagina's niet in static stonden maar in public. Dit is iets waarvan ik vond dat we het gewoon zo moesten laten omdat het geen extra problemen kan veroorzaken maar hun wouden hoe dan ook niet dat het public werd omdat het in de lessen overal static is.

## user object
Om voor de front-end het user object te kunnen gebruiken heb ik deze gekoppeld aan res.locals.user

## optimalisatie

Ik heb `views/pages/welcome.ejs` kleiner gemaakt door alle stappen op te delen in kleinere bestandjes.

```ejs
<section>
    <%- include(`../partials/welcomeForm/formStep${user.currentStep}`) %>
  </section>
```

![alt text](image-2.png)


## teamoverleg 2
Ik kreeg commentaar op 2 dingen van wat ik tot nu toe heb gemaakt van mijn team. Ze waren het niet eens met de router waar ik al meerdere iteraties over heb gedaan en wouden het terug naar de basis dat we tijdens de les kregen. Verder wouden zij het welcomeform in één bestand hebben omdat zij dit te verwarrend vonden. Hier hebben we over gesproken en hieruit bleek dat er angst was op hoe ze dingen toe moesten passen. Ik heb ze gerust gesteld dat ik ze hierbij zou helpen mochten niet uit mijn code komen. Dit omdat het laten werken van het formulier aan mij was.

# Week 4

## welcomeHandler

Ik heb een handler voor dit formulier geschreven waardoor gebruikers heen en weer kunnen naar de vorige en volgende stap binnenin het formulier.

`controllers/welcomeHandler.js`

```js
import User from '../models/userModel.js';

export const welcomeHandler = async (req, res) => {
    console.log('welcomeHandler')
    try{
        const user = await User.findById(req.session.userId)

        let currentStep = user.currentStep
        switch(currentStep){
            case 0:
                console.log('step 0')
                currentStep++
                break
            case 1:
                currentStep++
                user.age = req.body.age
                user.country = req.body.country
                user.language = req.body.language
                break
            case 2:
                currentStep++
                user.activeTime = req.body.activeTime
                user.social = req.body.social
                break
            case 3:
                currentStep++
                user.wantToDiscover = req.body.wantToDiscover
                user.spendingTimePreferences = req.body.spendingTimePreferences
                break
            case 4:
                currentStep++
                user.preferredArtForm = req.body.artStyle
                break
            case 5:
                currentStep++
                user.musicStyle = req.body.musicStyle
                break
            case 6:
                currentStep++
                user.completedWelcome = true
                user.emotion = req.body.emotion
                break
        }
        user.currentStep = currentStep
        await user.save()
        res.redirect('/')
    }
    catch(error){
        console.log('error', error)
    }
}
```

Deze data moet natuurlijk ook in de database terecht komen.
Hiervoor heb ik de data aangevuld in de middleware
![alt text](image-3.png)

Het usermodel heb ik daarvoor ook moeten aanvullen.

![alt text](image-4.png)

## small changes
- Ik heb async en await toegevoegd aan de router
- welcomeHandler toegevoegd aan router in de functions array

## leermoment
Abby kwam er niet uit met haar 'ticker' en ik merkte dat ze hier hulp mee nodig had. Alhoewel ze dit niet helemaal wou accepteren had ik aangegeven dat haar HTML structuur niet semantisch is. Zij zei dat dit te veel werk was om aan te passen en ze zat met nog wat meer...

Samen met Ivo heb ik een gesprek over Semantiek gehad en daaruit bleek dat zij dingen anders aangeleerd heeft gekregen maar ik kreeg uiteindelijk wel gelijk. Ik heb de data aangepast zodat het op zn minst semantisch correct is.

![alt text](image-5.png)

Even later ben ik hier verder mee gegaan omdat ik de HTML structuur eigenlijk helemaal niet vond kloppen.
![alt text](image-6.png) aangezien de 'dots' mij decoratie leken heb ik ze weg gehaald.

```css
* ////////////////////////////////// */
/* //////  jeffrey's 'ticker' /////// */
/* ////////////////////////////////// */

.sponsors {
    overflow: hidden;
}

.sponsors img {
    height: 70%;
}

.sponsors a, .sponsors a svg, .sponsors a {
    height: 3em;
    display: flex;
    align-items: center;
}

.sponsors h3 {
    font-size: 2em;
    padding: .4em;
    border: 1px solid black;
    border-radius: 1em;
    width: max-content;
}

.sponsors .unset h3 {
    border: none;
    font-size: 2.5em;
}

.sponsors > li{
    border-top:0.1rem var(--black) solid;
}

.sponsors li {
    display: flex;
}

.sponsors > li:last-of-type {
    border-bottom: 0.1rem var(--black) solid;
}

.sponsors li ul {
    display: flex;
    align-items: center;
    justify-content: start;
    gap: 1em;
    height: 6em;
    animation: scroll 20s linear infinite;
}

.sponsors li:hover ul {
    animation-play-state: paused;
}

.sponsors ul li::before {
    content: '';
    height: .6em;
    width: .6em;
    border-radius: 50%;
    background: var(--black);
    place-self: center;
    margin-right: 1.5em;
    margin-left: .5em;
}

.sponsors li:nth-of-type(even) ul li::before {
    content: url(../images/arrow.svg);
    background: unset;
    height: unset;
    width: unset;
}
.sponsors li:nth-of-type(even) ul li:first-of-type::before {
    content: '';
    background: unset;
    height: unset;
    width: unset;
}

@keyframes scroll {
    from {
        transform: translateX(0);
    }
    to {
        transform: translateX(-100%);
    }
}
```

Aangezien de svg's in de HTML allemaal te lang zijn zal ik alleen de structuur van de HTML delen.

```ejs
<h2 class="hidden">our sponsors</h2>
<ul class="sponsors">
    <li>
        <ul>
            <li>
                <a> <!-- item 1 --> </a>
                <a> <!-- item 2 --> </a>
                <a> <!-- item 3 --> </a>
                <a> <!-- item 4 --> </a>
            </li>
        </ul>
        <ul aria-label="hidden">
            <li> // ....
```

![alt text](image-7.png)

Echter werd dit niet in harte afgenomen. Sterker nog, Abby vond het niet leuk en heeft haar versie weer terug gezet.

### Mijn gedachtengang
Het was goed bedoeld om haar te helpen met iets waar zij al een hele lange tijd mee bezig was en wat duidelijk niet wou lukken. Daarom pakte ik het op voor haar zodat zij zich kon focussen op andere dingen. Echter zag zij dit als het weg gooien van haar harde werk. 

Ik heb hieruit gehaald dat ik dit soort dingen voortaan pas ga doen nadat ik schriftelijk toestemming heb. ongeacht of ze me hier verbaal toestemming voor geven ja of nee. Tijdens de les had ik namelijk toestemming om het een en andere te veranderen maar het compleet omgooien mocht blijkbaar niet.

## extra pagina

Ik heb de profielpagina alvast aangemaakt in `views/pages/profile.ejs`

Deze heb ik ook alvast toegevoegd aan mijn router.

`routes/routes.js`

```js
'/profile': { view: 'pages/profile', title: 'Profile', scripts: [], functions: [], errors: [], requiresAuth: true },
```

## small overig
- Ik kon op het welkomstformulier niet terug, de knop was wel gemaakt maar het werkte nog niet. Dat heb ik nu gefixt door in `controllers/welcomeHandler.js` 

```js
        if(req.body.action === 'back'){
            console.log('back JAAA')
            currentStep--
            user.currentStep = currentStep
            await user.save()
            return res.redirect('/welcome')
        }
```

toe te passen. Ik kijk of de waarde van de knop back is, zoja, dan doe ik een stap terug en zet ik de stap goed in de Database.

## fetchen 

Wij hadden gekozen voor de EventBrite API, deze was echter enorm lastig, wij gingen uit van oude documentatie waarin de /search endpoint nog werkte. Helaas is deze al heel lang uitgeschakeld en hier zijn we best laat achter gekomen.

Alle fetches die wij deden gaven ons 404 errors en permission denied errors. 

ik heb `api/fetchEventbride.js` aangemaakt.

en toegevoegd aan mijn route 

```js
import fetchApi from '../api/fetchEventbride.js'  
// ...
'/': { view: 'pages/index', title: 'Home of techGirlsss', layouts: 'default.ejs', scripts: ['script', 'test'], functions: [fetchApi], errors: [] },
```

Om te beginnen met het fetchen.

Echter lukte het een hele tijd niet omdat ik de import verkeerd aanriep.

Dit heb ik veranderd naar

```js 
import { fetchApi } from '../api/fetchEventbride.js'
```

Waardoor ik wel de functie kon aanroepen.

Hiermee ben ik aan de slag gegaan

```js
const organizers = [79704743823,74657367793,17298246000,18281033692,70651461373,76491990883,34136996893,42124400053,50530745423,52668656773,70367608213,77464058053,19198479168,19777351104,30259463840,30337016938,32296321733,50741540733,59156113293,59668394333]
const places = { 'Amsterdam': '101751893', 'Zaandam': '101751901'}
export async function fetchApi(req, res, next){
    const organizersString = organizers.join('%2C')
    const url = `https://www.eventbrite.com/api/v3/organizers/?ids=${organizersString}&expand.order=event&expand.event=organizer,venue&expand.organizer=follow_status&expand.venue=organizer`
    try{
        const response = await fetch(url, {
            headers: {
                'Authorization': `Bearer ${process.env.eventBriteKey}` 
            },
            search:{
                place:{
                    geo_point:{
                        lat: 52.3555584,
                        lon: 4.905768,
                        radius: 100
                    }
                }
            },
        })
        if (!response.ok) {
                // Log de volledige URL en response voor debuggen
                console.error("Fetch error:", url);
                console.error(await response.text()); 

                throw new Error(`HTTP error! status: ${response.status} ${response.statusText}`);
              }
            const data = await response.json()
            // console.log('test' + data.organizers[0].description)
            req.apiData = data; // store the data in the request object
            console.log('apiData:', req.apiData.organizers[0])
            next()
    }catch(error){
        console.error("Fetch error:", error);
        throw error;
    }
}
```

Zoals je ziet heb ik de URL geprobeerd te expanden met extra data. Echter kregen we geen evenementen uit deze fetch. we dachten van wel maar dit was blijkbaar alleen informatie over de organizers (dat ook weer anders is dan een organization).

Het fetchen van een specifieke event is mij gelukt door middel van het ID te gebruiken van een evenement.

`api/fetchEventbride.js` 

```js
export async function fetchSpecificEvent (req, res, next){
    const {id} = req.params
    console.log(id)
    const url = eventURL + id
    try {
        const response = await fetch(url, payload)
        if (!response.ok) {
            console.error("Fetch error:", url)
            console.error(await response.text())
            throw new Error(
              `HTTP error! status: ${response.status} ${response.statusText}`
            )
          }
        const data = await response.json()
        req.specificEvent = data
        console.log("eventData:", req.specificEvent)
        next()
    } catch (error) {
        console.log(error)
    }
}
```

![alt text](image-9.png)

Dit stelde mij in staat om op basis van mijn URL/ req.params (het id) te kunnen fetchen op de pagina die een ID heeft in de url.

Het fetchen van een specifiek event heb ik even later weten uit te breiden door middel van een tweede fetch. De prijzen konden namelijk niet worden ge-expand dmv de URL dus moest ik een 2e fetch uitvoeren en deze data doorsturen.

```js
export async function fetchSpecificEvent(req, res, next) {
  const { id } = req.params
  console.log(id)
  const url = eventURL + id
  try {
    const response = await fetch(url, payload)
    if (!response.ok) {
      console.error("Fetch error:", url)
      console.error(await response.text())
      throw new Error(
        `HTTP error! status: ${response.status} ${response.statusText}`
      );
    }
    const data = await response.json()
    const ticketClasses = await fetchTicketClasses(req, id)
    // const description = await fetchFullEventDescription(req, id)
    data.ticket_classes = ticketClasses
    req.specificEvent = data
    req.specificEvent.price = ticketClasses
    req.specificEvent.description = description
    next()
  } catch (error) {
    console.log(error)
    next()
  }
}
```

```js
export async function fetchTicketClasses(req, eventId) {
  // voor de prijs van de tickets
  const url = `https://www.eventbriteapi.com/v3/events/${eventId}/ticket_classes/`
  try {
    payload.headers = {
      Authorization: `Bearer ${process.env.privateToken}`,
    };
    const response = await fetch(url, payload)
    if (!response.ok) {
      console.error("Fetch error:", url)
      console.error(await response.text())
      throw new Error(
        `HTTP error! status: ${response.status} ${response.statusText}`
      );
    }
    const data = await response.json();
    //   console.log(data.ticket_classes[0].cost)
    req.price = data.ticket_classes
    return data.ticket_classes
  } catch (error) {
    console.error("Fetch error:", error)
    throw error
  }
}
```

Aan elke route voeg ik data toe. Als dit niet bestaat krijg je geen errors want leeg + leeg is leeg.

```js
res.render(route.view, {...route, 
    specificEvent: JSON.stringify(req.specificEvent), 
    popularEvents: JSON.stringify(req.popularEvents),
    apiData: JSON.stringify(req.apiData),}
                )               
```

al heb ik dit snel veranderd naar

```js
res.render(route.view, {...route, 
    specificEvent: req.specificEvent, 
    popularEvents: req.popularEvents,
    apiData: req.apiData,}
)       
```

omdat ik het als een object wil houden en niet omgezet.

## toevoegen van de data aan de view
Als test heb ik op één van de views de data van het event toegepast
![alt text](image-10.png)

Dit werkte direct.

Dit heb ik met andere fetches ook op andere pagina's gedaan. Hiermee konden de front-enders zien dat ze de data konden gebruiken.

![alt text](image-11.png)

Om de locatie van het evenement op te kunnen halen moest ik nog een fetch doen die de 'venue' fetchde, dat is blijkbaar een event locatie.

![alt text](image-12.png)

Niet ieder evenement heeft echter een venue omdat ze soms offline zijn. Om errors te voorkomen heb ik een if statement toegevoegd.

```js
if(data.venue_id){
    const vanue = await fetchVanueForLocation(req, data.venue_id)
    req.vanue = vanue
}
```

## Eureka zoekfunctionaliteit

Alhoewel de search endpoint van eventBrite is uitgeschakeld kwam ik erachter dat hun naar een andere endpoint fetchen bij het automatisch aanvullen van data.

![alt text](image-13.png)

Hiervoor heb ik in mijn netwerktab moeten kijken om erachter te komen hoe dit werkte.

Gelukkig geeft deze endpoint mij 5 directe resultaten bij elke search! dit is helaas zonder paginatie bleek uiteindelijk maar ik heb dit alsnog heel goed toe kunnen passen.

Zeker omdat de andere zoek functionaliteit niet kan werken.

```js
export async function autoCompleteSearch(req, res) {
  const q = req.body.query
  const url = `https://www.eventbrite.com/api/v3/destination/search/autocomplete/?&q=${q}&completion_types=event,query&expand.destination_event=primary_venue,image&place_id=${places.Amsterdam}`

  try {
    const response = await fetch(url)
    if (!response.ok) {
      console.error("Fetch error:", url)
      console.error(await response.text())
      throw new Error(
        `HTTP error! status: ${response.status} ${response.statusText}`
      );
    }
    const data = await response.json()
    req.autoComplete = data
    // refresh page but with the data in the body
  } catch (error) {
    return console.log(error)
  }
  return res.render('pages/search', { title: 'Search', scripts: [], autoComplete: req.autoComplete, givenQuery: q})
}
```

Aangezien de front-enders geen tijd hadden voor een extra pagina heb ik dat op mezelf genomen om te maken.

```ejs
<section class="basic">
    <h1>Find an event that suits you!</h1>
    <form action="/search" method="post">
        <label for="query">Search for events</label>
        <input type="text" id="query" name="query" value="">
        <button type="submit">search</button>
    </form>
</section>
<% if(givenQuery) {%>
<section class="basic">
    <h2>Results for <%= givenQuery %></h2>
        <% if(autoComplete) { console.log(autoComplete) %>
            <ul>
                <% autoComplete.event.forEach(function(event) { %>
                    <li>
                        <a href="/events/<%= event.id %>">
                            <img src="<%= event.image.url %>" alt="<%= event.name %>">
                            <h3><%= event.name %></h3>
                            <p><%= event.description %></p>
                            <p><%= event.start_date %></p>
                            <p><%= event.summary %></p>
                            <ul class="tags">
                                <% event.tags.forEach(function(tags) { %>
                                    <li><%= tags.display_name %></li>
                                <% }) %>
                            </ul>
                        </a>
                    </li>
                <% }) %>
            </ul>
        <% } %>
</section>
<% } %>
```

```css
.basic {
    padding: var(--margin-sides-small);
    text-align: center;
    text-align: -webkit-center;
    display: flex;
    flex-direction: row;
    align-items: center;
    flex-wrap: wrap;
    justify-content: center;
    gap: 1em;
    max-width: 70em;
    margin: 0 auto;
}

.basic img {
    max-width: 100%;
}

.results {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 1em;
}

.results a {
    display: flex;
    flex-wrap: wrap;
    gap: 1em;
    height: 100%;
    align-content: flex-start;
    justify-content: center;
    align-items: center;
    position: relative;
}

.summary {
    height: 7em;
    overflow: hidden;
}

.results a h3{
    width: 100%;
    height:4em;
}

.results > li {
    border-radius: 1em;
    overflow: hidden;
    padding: 1em;
    flex: 1 1 20em;
    background: var(--peachLight);
    transition: .5s;
}

.results > li img {
    width: 100%;
    height: 14em;
    object-fit: cover;
    border-radius: .5em;
}

.tags {
    display: flex;
    gap: .5em;
    flex-wrap: wrap;
    position: relative;
}

.tags li {
    background: var(--peach);
    padding: .5em;
    flex: 1 1 26%;
    display: flex;
    align-self: stretch;
    align-items: center;
    justify-content: center;
    border-radius: .3em;
}

.basic form {
    width: 100%;
    display: flex;
    flex-wrap: wrap;
    gap: 1em;
    justify-content: center;
}

.basic form label{
    display:none;
}

.basic form input {
    padding: 1em;
    border: none;
    background: var(--peachLight);
    border-radius: 12em;
    flex: 1 1 15em;
}

.basic form button{
    height: 3em;
    flex: 0 1 9em;
    transition: .5s;
}

.basic button, .basic a {
    cursor: pointer;
}

.results > li:hover {
    background: var(--peach);
    transform: scale(1.02);
}

.results > li:hover .tags li{
    background: #fae0d7;
}
```
![alt text](image-14.png)
![alt text](image-15.png)

## aanbevolen evenement logica
Abby kwam met een goed idee om ID's van evenementen te koppelen om ons concept alsnog weer te geven. Die logica heb ik in op de laatste dag moeten bedenken.

Ik heb de welcomeHandler compleet moeten uitbreiden om zo ID's te kunnen schrijven die we later kunnen uitlezen.

`welcomeHandler.js`

```js
import User from '../models/userModel.js'

const choiceToIdMapping = {
    'Night': ['906748518227', '901535917197'],
    'Morning': ['920869985917'],
    "Extravert": ['897275724847'],
    'NewExperiences': ['906787765617', '852932272387'],
    'ProfessionalGrowth': ['743010011947', '911969133227', '922738394377'],
    'UnleashCreativity': ['918895269487', '913980017837'],
    'Inspiration': ['910372377287'],
    'GameArt': ['907428301477'],
    'LikeMindedPeople': ['823564683137'],
}

export const welcomeHandler = async (req, res) => {
    console.log('welcomeHandler')
    try{
        const user = await User.findById(req.session.userId)
        let currentStep = user.currentStep
        if(req.body.action === 'back'){
            currentStep--
            user.currentStep = currentStep
            await user.save()
            return res.redirect('/welcome')
        }
        switch(currentStep){
            case 0:
                console.log('step 0')
                currentStep++
                break
            case 1:
                currentStep++
                console.log(user)
                user.age = req.body.age
                user.country = req.body.country
                user.language = req.body.language
                break
            case 2:
                currentStep++
                console.log(user)
                user.activeTime = req.body.activeTime
                user.social = req.body.social
                user.advertise = [...new Set([...user.advertise, ...(choiceToIdMapping[user.activeTime] || []), ...(choiceToIdMapping[user.social] || [])])] // remove duplicates from array and add new values to array by spreading them out and using Set to remove duplicates
                break
            case 3:
                currentStep++
                console.log(user)
                user.wantToDiscover = req.body.wantToDiscover.split(',').map(choice => choice.charAt(0).toUpperCase() + choice.slice(1))
                user.spendingTimePreferences = req.body.spendingTimePreferences.split(',')
                user.advertise = [...new Set([...user.advertise, ...user.wantToDiscover.flatMap(choice => choiceToIdMapping[choice] || []), ...user.spendingTimePreferences.flatMap(choice => choiceToIdMapping[choice] || [])])]
                break
            case 4:
                currentStep++
                user.preferredArtForm = req.body.artStyle
                user.advertise = [...new Set([...user.advertise, ...user.preferredArtForm.flatMap(choice => choiceToIdMapping[choice] || []), ...user.preferredArtForm.flatMap(choice => choiceToIdMapping[choice] || [])])]
                break
            case 5:
                currentStep++
                user.musicStyle = req.body.musicStyle
                user.advertise = [...new Set([...user.advertise, ...user.musicStyle.flatMap(choice => choiceToIdMapping[choice] || []), ...user.musicStyle.flatMap(choice => choiceToIdMapping[choice] || [])])]
                break
            case 6:
                currentStep++
                user.completedWelcome = true
                user.emotion = req.body.emotion
                user.advertise = [...new Set([...user.advertise, ...user.emotion.flatMap(choice => choiceToIdMapping[choice] || []), ...user.emotion.flatMap(choice => choiceToIdMapping[choice] || [])])]
                break
        }
        user.currentStep = currentStep
        await user.save()
        res.redirect('/')
    }
    catch(error){
        console.log('error', error)
    }
}
```

Vervolgends gebruik ik de data die in de database word opgeslagen om voor elk van deze id's een fetch uit te voeren.

```js
export async function multipleFetchSpecificEvent(req, res, next) {
  if (!res.locals.user) {
    return next()
  } else {
    console.log(res.locals.user.advertise)
    const userAdvertise = res.locals.user.advertise
    try {
      const fetches = userAdvertise.map(async(id) => {
        const url = `https://www.eventbriteapi.com/v3/events/${id}?expand=organizer,venue`
        return fetch(url, payload).then((response) => response.json())
      })

      const data = await Promise.all(fetches)
      req.multipleSpecificEvent = data
      console.log("multipleSpecificEvent:", req.multipleSpecificEvent)
      next()
    } catch (error) {
      console.log(error)
      next()
    }
  }
}
```

Dit heb ik toegepast op `recommended.ejs`
```ejs
<section class="recommended">
    <h2>Recommended for you</h2>
    <ul class="detailCard">
        <% if(user) { %>
            <% multipleSpecificEvent.forEach(function(event) { %>
                <li>
                    <a href="/events/<%= event.id %>">
                        <img src="<%= event.logo.url %>" alt="<%= event.name %>">
                        <h3><%= event.name.text %></h3>
                        <p><%= event.description.text %></p>
                    </a>
                </li>
            <% }); %>
        <% } %>
    </ul>
</section>
```

![alt text](image-16.png)

## tussentijd
- Tessa had voor het stylen van de welcome forms de routes aangepast. Dit heb ik terug gezet.

![alt text](image-8.png)

- Verder heb ik de regex in de validator zo aangepast dat de gebruiker een combinatie moet hebben van één hoofdletter, éen cijfer, één speciaal teken en minimaal een lengte van 6.
```js
rules.password += '|regex:^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d)(?=.*[^a-zA-Z0-9]).+$'}
```

- Ik heb de login en registreer acties weer goed gezet op de juiste pagina's. iemand had deze omgedraaid.

