## Wat is het?
Een sessie op het internet kan worden beschouwd als de tijd die iemand online besteedt terwijl hij of zij aan het browsen is op het World Wide Web. Tijdens deze sessie kunnen gebruikers verschillende activiteiten uitvoeren, waaronder het bezoeken van websites, het verzenden van e-mails, het downloaden van bestanden en het streamen van video's. De sessie begint zodra een gebruiker zijn of haar webbrowser opent en een website bezoekt. De browser maakt dan contact met de server van de website en laadt de pagina in de browser. Tijdens een sessie kan een gebruiker vaak verschillende pagina's openen en tussen tabbladen schakelen.

## Voorbeeld DigID
Een voorbeeld van een service die uitlogt na een bepaalde tijd van inactiviteit is DigiD, de Nederlandse digitale identiteitsverificatie voor burgers en overheid. DigiD logt automatisch uit na 10 minuten inactiviteit om de veiligheid van de gebruikers te waarborgen. Dit betekent dat als een gebruiker 10 minuten niet actief is op de website van DigiD, de sessie automatisch wordt beëindigd en de gebruiker moet opnieuw moet inloggen om toegang te krijgen tot zijn of haar account. Deze functie zorgt ervoor dat als een gebruiker zijn of haar DigiD vergeet af te sluiten of de computer onbeheerd achterlaat, niemand anders toegang kan krijgen tot zijn of haar account en de gevoelige informatie die daarin is opgeslagen. Dit is een belangrijk beveiligingsmechanisme om de privacy en gegevens van de gebruikers te beschermen.

![image](https://user-images.githubusercontent.com/62010539/227230488-ba82c528-5c2c-413e-ae10-b764965ab3a5.png)



## In onze app
We moeten gebruik maken van sessions in onze webapp. Dit komt omdat er een aantal dingen zijn die we willen onthouden van de gebruiker. Zo willen we bijvoorbeeld onthouden of de gebruiker is ingelogd of niet. Dit is iets dat gecheckt wordt door een sessions: Als een gebruiker inlogd wordt er een sessions aangemaakt, en als de gebruiker uitlogd wordt de sessions verwijderd. 
Dit is een belangrijk onderdeel van onze webapp, omdat we hiermee kunnen checken of de gebruiker is ingelogd of niet. Dit is belangrijk omdat we niet willen dat iedereen toegang heeft tot de webapp. We willen namelijk dat alleen de gebruikers die een account hebben toegang hebben tot de webapp. 
De sessions worden opgeslagen in een individuele cookie. Dit is een klein tekstbestand dat op de computer van de gebruiker wordt opgeslagen. De cookie wordt gebruikt om de sessie te identificeren. De cookie wordt opgeslagen op de computer van de gebruiker en wordt automatisch verwijderd wanneer de gebruiker zijn of haar browser sluit. De cookie wordt ook verwijderd wanneer de gebruiker uitlogt.
We kunnen die cookie gebruiken om de gebruikers gegevens op te halen en acces te geven tot bepaalde sites of juist niet.
### Database
We gebruiken een database om de sessions op te slaan. Dit doen we omdat we de sessions willen onthouden. Als we de sessions niet opslaan in een database, dan worden de sessions verwijderd wanneer de gebruiker zijn of haar browser sluit. Dit is niet wat we willen, want we willen dat de gebruiker ingelogd blijft totdat hij of zij uitlogt. 
![Opgeslagen sessions in de DB](SessionsDB.png)
### Cookie
We gebruiken een cookie om de sessions te identificeren. Dit doen we omdat we de sessions willen onthouden. Als we de sessions niet identificeren met een cookie, dan worden de sessions verwijderd wanneer de gebruiker zijn of haar browser sluit. Dit is niet wat we willen, want we willen dat de gebruiker ingelogd blijft totdat hij of zij uitlogt.
![Cookie in Firefox](Cookie.png)





## Bronnen
* How a web session is defined in Universal Analytics - Analytics Help. (z.d.). https://support.google.com/analytics/answer/2731565?hl=en#zippy=%2Cin-this-article 
* DigiD aanvragen. (2023, 24 februari). SeniorWeb.nl. https://www.seniorweb.nl/artikel/digid-aanvragen 


