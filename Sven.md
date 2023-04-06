# Chat-feature binnen Studs

Mijn functie is het chatten tussen de gebruikers in de app.

Dit was niet mijn feature voor het individuele gedeelte. Het was daarom ook allemaal nieuw voor mij.

Mijn feature voor A1 is ook filteren. Ik probeerde eerst het filteren met mongoose voor een extra punt, maar dit lukte mij niet my dynamische input. Zonder mongoose werkte het wel. Toen hadden we besloten dat Bart het filteren ging doen en ik wilde wel iets nieuws uitproberen met **socket.io**.


## Mijn webpagina

<img width="962" alt="Screenshot 2023-04-05 at 16 13 23" src="https://user-images.githubusercontent.com/56074363/230374505-b0821373-fd51-4b8b-85c5-d17fba2be72e.png">
<img width="1623" alt="Screenshot 2023-04-05 at 16 19 25" src="https://user-images.githubusercontent.com/56074363/230374595-89909e70-6694-423a-b155-bf9a4ba1bd59.png">


## EJS Code

<img width="942" alt="Screenshot 2023-04-05 at 16 22 25" src="https://user-images.githubusercontent.com/56074363/230374658-bc892dc0-e872-48f5-83e2-eca9d34c31fa.png">


### Uitleg van de code
> **<% Chats.forEach(function(chat){ %>**
- De methode forEach() roept een functie aan voor elk element in een array. De methode forEach() wordt niet uitgevoerd voor lege elementen.

> **<%= chat.message %>**
- Hier wordt de message ingeladen

> **<span><%= chat.sender %></span>**
- Hier wordt de sender ingeladen

> **< input id="message" class="message_input" placeholder="Typ een bericht" required autocomplete="off" />**
- Hier vul je de chat berichten in. **Autocomplete off** zorgt ervoor dat er niet allemaal dingen staan die je ooit hebt ingevuld in bijvoorbeeld chrome. **Required** zorgt ervoor dat je geen legen berichten kan sturen.


## Server side + Routing

### Route

<img width="438" alt="const express = require(express) ;" src="https://user-images.githubusercontent.com/56074363/230374720-c02c25a8-09aa-4c5d-b1a8-1f07b023169d.png">


#### Uitleg van de code
> **router.route("/").get((req, res) => {**
**Chats.find().then((results) => {**
**console.log(results)**
**res.render("chat", {Chats: results });**
  **});**
**});**
- Chats.find haalt alle chats op die in de database staan die overheenkomen met de schema

### Server

<img width="899" alt="setup event listener" src="https://user-images.githubusercontent.com/56074363/230374798-ecb9553f-cf4d-4ab5-832d-cdb65eff9a42.png">
<img width="899" alt="chat to the database" src="https://user-images.githubusercontent.com/56074363/230374823-be7b8dd4-2b50-4be1-bca7-03cd47e0a92c.png">

#### Uitleg van de code
Het bidirectional channel tussen de Socket.IO-server (Node.js) en de Socket.IO-client (browser, Node.js) wordt waar mogelijk tot stand gebracht met een WebSocket-verbinding en gebruikt **HTTP** long-polling als fallback.

**socket.on** is de methode die verantwoordelijk is voor het binnenkrijgen van berichten.

**socket.emit** is de methode die verantwoordelijk is voor het verzenden van berichten.

**socket.broadcast.emit** zorgt ervoor dat het verstuurd wordt naar alle verbonden clients behalve degene die het verstuurd heeft.


> **const http = require("http").Server(app);**
- De http module ophalen

> **socket = io(http);**
- integrating socket.io

> - **socket.on("connection", socket => {
socket.on("disconnect", function() {
});**

> - **socket.on("typing", data => {
socket.broadcast.emit("notifyTyping", {
user: data.user,
message: data.message
});
});
socket.on("stopTyping", () => {**

> - **socket.broadcast.emit("received", { message: msg });
connect.then(db => {
console.log("saved to database");**

> - **let chatMessage = new Chat({ message: msg, sender: "Anonymous" });
chatMessage.save();**


## Socket Client Side

<img width="749" alt="Screenshot 2023-04-05 at 16 23 42" src="https://user-images.githubusercontent.com/56074363/230374927-7f12e2a0-564d-497d-96be-b18f03a87d4a.png">
<img width="749" alt="isTyping event" src="https://user-images.githubusercontent.com/56074363/230374966-783536cf-1a96-4fc4-a1a9-c05b2bd8382c.png">


### Uitleg van de code
JQuery is een krachtige JavaScript-bibliotheek waarmee u functionaliteit aan uw website kunt toevoegen, een functionaliteit die niet kan worden bereikt door alleen html of css te gebruiken.

Ik heb **JQuery** gebruikt voor de form



## Mongoose Schema

<img width="465" alt="const Schema = mongoose  Schema;" src="https://user-images.githubusercontent.com/56074363/230375019-81c5a3ef-8bc2-49bb-9b43-a74cf8fb0d69.png">


### Uitleg van de code

Alles in **Mongoose** begint met een schema. Elk schema wordt toegewezen aan een MongoDB-verzameling en definieert de vorm van de documenten binnen die verzameling.

Hier definieer je dat de **message** wordt opgeslagen als een string
> - **message: {
type:  String
}**

Hier definieer je dat de **sender** wordt opgeslagen als een string
> - **sender: {
type:  String
}** 

Als je timestamps instelt op **true**, voegt Mongoose twee eigenschappen van het type Date toe aan uw schema:

- **createAt:** een datum die aangeeft wanneer dit document is gemaakt
- **updatedAt:** een datum die aangeeft wanneer dit document voor het laatst is bijgewerkt
> - **{
timestamps:  true
}**