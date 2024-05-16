# Voortgang 

## Voortgang week 1

Wij zijn samen gaan zitten om te brainstormen voor ons concept. Wij hadden aan het begin van het project een soort idee van een project bedacht, echter hebben wij dat bij onze eerste samenwerk sessie verder verwerkt.

![afbeelding die een mindmap toont voor het matchen](https://private-user-images.githubusercontent.com/118111104/331164889-1648b850-84fa-47d4-b777-54b5d77e3250.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTU4NjEwMzYsIm5iZiI6MTcxNTg2MDczNiwicGF0aCI6Ii8xMTgxMTExMDQvMzMxMTY0ODg5LTE2NDhiODUwLTg0ZmEtNDdkNC1iNzc3LTU0YjVkNzdlMzI1MC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwNTE2JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDUxNlQxMTU4NTZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0zMDFjZTVmOTc5MjY0NDA2MjFjN2VhN2VkODQ5OGJlNzNhN2Q0MjFlNWY2NjNjMzRiYTcxZTMzMzhkYjJhYjQyJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.unDvlQK8_3iTSDZ5OqJ115tHuPc0ud92NTMDjNqIcK0)

In de afbeelding hierboven hierboven kun je zien dat wij gebruikersdoelen hebben onderzocht wat wij konden verwerken in ons concept. Hierbij ben ik de groene kleur en is te zien dat ik mij heb gefocust op persoonlijke voorkeuren / profieleigenschappen. Hiervoor heb ik dating apps als inspiratie gebruikt omdat de essentie van matchen daarin voorkomt. 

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

Dit vond ik echter nog niet goed genoeg dus heb ik layout en router functionaliteit toegevoegd.

in app.js heb ik de volgende wijzigingen toegepast:
![Hierin zie je wijzigingen die ik in app.js heb aangebracht. Met name het toevoegen van de layout en het verplaatsen van de routes naar een ander bestand dat hieronder word laten zien](https://github.com/GekkeBoyJeff/TechGirlssss/assets/74112414/af108851-f895-42b7-8ac4-5f83e62fbee4)

mijn routes heb ik dus verplaatst naar een ander bestand. Verder heb ik het bestand aangevuld met extra routes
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

Hiervoor heb ik de volgende bronnen gebruikt:
* https://colinmackay.scot/tag/express-ejs-layouts/
* https://github.com/soarez/express-ejs-layouts
* https://www.digitalocean.com/community/tutorials/how-to-use-ejs-to-template-your-node-application#step-3-adding-the-ejs-partials-to-views

### Competentie 

> Verbeelden en conceptualiseren
* Vertaalt het belang van eindgebruikers naar ideeën en concepten.


***




> Opzet (voorbeeld)


```
Wat heb ik gedaan?
Welke keuzes heb ik gemaakt
Waarom heb ik deze keuzes gemaakt.

* we hebben gebruikersbelangen opgesteld, namelijk: afstand, aantal mensen etc (kijk naar afbeelding)
```

