
# Api research

Voor mijn app heb ik onderzoek gedaan naar browser en third party API's die ik van [MDN](https://developer.mozilla.org/en-US/docs/Web/API) en 
[Geoapify](https://github.com/public-apis/public-apis) gehaald heb. Ik wilde met API's het invoeren van de gebruikers plaats verbeteren. En ik heb uiteindelijk ervoor gekozen om dat te doen met twee API's.
* Notifications API.
* Geolocation API.
* Reverse geocoding API van Geoapify.

## Welke web API's zou ik willen implementeren en waarom?
* (Kort onderzocht, niet gebruikt) Notifications API, zodat ik de gebruiker in de site zelf een bericht kan geven voor als het uitgenodigde persoon het bericht accepteert of niet. Ik heb er uiteindelijk voor gekozen om deze API niet te implementeren want het vult niet veel aan op mijn huidige progressieve enhancement idee.
* Geolocation, zodat de gebruiker in één klik zijn locatie kan doorsturen voor in de uitnodiging. Het heeft alleen niet een perfecte oplossing. Want deze browser API geeft alleen de data van jouw huidige latitude en longitude. Daar heb je weinig aan. Daarom heb je een extra API nodig die deze data gebruikt om een (hele accurate) schatting te maken van jouw adres.
* Reverse geocoding, het zoeken van de gebruikers adres met de gekregen data van de Geolocation API. Eerst probeerde ik te doen met de reverse geocoding API van Google, maar daar moet je een account hebben dat maandelijks betalen aan heeft op een creditcard. Maar daar had ik geen zin in.

## Had de API precies de data die je wilde hebben of had je meerdere API calls nodig?
Niet helemaal, daarom had ik er twee nodig om de huidige locatie van de gebruiker automatisch in te vullen. De een zoekt naar latitude en longitude en de ander gebruikt dit om een passend adres te kiezen. 

**Geolocation API-call**:
```javascript
function getLocation() {
  if (navigator.geolocation) {
    navigator.geolocation.getCurrentPosition(onSuccess, onError);
  } else {
    resultElement.value = 'Geolocation is niet beschikbaar voor uw browser.';
  }
}
```
* Gebruikt de getCurrentPosition-methode van de navigator.geolocation om de huidige locatie van de gebruiker op te halen.

**Reverse Geocoding API-call**:
```javascript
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

function onError(error) {
  resultElement.value = 'Error opgelopen met het opladen van uw locatie: ' + error.message;
}

getLocationBtn.addEventListener('click', getLocation);
```
* Bouwt een URL op voor het reverse geocoding API-verzoek met behulp van de opgehaalde breedtegraad (latitude), lengtegraad (longitude) en de API-sleutel (apiKey).
* Voert een HTTP GET-verzoek uit naar de Geoapify Reverse Geocoding API via de fetch-functie.
* Verwerkt de respons van de API door de JSON-data te extraheren met behulp van de response.json()-methode.
* Haalt het geformatteerde adres (address) op uit de eigenschappen van de eerste functie in de responsdata.
* Vult het adres in het element met de ID plaats (het resultaat-element) in.

## Hoe werkt de web API?
**Geolocation API-call**
Je browser doet een aanvraag aan jouw systeem om hardware te gebruiken die jouw locatie kan meten. Hij probeert de meest recente data te pakken. Je kan met deze API een twee callback maken voor wanneer er iets fout gaat met het inladen van de code. Voor een browser API hoef je niet speciale authenticatie of een URL API-verzoek. Je kan meteen beginnen met .getCurrentPosition voor jouw code.

## Hoe werkt een third-party API, heb je authenticatie nodig om het te gebruiken
**Reverse Geocoding API-call**
Om deze third-party API te gebruiken van Geoapify moet je een account aanmaken op hun site. Dat moet je doen zodat je een authentication code kan krijgen van de site. Als je de API wilt aanroepen in jouw code heb je een URL API-verzoek nodig. Dat moet je doen omdat deze API niet ingebouwd is in jouw browser. De authentication code en URL API-verzoek ziet er zo uit:

```javascript
const apiKey = '15a0ff507ba54cdeaa2699add37a5999';

const reverseGeocodingUrl = `https://api.geoapify.com/v1/geocode/reverse?lat=${latitude}&lon=${longitude}&apiKey=${apiKey}`;
```
![Scherm­afbeelding 2023-05-19 om 15 12 44](https://github.com/marcanthonybakker/blok-tech-/assets/118165939/8a9d003d-646a-49f0-88a0-7673b08e9f78)

## Conclusie
**Wat heb ik gezien**
De basis principes een theorie van API's en waar ik open-source/gratis versies kan vinden van betaalde third party API's.

**Wat heb ik gedaan**
Ik heb onderzoek gedaan naar browser en third party API's. Hoe de deze aanroept in code. En hoe je de gekregen informatie toepast in een werkende functionaliteit in mijn web feature.

**Wat neem ik mee**
Waar ik naar moet kijken met browser en third party API's als ik die nodig heb. Hebben ze authentication keys en een URL API-verzoeken nodig of niet? En wat allemaal al mogelijk is met browser API's. 

## Bronnen
* Notifications API - Web APIs | MDN. (2023, 28 februari). Geraadpleegd op 11 mei 2023, van https://developer.mozilla.org/en-US/docs/Web/API/Notifications_API
* Geolocation API - Web APIs | MDN. (2023, 20 februari). Geraadpleegd op 11 mei 2023, van https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API
* Place Autocomplete  |  Places API  |  Google for Developers. (z.d.). Google for Developers. Geraadpleegd op 18 mei 18AD, van https://developers.google.com/maps/documentation/places/web-service/autocomplete
* Geoapify GmbH. (2022, 22 december). Maps, APIs and components | Geoapify Location Platform. Geoapify. https://www.geoapify.com/
* Reverse Geocoding  |  Maps JavaScript API  |  Google for Developers. (z.d.). Google for Developers. Geraadpleegd op 19 mei 2023, van https://developers.google.com/maps/documentation/javascript/examples/geocoding-reverse