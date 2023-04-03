# Algemeen

Mijn functie was **vakken selecteren en filteren**. De functionaliteit **filteren** had ik ook gebruikt in mijn individuele werk voor BlokTech. Hier kon ik filteren op een positie van een voetballer. Voor dit team project moet ik vanuit de MongoDB database alle vakken van CMD inladen en dan moeten deze gefilterd worden op jaar. 

Ik de eerste week heb ik samen met Ali(teamgenoot) nagedacht hoe we dit het best kunnen gaan vormgeven. Functionaliteit bouwen naar design dat Ali heeft opgeleverd

***

## Design van Ali

<img width="878" alt="image" src="https://user-images.githubusercontent.com/62010539/229533896-3badf9ff-eec0-4f8b-87f1-b81c0409157d.png">

***

## Mijn webpagina

<img width="978" alt="image" src="https://user-images.githubusercontent.com/62010539/229534330-ab3c4163-d35e-41da-a1a7-de0b07ca1859.png">

***

## EJS code

<img width="970" alt="image" src="https://user-images.githubusercontent.com/62010539/229535207-76d4de8a-8797-4056-b69c-b4f34f4b3c17.png">

## Uitleg van de code

 

`class="<%= (jaar == 1) ? 'active' : '' %>"` -> In het eerste formulier staan 3 buttons, deze filteren de vakken op jaar. De button die dan aangeklikt wordt veranderd van kleur en filtert de vakken op het juiste jaar.

`<form action="/nextPage" method="post" class="vakken">` -> form gebruiken om de vakken te versturen

` <ul class="vakken">` -> Alle li's die worden opgehaald uit de database worden als 5 per rij weergegeven.

`  <% for (var i=0; i < vakken.length; i++) { %>` -> ophalen van vakken

` <li style="--n: <%= vakken.length %>; --i:` -> styling van een vak

`<input type="checkbox" name="selectedVakken" value="<%= vakken[i] %>" hidden>` -> Vink de checkbox aan die je opgeslagen wilt hebben.


