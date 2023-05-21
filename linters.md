# Linters en formatters

Write about how you implemented linters and how you researched them.

Ik heb quick-lint-ejs gedownload als extensie op VScode. De research van de linter heb ik gedaan door op het detailsoverzicht door te lezen van quick-lint-ejs op de extensie pagina en door het te scannen van hun Github repository. 

## Welke linters heb ik onderzocht en waarom koos ik quick-lint-ejs specifiek?
Ik heb gekeken naar ESLint en quick-lint-ejs. Uiteindelijk heb ik gekozen voor quick-lint-ejs, want ik heb de voorkeur voor een simpele toevoeging aan mijn project. ESLint werd voor mij al snel te ingewikkeld voor als je die linter correct wilt installeren. Linters zorgen controleren constant naar de fouten die je maakt tijdens het schrijven van jouw JS code. Het kijkt bijvoorbeeld naar:

* Het gebruik van een variabele die niet bestaat.
* Het toewijzen aan een constante variabele.
* Await in een non-async function gebruiken
* Syntax errors.

## Welke formatters heb ik onderzocht en waarom koos ik voor Prettier?
Voor formatters heb ik alleen gekeken naar Prettier. Dit is de meest geïnstalleerde code formatter extensie op VSvode die ik kan vinden. Ook is deze zeer simpel om te installeren. Je hoeft verder alleen, wanneer je format, je voorkeur in te stellen op de Prettier formatter.

## Hoe worden mijn linters en formatters gebruikt? Door NPM run script? Met een extensie in mijn code editor?
Mijn linters en formatters worden simpelweg gebruikt alleen in de code editor zelf. Voor wanneer dit een groter project zou zijn. Dan is het handiger om voortdurend de code te laten checken zodat je minder bugs van jouw of andere teamleden vindt in de toekomst.

## Hoe heb ik de linters geconfigureerd en welke regels gebruik ik?
Tot nu toe heb ik de linter software niet geconfigureerd. Maar dat zal enorm handig zijn in een teamopdracht voor wanneer je met meerdere developers werkt. Zodat de code consistent in hetzelfde stijl geschreven wordt. Maar met mijn huidige is dat niet mogelijk, wel met Eslint.

## Clean Code Javascript

[ryanmcdermott](https://github.com/ryanmcdermott/clean-code-javascript/commits?author=ryanmcdermott) op GitHub heeft meerdere regels om schone code te schrijven voor javascript. Daar heb ik even naar gekeken en een paar van deze regels toegepast op mijn eigen code.

### 1. Variables
**We zullen meer code lezen dan we ooit zullen schrijven. Het is belangrijk dat de code die we schrijven leesbaar en doorzoekbaar is. Door geen namen te geven aan variabelen die belangrijk zijn voor het begrijpen van ons programma, benadelen we onze lezers. Maak je namen doorzoekbaar.**

Ik heb geprobeerd met het benamen van mijn variabele om ze zo duidelijk mogelijk te maken. Bij dit voorbeeld zijn er meerdere variabele die ongeveer dezelfde dingen moeten doen. Dus heb ik regelmaat gehouden door ze allemaal te eindigen met Input, Selector, Aan.

```javascript
const hobbyInput = document.getElementById("hobby-select");
const hobbySelector = document.querySelector(".form select");
let hobbyAan = false;

const plaatsInput = document.getElementById("plaats");
const plaatsSelector = document.querySelector(".form input");
let plaatsAan = false;

const datumInput = document.getElementById("datum");
const datumSelector = document.querySelector(".form input[type=date]");
let datumsAan = false;

const beschrijvingInput = document.getElementById("beschrijving");
const beschrijvingSelector = document.querySelector(".form main textarea");
let beschrijvingAan = false;
```

### 2. Functions
**Functies moeten één ding doen
Dit is veruit de belangrijkste regel in software engineering. Wanneer functies meer dan één ding doen, zijn ze moeilijker samen te stellen, te testen en te begrijpen. Wanneer je een functie kunt isoleren tot slechts één actie, kan deze gemakkelijk worden aangepast en wordt je code veel duidelijker leesbaar. Als je niets anders uit deze handleiding haalt dan dit, loop je voor op veel ontwikkelaars.**

Dit principe heb ik zo goed mogelijk toegepast. Al mijn functions doen in principe 1 ding. Mijn langste function heeft wel een paar variabelen die hij aanmaakt. Maar voor de rest doet het alleen maar 1 fetch. Deze ziet er zo uit.

```javascript
function onSuccess(position) {
  const latitude = position.coords.latitude;
  const longitude = position.coords.longitude;

  const reverseGeocodingUrl = `https://api.geoapify.com/v1/geocode/reverse?lat=${latitude}&lon=${longitude}&apiKey=${apiKey}`;

  fetch(reverseGeocodingUrl)
    .then((response) => response.json())
    .then((data) => {
      const address = data.features[0].properties.formatted;
      resultElement.value = address;
    })
    .catch((error) => {
      console.log("Error getting reverse geocoding data:", error);
      resultElement.value =
        "Kon het adres niet vinden. Er is een fout opgetreden.";
    });
}
```

### 3. Error Handling
**Gegooide fouten zijn een goede zaak! Ze betekenen dat de runtime succesvol heeft geïdentificeerd dat er iets mis is gegaan in je programma en het laat je dit weten door de uitvoering van de functie op de huidige stack te stoppen, het proces te beëindigen (in Node) en je op de console te informeren met een stack trace.**

In de code hierboven. Heb ik in de fetch een .catch((error) voor wanneer er geen adres gevonden wordt. Met een console.log van een fout en een  foutmelding die je in de browser ook kan zien. Deze is voor als de Reverse geocoding van Geoapify niet de data kan ophalen.

![Scherm­afbeelding 2023-05-21 om 12 56 10](https://github.com/marcanthonybakker/blok-tech-/assets/118165939/45f829b2-01e8-4cbc-87cd-821cc8fdb65c)

Maar ik heb ook een message in de browser en console.log voor wanneer het Browser geolocation API niet jouw latitude en longitude kan vinden

```javascript
// Error handling voor geolocation
function onError(error) {
  resultElement.value =
    "Error opgelopen met het opladen van uw locatie: " + error.message;
}
```

![Scherm­afbeelding 2023-05-21 om 13 00 20](https://github.com/marcanthonybakker/blok-tech-/assets/118165939/15b92ac3-11e2-4d98-a199-e227aa245c33)

### 4. Formatting
**JavaScript is ongetypeerd, dus hoofdletters geven veel informatie over je variabelen, functies, enz. Deze regels zijn subjectief, dus je team kan kiezen wat ze willen. Het belangrijkste is dat je, wat je ook kiest, consistent bent.**

Ik ben gewend aan camelCasing waarvan de het eerste woord van jouw function, variabele etc, begint met onderkast en elk daarop volgende woord wel begint met een hoofdletter. Dus bijvoorbeeld Api + Key wordt dan:

```javascript
const apiKey = "15a0ff507ba54cdeaa2699add37a5999";
```

Voor de rest gebruik ik de extensie Prettier voor alle overige stijl regels binnen de code zelf. Dat is lekker simpel door af en toe alle code te formatten in de code editor.


### 5. Comments
**Laat geen uitgecommentarieerde code achter in je codebase
Versiebeheer bestaat niet voor niets. Laat oude code in je geschiedenis staan.**

Ik had bijvoorbeeld eerst het idee om ook een voeg afbeelding toe functie toe te passen in mijn form, maar ik heb later vanwege tijdsnood besloten om dat toch niet te doen. Maar ik liet die code toch even als commentaar staan voor het geval dat ik het nog wel wil gebruiken. Nu is dat weg en kan ik dat op ieder moment terug kijken in mijn geschiedenis van de repository

![Scherm­afbeelding 2023-05-21 om 10 42 32](https://github.com/marcanthonybakker/blok-tech-/assets/118165939/f06cc0b5-7164-4e6b-8630-35b425b75666)

## Conclusie
**Wat heb ik gezien**
Wat linters kunnen doen en hoe je deze toevoegt aan mijn code editor.

**Wat heb ik gedaan**
Ik heb onderzoek gedaan naar verschillende linters, wat deze doen en welke ik handig vindt. Uiteindelijk heb ik gekozen voor een simpele Linter, quick-lint-js.

**Wat neem ik mee**
Het belang van Linters, en het schrijven van overzichtelijke code. Dat ESLint handiger is voor een team project vanwege de mogelijkheid van het maken van stijl regels.

## Bronnen
* Ryanmcdermott. (z.d.). GitHub - ryanmcdermott/clean-code-javascript: Clean Code concepts adapted for JavaScript. GitHub. Geraadpleegd op 15 mei 15AD, van https://github.com/ryanmcdermott/clean-code-javascript
