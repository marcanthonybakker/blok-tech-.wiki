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

https://github.com/ryanmcdermott/clean-code-javascript

### 1. Variables
Don't add unneeded context
If your class/object name tells you something, don't repeat that in your variable name.

Hoe ik het eerst had

```javascript
const submitButton = document.querySelector('.form main div:last-of-type>input');

const inputHobby = document.getElementById('hobby-select');
const hobbySelector = document.querySelector('.form select');
let hobbyAan = false;

const inputPlaats = document.getElementById('plaats');
const plaatsSelector = document.querySelector('.form input');
let plaatsAan = false;

const inputDatum = document.getElementById('datum');
const datumSelector = document.querySelector('.form input[type=date]');
let datumsAan = false;

const inputBeschrijving = document.getElementById('beschrijving');
const beschrijvingSelector = document.querySelector('.form main textarea');
let beschrijvingAan = false;
```

Hoe het er nu staat


### 2. Functions
Functions should do one thing
This is by far the most important rule in software engineering. When functions do more than one thing, they are harder to compose, test, and reason about. When you can isolate a function to just one action, it can be refactored easily and your code will read much cleaner. If you take nothing else away from this guide other than this, you'll be ahead of many developers.

### 3. Error Handling
Thrown errors are a good thing! They mean the runtime has successfully identified when something in your program has gone wrong and it's letting you know by stopping function execution on the current stack, killing the process (in Node), and notifying you in the console with a stack trace.

Don't ignore caught errors
Doing nothing with a caught error doesn't give you the ability to ever fix or react to said error. Logging the error to the console (console.log) isn't much better as often times it can get lost in a sea of things printed to the console. If you wrap any bit of code in a try/catch it means you think an error may occur there and therefore you should have a plan, or create a code path, for when it occurs.


### 4. Formatting
Use consistent capitalization
JavaScript is untyped, so capitalization tells you a lot about your variables, functions, etc. These rules are subjective, so your team can choose whatever they want. The point is, no matter what you all choose, just be consistent.

### 5. Comments
Don't leave commented out code in your codebase
Version control exists for a reason. Leave old code in your history.

## Conclusie
**Wat heb ik gezien**
Wat linters kunnen doen en hoe je deze toevoegt aan mijn code editor.

**Wat heb ik gedaan**
Ik heb onderzoek gedaan naar verschillende linters, wat deze doen en welke ik handig vindt. Uiteindelijk heb ik gekozen voor een simpele Linter, quick-lint-js.

**Wat neem ik mee**
Het belang van Linters, en het schrijven van overzichtelijke code. Dat ESLint handiger is voor een team project vanwege de mogelijkheid van het maken van stijl regels.

## Bronnen
* Ryanmcdermott. (z.d.). GitHub - ryanmcdermott/clean-code-javascript: Clean Code concepts adapted for JavaScript. GitHub. Geraadpleegd op 15 mei 15AD, van https://github.com/ryanmcdermott/clean-code-javascript
