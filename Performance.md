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

myApp/
  ├── controllers/
  │   ├── dashboardController.js
  │   ├── loginController.js
  │   ├── filterController.js
  │   ├── themeController.js
  │   └── chatController.js
  ├── models/
  │   └── user.js
  ├── views/
  │   ├── dashboard/
  │   │   └── index.ejs
  │   ├── login/
  │   │   └── index.ejs
  │   ├── filter/
  │   │   └── index.ejs
  │   ├── theme/
  │   │   └── index.ejs
  │   └── chat/
  │       └── index.ejs
  ├── routes/
  │   ├── dashboard.js
  │   ├── login.js
  │   ├── filter.js
  │   ├── theme.js
  │   └── chat.js
  ├── app.js
  └── package.json

<img width="236" alt="image" src="https://user-images.githubusercontent.com/62010539/230428129-e1f04b36-ddf3-481d-8752-30140a3a1d0a.png">
