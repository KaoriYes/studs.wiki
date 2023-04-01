# Regels, Guidelines en Code standaarden
Om orde te hebben, zijn regels en guidelines nodig. We werken in een groep van vijf en het kan makkelijk verkeerd gaan. Daarom hebben we met zijn alle een aantal regels en codingstandaarden besloten om een goede samenwerking te stimuleren.

## Algemene samenwerkingsregels
* We behandelen elkaar met respect en als even;
* Als we ergens mee zitten, of hulp nodig hebben, zijn we niet bang om hulp te vragen en de struggle aan te geven;
* We leveren ons werk optijd en (in hoeverre mogelijk) correct/volledig in.

## Github regels:
* De commit message wordt in de volgende structuur neergezet: 
> Naam/afkorting + ["commit message"];
* De branch naam wordt in de volgende structuur neergezet:
> Naam/afkorting_functie;
* Git mergen van branches moet gedaan worden met minimaal 2 approvals;
* De master branch is alleen voor de eindproducten, dus alleen voor de werkende versie van de applicatie en GEEN 

## Code standaarden
* We maken gebruik van de volgende modules:
  1. dotEnv
  2. Node(mon)
  3. Express
  4. Body-Parser
  5. Multer
  6. (Evt.) Request

* Linter/regels: In dit geval gebruiken we de Eslin Configuratie van Bart, waarbij ```;``` van belang zijn.
* We gaan gebruik maken van ```''``` en NIET ```""```, single tags
> const voorbeeld = document.queryselector('goedVoorbeeld');
* Variabele namen:``` Variabelen```, ```functies``` EN ```classes/ID's``` worden in camelCase geschreven.
* Commentaar: Commentaar wordt in de volgende structuur neergezet:
> // Naam/afkorting + ["commentaar"];
* Formatter: Beautify.

### HTML standaarden
We gebruiken .ejs HTML bestanden, hierdoor kunnen we headers en footers makkelijk hergebruiken. Ook kunnen we zo makkelijk data doorgeven aan de HTML bestanden.
Daarnaast hebben we een afspraken gemaakt over de structuur van de pagina en hoe we de HTML gaan schrijven.
#### Het is van belang dat we de volgende structuur aanhouden:
* Er is een header en footer include;
* Er is een ```<main>``` tag, waarin de content van de pagina komt;
* Daarin werken we semantisch en gebruiken we de juiste tags;
* Er komt een class op de grootste container van de pagina, deze class is gebaseerd op de naam van de pagina;
> Hierdoor kunnen we het CSS bestand netjes en gestructureerd houden. Zonder dat we een apart CSS bestand voor elke pagina hoeven te maken.
* Het is hierbij van goed om zo min mogelijk classes te gebruiken! Dit houdt het CSS bestand overzichtelijk en makkelijk te lezen.

### CSS standaarden
Het CSS is wordt een groot bestand omdat we alle pagina's in 1 bestand hebben staan. Daarom hebben we een aantal afspraken gemaakt over hoe we het CSS bestand gaan schrijven.
Deze afspraken zijn super belangrijk om aan te houden, anders zullen er veel conflicten ontstaan in het CSS bestand.
De afspraken:
* We gebruiken geen ID's in het CSS bestand;
* We gebruiken geen ```!important``` in het CSS bestand;
* We hebben een basis voor de volgende elementen:
> * ``` :root ```
> * ```<body>```
> * ```<header>```
> * ```<footer>```
> * ```<h1>```
> * ```<h2>```
> * ```<p>```
Deze basis mag individueel worden aangepast, maar de basis moet wel aanwezig zijn.
* We maken gebruik van @font-face om de fonts te importeren, dat staat in de css bovenaan en wordt niet aangepast;
* De CSS wordt in de volgende structuur neergezet:
    body main section.classNaam { ... }
Daarna kan je doorgaan in die section met de volgende structuur:
    body main section.classNaam element { ... } 
* De CSS wordt gestructureerd van de grooste naar de kleinste elementen. Dus eerst de body, daarna de main, daarna de sections en daarna de elementen, etc. 
> Als je dit niet doet, kan het zijn dat je de styling van een element niet kan aanpassen omdat het wordt overschreven door een andere styling. 
* Daarnaast werken we in de CSS van boven naar beneden en van links naar rechts. Dus stel:
          <section> 
              <h1></h1>
                  <p>
                  </p>
          </section>
Dan schrijven we eerst de styling voor de ```<h1>``` en daarna de styling voor de ```<p>```.

## Database standaarden
* We maken gebruik van de volgende databse:
> MongoDB
* Database naam: ```"studsdb"```
* Database beheerder: ***Bart***
