## Database Structure
Voor mijn database heb ik MongoDB gebruikt. De database wilde ik simpel houden. Mijn doel met het database is om alleen string date op te slaan. Denk aan wat je invult in het formulier en een gebruikers naam. Als ik tijd over heb, wil ik data zoals het tijdstip en datum van versturen ook verzamelen voor wanneer je, jouw formulier wilt terugkijken op de berichten pagina en wilt weten hoe lang geleden dat was.

## Welke gegevenstypen gebruikt u op basis van uw invoervelden?
Al deze data kan opgeslagen worden als string data, oftewel zinnen. Als het mij lukt, wil ik ook de datum en tijd opslaan van wanneer je het  formulier verzend. In mijn formulier verzamel ik de volgende data in ieder geval:
* Plaats, met HTML tag: input type="text"
* Hobby, met HTML tag: select
* Datum, met HTML tag: input type="date"
* Beschrijving, met HTML tag: textarea

## Hoe werkt de interactie met de datase?

**Versie 1**
Ik heb voor nu (23-5-2023) nog niet de bij behorende les gehad om aan de database te kunnen werken. Dit gedeelte zal ingevuld worden vóór ik mijn A1 back end mondeling heb. Voor nu heb ik mijn data opgeslagen op de server en verstuur ik deze met res.render met de URL van de bijbehorende pagina. Daar die roept een CONST variabele op die string data bewaart. Dit is tijdelijk voor mijn A1 project mondeling. Dit is simpelweg om de UX te demonstreren. Maar het doel is wel om deze data op te slaan naar de database en op te roepen om weer te plaatsen op de berichten pagina. Dit ziet er zo uit:

```javascript
// Formulier pagina https link
app.get('/', (req, res) => {
  res.render('form.ejs', { gebruikerData });
});

// Berichten pagina https link
app.get('/berichten', (req, res) => {
  res.render('berichten.ejs');

  //nep data om dynamisch te plaatsen op mijn template pagina's
  const plaatsData = 'Wibautstraat 2, 1091 GM Amsterdam, Netherlands (server data)';
  const hobbyData = 'tuinieren (server data)';
  const datumData = '26-05-2023 (server data)';
  const beschrijvingData = 'Ik hou van tuinieren (server data)';
  const verzendingData = '26-05-2023 om 14:00 (server data)';
  res.render('berichten.ejs', { plaatsData, hobbyData, datumData, beschrijvingData, verzendingData, gebruikerData });
});
```

**Versie 2**
In de tweede versie heb ik ervoor gezorgd met app.post, om de form data te versturen naar variabelen op de server zelf. Dat was een tijdelijke oplossing voor het cijfer van project. Maar verdere documentatie hiervan is te zien op de history pagina van deze repository.

**Versie 3**
Voor het oproepen van de gebruiker data van de database gebruik ik de .find en .toArray om de juiste data aan te wijzen. Daarna staat wat ik wil hebben in de curly brackets. Deze code ziet er zo uit: 

```javascript
  const gebruikerData = await collectionGebruikerData.find({}).toArray();
  res.render("form.ejs", { gebruikerData });
```

Daarna heb ik een ik een function die de data in de database stop als daar naar gevraagd wordt. Deze functie moet eerst met de mongoDB client koppelen zodat hij de data kan door sturen. Deze code ziet er zo uit:

```javascript
// Formulier gegevens naar de database sturen
async function stopDataInDatabase(data) {
  try {
    // Verbind met de database
    await client.connect();

    // Selecteer de gewenste database en collectie
    const db = client.db("bloktech");

    // Voeg de gegevens toe aan de collectie
    const result = await collectionFormulierData.insertOne(data);
    console.log(
      "Gegevens zijn succesvol toegevoegd aan de database:",
      result.insertedId
    );
  } catch (err) {
    console.error("Fout bij het toevoegen van gegevens aan de database:", err);
  }
}
```

Bij het plaatsen van de data moet op de berichten pagina moet er nog wat gedaan worden. Eerst wordt er weer naar de data gezocht met .find em .toArray. Ook wil ik een conditional voor wanneer er nog geen formulier data op de database staat. Want dan wil ik op zijn plaats staan dat er nog geen formulier is ingevuld. Dat doe ik met plaats.Data.length === 0. Dat kijkt of er wel gegevens staan. Zo niet dan wordt er dummy tekst toegevoegd met plaatsData: [{ plaatsData: "Nog geen formulier ingevuld" }]. Daarna wordt het gerenderd met of zonder dummy data. De code hiervan ziet er zo uit:

```javascript
// Laad de berichten pagina met de gegevens uit de database
app.get("/berichten", async (req, res) => {
  try {
    const gebruikerData = await collectionGebruikerData.find({}).toArray();
    const plaatsData = await collectionFormulierData.find({}).toArray();
    const hobbyData = await collectionFormulierData.find({}).toArray();
    const datumData = await collectionFormulierData.find({}).toArray();
    const beschrijvingData = await collectionFormulierData.find({}).toArray();

    if (
      // Check of er gegevens in de database staan, zo niet geef dummy data door
      plaatsData.length === 0 ||
      hobbyData.length === 0 ||
      datumData.length === 0 ||
      beschrijvingData.length === 0
    ) {
      // Genereer dummy data
      const dummyData = {
        gebruikerData: [{ gebruikerData: "" }],
        plaatsData: [{ plaatsData: "Nog geen formulier ingevuld" }],
        hobbyData: [{ hobbyData: "Nog geen formulier ingevuld" }],
        datumData: [{ datumData: "Nog geen formulier ingevuld" }],
        beschrijvingData: [{ beschrijvingData: "Nog geen formulier ingevuld" }],
      };

      // Geef de dummy data door aan de template
      res.render("berichten.ejs", dummyData);
    } else {
      // Geef de opgehaalde gegevens door aan de template
      res.render("berichten.ejs", {
        gebruikerData,
        plaatsData,
        hobbyData,
        datumData,
        beschrijvingData,
      });
    }
  } catch (err) {
    console.error("Fout bij het ophalen van gegevens:", err);
  }
});
```

De template maakt gebruik van EJS tags zoals ```html <%= plaatsData[0].plaatsData %>.``` Dit betekent dat hij van de plaatsdata pakt hij de eerste van de array. Want met een array begin je te tellen met 0.

## Heeft u meerdere collecties gebruikt?
Ik heb uiteindelijk twee collecties gebruikt. Collectie 1, formulierDataCollectie. Hierin worden er gebruikers informatie opgeslagen. Voor nu staat alleen ik er in als gebruiker. Voor in de toekomst zouden dat er meer kunnen zijn. Maar dat hoort niet bij mijn feature.

![Scherm­afbeelding 2023-05-30 om 14 46 32](https://github.com/marcanthonybakker/blok-tech-/assets/118165939/3e2cc32c-87ed-4f98-80b2-8e5a3bd1d26b)

Voor collectie 2, gebruikerData, daar sla ik de informatie op die je op de formulier pagina opstuurt. Deze informatie CREATE en recieve ik dus  via de browser. Tot zo ver ik het aan de praat kan krijgen kan je alleen je eerste verstuurde formulier zien in het prototype, maar de data komt wel van de database.

![Scherm­afbeelding 2023-05-30 om 14 46 22](https://github.com/marcanthonybakker/blok-tech-/assets/118165939/8fa96c0b-a42c-4f59-87f2-6a971e5bd19b)

## Conclusie
**Wat heb ik gezien**
Basis structuur en werking van mongoDB. En wat voor soort code ik moet gebruiken om de connecties te kunnen maken om date in ieder geval te kunnen creëren en oproepen via de database.

**Wat heb ik gedaan**
Ik heb ervoor gezorgd dat data binnenkomt via alleen de server en met de database.
Geworsteld, geschreeuwd en gevloekt om de database in enige werking te laten werken met mijn prototype.

**Wat neem ik mee**
Dat dit je heel goed van te voren in moet plannen hoe je data eruit gaat zien, hoe je dat gebruikt op jouw website en wat je daarmee gaat doen. Want als je dat nog niet gedaan hebt is het heel moeilijk om het te laten werken. Ik heb twee methoden van de CRUD kunnen laten werken op mijn feature. De methoden CREATE en RECIEVE.

## Bronnen
* Data Types — MongoDB Shell. (z.d.). Geraadpleegd op 30 mei 2023, van https://www.mongodb.com/docs/mongodb-shell/reference/data-types/
* Wikipedia contributors. (2023). Query string. Wikipedia. https://en.wikipedia.org/wiki/Query_string
* Route Parameters | Routing and Navigation | Vaadin Docs. (z.d.). Geraadpleegd op 30 mei 2023, van https://vaadin.com/docs/latest/routing/route-parameters