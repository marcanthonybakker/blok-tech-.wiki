# Local dev environment

Voor mijn eigen codeer omgeving laat ik zelf het liefst zo veel mogelijk 'vanilla'. Omdat mijn projecten nog relatief klein zijn, vind ik dat  ik nog niet zo veel hulp tools nodig heb. En ik zal later wel uitvinden wat misschien makkelijker kan door middel van een instelling, extensie etc.

## Welke editor gebruik ik en waarom?
Ik gebruik nu VSCode, omdat aangeraden werd op mijn opleiding. Ook is volgens [Stackoverflow](https://survey.stackoverflow.co/2022/#section-most-popular-technologies-integrated-development-environment) VSCode de meest populaire codeer software. Dus als ik problemen heb met de software is het makkelijk om online oplossingen te vinden van andere gebruikers die hetzelfde probleem hebben. Vroeger heb ik gewerkt met Adobe Dreamweaver, dat vond ik toen erg clunky en niet intuïtief. En als ik daar problemen mee had, dan kon ik het vaak ook niet vinden.

## Welk thema gebruik ik en waarom?
Zelf gebruik ik color thema: Dark High Contrast. Hoog contrast vind ik handig om duidelijk het verschil te zien in de code. En dark mode vind ik wat fijner voor mijn ogen dan een witte achtergrond. Vooral als je lang aan het coderen bent.

<img width="1439" alt="Scherm­afbeelding 2023-05-18 om 10 23 26" src="https://github.com/marcanthonybakker/blok-tech-/assets/118165939/b663cd04-c2c3-4f4a-8828-36f81844ea3c">

## Welke extensies vindt ik handig?
Tot nu toe gebruik ik extensies. En ik denk dat ik dat ik voor nu nog niet meer nodig heb met de code die ik schrijf. Deze extensies helpen mij de ervaring van coderen te verbeteren. Denk aan
* Live server van Ritwick Dey, dit maakt een live versie van je website zodat je live aanpassingen aan je website kan zien en meteen kan aanpassen.
* W3C Web Validator van Celian Rbiboulet, dit checkt of jouw html en css geschreven is zoals het W3C bedoelt heeft.
* GitHub Copilot van Github, dit geeft automatisch suggesties naar hoe je code zou verder invullen, heel handig voor bijvoorbeeld functions.
* quick-lint-js van quick-lint, zoekt syntax fouten in jouw code en duidt deze aan met een rood streepje onder de code.
* Prettier van Prettier, is een code formatter die een consistente stijl laat toepassen op jouw code.

## Heb ik mijn settings.json aangepast in mijn code editor om features aan of uit te zetten?
Tot zo ver ik zag, zag ik geen handige aanpassingen om in mijn editor te maken. Als ik dit zou doen dan zal ik waarschijnlijk onnodige problemen oplopen. Maar in ieder geval kan je deze settings bekijken doormiddel van cmd + shift + p en dan settings.json in te typen in de zoekbalk. Deze .json bevat instellingen zoals.

```
	// Controls whether the diff editor shows +/- indicators for added/removed changes.
	"diffEditor.renderIndicators": true,

	// When enabled, the diff editor shows arrows in its glyph margin to revert changes.
	"diffEditor.renderMarginRevertIcon": true,

	// Controls whether the diff editor shows the diff side by side or inline.
	"diffEditor.renderSideBySide": true,
```

![Scherm­afbeelding 2023-05-18 om 10 45 59](https://github.com/marcanthonybakker/blok-tech-/assets/118165939/08b12623-78c7-443b-a47c-503852b7cf8f)

## Heb ik mijn CLI (shell) aanpassingen gebracht.
* Wat betreft spaceship prompt. Deze toevoeging lijkt mij nog best ingewikkeld om te leren om het optimaal te gebruiken. En tot nu toe gebruik ik de CLI niet heel erg veel om het nodig.
* Wel heb ik de kleur en font aangepast. Van de basis wit naar een licht doorzichtig zwarte achtergrond en een grotere font. De zwarte achtergrond is fijner voor mijn ogen, net zoals bij mijn tekst editor. En ik vond de originele font grootte ook net wat te klein. Verder heb ik het niet aangepast, dat vind ik net te overdreven voor een al enorm simpel interface.
* En aliasing heb ik vermijd, ik vind dat enorm overbodig en ook erg ingewikkeld. Voor de paar commands die ik maak in mijn CLI.

<img width="722" alt="Scherm­afbeelding 2023-05-18 om 10 24 20" src="https://github.com/marcanthonybakker/blok-tech-/assets/118165939/54bd7391-1258-4c26-941a-d7206227757a">

## Conclusie
**Wat heb ik gezien**
Introductie van alle mogelijkheden aanpassingen. 

**Wat heb ik gedaan**
Ik heb goed gekeken naar mijn eigen code editing omgeving, wat ik hier aan kan verbeteren en wat er allemaal mogelijk is in de instellingen.

**Wat neem ik mee**
Voor in de toekomst als ik mij bedenk dat iets misschien makkelijker kan, dat ik dat kan aanpassen met modificaties, instellingen of extensies. Voor nu voel ik mij nog comfortabel met meest standaard instellingen. Maar met meer ervaring zal ik waarschijnlijk naar verlangen naar verbeteringen in mijn codeer omgeving.

## Bronnen
* Stack Overflow Developer Survey 2022. (z.d.). Stack Overflow. Geraadpleegd op 26 april 2023, van https://survey.stackoverflow.co/2022/#section-most-popular-technologies-integrated-development-environment
* Stanton, L. (2023). How to Open Settings.json in VS Code. Alphr. https://www.alphr.com/vs-code-how-to-open-settings-json/