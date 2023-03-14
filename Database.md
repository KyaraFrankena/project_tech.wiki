📈 ****Database****
----
Een database kan je zien als een grote collectie die allerlei gegevens verzameld. Waar je data vandaan kan halen en eventueel kan gebruiken voor je applicatie, maar ook andere programma's. 
<br>Ook voor mijn applicatie maak ik gebruik van een database. Hier staat de data verzameld die gaat over al het inspiratiebeeld met benamingen die op de website te vinden zijn. Die kan ik dan in mijn code aanroepen en zo wordt de data ingeladen. Omdat mijn database persoonlijk (beveiligd) is, en dus niet toegankelijk voor iedereen, zal ik het een en ander toelichten. 


**Database voor Maeve Interior**
<br>Voor het verzamelen van mijn data heb ik gekozen voor [MongoDB](https://www.mongodb.com). Een databank platform waarin je data in de cloud kan zetten in een handomdraai. Daarnaast heeft een groot voordeel: hij kan namelijk overweg met grote hoeveelheden data, dus dat is alvast één zorg minder. MongoDB werd vanuit mijn school aangeraden voor gebruik en ben daarom, heel eerlijk, ook niet verder gaan zoeken naar een eventuele optie b. Ondanks dat het mijn eerste keer werken met een database, en dus ook MongoDB, was had ik totaal geen problemen met het gebruik ervan.

Onderstaand zie je een schematische opzet van hoe ik mijn database zal inrichten. Het is niet al te complex en bestaat uit twee collecties: de interieur inspiratie en de likes vanuit de users. In mijn 'collectie' interieur inspiratie staat per inspiratie een afbeelding, interieur naam en interieur locatie. Mocht de user een interieur een like geven zal deze in mijn database op true worden gezet en door worden geplaatst naar mijn 'likepagina'. Later zou ik dit eventueel nog verder kunnen uitwerken, denk aan het toevoegen van meerdere gebruikers zodat die nog persoonlijker zal gaan werken alleen richt ik mij momenteel alleen op mijn feature zelf.
<br><img src="https://user-images.githubusercontent.com/112865106/225143385-745a8c21-cef8-44ac-86c2-bb11fbbd83db.png" width="70%" height="70%">








