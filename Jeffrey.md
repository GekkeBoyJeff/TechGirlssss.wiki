# Voortgang 

## Voortgang week 1

Wij zijn samen gaan zitten om te brainstormen voor ons concept. Wij hadden aan het begin van het project een soort idee van een project bedacht, echter hebben wij dat bij onze eerste samenwerk sessie verder verwerkt.

![](https://private-user-images.githubusercontent.com/118111104/331164889-1648b850-84fa-47d4-b777-54b5d77e3250.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTU4NjEwMzYsIm5iZiI6MTcxNTg2MDczNiwicGF0aCI6Ii8xMTgxMTExMDQvMzMxMTY0ODg5LTE2NDhiODUwLTg0ZmEtNDdkNC1iNzc3LTU0YjVkNzdlMzI1MC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwNTE2JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDUxNlQxMTU4NTZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0zMDFjZTVmOTc5MjY0NDA2MjFjN2VhN2VkODQ5OGJlNzNhN2Q0MjFlNWY2NjNjMzRiYTcxZTMzMzhkYjJhYjQyJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.unDvlQK8_3iTSDZ5OqJ115tHuPc0ud92NTMDjNqIcK0)

In de afbeelding hierboven hierboven kun je zien dat wij gebruikersdoelen hebben onderzocht wat wij konden verwerken in ons concept. Hierbij ben ik de groene kleur en is te zien dat ik mij heb gefocust op persoonlijke voorkeuren / profieleigenschappen. Hiervoor heb ik dating apps als inspiratie gebruikt omdat de essentie van matchen daarin voorkomt. 

Het is van belang dat gebruikers werkelijk een website hebben om door te kunnen navigeren. Daarom ben ik begonnen met het opzetten van een basis van de website.

```app.js
import express from 'express'
import dotenv from 'dotenv'
import routes from './routes/routes.js'
import expressLayouts from 'express-ejs-layouts'
dotenv.config()

const app = express()
const port = process.env.port

app.set('view engine', 'ejs')
app.set('layout', 'layouts/default');
app.use(express.static('public'))
app.use(expressLayouts)

app.get('/', async (req, res) => {
    res.render('pages/index');
});

app.get('/about', async (req, res) => {
    res.render('pages/about');
});
routes(app)

app.listen(port, function () {
    console.log(`Example app listening on port http://localhost:${port}`)
```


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

