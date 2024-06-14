# Competentieverslag

Naam: Jeffrey Ullers

School: Communicatie & Multimedia College

Leerjaar: 2023-2024

Leerlingennummer: 500801238

Vak: Project Tech
## week 1

In de eerste week heb ik me vooral geconcentreerd op het begrijpen van de kern van ons project en het vertalen van de gebruikersbehoeften naar een concreet concept. Ik heb actief deelgenomen aan de brainstorm sessies en mijn inzichten gedeeld over persoonlijke voorkeuren en profieleigenschappen.

Een belangrijk onderdeel van mijn werk was het onderzoeken van dating apps als inspiratiebron voor ons matchingsysteem. Ik heb een mindmap gemaakt om onze ideeën te visualiseren en de gebruikersdoelen duidelijk te definiëren.

![alt text](image-17.png)

Op technisch vlak heb ik een solide basis gelegd voor onze webapplicatie. Ik heb de basis website structuur opgezet met Express en EJS, en ervoor gezorgd dat er een duidelijke scheiding was tussen de verschillende componenten zoals headers, footers en pagina-specifieke content. Ook heb ik de nodige routes ingesteld en een 404-handler geïmplementeerd voor een betere gebruikerservaring. Hiervoor heb ik ook onderzoek gedaan en bronnen gedocumenteerd in mijn wiki.


`app.js`

```js
import express from 'express'
import dotenv from 'dotenv'
dotenv.config();

const app = express()
const port = process.env.port

app.set('view engine', 'ejs')
app.use(express.static('static'))

```

`404handler.ejs`

```js
export default function(req, res, err) {
    res.render('pages/404', { title: '404', scripts: null, title: '404'});
};
```

#### geraadpleedge bronnen 

- [Express ejs layouts](https://colinmackay.scot/tag/express-ejs-layouts/)
- [Express ejs layouts](https://github.com/soarez/express-ejs-layouts)
- [Express ejs partials & views](https://www.digitalocean.com/community/tutorials/how-to-use-ejs-to-template-your-node-application#step-3-adding-the-ejs-partials-to-views)
- [Express best practices file structure](https://srobbin01.medium.com/node-express-js-project-structure-best-practice-starter-kit-2292364625d3)
- [MongoDB & Mongoose](https://blog.appsignal.com/2023/08/09/how-to-use-mongodb-and-mongoose-for-nodejs.html)
- [MongoDB & Mongoose](https://mongoosejs.com/docs/guide.html)
- [Mongoose user registration](https://soufiane-oucherrou.medium.com/user-registration-with-mongoose-models-81f80d9933b0)
- [ExpressJS tips & Tricks](https://medium.com/@arulvalananto/5-advanced-nodejs-techniques-6ac0b7b024a8)

Om de code overzichtelijk en goed onderhoudbaar te houden, heb ik layout- en routerfunctionaliteit toegevoegd. Dit maakt het makkelijker om de website in de toekomst uit te breiden en aan te passen.

```js
import { registerUser, loginUser, logoutUser } from '../controllers/userController.js'
import { errorReporter } from '../controllers/formErrorHandler.js'
import { welcomeHandler } from '../controllers/welcomeHandler.js'
import { popularEventOrganizers, fetchSpecificEvent, autoCompleteSearch, multipleFetchSpecificEvent } from '../api/fetchEventbride.js'

export const routes = {
    '/': { view: 'pages/index', title: 'Home of techGirlsss', layouts: 'default.ejs', scripts: ['script', 'test'], fetches:[popularEventOrganizers], functions: [], errors: [] },
    '/login': { view: 'pages/login', title: 'Login', scripts: [], functions: [loginUser, errorReporter], fetches: [], errors: [] },
    '/register': { view: 'pages/register', title: 'Register', scripts: [], functions: [registerUser, errorReporter], fetches: [], errors: [] },
    '/about': { view: 'pages/about', title: 'About', scripts: [], functions: [], errors: [], fetches: [] },
    '/faq': { view: 'pages/faq', title: 'FAQ', scripts: ['pedro'], functions: [], errors: [], fetches: [] },
    '/search': { view: 'pages/search', title: 'Search', scripts: [], functions: [autoCompleteSearch], errors: [], fetches:[], givenQuery: ''},
    '/logout': { title: 'Logout', scripts: [], functions: [logoutUser], errors: [], onlyPost: true, fetches: [] },
    '/welcome': { view: 'pages/welcome', title: 'Introduction', scripts: [], functions: [welcomeHandler], errors: [], requiresAuth: true, fetches: [] },
    '/profile': { view: 'pages/profile', title: 'Profile', scripts: [], functions: [], errors: [], requiresAuth: true, fetches: [] },
    '/events': { view: 'pages/eventsWorkshops', title: 'Events & workshops', scripts: [], functions: [], errors: [], apiData: [], fetches: [] },
    '/events/:id': { view: 'pages/detailEvent', title: 'Event', scripts: [], functions: [], errors: [], fetches: [fetchSpecificEvent, multipleFetchSpecificEvent] },
}
```

`getRoutes.js`

```js
import {routes} from './routes.js'
import xssMiddleware from '../middlewares/xssMiddleware.js'
import isAuthenticated from '../middlewares/isAuthenticated.js'

export default function (app) {
    for (const [path, route] of Object.entries(routes)) {
        const middlewares = [xssMiddleware]
        if (route.requiresAuth) {
            middlewares.push(isAuthenticated)
        }
        if (!route.onlyPost) {
            app.get(path, middlewares, ...route.fetches, (req, res) => { 
                res.render(route.view, {...route, 
                    specificEvent: req.specificEvent, 
                    popularEvents: req.popularEvents,
                    popularEventOrganizers: req.popularEventOrganizers,
                    multipleSpecificEvent: req.multipleSpecificEvent,
                    apiData: req.apiData,}
                )                
            })
        }
    }
}

```

`postRoutes.js`

```js
import {routes} from './routes.js'
import xssMiddleware from '../middlewares/xssMiddleware.js'

export default function(app){
    for (const [path, route] of Object.entries(routes)) {
        app.post(path, xssMiddleware, async (req, res) => {
            route.functions.forEach(async func => await func(req, res))
        })
    }
}
```

Daarnaast heb ik een databaseconnectie opgezet met MongoDB, zodat we de gegevens van onze gebruikers veilig kunnen opslaan en ophalen. Ik heb ook nagedacht over hoe we scripts op een efficiënte manier kunnen inladen op specifieke pagina's, wat later in het project van pas zal komen.

`db.js`

```js
import mongoose from "mongoose"

mongoose.set("strictQuery", false);
// https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/mongoose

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
        // console.log(`Database connected: ${url}`)
    })

    try {
        await mongoose.connect(url);
        // console.log(mongoose.connection)
    } catch (err) {
        console.log(`Error connecting to the database: ${err}`);
    }
}
```

Om mijn teamgenoten te ondersteunen, heb ik een codevoorbeeld gemaakt voor het fetchen van data via een API. Dit voorbeeld kan als referentie dienen voor toekomstige implementaties.

### Competenties week 1

- A. Oriënteren en begrijpen: Ik heb technische problemen opgelost, zoals het omgaan met promises bij de MongoDB-connectie, en heb mijn keuzes onderbouwd. Ik heb ook onderzoek gedaan naar best practices voor Express en EJS, wat blijkt uit de bronnen die ik heb geraadpleegd.
- B. Verbeelden en conceptualiseren: Ik heb actief bijgedragen aan het concept van het project door middel van brainstormsessies en het opstellen van een mindmap.
- C. Prototypen en uitwerken: Ik heb een functioneel prototype van de website opgezet met behulp van Express, EJS en basis HTML/CSS. Ik heb layouts, router functionaliteit en een 404-handler geïmplementeerd. Ik heb ook registratiefunctionaliteit toegevoegd met MongoDB en Mongoose.
- E. Samen ontwerpen: Ik heb een codevoorbeeld gemaakt voor het fetchen van data via een API om mijn teamgenoten te ondersteunen.

## Week 2

In week twee heb ik me gericht op het verbeteren van de veiligheid en functionaliteit van de registratie- en loginprocessen. Ik heb password hashing geïmplementeerd met bcrypt om de wachtwoorden van gebruikers veilig op te slaan. Daarnaast heb ik de loginfunctionaliteit toegevoegd, zodat gebruikers kunnen inloggen met hun versleutelde wachtwoord.

`encryptPassword.js`

```js
import bcrypt from 'bcrypt'

export function encryptPassword(password) {
    const saltRounds = 10

    if (!password) {
        console.log('No password provided')
        return
    }

    const hash = bcrypt.hashSync(password, saltRounds)
    return hash
}
```

`userController.js`

```js
export const loginUser = async (req, res) => {
    if(req.body.email && req.body.password) {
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
    }
}
```

Om de gebruikerservaring te verbeteren, heb ik server-side validatie toegevoegd aan de formulieren. Hierdoor krijgen gebruikers direct feedback als ze bijvoorbeeld een ongeldig e-mailadres of een te kort wachtwoord invoeren. Ik heb ook een form error handler gemaakt om de code overzichtelijker te houden en herhaling te voorkomen.

`inputValidation.js`

```js
import Validator from 'validatorjs'

const messages = {
  required: 'The :attribute field is required.',
  email: 'The :attribute field must be a valid email address.',
  min: 'The :attribute field must be at least :min characters long.',
  regex: 'The :attribute field must contain at least one uppercase letter, one number, and one special character.',
}

export function validate(data, route) {

  console.log('Data to validate:', data) 

  let rules = {
    email: 'required|email',
    password: 'required|min:6',
  }
  
  if (route.path !== '/login') {
    rules.name = 'required|min:2' 
    rules.password += '|regex:^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d)(?=.*[^a-zA-Z0-9]).+$'
    }

  const validation = new Validator(data, rules, messages)

  if (validation.fails()) {
    const errors = validation.errors.all()
    console.log(errors)
    return Object.keys(errors).map((key) => ({ field: key, msg: errors[key] }))
  }
}
```

`errorFormHandler.js`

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

`errors.ejs`

```ejs
<% if (errors.length > 0) {%>
    <ul class="errorMessage">
        <% errors.forEach(function(error) { %>
        <li><%= error.msg %></li>
        <% }) %>
    </ul>
<% } %>
```

Een belangrijke stap was het implementeren van sessies, zodat gebruikers kunnen inloggen en hun gegevens worden onthouden tijdens hun bezoek aan de website. Ik heb 2 middleware functies geschreven die waardoor er bij elke route wordt controleert of de gebruiker is ingelogd waarna het de gebruikersgegevens ophaalt uit de database.

`session.js`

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

`fetchUserData.js`

```js
import User from '../models/userModel.js'

export default async function fetchUserData(req, res, next){
    let user
    if(req.session.userId && req.originalUrl !== '/favicon.ico' && req.originalUrl !== '/logout'){
        console.log("fetchUserData middleware triggered for: ", req.originalUrl); 
        try{
            user = await User.findById(req.session.userId)
            // console.log(user)
            res.locals.user = {
                id: user._id,
                name: user.name,
                email: user.email,
                introduction: user.completedWelcome,
                currentStep: user.currentStep,
                age: user.age,
                country: user.country,
                language: user.language,
                activeTime: user.activeTime,
                social: user.social,
                wantToDiscover: user.wantToDiscover,
                spendingTimePreferences: user.spendingTimePreferences,
                preferredArtForm: user.preferredArtForm,
                musicStyle: user.musicStyle,
                emotion: user.emotion,
                advertise: user.advertise
            }
            user = res.locals.user
            // console.log(user)

            if(user.introduction === false){
                console.log('introduction not completed yet')
                if(req.originalUrl !== '/welcome'){
                    return res.redirect('/welcome')
                }
            }
        }
        catch (error){
            console.log(error)
            res.locals.user = null
            user = null
        }
    }
    else{
        res.locals.user = null
        user = null
    }
    next();
}
```

Om de veiligheid verder te verhogen, heb ik XSS-beveiliging toegevoegd met behulp van de xss library. Dit beschermt de website tegen cross-site scripting aanvallen.

`xssMiddleWare.js`

```js
import xss from 'xss'

export default function xssMiddleware(req, res, next) {
    if (req.body) {
        for (let key in req.body) {
            req.body[key] = xss(req.body[key])
        }
    }
    next()
}
```

Ik ben ook begonnen met het ontwerpen van het welkomstformulier dat nieuwe gebruikers te zien krijgen na registratie. Ik heb het userModel uitgebreid met velden om bij te houden of de gebruiker het formulier heeft ingevuld en in welke stap van het formulier ze zich bevinden.

Tot slot heb ik ESLint geïntegreerd in het project om de codekwaliteit te waarborgen en consistente coderingsstijlen af te dwingen.

### Competenties week 2

- A. Oriënteren en begrijpen: Ik heb me verdiept in de werking van bcrypt en express-session om veilige authenticatie te implementeren. Ik heb ook ESLint geïntegreerd om de codekwaliteit te verbeteren.
- C. Prototypen en uitwerken: Ik heb de registratie- en loginfunctionaliteit uitgebreid met password hashing, server-side validatie, sessies en XSS-beveiliging. Ik ben ook begonnen met het ontwerpen van het welkomstformulier.

## Week 3

In week drie heb ik me vooral gericht op het verder uitwerken van de account setup en het verbeteren van de gebruikerservaring. Ik heb de logica voor het welkomstformulier geïmplementeerd, zodat gebruikers stapsgewijs hun profiel kunnen invullen. Ik heb ook een bug opgelost waarbij de favicon.ico een extra request veroorzaakte.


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

```js
export default async function fetchUserData(req, res, next){
    if(req.session.userId && req.originalUrl !== '/favicon.ico' && req.originalUrl !== '/logout'){
```

Daarnaast heb ik de sessie-functionaliteit verder uitgebreid. Ik heb ervoor gezorgd dat gebruikers automatisch worden doorgestuurd naar het welkomstformulier als ze dit nog niet hebben ingevuld. Ik heb ook pagina's beveiligd zodat alleen ingelogde gebruikers er toegang toe hebben.

```js
if(user.introduction === false){
    console.log('introduction not completed yet')
    if(req.originalUrl !== '/welcome'){
        return res.redirect('/welcome')
    }
}
```

Een belangrijk leermoment deze week was het omgaan met feedback van mijn teamgenoten. Ze hadden een andere voorkeur voor de naamgeving van de map met statische bestanden en voor de structuur van het welkomstformulier. Ik heb naar hun feedback geluisterd en de nodige aanpassingen gedaan om het voor hun weer logisch te maken.

Op het gebied van data ophalen, ben ik begonnen met het fetchen van gegevens van de Eventbrite API. Dit bleek echter lastiger dan verwacht, omdat sommige endpoints niet meer beschikbaar waren. Ik heb uiteindelijk een manier gevonden om specifieke evenementen op te halen op basis van hun ID, en ik heb deze gegevens doorgegeven aan de views zodat de front-end developers ermee kunnen werken.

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
    }
    const data = await response.json()
    const ticketClasses = await fetchTicketClasses(req, id)
    // data.ticket_classes = ticketClasses
    req.specificEvent = data
    req.specificEvent.price = ticketClasses
    if (data.venue_id) {
      const vanue = await fetchVanueForLocation(req, data.venue_id)
      req.specificEvent.address = vanue
    }
    // const capacity = await fetchCapacity(req, id)
    // req.specificEvent.capacity = capacity
    // console.log('hoi' + req.specificEvent.capacity)
    next()
  } catch (error) {
    console.log(error)
    next()
  }
}
```

### Competenties week 3

- A. Oriënteren en begrijpen: Ik heb de werking van de Eventbrite API onderzocht en een manier gevonden om specifieke evenementen op te halen, ondanks de beperkingen van de API.
- B. Verbeelden en conceptualiseren: Ik heb actief deelgenomen aan teamoverleggen en ideeën uitgewisseld over de implementatie van de API en de structuur van het welkomstformulier.
- C. Prototypen en uitwerken: Ik heb de logica voor het welkomstformulier geïmplementeerd en ervoor gezorgd dat gebruikers stapsgewijs het formulier kunnen invullen. Ik heb ook pagina's beveiligd en de opgehaalde gegevens van de Eventbrite API doorgegeven aan de views.
- E. Samen ontwerpen: Ik heb geluisterd naar de feedback van mijn teamgenoten en de nodige aanpassingen gedaan aan de mapstructuur en de structuur van het welkomstformulier.

## Week 4

In de laatste week heb ik me gericht op het afronden van de belangrijkste functionaliteiten en. Ik heb een handler bijgewerkt voor het welkomstformulier, zodat gebruikers makkelijk door de stappen kunnen navigeren en hun gegevens kunnen opslaan. Ik heb ook de middleware aangepast om de ingevulde gegevens op te slaan in de database waarbij ook een aantal eventID's stiekem worden meegegeven.

- zie week 3 welcomeHandler.js

Daarnaast heb ik een leermoment gehad met betrekking tot semantische HTML-structuur. Ik heb een teamgenoot geholpen met het verbeteren van de structuur van haar code, maar dit werd niet helemaal positief ontvangen. Ik heb hieruit geleerd dat het belangrijk is om altijd eerst expliciete toestemming te vragen voordat ik grote wijzigingen aanbreng in de code van anderen, zelfs als ik denk dat het een verbetering is.

Ik heb ook een extra pagina aangemaakt voor het profiel van de gebruiker en deze toegevoegd aan de router. Verder heb ik kleine verbeteringen aangebracht aan de code, zoals het toevoegen van async/await aan de router en het fixen van een bug in het welkomstformulier.

Een belangrijke uitdaging deze week was het vinden van een alternatieve zoekfunctionaliteit voor de Eventbrite API, omdat de oorspronkelijke zoek-endpoint niet meer werkte. Ik heb uiteindelijk een autocomplete-endpoint gevonden die suggesties geeft op basis van de zoekopdracht van de gebruiker. Ik heb hiervoor een nieuwe pagina gemaakt en de zoekresultaten daarop weergegeven. Deze endpoiont stond niet in hun documentatie en ik neem aan dat deze eigenlijk ook niet gebruikt hoort te worden.

```js
export async function autoCompleteSearch(req, res) {
  const q = req.body.query
  const url = `https://www.eventbrite.com/api/v3/destination/search/autocomplete/?&q=${q}&completion_types=event,query&expand.destination_event=primary_venue,image&place_id=${places.Amsterdam}`

  try {
    const response = await fetch(url)
    if (!response.ok) {
      console.error("Fetch error:", url)
      console.error(await response.text())
    }
    const data = await response.json()
    req.autoComplete = data
    // refresh page but with the data in the body
  } catch (error) {
    return console.log(error)
  }
  return res.render("pages/search", {
    title: "Search",
    scripts: [],
    autoComplete: req.autoComplete,
    givenQuery: q,
  })
}
```

```ejs
<section class="basic">
    <h1>Find an event that suits you!</h1>
    <form action="/search" method="post">
        <label for="query">Search for events</label>
        <input type="text" id="query" name="query" value="">
        <button type="submit" class="primary_button">search</button>
    </form>
</section>
<% if(givenQuery) {%>
<section class="basic">
    <h2>Results for <%= givenQuery %></h2>
        <% if(autoComplete) { console.log(autoComplete) %>
            <ul class="results">
                <% autoComplete.event.forEach(function(event) { %>
                    <li>
                        <a href="/events/<%= event.id %>">
                            <img src="<%= event.image.url %>" alt="<%= event.name %>">
                            <h3><%= event.name %></h3>
                            <p class="floatingInImage"><%= event.start_date %></p>
                            <p class="summary"><%= event.summary %></p>
                            <ul class="tags">
                                <% for(let i = 0; i < Math.min(6, event.tags.length); i++) { %>
                                    <li><%= event.tags[i].display_name %></li>
                                <% } %>
                            </ul>
                        </a>
                    </li>
                <% }) %>
            </ul>
        <% } %>
</section>
<% } %>
```

Tot slot heb ik samen met mijn teamgenoten een logica bedacht om evenementen aan te bevelen aan gebruikers op basis van hun antwoorden in het welkomstformulier. Ik heb de welcomeHandler uitgebreid om de relevante evenement-ID's op te slaan in de database, en ik heb een nieuwe functie geschreven om deze evenementen op te halen en weer te geven op de aanbevolen pagina.

```js
export async function multipleFetchSpecificEvent(req, res, next) {
  // get the user from locals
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

### Competenties week 4

- A. Oriënteren en begrijpen: Ik heb de werking van de autocomplete-endpoint van Eventbrite onderzocht en een nieuwe pagina gemaakt om zoekresultaten weer te geven. Ik heb ook de logica voor het aanbevelen van evenementen geïmplementeerd op basis van gebruikersgegevens.
- B. Verbeelden en conceptualiseren: Ik heb een alternatieve zoekfunctionaliteit bedacht en geïmplementeerd, omdat de oorspronkelijke zoek-endpoint van Eventbrite niet meer werkte. Ik heb ook meegedacht over de logica voor het aanbevelen van evenementen.
- C. Prototypen en uitwerken: Ik heb de handler voor het welkomstformulier verder uitgewerkt, zodat gebruikers hun gegevens kunnen opslaan en door de stappen kunnen navigeren. Ik heb ook een nieuwe pagina gemaakt voor de zoekfunctionaliteit en de logica voor het aanbevelen van evenementen geïmplementeerd.
- E. Samen ontwerpen: Ik heb samengewerkt met mijn teamgenoten om de logica voor het aanbevelen van evenementen te bedenken en te implementeren. Ik heb ook een teamgenoot geholpen met het verbeteren van haar HTML-structuur, hoewel dit niet helemaal positief werd ontvangen.

___
Ik ben trots op wat ik heb bereikt in dit project. Ik heb veel geleerd over backend-ontwikkeling met Express, MongoDB en EJS, en ik heb waardevolle ervaring opgedaan met het werken in een team en het omgaan met feedback. Ik ben ervan overtuigd dat mijn bijdrage aan dit project waardevol is geweest en dat ik mijn competenties als backend developer heb kunnen laten zien.