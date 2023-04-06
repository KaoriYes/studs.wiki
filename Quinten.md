# Registreren, inloggen en sessions in StudS
Mijn function in StudS is om de gebruikers te registreren, in te loggen en de sessies te beheren. Dit is een extensie van de A1, waarbij ik me heb gefocust op het registreren van een gebruiker. Ik heb bij de A2/StudS dus het inloggen en de sessions geregeld.

## Team leider
Bij de eerste dag werd ik soort van per ongeluk de teamleider, toen ik de github Repo had gemaakt. Ik heb deze taak toen gelijk serieus genomen en alle afspraken met iedereen besproken, hier vielen dus ook de regels en deadlines onder. Dit ging allemaal behoorlijk goed,
de taken zijn allemaal goed verdeeld en iedereen heeft zijn taak goed uitgevoerd. Ik heb ook de code van iedereen bekeken en gekeken of er nog dingen verbeterd konden worden. Dit was ook het geval, maar dit was niet zo erg, omdat iedereen zijn taak goed had uitgevoerd. 
### Mergen
Ik hoorde van eigenlijk iedereen dat mergen veel problemen zou veroorzaken, dus maakte ik me hier wel zorgen om. Ik vond het spannend, maar door een goede tip hebben we eerst naar een devBranch gemerged. Ik ben ongelofelik trots op iedereen, want doordat iedereen de regels en standaarden goed volgden is er geen enkel probleem geweest met mergen. Ik ben bij elke merge geweest en alles ging goed!

## Registreren
Dit is eigenelijk een letterlijke kopie van A1, alleen het design was iets anders. 
Ik heb hierbij het design niet helemaal opgevolgd, want ik was er niet helemaal mee eens en heb het iets practischer gemaakt. 
![Alt text](../../../../var/folders/tr/dklkxkz56k78f6x9vl5f68q00000gp/T/TemporaryItems/NSIRD_screencaptureui_3Yq1M5/Screenshot%202023-04-06%20at%2014.29.54.png)



![Alt text](../../../../var/folders/tr/dklkxkz56k78f6x9vl5f68q00000gp/T/TemporaryItems/NSIRD_screencaptureui_RMFKyv/Screenshot%202023-04-06%20at%2014.30.45.png)

### Sever.js
    app.post("/studentRegister", async (req, res) => {
    const name = req.body.name;
    
    const surname = req.body.surname;
    const email = req.body.email;
    const password = req.body.password;
    const secondpassword = req.body.confirm_password;
    const leerjaar = req.body.leerjaar;

       if (password !== secondpassword) {
          res.render("studentRegister.ejs", {
         title: "Student Register",
          subtitle: "Password does NOT match!",
      });
      } else if (
     !name ||
      !surname ||
     !email ||
       !password ||
      !secondpassword ||
      !leerjaar
    ) {
      res.render("studentRegistrer.ejs", {
        title: "Student Register",
         subtitle: "Please fill in all fields!",
       });
     } else {
        const hashedpw = await bcrypt.hash(password, saltRounds);
      var userdata = {
         name,
         surname,
         hashedpw,
         email,
         leerjaar,
         selectedVakken: "",
         // no need for : value if key and value are the same
       };

       collectionUsers.insertOne(userdata, function (err) {
         if (err) {
           throw err;
          } else {}
       });
       const requestedUser = await collectionUsers.findOne({
         email
        });
       console.log(requestedUser);
       req.session.authenticated = true;
       req.session.user = {
         email,
         id: requestedUser._id,
        name: requestedUser.name,
       };
       req.session.save();

       res.redirect("/filter");
      }
    });

## Inloggen
Dit was nieuw, maar niet super ingewikkeld, het was een leuk ding om toe te voegen. Het lastige was voornamelijk de sessions, maar dit is uiteraard ook gelukt.

![Alt text](../../../../var/folders/tr/dklkxkz56k78f6x9vl5f68q00000gp/T/TemporaryItems/NSIRD_screencaptureui_h9It0j/Screenshot%202023-04-06%20at%2014.30.20.png)

### Server.js   
    app.post("/login", async (req, res) => {
     res.locals.title = "Login";
     // get form data and requested email from db
     const {
    email,
    password
    } = req.body;
    const requestedUser = await collectionUsers.findOne({
      email
    });
    console.log(requestedUser);

    // --- check if login is valid ---
    if (requestedUser) {
      // check db for input email and compare passwords > if match log in user
      const isMatch = await bcrypt.compare(password, requestedUser.hashedpw);
      if (isMatch) {
       req.session.authenticated = true;
       req.session.user = {
         email,
         id: requestedUser._id,
         name: requestedUser.name,
          };
         req.session.save();
          res.redirect("/filter");
          // console.log(session);
    } else {
          // if password incorrect
        res.render("preRegister", {
         email: req.body.email,
         error: "Incorrect email or password",
       });
          console.log("Incorrect  password");
     }
    }
    });


## Sessions
Dit was iets ingewikkelder en ik heb ook wat hulp gehad van Filippe de student assistent. Maar voornamelijk om een foutje te vinden. Daarnaast werkt het verder allemaal goed. 
 [Wiki over Sessions](https://github.com/KaoriYes/studs/wiki/Sessions)
### Authentificatie
Ik heb een authentificatie gedaan waarbij je alleen op specifieke pagina's kan komen als je bent ingelogd. Dit heb ik gedaan door een if statement te maken die kijkt of je bent ingelogd. Als je niet bent ingelogd wordt je naar de login pagina gestuurd.

Ook heb je dat als je al ingelogd bent dat je sommige pagina's niet kan openen, waaronder bijvoorbeeld de login pagina.
 ### server.js
    const store = new MongoDBSession({
    uri: uri,
    collection: "col_sessions",
     databaseName: "studsdb",
    });
    const secret = process.env.SECRET;
    const session1 = session({
     secret: secret,
      cookie: {
        maxAge: 2592000000
      },
     resave: false,
     saveUninitialized: false,
     store: store,
    })
    app.use(session1);

    // session auth
    const checkLogin = (req, res, next) => {
    if (req.session.user) {
      next();
    } else {
        res.redirect("/preRegister");
     }
    };

    const checkLoggedin = (req, res, next) => {
      if (req.session.user) {
        res.redirect("back");
     } else {
       next();
     }
    };


## Tevreden

Als leider merkte ik dat er soms wat overzicht verloor en dat het zicht op doel iets vertroebelde, of hoop niet te vinden was. Waar ik dan ook persoonlijk erg tevreden over ben, is dat ik toch iedereen kon motiveren om te blijven zoeken en er van te genieten. "Het hoeft niet perfect te zijn", was een zin die ik genoeg gezegd heb en die ik zelf ook vaak tegen mezelf moest zeggen. Het is niet perfect, maar voor de drie weken tijd ben ik erg trots op het team en het resultaat.
