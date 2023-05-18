## Templating

## Onderzoek
Ik heb gekeken naar EJS en PUG. Van beide vindt ik hun Getting started pagina erg overweldigend. Ja, er zit verschil tussen deze manieren van templating, maar met beide kost het even om te begrijpen. In principe komt het toch op het zelfde neer. Maar wat kan je met een EJS? Je kan dynamisch gegevens weergeven, bijvoorbeeld van een database of andere delen van jouw template weergeven. Deze templates zijn voor meerendeel gebaseerd op HTML samen met EJS specifieke tags. En dat ziet er zo uit:

```javascript
<head>
    <%- include('partials/head.ejs') %>
    <title>Hobby Match prototype</title>
</head>

<body class="form">

    <header>
        <%- include('partials/header.ejs') %>
    </header>
```

## Waarom EJS
Omdat dat de templating taal is die mijn docent ook gebruikt. Dan als ik ergens vast zit, dan kan mijn docent dat gemakkelijk beantwoorden. Ook hebben veel mede studenten voor dezelfde reden EJS gekozen. Wat helpt, want dan kan ik ook vragen stellen en op hun repositories kijken.
Dat heeft mij dus ook heel goed geholpen met het maken van mijn EJS templates.

## Handige features

* Ast-compileren en renderen
* Eenvoudige sjabloontags: <% %>
* Aangepaste scheidingstekens (bijv. gebruik [? ?] in plaats van <% %>)
* Inclusie van sub-sjablonen
* Wordt geleverd met een opdrachtregelinterface (CLI)
* Ondersteuning voor zowel server-side JS als browser
* Statische caching van tussenliggende JavaScript
* Statische caching van sjablonen
* Voldoet aan het Express weergavesysteem.

## Conclusie
**Wat heb ik gezien**
Welke templating engines er zijn, hoe ze werken met de server. En wat de verschillen zijn van EJS en Handlebars

**Wat heb ik gedaan**
Ik heb dynamische pagina's gemaakt met EJS. Even vastgelopen met het mijn server want app.get en res.render werkte niet. Maar dat had te maken met de file naam van mijn templates.

**Wat neem ik mee**
Wat de basis is van een templating engine en hoe ik dat in mijn feature moet toepassen. Wat de verdere mogelijkheden zijn van de templating engine.

## Bronnen
* EJS -- Embedded JavaScript templates. (z.d.). Geraadpleegd op 12 mei 2023, van https://ejs.co/
