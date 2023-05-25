## Application Structure
Hier ga ik het hebben over de structuur van mijn feature. Omdat het alleen maar een feature is zal het niet een enorme structuur zijn, maar er valt wel wat uit te leggen voor duidelijkheid.

## Hoe werkt de client-/serverflow in jouw applicatie
Het formulier wordt ingevuld en deze data wordt doorgestuurd naar de database. Deze wordt daar opgeslagen zodat ik die later weer kan oproepen. Als de gebruiker op de berichten pagina is dan, wordt de verstuurde data opgeroepen zodat je deze kan bekijken. Dat maakt het formulier en bericht pagina dynamische pagina's. Omdat ik van de server en database data ophaal die ik weer invul met de templating engine. Ik heb de 404 ook dynamisch gemaakt want ik wilde meer oefenen met EJS,  maar deze kan ook statisch zijn.

![Adobe_Scan_17_mei_2023_1](https://github.com/marcanthonybakker/blok-tech-/assets/118165939/16e4a864-9951-4dd0-b20d-edba58cd13a0) 

## Welke gegevens worden van de client naar de server verzonden?
Je start met het invullen van de form met de volgende data: 1. Hobby 2. Plaats 3. Datum 4. Beschrijving
* Hobby, wat is jouw hobby die jouw interesseert. Dit is een keuze die je maakt uit een paar opties van een dropdown.
* Plaats, wat is de locatie van jouw uitnodiging. Deze functie wil ik progressief enhancen met een Geolocation API en een Google (maps) Place autocomplete.
* Datum, wat is de datum van jouw uitnodiging, ingevuld met een HTML input type="date' tag.
* Beschrijving, vertel in het kort wat je wilt doen met jouw uitnodiging.

## Wat doe je met de gegevens op de server? (schoonmaken/filteren, etc.)
De form data wordt in MongoDB opgeslagen als tekst data. Omdat ik de afbeelding feature pas wil toevoegen als ik tijd over heb (waarschijnlijk niet) zal er niet echt iets op de server zelf toegevoegd worden vanaf de webbrowser door de gebruiker zelf. Verder gebeurt er niks ingewikkeld met de server. 

## Hoe heb je je routes gestructureerd (heb je MVC gebruikt)?
Mijn routes zijn super straight forward. De standaard pagina die op localhost:3000/ staat verstuurd je naar het formulier pagina. /berichten brengt je naar de berichten pagina en als je een niet bestaande link intypt in de browser word je automatisch verstuurd naar de 404 pagina. Zo ziet een vroege versie van dit soort code eruit. 

```javascript
// Formulier pagina https link
app.get('/', (req, res) => {
  res.render('form.ejs');
});

// Berichten pagina https link
app.get('/berichten', (req, res) => {
  res.render('berichten.ejs');
});

// Server open zetten op port 3000
app.listen(3000, () => {
  console.log("Server aan op port 3000");
});

// Error 404 missende pagina/icorrect pad
app.use(function (req, res) {
  res.status(404);

  res.render('error.ejs');
});
```

Wat MVC betreft, ik heb er wat onderzoek over gedaan. Model-View-Controller is een manier waarop je de functionaliteit van een applicaitie met een server organiseerd. Model, dat staat voor de gegevens en logica van de applicatie. View, staat voor hoe de server de HTML en template engine gebruikt. Controller, staat voor de regeling van de ontvangen gebruiker interacties en laat dat weer zien met views. Ik heb de MVC structuur niet toegepast in mijn eigen server, want ik begrijp nog niet helemaal goed, en ik ben bang dat mijn server dan niet meer werkt. En tot zo ver is mijn server nog zo klein dat dit structuur niet veel zou helpen.

## Conclusie
**Wat heb ik gezien**
Hoe basis servers werken en hoe ik structuur daar aan kan geven met het MVC structuur. 

**Wat heb ik gedaan**
Ik heb mijn server gebouwd en goed nagedacht hoe mijn routes geschreven moeten worden. Ik heb een kort onderzoek gedaan naar MVC. Om mijn server structuur beter te begrijpen heb ik het eerst uitgeschetst op papier.

**Wat neem ik mee**
Hoe basis servers werken en hoe ik structuur aan kan geven met het MVC structuur. Hoe ik mijn routes moet schrijven. Het schetsen van mijn server structuur vind ik enorm handig. Want het hielp mij met het begrijpen van wat ik nou precies zit te coderen.
