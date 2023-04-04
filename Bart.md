
<img src="https://user-images.githubusercontent.com/118130116/229745663-88f02246-a4ed-419a-99f4-38da58190100.png" width="50%">

Mijn functie was **vakken selecteren en filteren**. De functionaliteit **filteren** had ik ook gebruikt in mijn individuele werk voor BlokTech. Hier kon ik filteren op een positie van een voetballer. Voor dit team project moet ik vanuit de MongoDB database alle vakken van CMD inladen en dan moeten deze gefilterd worden op jaar. 

Ik de eerste week heb ik samen met Ali(teamgenoot) nagedacht hoe we dit het best kunnen gaan vormgeven. Nadat Ali het design klaar had kon ik beginnen met mijn functie werkend maken en de frontend in de orde maken naar het gewenste design.

***

## Design van Ali

<img src="https://user-images.githubusercontent.com/118130116/229746368-db1f8bca-5c44-471f-a112-3ae948aebdc2.png" width="80%"> 
***

## Mijn webpagina

<img width="978" alt="image" src="https://user-images.githubusercontent.com/62010539/229534330-ab3c4163-d35e-41da-a1a7-de0b07ca1859.png">

***

## 👨‍💻 EJS code

<img width="970" alt="image" src="https://user-images.githubusercontent.com/62010539/229535207-76d4de8a-8797-4056-b69c-b4f34f4b3c17.png">

## 👨‍🔧 Uitleg van de code

* `class="<%= (jaar == 1) ? 'active' : '' %>"` --> In het eerste formulier staan 3 buttons, deze filteren de vakken op jaar. De button die dan aangeklikt wordt veranderd van kleur en filtert de vakken op het juiste jaar.

* `<form action="/nextPage" method="post" class="vakken">` --> form gebruiken om de vakken te versturen

* ` <ul class="vakken">` --> Alle li's die worden opgehaald uit de database worden als 5 per rij weergegeven.

* `  <% for (var i=0; i < vakken.length; i++) { %>` --> ophalen van vakken

* ` <li style="--n: <%= vakken.length %>; --i:` --> styling van een vak

* `<input type="checkbox" name="selectedVakken" value="<%= vakken[i] %>" hidden>` --> Vink de checkbox aan die je opgeslagen wilt hebben.

***

## 👨‍💻 Server side

<img width="611" alt="image" src="https://user-images.githubusercontent.com/62010539/229554817-ee28f112-d414-4933-8086-be1d4c351b56.png">

## Server side uitleg

### app.get

* `app.get` is voor om alle vakken te laden
* Dit lukt met behulp van: `collectionVakken.find({}).toArray().then((vakken, jaar) => {` en `const vaknamen = vakken.map((vak) => vak.naam);` Deze twee stukjes code gaan de vakken zoeken in de database
* Om de vakken weer te geven op de website doe je door: `res.render("filter.ejs", { vakken: vaknamen, jaar, user });`

### app.post voor filter

* De `app.post` zorgt ervoor dat de **filter** wordt toegepast door: `collectionVakken.find({ jaar: selectedJaar }).toArray().then((vakken) => {`
* De filter renderen doe je door: `res.render("filter.ejs", { vakken: vaknamen, jaar: selectedJaar, user });`

### app.post voor versturen data

* Data doorsturen naar andere pagina doe je door: `app.post("/nextPage", async (req, res) => {`
* Opslaan in database doe je door: `collectionUsers.updateOne({email: req.session.user.email}, {$set : {  selectedVakken}});`
* De vakken op de volgende pagina (overzichtspagina) weergeven kun je doen met de volgende code: `res.render("nextPage.ejs", { selectedVakken });`

***

## 🎨 Styling

<img width="502" alt="image" src="https://user-images.githubusercontent.com/62010539/229723260-daf5befd-0834-465a-8ed7-5d488a4783d5.png">

## Uitleg

Alle vakken worden ingeladen in een `li` die weer in een `ul` staan. Er staan 5 per rij en deze worden dmv `display: flex;` & `flex-wrap: wrap;` afgebroken op het einde van de regel. De laagste `opacity` is `0.5` en de hoogste is `1.0`. Dit wordt berekend door de CSS. De CSS telt de aantal `li` en berekend dan hoeveel opacity elk `li` element erbij moet krijgen. 