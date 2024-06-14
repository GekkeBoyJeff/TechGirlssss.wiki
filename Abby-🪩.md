### Inleiding

Wiki met verslag van mijn persoonlijke voortgang m.b.t. de CMD competenties per week tijdens het blok TECH(Jaar 2, Blok 4).

# Week 4

## Verslag 

Met overzicht van wat ik heb onderzocht of geëxperimenteerd:

### A. Oriënteren en begrijpen

* Ik heb mij thuis en buiten de lessen om weer meer verdiept in JavaScript, door de JavaScript cursus te volgen op YouTube, om dit weer op te halen. En ook ben ik over de eerdere lesstof en opdrachten gegaan

### B. Verbeelden en conceptualiseren

* Mijn het team hebben we onze eerste ideeën verder uitgewerkt tot een echt concept. We zijn hierbij verder gegaan op een van onze eerste ideeën om een matching website te maken omtrent kunst, omdat het een breed onderwerp is en daardoor voor iedereen iets leuks uit te halen valt en ook veel mogelijkheden biedt

* Door gebruik te maken van een mindmap/bloom association als brainstorm methode hebben we ons match component uitgedacht tot het matchen van mensen aan evenementen/workshops. We kozen voor deze methode omdat we hierdoor snel op allerlei dingen en ideeën kwamen om mee, of op te matchen. Ook dingen die niet zo zeer bij kunst horen. Hierbij konden we ook makkelijk op elkaars ideeën doorwerken, waardoor er nog meer ideeën kwamen. Uiteindelijk hebben we voor evenementen/workshops gekozen, omdat dit goed past bij ons eerste idee en we hierop verder kunnen met leuke functionaliteiten en vormgeving.

* Dit hebben we samen gebracht met ons eerdere idee tot het volgende concept: mensen worden gematcht met een evenement/workshop aanbevolen op basis van hun art voorkeuren. Hen wordt eerst persoonlijke- en kunst gerelateerde vragen gesteld met een interactieve quiz. Hierna krijgt de gebruiker een reeks evenementen aangeboden die bij hem/haar passen.

* Nadat het concept duidelijk was heb ik samen met Sara onze doelgroep gekozen en deze onderzocht, via online onderzoek: 

Onze doelgroep zijn jong volwassenen (18-30) die creatief zijn en interesse hebben in verschillende soorten kunst design en technologie en inspiratie willen opdoen. Naast dit zijn ze graag actief bezig en ondernemen ze graag sociale activiteiten. Onze doelgroep wil graag nieuwe ervaring opdoen, nieuwe mensen ontmoeten die gelijk stemt zijn, workshops doen die aansluiten bij hun voorkeuren en een goed beeld hebben van de mogelijkheden en leuke ideeën hebben.

Hun uitdaging hierbij is, dat ze uit hun comfortzone willen stappen en hierbij een duwtje in de rug kunnen gebruiken.

Wij hebben onderzoek gedaan naar verschillende online community platforms met creatieve uitgangspunten. Zo heb je:

<img width="800" alt="Screenshot 2024-06-14 at 11 45 53" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/637ea2ee-3074-4f9f-b4d9-e061bdce5a9c">
<img width="800" alt="Screenshot 2024-06-14 at 11 46 10" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/0c846fd1-483b-47d5-ac80-273a261af2c9">

[Ilovecreatives](https://ilovecreatives.com/) Een website die creatieve workshops aanbied en gebruikers kunnen hun profiel aanmaken en de resultaten van de workshops met elkaar delen.

<img width="800" alt="Screenshot 2024-06-14 at 11 47 02" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/203e726a-321d-4373-aeca-f66ca2438060">

[Behance](https://www.behance.net/)

<img width=8004" alt="Screenshot 2024-06-14 at 11 49 19" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/2d0a00cd-e138-4d85-bf18-d6087be06032">

[DeviantArt](https://www.deviantart.com/) Een online community platform voor artists om hun werk met elkaar te delen en te contact met elkaar hebben over verschillende art topics.

* Ook hebben we overlegt over hoe we de data gaan aanpakken(dummydata en data van Pinterest API fetchen), dat we grenzen moeten bedenken en geven aan kunst, welke vragen we moeten stellen en welke functionaliteiten we willen toevoegen

Een goede evenementen en workshop API vinden was vrij lastig, waardoor we bedacht hebben data van een API te fetchen en te gebruiken in het matching proces, waarbij de gebruiker zijn/haar voorkeuren aangeeft mbt kunst en sfeer. We willen hierbij de gebruiker de mogelijkheid geven zijn/haar Pinterest borden en pins toevoegen om zo een beter beeld van de gebruiker en zijn/haar voorkeuren te krijgen en beter te kunnen matchen aan een event. Specifiek willen we deze link leggen door keywords. Data voor evenementen schieten we zelf in mbv dummydata die we zelf verzamelen. Twee mensen maken bijvoorbeeld een lijst voor de database met de evenementen(zelf bedacht of van het internet gehaald) en de benodigde informatie en data hiervan voor de functionaliteiten, zoals filters.

* Bij het bedenken van mogelijke vragen (en functionaliteiten) die we de gebruiker willen en moeten stellen hebben we vooral eerst geprobeerd na te denken over wat van belang is voor de gebruiker, hoofdzakelijk het vinden van een leuk evenement wat bij de gebruiker past. Door te kijken naar kenmerken van evenementen, zoals of ze groot/klein zijn(hoeveelheid mensen), de locatie en het tijdstrip(in ochtend of avond) weten we wat we van de gebruiker te weten moeten komen. Is hij/zij een avondmens of ochtendmens en een introvert of extravert? Mogelijke vragen die we hebben opgesteld:

#### Persoonlijke vragen
* Naam
* Leeftijd
* Stad/woonplaats
* Introvert/extrovert
* Ochtend/avond mens

Wat hoop je te kunnen vinden?
Hoe breng je het liefste tijd door met vrienden of familie?

#### Art vragen

Welke kunststijl spreekt jou het meest aan?

Welke thema’s spreken je aan in kunst?(natuur, menselijke figuren, abstract, maatschappelijkritiek)

Wat is je favoriete muziekgenre?

#### Visuele keuzevraag

Welk kunstwerk spreekt je het meeste aan? (Worden afbeeldingen getoond van verschillende kunststijlen/werken 3D, game-art, beeldende kunst, fashion, fotografie)

This or that
Voor welk werk/welke versie/welke stijl heb je een voorkeur?

#### Sfeer en emotie vragen
Welke emotie wil je graag voelen of uitdrukken door kunst? (Vreugde, nostalgie, rust, opwinding)

#### Functionaliteit ideeën
Met groep en anderen connecten

Chatten

Eigen evenementen organiseren

### C. Prototypen en uitwerken

* Verder heb ik al wat eerste vormgeving inspiratie verzameld op Pinterest om zo een indruk te krijgen van andere websites met een vergelijkbaar doel en hoe hun ontwerp eruit ziet
<img width="800" alt="Screenshot 2024-05-17 at 00 44 22" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/465bc85c-3dec-4bec-9143-6fe485cdd153">

* In Figma hebben we een project aangemaakt en de eerste pages voor moodboards die we willen maken en wireframes. Door ieder een moodboard te maken voor de vormgeving en functionaliteiten voor de website kunnen we eerst individueel inspiratie opdoen en dit later met elkaar delen, vergelijken en tot één stijl en vormgeving komen waar iedereen blij van wordt

**Mijn moodboard:**
![Abby](https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/ceb75d59-060b-4a55-a233-ed61b954e77c)

### D. Evalueren

## Feedbackvragen
* Matching proces (visueel) uitdenken.

* Hoe ziet het pad van de gebruiker eruit?

* Wat kan de gebruiker? Welke functionaliteiten horen daarbij of willen we toevoegen? Wat is hierin must have, should have, could have, won't have?

* Specifiek wie doet wat, taken verdelen?

## Hulpvragen

## Opbrengst van de feedback
* Bevestiging dat het idee en onderwerp heel groot, klein houden en goed onderscheiden wat must have is en wat extra is(wat we graag willen uitwerken als er tijd voor is)

* Dat we het kunstonderdeel en 'wat is kunst' klein moeten houden, door voor onszelf een aantal kunststromingen en onderwerpen uit te zoeken en het hierbij te houden

* Engels en Nederlands ondersteunen met alleen een module en knop is niet complex genoeg, kan wel via browser instellingen

# Week 5

## Verslag

Met overzicht van wat ik heb onderzocht of geëxperimenteerd:

### A. Oriënteren en begrijpen

### B. Verbeelden en conceptualiseren

* We zijn week 5 begonnen met het samenkomen buiten de les om en het verder uitdenken van de Lo/Me-Fi schermen door per scherm content en functionaliteiten op te schrijven die hierin moeten en die we willen toevoegen. Hierna hebben we de schermen Me/Fi uitgewerkt en deze punten verwerkt.

* 

### C. Prototypen en uitwerken

* Na het bespreken van de Me-Fi schermen met ons team hebben we een stijlblad gemaakt om duidelijk beeld te krijgen van onze stijl en de opmaak van de elementen.

* Met drie vooral designers in het team wilde we de schermen eerst volledig Hi/Fi uitwerken om een goed beeld te krijgen van hoe het resultaat eruit komt te zien en dit zo voor ons als designers makkelijker te kunnen coderen. Dit omdat we vaak gaan de weg ontwerpen en dingen dus vaak nog achteraf aangepast worden. Door eerst dit visueel uit te werken in plaats van tijdens het coderen dit op te bouwen en te bedenken, waardoor je continu aanpassingen moet doen en moet experimenteren met de code, scheelt dit een heleboel tijd, onduidelijkheid en latere aanpassingen.


### D. Evalueren

* Tijdens het bespreken en doornemen van de schermen, hebben we vragen gesteld aan elkaar en aantekeningen gemaakt van verbeteringen voor de Hi-Fi versie. Bij deze besprekingen kwamen we ook tot de conclusie dat het misschien toch beter is om een API te gebruiken voor de data en informatie van evenementen ipv van Onderstaand het overzicht met onze aantekeningen:

#### Wireframes aantekeningen, aanpassingen en vragen


#### Wat we (mogelijk) nog willen toevoegen

* Uitklapbaar sub-menu met meteen filter opties voor locatie en prijs, zodat gebruikers hier meteen op kunnen zoeken

* Social highlight toevoegen aan homepage

* Upcoming events/this week toevoegen

* Bij de event overzichten wat basisinfo als locatie, tijd en prijs als secundaire info toevoegen, zodat dit in één opslag duidelijk is voor de gebruiker en deze niet helemaal door hoeft te klikken naar de detail pagina van het event

* Start your own event onderdeel toevoegen aan event pagina

* Duur in totale tijd toevoegen

* Organisator/host toevoegen

* Google maps functie bij location toevoegen

* Like/opslaan en deel button toevoegen

* Een personal recommendations pagina maken en homepagina laten aanpassen als je ingelogd bent met nieuwe aanbevelingen, om na het matching proces dit persoonlijker te maken

Na het persoonlijke registratieproces komt de gebruiker op een persoonlijke aanbevelingspagina met de evenementen en workshops waaraan de gebruiker is gematcht. En nadat een gebruiker de website opnieuw bezoekt worden er nieuwe matches verzameld en getoond, op basis van het profiel van de gebruiker, uit de nieuwe evenementen en workshops op de homepagina.
Eerst wilde we deze persoonlijke resultaten op de evenementen overzichtspagina in een carousel zetten of de resultaten alleen bij het profiel zetten. 
Omdat ons hele concept om persoonlijke aanbevelingen en matches gaat, mag je ervan uit gaan dat gebruikers om deze reden de website bezoeken, daarom hebben we concept zo uitgewerkt dat er een ‘dedicated’ pagina is na het registratieproces met de matches en dat elke keer als de gebruiker opnieuw de website bezoekt er weer nieuwe persoonlijke matches klaar staan. Zo wordt het persoonlijker voor de gebruiker en krijgt deze meteen te zien waar hij/zij voor komt, zonder hiervoor te moeten navigeren of moeite te doen.
**Screenshots toevoegen**

* Light/dark mode knop, language en cookies in dunne banner bovenaan met light/dark mode en language weergeven op basis van browser instellingen


#### Wat we gaan veranderen of tweaken en waarom

* Footer iets uitgebreider, Get involved, om mensen aan te sporen te starten met verschillende acties

* Amount of people(attendees) gebruiken wanneer er geen max. aantal mensen is en capacity gebruiken wanneer beperkte plekken zijn

* Reserve a spot/tickets knop veranderen, waarbij je meteen je plek/ticket kan reserveren en ook voor meerdere tegelijk, als je iemand wilt meenemen bijvoorbeeld

* Kopje toevoegen met hoe populair een evenement is, met bijvoorbeeld ‘Almost full’ of ‘Only a few tickets left’

* Images impression van internet halen ipv API, we willen foto’s van een evenement of locatie toevoegen om een indruk te geven, deze staan niet in de API en willen we toevoegen door deze van het internet te halen

* Which artistic themes spark joy for you? -vraag weglaten, omdat we dit achteraf gezien niet echt kunnen combineren met de API en heeft waarschijnlijk geen meerwaarde voor het matchen van mensen 

* Pinterest board functie weglaten, achteraf gezien willen we toch een API gebruiken voor de informatie en data voor de evenementen in plaats van het kunnen toevoegen van de gebruiker zijn/haar Pinterest in het matching proces. Dit omdat het linken van deze Pinterest afbeeldingen aan onze events erg moeilijk blijkt te zijn.



## Feedbackvragen


## Hulpvragen

* Moeten we de profielpagina uitwerken met edit en settings zodat de gebruiker zijn account kan aanpassen?

## Opbrengst van de feedback


