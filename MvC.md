## ❓ Wat is het?

MVC is een veelgebruikt ontwerppatroon in de softwareontwikkeling dat staat voor Model-View-Controller. Het patroon verdeelt een toepassing in drie delen:

- Model: Dit deel van de toepassing bevat de gegevens en logica die worden gebruikt in de toepassing. Het kan bijvoorbeeld gegevens uit een database halen en deze voorbereiden voor de Controller.
- View: Dit deel van de toepassing bepaalt hoe de gegevens worden gepresenteerd aan de gebruiker. Het kan bijvoorbeeld een HTML-pagina zijn die de gegevens op een overzichtelijke en aantrekkelijke manier weergeeft.
- Controller: Dit deel van de toepassing ontvangt de input van de gebruiker en handelt verzoeken af. Het kan bijvoorbeeld gegevens ophalen vanuit het Model en deze doorgeven aan de View.

## ❓ Wat is het doel?

Het doel van het MVC-ontwerppatroon is om de verschillende delen van een toepassing te scheiden en zo de ontwikkeling, het onderhoud en de uitbreiding ervan gemakkelijker te maken. Door de delen apart te ontwikkelen en te testen, wordt de toepassing modulair en flexibeler. Zo kunnen updates in het ene deel van de toepassing worden doorgevoerd, zonder dat dit invloed heeft op de andere delen. Al met al zorgt het MVC-ontwerppatroon dus voor meer structuur en overzicht in de softwareontwikkeling.

## Onze applicatie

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