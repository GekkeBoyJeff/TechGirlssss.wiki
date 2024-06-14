### Inleiding

Wiki met verslag van mijn persoonlijke voortgang m.b.t. de CMD competenties per week tijdens het blok TECH(Jaar 2, Blok 4).

# 💗 WEEK 4

## Verslag 

Met overzicht van wat ik heb onderzocht of geëxperimenteerd:

### A. Oriënteren en begrijpen

* Ik heb mij thuis en buiten de lessen om weer meer verdiept in JavaScript, door de JavaScript cursus te volgen op YouTube, om dit weer op te halen. En ook ben ik over de eerdere lesstof en opdrachten gegaan

![IMG_7645](https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/088b6b58-3e21-4cbe-9713-dd7cd5ecb226)
![IMG_7646](https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/7107501d-8f15-4892-abaf-d41ad060b845)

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

*** Taak verdeling**

Abby: front-end

Tessa: front-end/misschien beetje back-end

Sara: front-end/misschien beetje back-end

Jeffrey: back-end

# 🎱 WEEK 5

## Verslag

Met overzicht van wat ik heb onderzocht of geëxperimenteerd:

### A. Oriënteren en begrijpen

### B. Verbeelden en conceptualiseren

* We zijn week 5 begonnen met het samenkomen buiten de les om en het verder uitdenken van de Lo/Me-Fi schermen door per scherm content en functionaliteiten op te schrijven die hierin moeten en die we willen toevoegen

Per scherm content en functionaliteiten bedacht en opgeschreven:
![Group 29](https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/263b9776-1f98-46c4-8aaa-b833d869fa8d)

### C. Prototypen en uitwerken (Sara, Tessa en Abby)

* Hierna hebben we de schermen Me/Fi uitgewerkt en deze punten verwerkt:
<img width="800" alt="Screenshot 2024-05-21 at 15 55 13" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/90e5a3e6-3716-48ef-98eb-7de78e19f372">

* Na het bespreken van de Me-Fi schermen met ons team hebben we een stijlblad gemaakt om duidelijk beeld te krijgen van onze stijl en de opmaak van de elementen

* Met drie vooral designers in het team wilde we de schermen eerst volledig Hi/Fi uitwerken om een goed beeld te krijgen van hoe het resultaat eruit komt te zien en dit zo voor ons als designers makkelijker te kunnen coderen. Dit omdat we vaak gaan de weg ontwerpen en dingen dus vaak nog achteraf aangepast worden. Door eerst dit visueel uit te werken in plaats van tijdens het coderen dit op te bouwen en te bedenken, waardoor je continu aanpassingen moet doen en moet experimenteren met de code, scheelt dit een heleboel tijd, onduidelijkheid en latere aanpassingen.

![Intro scherm](https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/eb8540ef-e959-44eb-aeae-bd4e0f313fa0)

* Na feedback van Berry, hebben we de al in wireframes uitgedachte content en functionaliteiten in HTML toegevoegd in de code, en tegelijkertijd de opmaak en lay-out van de schermen Hi-Fi uitgewerkt in Figma. In plaats van in een keer in de CSS dus. (zie **Feedbackvragen**)

* Hiervoor hebben we ook onze VScode omgeving opgezet met een development branch, en voor alvast wat eerste onderdelen een branch

* Iedereen is hierna aan de slag gegaan met een eerste view/component voor de website:

**Eerste taakverdeling front-end onderdelen**

**Sara:** home banner met afbeeldingen en titel

**Tessa:** detail cards in een slider

**Abby:** geanimeerde sponsorbanner/ticker

### SPONSORBANNER/TICKER PROCES Begin
<img width="800" alt="Screenshot ticker begin 1" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/c4f5a132-ee28-423c-a6a0-bdfe1ec7dbb7">
<img width="800" alt="Screenshot ticker begin 2" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/2e7eec2c-9a91-4348-9ee6-90c23d932fe4">

Voor het animeren van de ticker wilde ik drie horizontale banners laten bewegen, daarom begon ik met het maken van drie banners in HTML, binnenin de ticker. Eenmaal gevuld met de afbeeldingen en tekst paste ik lay-out toe met flexbox en zette ik een hoogte op de afbeeldingen van 100% en op de a's waarin ze staan een set height, waardoor deze allemaal dezelfde hoogte kregen. Voor de animatie maakte ik een verplaatsing(translate3d) op de X-as van 0 naar -100%(naar links bewegen) op het article in de section, zodat de animatie niet beïnvloed werd door lay-out en opmaak. 

<img width="800" alt="Screenshot ticker begin 3" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/db8286db-5a30-4909-8638-ec6a1dad46ae">

Ik heb daarna toch voor iedere ticker een eigen animatie gebruikt, zodat ze anders van elkaar bewegen, door de begin en eindpunten te veranderen.

Bij het maken hiervan had ik eigenlijk geen problemen, alleen nam de <a> met hierin <h4> een hoogte over van een andere a met een hogere height uit de code. Dit heb ik opgelost met `a:has(h4) { height: unset; }`.(Tip van Jeffrey)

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

* Light/dark mode knop, language en cookies in dunne banner bovenaan met light/dark mode en language weergeven op basis van browser instellingen


#### Wat we gaan veranderen of tweaken en waarom

* Footer iets uitgebreider, Get involved, om mensen aan te sporen te starten met verschillende acties

* Amount of people(attendees) gebruiken wanneer er geen max. aantal mensen is en capacity gebruiken wanneer beperkte plekken zijn

* Reserve a spot/tickets knop veranderen, waarbij je meteen je plek/ticket kan reserveren en ook voor meerdere tegelijk, als je iemand wilt meenemen bijvoorbeeld

* Kopje toevoegen met hoe populair een evenement is, met bijvoorbeeld ‘Almost full’ of ‘Only a few tickets left’

* Images impression van internet halen ipv API, we willen foto’s van een evenement of locatie toevoegen om een indruk te geven, deze staan niet in de API en willen we toevoegen door deze van het internet te halen

* Which artistic themes spark joy for you? -vraag weglaten, omdat we dit achteraf gezien niet echt kunnen combineren met de API en heeft waarschijnlijk geen meerwaarde voor het matchen van mensen 

* Pinterest board functie weglaten


### API verandering

* Achteraf gezien willen we toch een API gebruiken voor de informatie en data voor de evenementen in plaats van het kunnen toevoegen van de gebruiker zijn/haar Pinterest in het matching proces. Dit omdat het linken van deze Pinterest afbeeldingen aan onze events erg moeilijk blijkt te zijn. Na het bekijken van meerdere API opties, hebben we voor de Eventbright API gekozen, omdat deze duidelijke uitleg heeft en veel filter en categorie opties heeft doordat ze gebruik maken van attributes waaraan we keywords kunnen koppelen.

### GitHub projects

Vanaf deze week hebben we intensief gebruik gemaakt van GitHub projects, waarbij we de taken van week 4 hebben kunnen afvinken en het Hi-Fi uitwerken van de schermen hebben toegevoegd.
<img width="800" alt="Screenshot Git Projects begin" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/dcc6859b-cc89-4f1e-aa05-a7d3f53453cd">


## Feedbackvragen

* Feedback van Berry: begin alvast met het toevoegen van HTML code in VScode en werk tegelijktijd de Hi-Fi schermen uit, om de opmaak, lay-out en posities duidelijk te krijgen. Zo ga je in ieder geval alvast aan de slag met de code en kun je alvast alle elementen die uitgedacht zijn toevoegen. En de CSS en opmaak pas per scherm toevoegen, wanneer dit Hi-Fi uitgewerkt is.

* Beginnen met het fetchen en laten zien van evenementen van deze maand, pas wanneer er op een andere optie gefilterd wordt dat fetchen - Danny

* Moeten we de profielpagina uitwerken met edit en settings zodat de gebruiker zijn account kan aanpassen?

* <style> en <script> gebruiken in EJS bestand component voor specifieke code afwijkend van algemene opmaak, advies Berry

* Hoe krijg je de los gecodeerde onderdelen/components samen op een pagina?

## Hulpvragen

* **IPA en fetchen aanpassingen:** Welke data gaan we voor welke functies gebruiken en wat is wel en niet mogelijk?

## Opbrengst van de feedback

* Tegelijkertijd views met Hi-Fi schermen gaan maken

* <style> en <script> gebruiken voor specifieke code

* De optie/het scherm om de gebruiker de optie te geven zijn/haar profiel aan te passen, hoeft niet uitgedacht of gemaakt te worden

* Views included binnen pagina's en views laten zien door Berry

* **IPA en fetchen aanpassingen:** Na het bekijken van de API hebben we gezien dat we geen gebruik kunnen maken van reviews of scores, omdat deze niet in de Eventbright API voorkomen. We gaan deze dus niet meer laten zien en er ook niet op kunnen filteren. Uiteindelijk filters aangepast op attributes uit API.

# 🍋 WEEK 6

## Verslag

Met overzicht van wat ik heb onderzocht of geëxperimenteerd:

### A. Oriënteren en begrijpen

* Deze week hebben we als front-enders wat extra uitleg gekregen over het fetchen van data, waardoor dit weer wat duidelijker werd

**Mijn korte aantekeningen hierbij:**

**Fetchen**
Async function met naam
Let url = ‘https’ **URL met API key** met parameters

In stappen
1. Js bestand met fetchen van info
2. Data in route opnemen
3. Data ophalen in view

### B. Verbeelden en conceptualiseren

### C. Prototypen en uitwerken

* Verder zijn we de week begonnen door de rest van de website onderdelen/components onder te verdelen onder de front-enders met projects in GitHub en in Figma:
<img width="800" alt="Screenshot GitHub projects later" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/d1cca0fd-392b-48ff-83ec-a4e0fada0bd0">

#### Verdere taak verdeling

#### Home page

Navigatie menu - Sara 

Banner - Sara

Cards - Tessa

Sponsor banner - Abby

Instagram implementeren - Tessa

Footer - Abby 

#### Events & workshops page

Titel - Sara

Categories - Tessa

Zoekbalk & filters - Sara

Cards grid - Tessa

#### Events & workshops detail page

Titel - Abby

Event details - Sara

Impression - Tessa

Programma - Sara

#### Registration & log-in page

Registratie formulier - Tessa

#### Registration questions

Questions 1 to 6 - Tessa

#### Recommended events & workshops

#### Account pagina
- Abby

#### Back-end

Hele registratie back-end - Jeffrey 

Filteren & sorteren - Tessa, Abby, Sara 

### FOOTER PROCES

<img width="800" alt="Screenshot Footer 1" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/a9144ceb-f33c-4d9f-a328-06cc8ff02937">
<img width="800" alt="Screenshot Footer 2" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/03c7ecf6-e054-41bd-a7b5-ff91bc70d770">

In week 6 ben ik begonnen aan de footer. Ik heb deze opgebouwd met twee articles om de e-mail subscription en de footer navigatie apart te kunnen stijlen. En deze beide gepositioneerde in hetzelfde grid. Voor de footer navigatie heb ik drie <ul> lists gebruikt en op hun container een flexbox gezet. Ik had hier eigenlijk geen problemen mee, alleen voor het opmaken van het input veld moest ik soms weer even de specifieke selectoren opzoeken om bepaalde --web-kit styling aan te passen. En bij de social media iconen wilde ik deze onder het kopje zonder deze weer in een container te moeten plaatsen. Dit heb ik opgelost door classes met .grow en .break toe te voegen waardoor het eerste item, het kopje, zo groot mogelijk werd, en de social media buttons naar de volgende rij sprongen.

### SPONSOR BANNER/TICKER PROCES HALVERWEGE

Nadat ik begonnen was aan mijn sponsor banner/ticker had Jeffrey mijn code veranderd. Iets waar ik niet erg blij mee was, waardoor mijn code hiervan kwijt was. Ik heb deze daarom later opnieuw moeten doen.

* Voorafgaand aan het coderen wisten we nog niet wat we wel en niet vooraf moesten afspreken als het gaat om manier van coderen en afspraken. Inmiddels waren we tegen wat dingetjes aangelopen en hebben we de volgende afspraken gemaakt/dingen op een rijtje gezet:


**Code guidelines**

<div> en <span> mag gebruikt worden, maar niet te vaak of onnodig

<section> moet een header hebben, dus zoveel mogelijk articles gebruiken

Let op css indentatie, css tegen base line behalve in @media tag en netjes spatie tussen selector en haakjes en hoofdletters

Tussen css code per onderdeel, voor ordening en leesbaarheid

/* ///////////////////////////////// */

/* 🌶️🌶️🌶️ RESPONSIVE DEVICE 🌶️🌶️🌶️ */

/* ///////////////////////////////// */

Branches en bestand namen schrijven in CamelCase

Alleen gebruik van rem, em and %

Zoveel mogelijk conflicten voorkomen, bijvoorbeeld door CSS code niet specifiek voor branch weghalen voordat er gemerged wordt naar development

#### D. Evalueren

### API verandering

* Ook deze week liepen we weer tegen de API aan, waarbij Jeffrey ontdekte dat hij niet bruikbaar is doordat we niet specifiek door de data heen kunnen fileren. Hierdoor neigde we om de API van TripAdvisor te gebruiken.

## Feedbackvragen

* Deze week hebben we niet zo zeer feedback gekregen, maar heb ik wel het volgende aan Jeffrey gegeven:

Ik vind het eigenlijk niet chill dat je zomaar mijn werk hebt aangepast. Ik kan me ook niet herinneren dat ik je 'toestemming' heb gegeven om zomaar er doorheen te lopen en van alles aan te passen. Ik snap dat je eager bent, maar liever op en aanmerkingen bewaren voor de momenten waarop we laten zien wat we gedaan hebben aan elkaar en zeker niet naast je eigen taken nog dingen overnemen, is zonde van je tijd en niet helemaal wat we hadden afgesproken, aangezien wij vooral het front-end deel doen. Ik snap dat je het goed bedoeld, maar lekker met je eigen dingen bezig houden en dan komen we later bij op of aanmerkingen. Ik snap je perspectief en kan er daardoor oké mee om gaan, maar wees voorzichtig want het komt een beetje over alsof je meer aan het verbeteren bent op zo'n moment dan echt helpen, op anderen kan dat erger overkomen en vatten het miss niet goed op.

* En feedback in het algemeen, dat we goed moeten opletten met mergen, omdat er vaker stukken code verdwenen doordat we zo veel CSS hebben dat de merge editor vaak de verkeerde dingen overschrijft. En het bijna niet meer te overzien is.

## Hulpvragen

## Opbrengst van de feedback


# 👀 WEEK 7

## Verslag

Met overzicht van wat ik heb onderzocht of geëxperimenteerd:

### A. Oriënteren en begrijpen

* Over het weekend van week 6 naar week 7 had Tessa onderzoek gedaan naar de Eventbright API en toch een manier gevonden om het werkend te krijgen. Door eerst alle data naar onze eigen database te fetchen en daarna te filteren in onze eigen database. Dit had wat meer nadelen voor ons en de gebruiker als je voor de ideale situatie zou gaan, maar maakte wel dat we gewoon door konden gaan met ons concept. We zouden dan iedere dag de database kunnen laten 'refreshen' om de informatie van de events up to date te houden. Ook als nadeel zou de gebruiker zijn/haar toegepaste filters niet opgeslagen worden in de URL, omdat we niet direct uit de API fetchen.


Jeffrey had een manier om de filters toch via de URL op te kunnen slaan en ging dit uitzoeken. En dit is onze definitieve API aanpak.

### B. Verbeelden en conceptualiseren

### C. Prototypen en uitwerken

### PROFILE PAGE PROCES Begin

#### Verdwijnen en verschijnen met switch buttons en microinteractie JS
Ik had de profiel pagina op me genomen en ging hiermee aan de slag. Het toevoegen van de banner, titel/naam en bio tekst ging soepel. Ik heb voor het positioneren hiervan grid gebruikt. Daarna had ik bedacht de functies 'wishlist' en 'upcoming events' op dezelfde pagina te laten zien bij het profiel, maar deze te laten verdwijnen en verschijnen met buttons/kopjes. Voor de buttons zelf heb ik een article als container gebruikt hierop flexbox gebruikt. De buttons zelf bestaan uit een <button>, <svg> en <p>. Ook wilde ik een micro interactie maken op deze 'switch' buttons, waarbij de tekst en de <svg> dikker worden en een lijn krijgen. 

Mijn code om de 'wishlist' en 'upcoming events' te laten verdwijnen en verschijnen met microinteractie:
<img width="800" alt="Screenshot Profile bio classes path maar geen for each" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/ada81b9a-6d3c-4025-90fb-9cfd6c5ea8a3">
Het verdwijnen en verschijnen heb ik gedaan door een class .hidden toe te voegen en af laten halen op 'click' met JavaScript en paste hetzelfde toe voor de microinteractie met een class op de <svg>'s. Toen de microinteractie niet werkte besefte ik mij dat ik de class op de path van de <svg> moet zetten en in JavaScript wel ForEach moet gebruiken. Beetje voor de hand liggend, maar zag mijn fout niet meer door het lange kijken naar code. Chat GPT hielp me de JS fout toch te herkennen. 
<img width="1840" alt="Screenshot Switchbuttons before path" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/85036a68-7db5-4c24-8cd8-dc80a3ebe172">

Bron ChatGPT: https://chatgpt.com/share/f122abc6-d735-4f1e-af98-76150d42548e

**De code met ForEach**
<img width="1840" alt="Screenshot Switchbuttons ForEach" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/844eb1f0-f745-4b92-9ed1-e2dd08e1d09c">

Nadat dit werkte heb ik nog de lijn onder de button toegevoegd, wederom met verdwijnen en verschijnen op dezelfde manier.
<img width="800" alt="Screenshot Microinteraction fixed ForEach" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/3bb66cb5-c460-4681-8f04-618cbdd838fe">

Switch buttons niet werkend(voordat ik ForEach gebruikte)
<img width="400" alt="Screenshot Switchbuttons before" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/26eed46a-34ab-4689-bcd1-de6110826517">

Switch buttons werkend(met ForEach)
<img width="400" alt="Screenshot Switchbuttons after" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/8d480165-458c-4d1f-b840-5d695228a59d">

#### Lay-out van detailCards in 'upcoming events'

Voor de 'upcoming events' weergave had ik een andere lay-out van de included detailCards bedacht. Hier mijn Hi-Fi Figma uitwerking hiervan:
![Account](https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/1d894053-cbfd-4a60-99a4-883970f87f2c)

#### Layout met extra buttons

Allereerst had ik extra buttons bedacht waarmee de gebruiker snel naar de gedetailleerde info van het event kan navigeren en zich makkelijk met één klik kan afmelden voor een event. Deze moeten alleen zichtbaar worden als er op de 'switch button' 'upcoming events' wordt geklikt en alleen op die pagina/dat stuk van de website en niet de hele website. Daarom wilde ik een article toevoegen op de pagina ipv deze standaard bij de detail cards te zetten met een display: none; die getoggeled wordt. Ik heb hierbij een beetje hulp gehad van ChatGPT: https://chatgpt.com/share/cd316894-a29f-4884-8ce8-1c6e76934eaf

Ik heb het article met de buttons eerst in HTML toegevoegd om ze te kunnen stijlen
<img width="800" alt="Screenshot Profile added buttons" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/0d034e5e-83ed-4c1d-b3a1-0d587d32a475">

En daarna via JS laten toevoegen on 'click'.
<img width="800" alt="Screenshot Upcoming events article JS" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/cf189a3d-4bfb-4e9a-853d-1718c648a16d">

Zie hier dat het article wordt toegevoegd als je op de 'switch button' klikt
<img width="800" alt="Screenshot Profile add article buttons EX" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/6ce8a240-e89d-4497-8a38-6714a573fb59">

En deze weer laten verdwijnen met article.remove als er weer op de andere 'switch button' 'wishlist' wordt geklikt.
<img width="800" alt="Screenshot Upcoming events add section and remove" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/a533e366-45fe-4ee8-86e5-82825c3da9d7">

#### Layout met extra <section>

Voor het makkelijk veranderen van de lay-out heb ik een section als container om de tekst van de detail card gezet, om hiervan één apart flexbox item te kunnen maken binnenin de flexbox container a waarin deze al staat. Iets wat goed werkt, maar de originele detailCard aanpast over de hele website. Ik moest dus iets bedenken waarbij er een nieuwe section werd toegevoegd met dezelfde inhoud als de 'switch button' 'upcoming events' werd geklikt.

**<section> om HTML in originele detailCard**
<img width="722" alt="Screenshot HTML Section for layout" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/a357d6ab-fe90-4b23-a1a6-56030578f53f">

**CSS layout en styling van deze <section>**
<img width="767" alt="Screenshot Upcoming events cards lay-out" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/e407ed50-07a4-4a2f-8f57-c9af3ef8c746">

#### Verdwijnen <h3> en <p>'s en toevoegen <section> on 'click'

Ik kon het toevoegen van het article met buttons hier ook toepassen, maar met de section en de originele alleen nog laten verdwijnen. Dit heb ik gedaan door op 'click' de tekst uit de originele card te laten verdwijnen met een class op hun container a .addSection > h3, .addSection > p met display: none; en tegelijkertijd een nieuwe section, met dezelfde inhoud, toe te laten voegen op dezelfde plek. Visueel verandert er dus niks maar aan de achterkant toch een heleboel.

**Verdwijnen <h3> en <p>'s met class**
<img width="800" alt="Screenshot Upcoming events remove h and   p" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/932b5cc3-1b6c-4d93-904a-ffc182db34ae">

**Toevoegen <section> on 'click'**
<img width="800" alt="Screenshot Upcoming events add section" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/5b05cac2-e8fe-44ce-9eca-f8c844685b2c">

En dit allemaal weer terug te draaien, ofwel 'section.remove' wanneer er weer op de andere 'switch button' 'wishlist' wordt geklikt.
<img width="800" alt="Screenshot Upcoming events add section and remove" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/a533e366-45fe-4ee8-86e5-82825c3da9d7">

#### Responsive profile page

Als laatste heb ik de profiel pagina responsive gemaakt. Met de vele aanpassingen die ik heb gedaan was dit behoorlijk veel werk, omdat twee @media queries, één voor klein scherm formaat (max-width: 390px) en één voor er tussenin (max-width: 1400px), niet genoeg was om het mooi te maken. Ik heb daarom ook een derde @media query toegevoegd met (min-width: 768px) and (max-width: 1400px). 

**Profile bio responsive code**
<img width="765" alt="Screenshot Profile responsive" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/797b2ed9-dd09-4f62-8cd9-64547336842d">

**Wishlist cards responsive code**
<img width="800" alt="Screenshot Wishlisht cards responsive" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/7ed87662-8ba1-46de-94aa-3c5d6411a2a1">

**Upcoming cards responsive code**
<img width="1840" alt="Screenshot Upcoming events cards responsive" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/61a704c0-9a9f-4cd5-a19c-1b29eb972027">
<img width="1840" alt="Screenshot Upcoming events cards responsive 2" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/38b67e2e-3150-4fb5-8e93-976f65d7e417">

**Het responsive eindresultaat**

**(max-width: 390px)**
<img width="869" alt="Screenshot Screenshot Upcoming events cards responsive 768px EX" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/23081d32-0856-484d-a2b4-c0031729ed9b">

**(min-width: 768px) and (max-width: 1400px)**
<img width="1493" alt="Screenshot Screenshot Upcoming events cards responsive 768px - 1400px EX" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/41c6efa6-989e-4154-9b72-7fc2d8d8ad73">

**(max-width: 1400px)**
<img width="1840" alt="Screenshot Upcoming events cards responsive 1400px EX" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/39f03fa5-8b67-4bcb-9b46-50f7dd3905c2">

### D. Evalueren

## Feedbackvragen

* Responsive in één @media tag of per onderdeel een media tag voor goede ordening?

* CSS even ordenen en gelijkstromen?

* Meerdere css files?

## Hulpvragen

## Opbrengst van de feedback

* Per onderdeel/component @media tag onderaan de code daarvan zetten voor overzicht en logische ordening

# 🔥 WEEK 8

## Verslag

Met overzicht van wat ik heb onderzocht of geëxperimenteerd:

### A. Oriënteren en begrijpen

* In de laatste week wilde ik nog graag wat onderzoek doen naar een drag and drop functie en ik heb dit gecombineerd met de library dropzone JS(kwam Tessa tegen). Ik ben het hele stappen proces op de website langs gegaan en heb dropzone geïnstalleerd via de terminal. Ik wilde graag hun aangeleverde CSS bestand gebruiken voor de opmaak en deze aanpassen naar mijn wensen voor de styling. Deze was 'optional' en kon ik niet vinden na het installeren, waardoor ik uiteindelijk maar dropzone heb gebruikt dmv de <script> en <style> tags.

<img width="1604" alt="Dropzone" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/3dad70eb-92b7-4add-b7d6-f483364fea71">

<img width="1840" alt="Screenshot Install " src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/358f89bf-2f13-4d2b-a4d7-d8a071467894">


### B. Verbeelden en conceptualiseren

### C. Prototypen en uitwerken

* De week ben ik begonnen met het afmaken van de event detail pagina door de titel en eerste tekst toe te voegen. Dit ging allemaal vrij soepel, alleen het responsive maken kosten best wel wat geëxperimenteer en tijd.

<img width="1840" alt="Event detail title 1" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/c1c5b68e-a8c8-4a74-a650-14f686bf7397">
<img width="1604" alt="Screenshot Event title" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/daf3dcf0-cb6e-489f-9bc4-0c912834f39c">

* Voor het maken van de laatste aanpassingen en het fixen van de laatste bugs, wilden we alle code die nog niet gemerged was naar development daarin mergen. Omdat we ontzettend veel CSS hadden, zorgde dit voor te veel merge conflicts en raakt de code overhoop. We hebben daarom met z'n drieeën(Abby, Sara en Tessa) de code handmatig gemerged en gecheckt. Het koste wat tijd, maar hierna hebben we bij geen van de aanpassingen meer conflicts gehad. 

* Dit ook omdat we met z'n drieën gestart waren het CSS file helemaal te ordenen en netjes te maken, waarna ik dat heb afgemaakt. Door basis properties in variabelen te zetten en deze op bij behorende attributen te zetten. Hierdoor worden buttons bijvoorbeeld automatisch kleiner doordat ze een class bevatten met een @media query en var() waarden.

* Als een van de laatste toevoegingen heb ik nog een animatie op de like button gezet. Ik had eerst de :hover met animatie aangeroepen, op de <svg> in de button toegepast, maar besefte me dat ik geen :click, :focus, of :active kon gebruiken om het resultaat te krijgen wat ik wilde. Waarna ik de hover op de button heb gezet en de animatie heb aangepast op de <svg>. De 'click' actie heb ik toegepast met JS door een class te laten toggelen op 'click'.

<img width="1840" alt="Screenshot Heart animation 1" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/64b3d9ea-6092-4820-9483-3f97425e07a4">
<img width="768" alt="Screenshot Heart animation 2" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/a20773e0-5d6c-4ab6-9d00-1c73ef2a76b5">
<img width="770" alt="Screenshot Heart button CSS DEF" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/f99804e1-87a4-48e3-ad74-10970c778d42">
<img width="767" alt="Screenshot Heart button DEF" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/2920e457-2503-492f-8fa8-a8e985330fe5">

* Ik heb uiteindelijk een drag en drop field kunnen maken van de profile image, zodat gebruikers een eigen profiel foto kunnen toevoegen. Omdat de back-end uiteindelijk niet werkt zoals we wilde was er geen URL voor me om de foto op te slaan en te laten zien, maar de functie en concept zijn werkend.

<img width="1840" alt="Screenshot Dropzone img styling" src="https://github.com/GekkeBoyJeff/TechGirlssss/assets/121155006/d3011284-de3b-4e21-b63a-b81413c5cda0">

### D. Evalueren

## Feedbackvragen

* Events per ID fetchen en zo toch nog concept duidelijk maken

## Hulpvragen

## Opbrengst van de feedback

# Reflectie

Uiteindelijk vind ik dat we een sterk concept hebben bedacht met een prototype als uitgangspunt, waarbij iedereen een uitdaging heeft gehad op zijn of haar front of back end gebied. Voor mij persoonlijk vond ik het erg interessant om 'echt' een website te bouwen en dit te leren met het fetchen, includen, EJS en de deep dive in GitHub. Overal erg waardevol voor UX/UI designers die graag ook iets met tech willen doen, maar weer niet per se helemaal front-ender willen worden. ☺️