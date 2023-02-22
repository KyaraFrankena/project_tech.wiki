🔐 ****Templating engine****
----

Voor mijn template engine heb ik gekozen om te gaan werken met HBS (Handlebars). 
Om vast te kunnen stellen waarom ik liever hbs boven ejs zou kiezen heb ik wat onderzoeken verricht via internet. 

Om te beginnen is het wellicht handig om toe te lichten wat **Handlebars** precies inhouden. **Handlebars** is een populaire template engine voor het opbouwen van dynamische HTML-templates. Er word binnen de template een bepaalde structuur bescherven waarin informatie moet worden getoond. Via semantische tags word dan vervolgens vertelt waar de dynamische content geplaatst- en vooral hoe het moet worden weergegeven. 
Op het moment van weergeven van de gegevens word de gemaakte data via de **Handlebars** omgezet naar HTML-code die in de browser vervolgens te zien zal zijn. Hier zit een verschil in ten opzichte van andere template engine, via hbs word het namelijk compleet door de browser van de bezoeker uitgevoerd: **Handlebars** templates worden binnen de browser via JavaScript (node.js) verwerkt. Het voordeel van dit gehele proces is dat het de server waarop het systeem draait bijna niet wordt belast en het voor de gebruiker zorgt voor een hogere snelheid en responsiviteit van de applicatie.


Daarnaast vind ik het schrijven van **Handlebars** code persoonlijk ook veel overzichtelijker. Hieronder kan je een duidelijk overzicht zien van beide naast elkaar.  
<img width="479" alt="Schermafbeelding 2023-02-22 om 15 07 58" src="https://user-images.githubusercontent.com/112865106/220644798-fbdfd0b3-d9ce-441e-b00d-2d8f62721286.png">
<img width="479" alt="Schermafbeelding 2023-02-22 om 15 08 48" src="https://user-images.githubusercontent.com/112865106/220645105-cf6f2bec-ca7b-4d4e-9a7b-d592135e5aee.png">

Zoals je bovenstaand kan zien (boven **Handlebars** en onder **EJS**) is er wel degelijk een verschil in het schrijven van beide. 
Bij EJS zie je veel meer gebruik van losse tekens die ik mijn ogen meer zorgen voor verwarring. Zodra je kijkt naar de afbeelding van de Handlebars zie je voornamelijk gebruik van de krul haakjes {{ ... }} waartussen de nodige content wordt geplaatst. 


Naast bovenstaande voordelen heb ik nog een aantal sterkte punten van de Handlebars verzameld die zal ik hieronder nog even benoemen:
* Handlebars is beschikbaar als een JavaScript bibliotheek, daarom zowel voor frontend als backend te gebruiken. 
* Je kunt diverse soorten comments toepassen.
* Biedt een hoop API's, built-in-helpers en hulpprogramma's voor applicaties.

> 👩🏼‍💻 https://handlebarsjs.com/guide/#nested-input-objects

> https://javascript.plainenglish.io/handlebars-eta-ejs-1623a6140e56

> https://www.slant.co/versus/181/184/~handlebars-js_vs_ejs

> https://gargaryan82000.medium.com/what-is-template-engine-difference-between-handlebars-and-ejs-templating-in-node-js-cb9cdd7cacb7#:~:text=Advantages%20Of%20Using%20Handlebars,With%20Collaboration%20Of%20Express%20JS

> https://ambrero.nl/kennis/handlebars
