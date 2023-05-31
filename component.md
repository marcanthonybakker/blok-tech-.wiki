## Client-side Component
### Progressieve enhancement 1 | CONCEPT.
Ik heb twee progressieve enhancements die JS gebruiken. De eerst zorgt ervoor dat je pas de submit button ziet wanneer je alle form velden hebt gefocust. Met het focussen van de form velden krijg je een groene lijn rondom het veld. Dit laat de gebruiker herinneren om alle velden in te vullen. Dat is handig vanwege het feit dat de doelgroep, senioren vergeetachtig kan zijn. 

Form niet ingevuld zonder submit button             |  Form submit zichtbaar maar niet compleet ingevuld
:-------------------------:|:-------------------------:
![Scherm­afbeelding 2023-05-20 om 11 00 59](https://github.com/marcanthonybakker/blok-tech-/assets/118165939/47a2575a-1d09-4556-be97-24aa1509bcc5) |  ![Scherm­afbeelding 2023-05-20 om 10 34 22](https://github.com/marcanthonybakker/blok-tech-/assets/118165939/5c59b3a0-96a0-43c0-be12-938e51d018ac)

### Progressieve enhancement 1 | FALLBACKS.
**Javascript**
Voegt een groene border rondom het element toe als je over een formulier tag focust, dat is dus click en/of tab voor omdat niet alle gebruikers kunnen makkelijk een muis bewegen, inclusief design dus. Ook heb ik een het een langzame en smooth groei animatie toegevoegd zodat de gebruiker niet schrikt van de plotselinge verandering. Ook zie je pas de submit knop als alle input velden tenminste 1 keer gefocust zijn geweest.

![Scherm­afbeelding 2023-05-31 om 09 45 11](https://github.com/marcanthonybakker/blok-tech-/assets/118165939/bbce5bb3-ad1b-46b2-873d-87582ddaa034)

**CSS**
Als de JS uitvalt heb ik nog styling die de gebruiker laat herinneren dat hij iets moet invullen. Als het persoon over een formulier tag heen hover of focust dan voegt het een blauwe border rondom het element toe om de gebruiker te laten herinneren om iets in te vullen. Nogmaals :hover en :focus voor inclusief design. Nogmaals een smooth transitie.

![Scherm­afbeelding 2023-05-31 om 09 44 25](https://github.com/marcanthonybakker/blok-tech-/assets/118165939/78c0c0fb-1232-4dca-a7af-eaa0c2380d98)

**HTML**
Ook als de JS en de CSS uitvalt heb ik een manier om de gebruiker te herinneren om wat in te vullen. Met de html tag toevoeging required zorg ik ervoor het formulier ook niet verstuurd wordt voordat alles is ingevuld. En deze melding laat hij zien op elke formulier invul tag. Dat wordt ook met een grafische melding te zien op je browser zelfs zonder CSS en JS. Door de fieldset tag krijg je een duidelijk randje rondom het formulier om duidelijk te maken dat alle input velden om hetzelfde formulier gaan. En de legend tag laat weten waar het formulier gaat.

Duidelijk form veld door tags fieldset en legend             |  Nog niet ingevuld formulier deel melding
:-------------------------:|:-------------------------:
![Scherm­afbeelding 2023-05-31 om 09 38 20](https://github.com/marcanthonybakker/blok-tech-/assets/118165939/ab0ec1a9-10ee-494c-9711-dace7af1b1cd) |  ![Scherm­afbeelding 2023-05-31 om 09 38 26](https://github.com/marcanthonybakker/blok-tech-/assets/118165939/533610eb-c71c-4f0d-aada-f0357bc09a27)

### Progressieve enhancement 2 | CONCEPT.
De tweede progressieve enhancement die JS gebruikt is het automatisch invullen van jouw locatie met de "Gebruik huidige locatie" knop onder de plaats form. Dat doe ik met het browser Geolocation API en Reverse geocoding API van Geoapify, waar ik in het API research wiki page extensief over gehad heb. Deze functie is handig omdat ik mij zo kan voorstellen dat de gebruiker vaak zijn of haar eigen huis als locatie wil gebruiken om af te spreken.

### Progressieve enhancement 2 | FALLBACK.
**Javascript**
Automatisch invullen van jouw eigen huidige locatie. doormiddel van een knop en twee API's. Het uitzetten van een waarschuwing wanneer de JS aanstaat. Uitleg onder het kopje CSS.

```javascript
// css fallback voor geolocation, stop met het hiden van een waarschuwing blok
const jsCheck = 1;
const geenGeolocatieWaarschuwing = document.querySelector("fieldset>section>p");
const locatieKnopSelector = document.querySelector("fieldset>section>button");

if (jsCheck == 1) {
  geenGeolocatieWaarschuwing.classList.add("uit");
  locatieKnopSelector.classList.remove("uit");
}
```

```css
.uit {
  display: none;
}

fieldset>section>p {
  margin-top: 0.5em;
  font-size: 1.5em;
  color: var(--red);
}
```

**CSS**
Als de JS uitvalt dan werken de API's natuurlijk niet meer. Dus ik heb ervoor besloten om waarschuwing en mogelijk oplossing tekst te verbergen als de JS aan staat. En dat die tekst aanstaat als de JS uit is. Ook heb ik ervoor besloten om het gebruik huidig locatie knop weg te  doen omdat die dan toch niet meer werkt als de JS niet aanstaat. Op dat moment staat hij toch in de weg. De CSS helpt daarmee door middel van de selectoren die bijvoorbeeld met display none delen onzichtbaar maken, of de rode kleur die de waarschuwing duidelijk maakt dat je moet opletten.

![Scherm­afbeelding 2023-05-31 om 11 01 34](https://github.com/marcanthonybakker/blok-tech-/assets/118165939/ec7181d4-a164-435b-9187-dd3f62c7709f)

**HTML**
Ook als de JS en de CSS uitvalt staat er inderdaad nog steeds een veld waar je jouw adres kan invullen. En de waarschuwingstekst staat er nog steeds. Zolang de server werkt, kan je nog steeds de data versturen naar de database.

![Scherm­afbeelding 2023-05-31 om 11 47 36](https://github.com/marcanthonybakker/blok-tech-/assets/118165939/9c8efa99-a3c9-43de-a269-0452ebe5342a)

## Welke client-side JavaScript gebruik je? Leg je code uit.
Voor de hide submit button code maak ik veel gebruik van const, om html tags van het dom aan te roepen. Let omdat de data moet veranderbaar moet zijn, zoals van false naar true veranderen. Ook gebruik ik .addEventlistener focus. Omdat ik wil dat de gebruiker naast klikken, ook zijn toetsenbord kan gebruiken om de progressive enhancement af te laten gaan. Dat kan handig zijn voor senioren waarvan gewrichten niet zo goed meer werken. Verder maak ik ook gebruik van .classList.add om CSS classes toe te voegen zodat de randen van de form tags toegevoegd worden. Tot slot maak ik gebruik van .classList.remove om de submit button weg te halen. De eerste versie van de code ziet er zo uit.

```javascript
// Dom elementen selecteren
const submitButton = document.querySelector(".form main div:last-of-type>input");

const inputHobby = document.getElementById("hobby-select");
const hobbySelector = document.querySelector(".form select");
let hobbyAan = false;

const inputPlaats = document.getElementById("plaats");
const plaatsSelector = document.querySelector(".form input");
let plaatsAan = false;

const inputDatum = document.getElementById("datum");
const datumSelector = document.querySelector(".form input[type=date]");
let datumsAan = false;

const inputBeschrijving = document.getElementById("beschrijving");
const beschrijvingSelector = document.querySelector(".form main textarea");
let beschrijvingAan = false;


// De submit button wordt uitgezet als er nog geen input is
if (
  hobbyAan == false &&
  plaatsAan == false &&
  datumsAan == false &&
  beschrijvingAan == false
) {
  console.log("submit uit");
  submitButton.classList.add("uit");
}

// De submit button wordt aangezet als alle input zijn tenminste 1 keertje zijn aangeklikt/gefocusd
function checkSubmitButton() {
  if (hobbyAan && plaatsAan && datumsAan && beschrijvingAan) {
    console.log("submit aan");
    submitButton.classList.remove("uit");
  }
}

inputHobby.addEventListener("focus", () => {
  console.log("hobby gefocust");
  hobbySelector.classList.add("ingevuld");
  hobbyAan = true;
  checkSubmitButton();
});

inputPlaats.addEventListener("focus", () => {
  console.log("plaats gefocust");
  plaatsSelector.classList.add("ingevuld");
  plaatsAan = true;
  checkSubmitButton();
});

inputDatum.addEventListener("focus", () => {
  console.log("datum gefocust");
  datumSelector.classList.add("ingevuld");
  datumsAan = true;
  checkSubmitButton();
});

inputBeschrijving.addEventListener("focus", () => {
  console.log("beschrijving gefocust");
  beschrijvingSelector.classList.add("ingevuld");
  beschrijvingAan = true;
  checkSubmitButton();
});
```

Wat betreft het gebruik huidig locatie knop dat werkt met API's, daar heb ik al grondig over verteld in het API research wiki page. Maar nog even de belangrijke stukjes code in het kort. 
* .getCurrentPosition, gebruik jouw browser API om latitide en longitude op te halen.
* fetch(reverseGeocodingUrl), gebruikt de Reverse geocoding API van Geoapify met door de URL op te halen via de const met de parameter.
* response.json, maakt een JSON-response van het Reverse geocoding API HTTP-verzoek./
De eerste versie van de code ziet er zo uit.

```javascript
// Code voor geolocation API en reverse geocoding van Geoapify
const apiKey = 'apikey';
const resultElement = document.getElementById('plaats');
const getLocationBtn = document.getElementById('getLocationBtn');

function getLocation() {
  if (navigator.geolocation) {
    navigator.geolocation.getCurrentPosition(onSuccess, onError);
  } else {
    resultElement.value = 'Geolocation is niet beschikbaar voor uw browser.';
  }
}

// Reverse geocoding van Geoapify
function onSuccess(position) {
  const latitude = position.coords.latitude;
  const longitude = position.coords.longitude;

  const reverseGeocodingUrl = `https://api.geoapify.com/v1/geocode/reverse?lat=${latitude}&lon=${longitude}&apiKey=${apiKey}`;

  fetch(reverseGeocodingUrl)
    .then(response => response.json())
    .then(data => {
      const address = data.features[0].properties.formatted;
      resultElement.value = address;
    })
    .catch(error => {
      console.log('Error getting reverse geocoding data:', error);
      resultElement.value = 'Kon het adres niet vinden. Er is een fout opgetreden.';
    });
}

// Error handling voor geolocation
function onError(error) {
  resultElement.value = 'Error opgelopen met het opladen van uw locatie: ' + error.message;
}
```

## Welke functies van ES6 gebruik je?

* Arrow functions
* Let en const variabelen
* Template literals
* Object destructuring
* Array methoden

## Wat heb je verbeterd met CSS?
**Flex box** Ik zet delen van de site onder elkaar om beter leesbaar te worden met Flexbox. Bijvoorbeeld  "1. Plaats:" staat nu boven "Jouw adres" staan onder elkaar in plaats van naast elkaar. Dat helpt geeft een beter lees overzicht van alle form delen.

**Typografie en opmaak** Ik heb het font groter gemaakt zodat de senioren doelgroep de site makkelijker kan lezen. Ook de algemene opmaak helpt de gebruiker de site gebruiken. Denk bijvoorbeeld aan kleur contrast. Ook heb ik net genoeg afstand aan alle form delen gegeven om een beter overzicht te houden van het gehele invul form.

**CSS animatie** Als je over de titel of op de form invoer elementen heen hovert dan krijg je een ander kleurtje. Dat geeft aan de gebruiker aan dat, dat element belangrijk is. Zodat zij niet vergeten om dat in te voeren.

## Hoe is de browserondersteuning? Werkt de functie in alle browsers?
Tot zo ver heb de de site op de volgende browser geprobeerd. Je moet alleen op jouw computer locatie aanzetten. En misschien ook per browser.
Verder heb ik ook een prefixer over mijn CSS heen gegooid. Dit zorgt ervoor dat als sommige css features niet ondersteund zijn op bepaalde browsers, dat ze op een andere manier bijna het zelfde eruit zien.
* ✅ Chrome, werkt 
* ✅ Safari, werkt 
* ✅ Firefox, werkt 
* ✅ Opera, werkt 

## Conclusie
**Wat heb ik gezien**
Ik heb terug gekeken naar mijn code en kritisch gekeken naar wat er precies staat en hoe het werkt.

**Wat heb ik gedaan**
Ik heb twee progressive enhancements gemaakt. De eerste die de submit button pas laat zien nadat de gebruiker met alle form tags interactie heeft gehad heeft. Deze is handig omdat de site ook zonder CSS en JS de gebruiker blokkeert met het versturen van de form als hij niet helemaal ingevuld is. De tweede progressive enhancement werkt met API's en die werkt niet meer als de JS niet werkt. Maar ik heb wel voor beide progressive enhancements creatieve fallbacks bedacht.

**Wat neem ik mee**
Ik vind het alleen nog te moeilijk om ervoor te zorgen dat de site kan checken of de data die je ingevuld hebt ook echt klopt bij de vorm. Als ik meer tijd had dan zou ik dat implementeren, maar voor nu ben ik tevreden.

## Bronnen
* Autoprefixer CSS online. (z.d.). Geraadpleegd op 31 mei 2023, van https://autoprefixer.github.io/
