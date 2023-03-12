🔐 ****Templating engine****
----

**Wat is een templating engine?**
<br>Het zit eigenlijk al deels in het woord zelf, het is een bepaalde manier om gebruik te maken van templates. Het werkt vaak in combinatie met node.js, met daarnaast een schakeling tussen de frontend en backend. 
<br>Wellicht dat je er al wel een keer van hebt gehoord, de meest populaire template engines zijn: ```EJS, PUG, HandlebarsJS, Jade en Blade```. 

Binnen mijn eigen concept moest ik natuurlijk ook een keuze maken voor een template engine. Voor mij ging het tussen ```EJS``` en ```HBS```. Toch heb ik mijn keuze laten van voor ```HBS```. Dit kwam voornamelijk door de manier van schrijven. Bij het bekijken van ```EJS``` code merkte ik dat het voor mij minder overzichtelijk werkte, er wordt hier veel gebruik gemaakt van speciale tekens en dat bood mij geen duidelijkheid. Daar waar het bij ```HBS``` code een gerust gevoel gaf en ik de manier code schrijven meer begreep.

Het maken van een keuze op basis van code schrijven kan al een doorslag zijn, maar ik heb ook onderzoek gedaan naar wat HandlebarJS inhouden.
<br>```HBS``` is een populaire template engine voor het opbouwen van dynamische HTML-templates. Er word binnen de template een bepaalde structuur beschreven waarin informatie moet worden getoond. Via semantische tags word dan vervolgens vertelt waar de dynamische content geplaatst- en vooral hoe het moet worden weergegeven. 
<br>Op het moment van weergeven van de gegevens word de gemaakte data via de ```HBS``` omgezet naar HTML-code die in de browser vervolgens te zien zal zijn. Hier zit een verschil in ten opzichte van andere template engine, via ```HBS``` word het namelijk compleet door de browser van de bezoeker uitgevoerd: ```HBS```` templates worden binnen de browser via JavaScript (Node.js) verwerkt. Het voordeel van dit gehele proces is dat het de server waarop het systeem draait bijna niet wordt belast en het voor de gebruiker zorgt voor een hogere snelheid en responsiviteit van de applicatie.

Hieronder is een overzicht te zien van ```HBS``` en ```EJS``` code
 
<img width="479" alt="Schermafbeelding 2023-02-22 om 15 07 58" src="https://user-images.githubusercontent.com/112865106/220644798-fbdfd0b3-d9ce-441e-b00d-2d8f62721286.png">
<img width="479" alt="Schermafbeelding 2023-02-22 om 15 08 48" src="https://user-images.githubusercontent.com/112865106/220645105-cf6f2bec-ca7b-4d4e-9a7b-d592135e5aee.png">


> 👩🏼‍💻 https://handlebarsjs.com/guide/#nested-input-objects

> https://javascript.plainenglish.io/handlebars-eta-ejs-1623a6140e56

> https://www.slant.co/versus/181/184/~handlebars-js_vs_ejs

> https://gargaryan82000.medium.com/what-is-template-engine-difference-between-handlebars-and-ejs-templating-in-node-js-cb9cdd7cacb7#:~:text=Advantages%20Of%20Using%20Handlebars,With%20Collaboration%20Of%20Express%20JS

> https://ambrero.nl/kennis/handlebars
