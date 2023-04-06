# Chat-feature

## Socket.io

![socket io](https://user-images.githubusercontent.com/56074363/230377795-9f23c2c6-efa0-4fa6-954d-c240b02db557.png)

**Socket.IO** is een bibliotheek die low-latency, bidirectional en op gebeurtenissen gebaseerde communicatie tussen een client en een server mogelijk maakt. Het is gebouwd bovenop het WebSocket-protocol en biedt extra garanties, zoals terugvallen op HTTP long-polling of automatische herverbinding.

Hoewel **Socket.IO** waar mogelijk inderdaad WebSocket gebruikt voor transport, voegt het extra metadata toe aan elk pakket. Daarom kan een WebSocket-client geen verbinding maken met een Socket.IO-server en kan een Socket.IO-client ook geen verbinding maken met een gewone WebSocket-server.

### Functies
Dit zijn de functies van **Socket.IO** via gewone WebSockets:

**HTTP-terugval voor lange polling**

De verbinding valt terug op HTTP long-polling als de WebSocket-verbinding niet tot stand kan worden gebracht.

  

Deze functie was de #1 reden waarom mensen **Socket.IO** gebruikten toen het project meer dan tien jaar geleden (!) werd gemaakt, aangezien de browserondersteuning voor WebSockets nog in de kinderschoenen stond.

Zelfs als de meeste browsers nu WebSockets ondersteunen (meer dan 97%), is het nog steeds een geweldige functie omdat we nog steeds meldingen ontvangen van gebruikers die geen WebSocket-verbinding tot stand kunnen brengen omdat ze achter een verkeerd geconfigureerde proxy zitten.
<br>
**Automatic reconnection**

Onder bepaalde omstandigheden kan de WebSocket-verbinding tussen de server en de client worden onderbroken, waarbij beide partijen zich niet bewust zijn van de verbroken status van de link.

Daarom bevat **Socket.IO** een heartbeat-mechanisme, dat periodiek de status van de verbinding controleert.

En wanneer de client uiteindelijk wordt losgekoppeld, maakt deze automatisch opnieuw verbinding met een exponentiële terugvalvertraging, om de server niet te overweldigen.
<br>

**Packet buffering**

De pakketten worden automatisch gebufferd wanneer de verbinding met de client wordt verbroken en worden verzonden wanneer er opnieuw verbinding wordt gemaakt.
<br>

**Broadcasting**

Aan de serverside kunt u een gebeurtenis naar alle aangesloten clients of naar een subset van clients sturen:
<br>

**Multiplexing**

Met naamruimten kunt u de logica van uw toepassing splitsen over een enkele gedeelde verbinding. Dit kan bijvoorbeeld handig zijn als u een "admin"-kanaal wilt maken waar alleen geautoriseerde gebruikers lid van kunnen worden.


## Bluebird

![BlueBird](https://user-images.githubusercontent.com/56074363/230377901-057faab4-f03b-4c2c-89b5-76e5974db40a.png)


Er zijn veel promise libraries van derden beschikbaar voor JavaScript en zelfs de standaardbibliotheek bevat een belofte-implementatie in nieuwere versies van browsers en node/io.js. Op deze pagina wordt onderzocht waarom men bluebird-beloften zou kunnen gebruiken in plaats van andere implementaties van derden of de standaardbibliotheek. Voor redenen om beloften in het algemeen te gebruiken, zie de Waarom beloften? artikel.
<br>

### Bluebird is gebouwd met de volgende ontwerpprincipes in gedachten:

**Pragmatisch en niet theoretisch** - Bluebird zal altijd de pragmatische route kiezen versus de theoretisch elegante route als er een conflict is. De API van de bibliotheek is gemaakt op basis van real-life use cases en na lang nadenken.

**Volledig uitgerust zonder bloat** - Bluebird biedt alle tools en hulpprogramma's die nodig zijn om een zeer expressieve en vloeiende DSL voor asynchrone JavaScript te realiseren zonder last te hebben van bloat door functies te vermijden die uitsluitend worden gemotiveerd door theoretische argumenten, een extreem beperkte toepasbaarheid hebben of een beperkte synergie en composability met bestaande functies.

**Gemakkelijk te debuggen** - Een belangrijk gevolg van het verkiezen van pragmatisme boven theoretische elegantie, een eigenschap die uniek is voor bluebird onder beloftebibliotheken die tot op deze hoogte worden gebruikt.

**Bluebird** wordt geleverd met de beste platformonafhankelijke longstack-sporen die er zijn en een waarschuwingssysteem. Dit helpt u veelvoorkomende en verwoestende gebruiksfouten in beloften vroegtijdig te herkennen voordat ze later leiden tot moeilijk te debuggen code.

Onverwerkte fouten worden niet standaard stilzwijgend ingeslikt, maar gerapporteerd samen met nuttige stacktraceringen waar van toepassing. Dit alles is natuurlijk configureerbaar.

**Geen overhead abstractie** - In server-side applicaties zijn de prestaties van een belofte-implementatie van belang. De server-side prestaties van Bluebird worden gemeten met zeer relevante en realistische end-to-end macro-benchmarks en komen consequent als beste uit de bus. We begrijpen dat als bluebird zo dicht mogelijk bij een nulkosten-abstractie komt, ontwikkelaars niet in de verleiding zullen komen om kortsluiting te veroorzaken en de complexiteit zelf te absorberen.

**Draait overal** - Bluebird draait op vrijwel elk platform. Dit maakt bluebird ideaal voor projecten die een consistente platformonafhankelijke en versieoverschrijdende ervaring belangrijk vinden. Het draait op oude IE, het is zelfs bekend dat het op Netscape 7 draait.

**Spec-compatibel** - Bluebird kan werken als een drop-in-vervanging voor native beloften voor een onmiddellijke prestatieverbetering. Het passeert de Promises/A+ testsuite en voldoet volledig aan de specificaties.


## Mongoose

![Pasted Graphic 1](https://user-images.githubusercontent.com/56074363/230378024-68f1509b-a91e-45b3-830c-ce4213710b2d.png)

Mongoose is een ODM-laag (Object Document Modeling) die bovenop de MongoDB-driver van Node zit. Als je van SQL komt, is het vergelijkbaar met een ORM voor een relationele database. Hoewel het niet verplicht is om Mongoose met de Mongo te gebruiken, zijn hier vier redenen waarom het gebruik van Mongoose met MongoDB over het algemeen een goed idee is.
<br>

**Schemas**

MongoDB is een denormalized NoSQL-database. Dit maakt het inherently schema-less, aangezien documenten verschillende sets velden met verschillende gegevenstypen hebben. Hoewel dit uw gegevensmodel flexibiliteit biedt terwijl het in de loop van de tijd evolueert, kan het moeilijk zijn om ermee om te gaan als u een SQL-achtergrond heeft. Mongoose definieert een schema voor uw gegevensmodellen, zodat uw documenten een specifieke structuur volgen met vooraf gedefinieerde gegevenstypen.
<br>

**Validation**

Mongoose heeft ingebouwde validatie voor schemadefinities. Dit bespaart u het schrijven van een heleboel validatiecode die u anders met het MongoDB-stuurprogramma moet schrijven. Door simpelweg zaken als vereist:true op te nemen in uw schemadefinities, biedt Mongoose out-of-the-box validaties voor uw verzamelingen (inclusief gegevenstypen).
<br>

**Instance**

Mongoose biedt optionele pre- en post-save-bewerkingen voor datamodellen. Dit maakt het gemakkelijk om hooks en aangepaste functionaliteit te definiëren voor succesvolle lees-/schrijfbewerkingen enz. U kunt ook aangepaste methoden definiëren die werken op een bepaalde instantie (of document). Hoewel u vergelijkbare functionaliteit kunt bereiken met het oorspronkelijke MongoDB-stuurprogramma, maakt Mongoose het eenvoudiger om dergelijke methoden binnen uw schemadefinitie te definiëren en te organiseren.
<br>

**Returning results**

Mongoose maakt het retourneren van bijgewerkte documenten of queryresultaten eenvoudiger. Een goed voorbeeld is te vinden bij updatequery's. Terwijl de native driver een object retourneert met een succesvlag en het aantal gewijzigde documenten, retourneert Mongoose zelf het bijgewerkte object, zodat u gemakkelijk met de resultaten kunt werken.