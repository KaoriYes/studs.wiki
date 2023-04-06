# 💡 Studs displayen & liken feature

![feature](https://user-images.githubusercontent.com/60386159/229960822-47702623-fba0-4e7d-a4b0-45a73f26171f.png)

Een Stud is een woord die opgemaakt is voor onze applicatie, het is een verkorting van Studentassistent.
De Studs moeten binnen de applicatie natuurlijk zichtbaar zijn, zo kan een user acties uitvoeren zoals het berichten, liken of inplannen van een Stud.

## ❓ Hoe werkt het?
Laten we beginnen bij de basis, om een zogenoemde Stud in de applicatie weer te geven moet hij ergens worden opgeslagen, namelijk de _database_, we hebben gekozen om MongoDB **zonder** Mongoose te gebruiken

![database](https://user-images.githubusercontent.com/60386159/229958056-17f7a964-6b21-4a13-8dcc-19d14208f550.png)

We werken in een collectie genaamd col_studs. Ik heb een afspraak gemaakt met het team om alle collections "col_" als prefix te geven zodat we overzicht hebben in de code, dan weten we namelijk direct dat het over een collectie gaat.

In col_studs worden de volgende keys opgeslagen:
* `_id (unique)`
de id wordt automatisch aangemaakt door MongoDB, dit wordt gebruikt om Studs appart van elkaar te houden, zo creëren we unieke profielen waar we doorheen kunnen loopen. 
* `studsnaam (string)`
de studsnaam is een string die gebruikt wordt voor de volledige namen van de Studs, dus voor (middel) en ook achternaam
* `studsleerjaar (string (kon ook integer zijn))`
de studsleerjaar is zoals de naam het zegt, de stud zijn huidige leerjaar. Zo kan de gebruiker zien in welk leerjaar de Stud zit.
* `vakken (array)`
Vakken is een array waar de aangeboden vakken zich in bevinden, het is een array zodat er meerdere vakken toegevoegd kunnen worden.
* `liked (boolean)`
liked is de key die ik gebruik om de Stud te kunnen liken, het is een boolean omdat het maar 2 waardes kan hebben, namelijk true of false.

## 🖼 Templating (EJS)
We hebben er voor gekozen om EJS te gebruiken in het team, de primaire reden hiervoor was omdat iedereen EJS voorheen had gebruikt, daar viel dus weinig in te discusseren.

![code studslist](https://user-images.githubusercontent.com/60386159/229961276-bb6d08fa-fc93-4763-bc3e-1b785dc9509c.png)

We maken een `<ul>`, in deze ul wordt er met  `<% studs.forEach(function(stud) { %>` geloopt door de Studs heen, met de forEach functie. Zo creëren we voor elke stud een eigen `<li>`.

![image](https://user-images.githubusercontent.com/60386159/229961724-3afa2711-c4a0-4c4c-acfc-04b4a7b0edad.png)

De profielfotos heb ik opgeslagen in public/img met dezelfde naam als de studs.studnaam met .jpg er achter. Zo laat ik alsnog dynamisch de fotos in. Dit wordt gedaan met dit stukje code `<img src='/public/img/<%= stud.studsnaam %>.jpg' />`.

Om alsnog semantische html te behouden moest ik creatief zijn om geen div's te gebruiken met styling, daarom heb ik sections en articles gebruikt.

In de article geven we direct alle details buiten de foto om.
Hier geven wij de elementen aan en gebruiken we EJS voor het weergeven van de data uit de database.

## Integratie filters

Om de filters van de vakken te laten werken moest Bart zijn feature implementeren in mijn code. Bart zijn feature gebruikt een **POST** method om op de geselecteerde vakken te filteren. 

Deze geselecteerde vakken geven we mee aan mijn MatchPage.ejs:

![image](https://user-images.githubusercontent.com/60386159/230384277-8c5f214b-1ebe-49ef-9ac9-300cf781fe85.png)

De challenge hier is dat Bart zijn filter vakken in een andere collection zitten dan de Studs met de aangeboden vakken.
We moeten daarom controlleren op gelijkheid van de vaknamen.

![image](https://user-images.githubusercontent.com/60386159/230384716-21dd84bf-689a-4a55-a8e4-435b7e28e9be.png)

Met dit stukje code kijken we of de `selectedVakken` in `selectedStuds` bestaat. Hierdoor kunnen we filteren met welke studenten worden weergeven.

Daarom moeten we ook de selectedVakken meegeven in de render zodat we die kunnen gebruiken voor de selectedStuds:

![image](https://user-images.githubusercontent.com/60386159/230385300-5b29d7c2-3de9-457c-a90b-6be3bf93dc42.png)


## Integratie User

Zoals in de foto hierboven te zien is wordt er ook een user meegegeven.

De user feature komt vanuit Quinten, deze moeten we integreren in de sidebar.ejs partial.

![image](https://user-images.githubusercontent.com/60386159/230385799-2d61e359-5b23-4ada-8888-8d12c9908ae8.png)

in de `sidebar.ejs` moeten we de user displayen:

![image](https://user-images.githubusercontent.com/60386159/230385942-cd1f59e1-e29e-4cf1-bfc0-d7d05de1f2b5.png)




### Geliked Studs

verschil tussen matchpage en likedstuds

blank state likedStuds

sidebar & header partial

## ♥ Liken

server.js route
post method

unliken

## Styling

bespreking team
css laten zien
