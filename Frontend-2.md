# Front-end Week 1: Progressive Enhancement Findings

## Desk research **Progressive Enhancement**

Progressive Enhancement houdt in dat je website/ app op elke browser werkt. Dit houdt dus ook in op oudere versie van browsers. De eerste laag bestaat uit HTML (semantisch correct). Zodat de informatie/inhoud centraal staat en voor iedereen dus goed te volgen is. Daarna komt de tweede laag, die bestaat uit CSS. Zodat je de visuele weergave kan opmaken. En als laatste Javascript voor nog meer gebruiksvriendelijkheid. Door Progressive Enhancement is je website altijd goed te volgen ook als bijvoorbeeld javascript of css weg valt. Je hebt altijd een sterke basis om terug te vallen. 

bronnen: 
- Dwyer, S. (2009, 22 april). Progressive Enhancement: What It Is, And How To Use It? Smashing Magazine. https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/

- Bell, A. (2018, 13 augustus). The power of progressive enhancement - No Divide. Medium. https://medium.com/no-divide/the-power-of-progressive-enhancement-98738766b009

## Chapter 4 - Data Structures: Objects and Arrays
In JavaScript zijn datastructuren opgebouwd uit de volgende onderdelen: Strings, Boleans en nummers. 
JavaScript heeft een datatype dat je kan gebruiken voor het opslaan van verschillende waarden. Dit noem je een **array** en schrijf je tussen [vierkante haken], gescheiden door komma's. Een array kan bestaan uit een lange lijst. (zie mijn code dogs.json bestand als voorbeeld). JSON (JavaScript Object Notation) wordt veel gebruikt voor opslag van gegevens.
Om een waarden op te halen uit een Array begin je met tellen vanaf 0 en niet met 1. Voorbeeld: listOfNumbers[0]. 

De elementen van een array worden opgeslagen als eigenschappen. De length is bijvoorbeeld een eigenschap van een array die laat zien hoeveel elementen een array heeft. `` array.length `` Als je weet dat de eigenschap die je wilt ophalen color heet, gebruik je `` value.color `` Er zijn enkele uitzonderingen: undefind en null, deze waardes hebben geen properties. Properties kunnen ook functies bevatten, dit noem je methods. 

Van getallen, strings en Booleans is het onmogelijk om waarden te veranderen. **Objecten** werken anders, je kan de eigenschappen wel veranderen, waardoor een objectwaarde op verschillende momenten een andere inhoud heeft. Je kan objecten vergelijken met de operator ==.  Als beide objecten precies dezelfde waarde hebben, krijg je "true" terug.


Nuttige array methods zijn push and pop, deze verwijderen of voegen elementen toe aan het einde van een array. De method indexOf doorzoekt de gehele array en geeft de index terug waar de waarde wordt gevonden. Een string kan worden herhaald met de methode repeat, die een nieuwe string maakt met kopieën aan elkaar geplakt. Voorbeeld: `` console.log("LA".repeat(3)); 
// → LALALA ``

## Chapter 13 - JavaScript and the Browser

Een netwerkprotocol beschrijft de communicatie over een netwerk. Er zijn verschillende protocollen voor het verzenden en ophalen van e-mail, delen van bestanden. Het **Hypertext Transfer Protocol (HTTP)** is een protocol voor het ophalen van informatie, zoals websites of afbeeldingen. 

**Transmission Control Protocol (TCP)** zorgt ervoor dat alle devices die verbonden zijn met het internet met elkaar communiceren via ports.

Het **World Wide Web** is een geheel van protocollen die het mogelijk maak websites in een browser te bezoeken. 

Machines die met het Internet verbonden zijn krijgen een **IP** adres, wat een nummer is dat gebruikt kan worden om berichten naar die machine te sturen.  **HTML (Hypertext Markup Language)** is een document indeling wat bevat tekst, maar ook tags die structuur geven aan de tekst. Het document begint met `` <!doctype html> `` dat aangeeft aan browsers dat het html tekst is. 

 

## Chapter 14 - The Document Object Model

Een HTML-document bestaat uit een verzameling van geneste "boxen". Namelijk tags zoals ``<body> en </body>`` etc.  Dit noem je ook wel het Document Object Model **(DOM)** . Om door de DOM heen te navigeren kan je: `` firstChild, LastChild, PreviousSibling en NextSibling `` gebruiken.

**TREE ** De gegevensstructuur heeft allemaal verschillende vertakkingen vandaar de naam Tree.  In het geval van het DOM wordt ``document.documentElement`` gezien als wortel. Bijna alles aan de DOM-gegevensstructuur kan worden veranderd. De vorm van de documentboom kan worden gewijzigd door ouder-kind relaties te veranderen. 


Finding Elements : `` getElementsByTagName, getElementsById, getElementsByClassName ``

# Front-end Week 2: Codeplan

## Chapter 15 - Handling Events

Bijna alles aan de DOM-gegevensstructuur kan worden veranderd. De vorm van de documentboom kan worden gewijzigd door ouder-kind relaties te veranderen. Nodes hebben een methode remove om ze van hun huidige parent node te verwijderen. Om een child node aan een element node toe te voegen, kunnen we appendChild gebruiken, dat het aan het einde van de lijst met children plaatst, of insertBefore, dat de node die als eerste argument wordt gegeven vóór de node die als tweede argument wordt gegeven invoegt.

Een oplossing hiervoor is om de toetsaanslag in de wachtrij te zetten. Een programma kan dan controleren op nieuwe gebeurtenissen en hierop reageren. Maar een nog betere oplossing is: code actief op de hoogte te stellen wanneer er een gebeurtenis plaatsvindt.

Event handlers maken het mogelijk om gebeurtenissen op onze webpagina te detecteren en erop te reageren. De addEventListener methode wordt gebruikt om zo'n handler te registreren. Het indrukken van een toets vuurt "keydown" en "keyup" events af. Drukken op een muisknop vuurt "mousedown", "mouseup" en "click" events af. Verplaatsen van de muis vuurt "mousemove"-gebeurtenissen af. Touchscreen interactie zal resulteren in "touchstart", "touchmove", en "touchend" events.

Voorbeelden van de events: 
- Key events,  Wanneer een toets op het toetsenbord wordt ingedrukt, vuurt je browser een "keydown" event af. Wanneer hij wordt losgelaten, krijg je een "keyup" event.

- Pointer events,  zoals mouse clicks, mouse motion, 

- Touch events,  Als je op je scherm tikt, krijg je "mousedown", "mouseup", en "click" events.

- Scroll events, Telkens wanneer een element gescrolled wordt, wordt er een "scroll" event op afgevuurd. Dit heeft verschillende toepassingen, zoals weten waar de gebruiker op dat moment naar kijkt (om animaties buiten het scherm uit te schakelen of spionagerapporten naar je kwaadaardige hoofdkwartier te sturen) of een indicatie van de voortgang tonen (door een deel van een inhoudsopgave te markeren of een paginanummer te tonen).

Scrollen kan worden gedetecteerd met de "scroll" event, en focus veranderingen kunnen worden gedetecteerd met de "focus" en "blur" events. Als het document klaar is met laden, vuurt er een "load" event op het venster.
- Focus events, Wanneer een element focus krijgt, vuurt de browser er een "focus" event op af. Wanneer het de focus verliest, krijgt het element een "blur" event.

- Load event,  Wanneer een pagina klaar is met laden, vuurt de "load" event op het venster en de body-objecten van het document. Dit wordt vaak gebruikt om initialisatie-acties te plannen die vereisen dat het hele document is opgebouwd. Onthoud dat de inhoud van <script> tags onmiddellijk wordt uitgevoerd als de tag wordt aangetroffen. Dit kan te snel zijn, bijvoorbeeld wanneer het script iets moet doen met delen van het document die na de <script> tag verschijnen.



## Chapter 18 - HTTP and Forms
https://eloquentjavascript.net/18_http.html

# Front-end Week 3:

Continue working on job story. Make sure to finish HTML & CSS. Start working on the client side JavaScript Enhancement

## Scope

Bronnen:
- Rascia, T. (2021, 16 mei). Understanding variables, scope, and hoisting in JavaScript. DigitalOcean. https://www.digitalocean.com/community/tutorials/understanding-variables-scope-hoisting-in-javascript
- w3schools. (z.d.). JavaScript Scope. Geraadpleegd op 16 mei 2021, van https://www.w3schools.com/js/js_scope.asp

## Context
Bronnen:
- Morr, R. (2013, 16 augustus). Understanding Scope and Context in JavaScript | Ryan Morr. Ryan Morr. http://ryanmorr.com/understanding-scope-and-context-in-javascript/
- Witkowski, M. (2020, 16 januari). The many faces of `this` in javascript - Pragmatists. Medium. https://blog.pragmatists.com/the-many-faces-of-this-in-javascript-5f8be40df52e

# Front-end Week 4:

## Closure

Bronnen:
- MDN. (2021, 27 april). Closures - JavaScript | MDN. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures
- W3Schools. (z.d.). JavaScript Function Closures. Geraadpleegd op 17 mei 2021, van https://www.w3schools.com/js/js_function_closures.asp
- Tutorials Teacher. (z.d.). Closure in JavaScript. Geraadpleegd op 17 mei 2021, van https://www.tutorialsteacher.com/javascript/closure-in-javascript

## Hoisting

Bronnen:
- W3schools. (z.d.). JavaScript Hoisting. Geraadpleegd op 16 mei 2021, van https://www.w3schools.com/js/js_hoisting.asp

