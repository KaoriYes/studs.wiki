<p align="left"><img src="https://user-images.githubusercontent.com/118130116/229537029-4fe87a4b-f03b-415d-9cdc-7fcceb7c5e22.png" width="80%"></p>
<p>De thema-bouwer is een krachtige tool/feature die studenten en student-assistenten kunnen gebruiken om de gebruikersinterface van hun account aan te passen en te personaliseren. Met deze tool kunnen gebruikers hun eigen kleurenschema's, lettertypen en andere visuele elementen kiezen om een unieke look en feel te creëren die past bij hun persoonlijke voorkeuren en behoeften. Of je nu wilt dat je account er professioneel uitziet voor een stage of dat je gewoon je eigen stijl wilt toevoegen aan je online leerervaring, onze thema-bouwer maakt het gemakkelijk om de perfecte look te vinden. Je kunt kiezen uit een breed scala aan kleurenschema's en lettertypen, en je kunt ook aangepaste achtergronden en afbeeldingen uploaden om je account nog persoonlijker te maken.

Onze thema-bouwer is ontworpen met de gebruiker in gedachten. Je zult vinden dat onze thema-bouwer eenvoudig en gemakkelijk te begrijpen is. Probeer onze thema-bouwer vandaag nog uit en ontdek hoe gemakkelijk het is om je account te personaliseren en aan te passen aan jouw unieke stijl en smaak!</p>
<br>
<p align="left"><img src="https://user-images.githubusercontent.com/118130116/229563948-4424886d-1ca2-418a-ad50-09091542ab75.png" width="60%"></p>

<p align="left"><img src="https://user-images.githubusercontent.com/118130116/229566284-5e979993-93a8-46e6-8192-0228e83f4380.png" width="40%">

### *De definitieve schermen kunnen afwijken van het XD Prototype
https://user-images.githubusercontent.com/118130116/229568129-a7ac367d-07ee-4d51-ac9f-6b002ccf55cd.mp4

<p align="left"><img src="https://user-images.githubusercontent.com/118130116/229754337-f559cb0e-c040-4b55-9e41-dd314d53af10.png" width="50%">

https://user-images.githubusercontent.com/118130116/229756329-3a978864-1155-49ea-a9ad-403ab5812fa7.mp4

***

<br>
<img src="https://user-images.githubusercontent.com/118130116/229799991-55d245b0-44ca-4a58-8732-db086a4d6625.png" width="30%">
<br>
<img width="500" alt="Scherm­afbeelding 2023-04-04 om 13 15 16" src="https://user-images.githubusercontent.com/118130116/229800726-1f7af6c4-3a83-4886-bd8d-64d95e28c886.png">
<br>
De Route-handler wordt aangeroepen wanneer een POST-verzoek wordt gedaan naar de '/nieuwThema'-endpoint van de webapplicatie. Het verwerkt een formulier dat een afbeelding (geüpload met behulp van een bestand-input met het "image" -veld) en andere thema-informatie bevat (zoals de naam, achtergrondkleur, lettertype en tekstkleur). De handler haalt de geüploade afbeelding op uit de request-object als een "file" -object (in de "req.file" -property) met behulp van de "upload" middleware. Het maakt vervolgens een nieuw thema-object aan met behulp van de informatie uit het formulier en het bestandsobject, en voegt dit thema toe aan een MongoDB-collectie met behulp van de "insertTheme" -functie.
<br>
<br>
Als het toevoegen van het thema succesvol is, haalt de handler alle thema's op voor de huidige gebruiker (opgeslagen in de "collection" -variabele) en rendert de "theme-builder2" -weergave met de thema's, het toegevoegde thema en andere informatie, zoals een willekeurig citaat en de gebruikersgegevens.Als er een fout optreedt bij het toevoegen van het thema of bij het ophalen van de thema's, stuurt de handler een foutreactie terug met de juiste statuscode.
<br>
<br>

***

<img width="696" alt="Scherm­afbeelding 2023-04-04 om 13 15 38" src="https://user-images.githubusercontent.com/118130116/229801260-cbfe5135-6936-4ecb-a59e-9d9593496422.png">
<br>
Deze route-handler wordt aangeroepen wanneer een GET-verzoek wordt gedaan naar de '/themaAanpassen'-endpoint van de webapplicatie. Het haalt alle thema's op die zijn opgeslagen in een MongoDB-collectie (opgeslagen in de "collection" -variabele) voor de huidige gebruiker (opgeslagen in de "req.session.user.email" -property). Als de database-verbinding niet kan worden gemaakt, stuurt de handler een foutreactie terug met de juiste statuscode. Als er een fout optreedt bij het ophalen van de thema's, stuurt de handler ook een foutreactie terug met de juiste statuscode.
<br>
<br>
Als het ophalen van de thema's succesvol is, rendert de handler de "theme-builder" -weergave met de opgehaalde thema's en de gebruikersgegevens. De opgehaalde thema's worden doorgegeven aan de weergave als een "col_thema" variabele en de gebruikersgegevens als een "user" variabele. De "renderData" -variabele bevat de opgehaalde thema's in de vorm van een array.Kortom, deze route-handler haalt de thema's op die zijn opgeslagen in de database voor de huidige gebruiker en rendert de "theme-builder" -weergave met deze thema's en de gebruikersgegevens.

***

<img width="661" alt="Scherm­afbeelding 2023-04-04 om 15 13 52" src="https://user-images.githubusercontent.com/118130116/229802948-e13e4284-66c6-478a-9671-eb70292c947b.png">
<br>
Deze route-handler wordt aangeroepen wanneer een DELETE-verzoek wordt gedaan naar de '/col_thema/:themeID'-endpoint van de webapplicatie. Het verwijdert een thema uit een MongoDB-collectie op basis van het meegegeven "themeID" -parameter.Als de database-verbinding niet kan worden gemaakt, stuurt de handler een foutreactie terug met de juiste statuscode. Als het thema niet kan worden gevonden in de database, stuurt de handler ook een foutreactie terug met de juiste statuscode.
<br>
<br>
Als het thema succesvol is verwijderd, wordt de gebruiker doorgestuurd naar de '/themaAanpassen'-pagina met behulp van de "res.redirect" -functie.Als er een fout optreedt bij het verwijderen van het thema, stuurt de handler een foutreactie terug met de juiste statuscode.

***

<p align="left"><img src="https://user-images.githubusercontent.com/118130116/229774683-6f5dfe5b-d87f-414f-8c97-3b38965b771f.png" width="20%"></p>

## Thema-feature _voor_ het toevoegen van een thema. 
<img width="1289" alt="Scherm­afbeelding 2023-04-04 om 14 27 59" src="https://user-images.githubusercontent.com/118130116/229791793-b1c7d6d0-4bd8-4209-b4a0-d16edc4c3aab.png">
<img width="1254" alt="Scherm­afbeelding 2023-04-04 om 14 28 09" src="https://user-images.githubusercontent.com/118130116/229791810-a4c31b21-3ec4-41a9-be99-438e5e859fcf.png">

## 👨‍🔧 Uitleg van de code

* `<h1><%= user.name %> <%= user.surname %></h1> <p>Student | Leerjaar <%= user.leerjaar %></p>` --> Hier wordt de naam + achternaam ingeladen van de ingelogde student/student-assistent. (In samenwerking met Quinten's registratie data).  

* `<a href="/col_thema/<%= theme._id %>" style=" font-size: 13px; text-decoration:none; text-align: center; display:flex; background-color: <%= theme.backgroundColor %>"> <span style="margin: 10px auto 10px auto; text-align: center; color: <%= theme.textColor %>;"><%= theme.name %></span></a>` --> Bestaande thema's die opgeslagen staan in de database. Er komt een nieuwe button staan die de thema-waardes bezit en via `theme.name` de naam zal weergeven van de thema als een soort "thumbnail". Daar bovenop passen "theme.textColor" & "theme.backgroundColor" de styling van de thema-toepas button. 

***

## Thema-feature _na_ het toevoegen van een thema. 
<img width="1280" alt="Scherm­afbeelding 2023-04-04 om 14 27 19" src="https://user-images.githubusercontent.com/118130116/229794258-49f13b1a-5bc6-4c42-a309-c150889da4db.png">
<img width="1285" alt="Scherm­afbeelding 2023-04-04 om 14 27 37" src="https://user-images.githubusercontent.com/118130116/229794276-c42f4d8d-8339-476e-b3ce-8e80629d49f0.png">

## 👨‍🔧 Uitleg van de code

* `<h1><%= user.name %> <%= user.surname %></h1> <p>Student | Leerjaar <%= user.leerjaar %></p>` --> Hier wordt de naam + achternaam ingeladen van de ingelogde student/student-assistent. (In samenwerking met Quinten's registratie data).  

* `<a href="/col_thema/<%= theme._id %>" style=" font-size: 13px; text-decoration:none; text-align: center; display:flex; background-color: <%= theme.backgroundColor %>"> <span style="margin: 10px auto 10px auto; text-align: center; color: <%= theme.textColor %>;"><%= theme.name %></span></a>` --> Bestaande thema's die opgeslagen staan in de database. Er komt een nieuwe button staan die de thema-waardes bezit en via `theme.name` de naam zal weergeven van de thema als een soort "thumbnail". Daar bovenop passen "theme.textColor" & "theme.backgroundColor" de styling van de thema-toepas button. 

* `<h3 style="color: <%= theme.textColor %>;">StudS</h3>` & `<p style="color: <%= theme.textColor %>;">Leerjaar 1</p>` &
`<p style="color: <%= theme.textColor %>;">1 min. geleden</p>` --> krijgen alle 3 de `theme.textColor` toegepast die de kleur van het font aanpassen. 

* `<article class="fb-post-content"> <p style="color: <%= theme.textColor %>; font-family: <%= theme.fontFamily %>">Welkom bij StudS! Wij verbinden studenten en student-assistenten op een platform waar ze elkaar kunnen vinden en helpen. Tijdens je registratie geef je als student aan welke vakken je volgt, en als student-assistent welke vakken je wilt ondersteunen. Uiteindelijk voor een tijdlijn gegenereerd waar beide partijen elkaar kunnen bereiken doormiddel van posts, chat berichten en andere vormen van contacten! </p><a href="#" style="color: <%= theme.textColor %>; font-family: <%= theme.fontFamily %>;"><img src="../public/img/thumbsup.svg" alt="Thumbs up">Vind ik leuk</a></article>` --> Hier krijgt het bericht een nieuwe kleur en **_stijl_** doormiddel van zowel `theme.textColor` en `theme.fontFamily`. 

* `<article class="fb-post-footer"><a href="#" style="color: <%= theme.textColor %>; font-family: <%= theme.fontFamily %>;"><img src="../public/img/thumbsup.svg" alt="Thumbs up">Vind ik leuk</a><a href="#" style="color: <%= theme.textColor %>; font-family: <%= theme.fontFamily %>;"><img src="../public/img/bericht.svg" alt="opmerking">Opmerkingen</a><a href="#" style="color: <%= theme.textColor %>; font-family: <%= theme.fontFamily %>;"><img src="../public/img/repost.svg" alt="delen">Delen</a></article>` --> Ook hier krijgt het bericht een nieuwe kleur en **_stijl_** doormiddel van zowel `theme.textColor` en `theme.fontFamily`. 








