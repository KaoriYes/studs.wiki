Dit is een deel van het Frontend vak: 
Hierbij willen we de performance van onze applicatie verbeteren.
We hebben een aantal dingen onderzocht om de performance te verbeteren:
- De grootte van de afbeeldingen (compressie)
- De grootte van de CSS (```minify``` en ```gzip```)
- De grootte van de Javascript (```minify``` en ```gzip```)
- De grootte van de HTML (```minify``` en ```gzip```)
- De snelheid van de applicatie (```Lighthouse```)

We willen de performance verbeteren door minder mb's naar de gebruiker te sturen. Hierdoor hoeft de gebruiker minder te laden en wordt de laadtijd van de applicatie dus korter. Ofwel een winwin.

## Gzip
Voor de overzichtelijkheid hebben we routes gebruikt. Hieronder is een overzicht te zien hoe we dit hebben gesorteerd in mappen. Het gebruik van gzip is dus een methode om bestanden te comprimeren om zo de grootte te verkleinen. Gzip wordt vaak gebruikt bij het verzenden van bestanden via het internet om de tijdduur te verkleinen van het wachten. Ook wordt de server dan minder belast.

<img width="236" alt="image" src="https://user-images.githubusercontent.com/62010539/230428129-e1f04b36-ddf3-481d-8752-30140a3a1d0a.png">

## Uitleg

Onze structuur bevat een map "myApp" die de hoofdmap van de applicatie is en verschillende submappen bevat voor verschillende componenten van onze applicatie.

### Controller

De "controllers" map bevat JavaScript-bestanden die de logica bevatten voor het verwerken van verzoeken en het verzenden van reacties naar de client. Elk JavaScript-bestand in de "controllers" map vertegenwoordigt een controller die verantwoordelijk is voor een specifiek deel van de applicatie, zoals het beheren van de dashboard, het inloggen, het filteren, het thema en de chatfunctie.

### Models

De "models" map bevat JavaScript-bestanden die de modellen van de applicatie definiëren. In onze applicatue hebben we een "user.js" bestand gebruikt en die staat in de map "models".

### Views

De "views" map bevat sjablonen die worden gebruikt om de HTML-output te genereren die naar de client wordt verzonden (client side). Elke submap in de "views" map vertegenwoordigt een specifieke functie van de applicatie, zoals: 
- dashboard (Ufuk)
- inloggen (Quinten)
- filteren (Bart)
- thema (Ali)
- chat (Sven). 

Elke submap bevat op zijn beurt het bestand met de naam "index.ejs".

### Routes

De "routes" map bevat JavaScript-bestanden die de routing van de applicatie definiëren. Elke JavaScript-bestand in de "routes" map definieert een set van routes die verzoeken van de client naar de juiste controller doorsturen. Iedereen heeft een eigen routes gekregen en uitgewerkt.

### Algemeen

Het "package.json" bestand bevat allemaal algemene informatie over het project.

* `name`
* `version`
* `description`
* `main`
* `scripts`
* `repository`
* `author`
* `license`
* `bugs`
* `homepage`
* `dependencies`

