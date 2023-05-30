## Database Structure
Voor mijn database heb ik MongoDB gebruikt. De database wilde ik simpel houden. Mijn doel met het database is om alleen string date op te slaan. Denk aan wat je invult in het formulier en een gebruikers naam. Als ik tijd over heb, wil ik data zoals het tijdstip en datum van versturen ook verzamelen voor wanneer je, jouw formulier wilt terugkijken op de berichten pagina en wilt weten hoe lang geleden dat was.

## Welke gegevenstypen gebruikt u op basis van uw invoervelden?
Al deze data kan opgeslagen worden als string data, oftewel zinnen. Als het mij lukt, wil ik ook de datum en tijd opslaan van wanneer je het  formulier verzend. In mijn formulier verzamel ik de volgende data in ieder geval:
* Plaats, met HTML tag: input type="text"
* Hobby, met HTML tag: select
* Datum, met HTML tag: input type="date"
* Beschrijving, met HTML tag: textarea

## Hoe heeft u uw database gestructureerd (datamodel)?
**Ik heb voor nu (23-5-2023) nog niet de bij behorende les gehad om aan de database te kunnen werken. Dit gedeelte zal ingevuld worden vóór ik mijn A1 back end mondeling heb. Voor nu heb ik mijn data opgeslagen op de server en verstuur ik deze met res.render met de URL van de bijbehorende pagina. Daar die roept een CONST variabele op die string data bewaart. Dit is tijdelijk voor mijn A1 project mondeling. Dit is simpelweg om de UX te demonstreren. Maar het doel is wel om deze dat op te slaan naar de database en op te roepen om weer te plaatsen op de berichten pagina. Dit ziet er zo uit:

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



## Hoe ziet de documentstructuur eruit in MongoDB?
Zie zin **Ik heb (..) mondeling heb.

## Heeft u meerdere collecties gebruikt?
Zie zin **Ik heb (..) mondeling heb.

(It can be helpful to visualize the database with diagrams or screenshots of your cluster.)

## Conclusie
**Wat heb ik gezien**
a

**Wat heb ik gedaan**
a

**Wat neem ik mee**
a

## Bronnen
* 