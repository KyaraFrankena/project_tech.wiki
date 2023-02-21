🧠 ****Het concept****
----

Een ruimte in je huis opnieuw willen indelen maar de inspiratie hiervoor nog steeds niet gevonden? Daar wil ik met mijn concept op    inspringen. Het maken van een applicatie die mensen laat inspireren door middel van interieur voorbeelden. De werking ervan zal gemakkelijk zijn en daardoor ook voor veel mensen toegankelijk. Binnen de applicatie zullen er allerlei soorten van interieur worden geboden, denk hierbij aan een woonkamer, keuken, slaapkamer, badkamer etc. Heeft u een interieur gevonden waar u wellicht iets mee kan, is het mogelijk om deze, door middel van het hartje, een like te geven. Vervolgens kunt u dan met een snel gemak de eerder gelikte interieur inspiratie terug vinden door onderin de menu balk op het hartje te klikken. Hier biedt de applicatie u dus een overzicht, kunt u eerder gelikte inspiratie 'unliken' en nieuwe inspiratie toevoegen. 

De **doelgroep** die ik binnen mijn concept wil bereiken zijn zowel mannen als vrouwen die op zoek zijn naar inspiratie binnen het eventueel creëren van een nieuw interieur. De leeftijd hiervan kan variëren tussen de **18 jaar (studenten die net op zichzelf gaan wonen) tot volwassen tot een jaar of 60**. Zij hoeven zich niet direct zorgen te maken om een bepaald budget of iets om dit te kunnen realiseren, het gaat echt om inspiratie opdoen, niet direct om het ook realiseren hiervan. Er zijn natuurlijk ook altijd goedkopere opties, of aanpassingen om jouw droom interieur waar te kunnen maken. 


👀 **Opzoek naar inspiratie, wat is er al te vinden? Afgebeeld in een moodboard en styleguide.**
----
Aangezien mijn applicatie werkt met een doelgroep die voor zowel mannen als vrouwen moet kunnen werken zal ik met mijn vormgeving hier ook rekening mee moeten houden. Kleuren, typografie etc die passend is voor veel mensen. Zoals ook zichtbaar is in mijn moodboard en styleguide onderstaand zie je veel 'neutrale tinten', een font dat niet te vrouwelijk of mannelijk is en afbeeldingen die relevant genoeg zijn. 

<img src="https://user-images.githubusercontent.com/112865106/219512673-0681b294-c00b-4466-8286-b914759f0fc3.jpg" width="350" height="250">

> Tekst toevoegen die relevant is eventueel als ondersteuning voor moodboard en styleguide. 


📚 **Wat zal er gedaan worden door de server-inside, en wat door de client-side?**
----

De feature die ik zal gebruiken binnen mijn applicatie is **liken**. Het liken van een interieur inspiratie naar keuze om dit vervolgens snel in een overzichtelijke lijst terug te kunnen vinden. Deze feature werkt samen met een **server-inside en client-inside**. 

Liken is een feature die werkt op de server-side, ondanks dat kan ik hem ook progressively enhancen door het op de client-side te doen. 
Mocht ik hem alleen op de server-side laten gebeurt het volgende: 
1. Je klikt op de 'like' button (hartje).
1. De pagina zal refreshen en een req wordt gestuurd naar de server.
1. De server slaat vervolgens de like op in de database.

Hetgeen wat hierbij niet fijn werkt voor de gebruiker is het refreshen van de pagina. Hierdoor is de optie om eventueel iets te kunnen doen met de knop direct weggenomen. 
Wat ik dan eventueel zou kunnen doen op de client-side is het volgende: 
1. Ten eerste het zorgen dat de pagina niet zal refreshen. 
1. Een req sturen via de client naar je server, die vervolgens de like zal opslaan. 
1. Wellicht een animatie toevoegen op de like button (hartje), denk aan langzaam vollopen van het hartje, van klein naar groot etc. 


👩🏼‍💻 **Strategie**
----

De applicatie (MaeveInterior) zal zo gebouwd worden dan het **duidelijk** en **gemakkelijk** is in gebruik. Omdat het **toegankelijk** moet zijn voor een grote doelgroep (18-60 jaar man en vrouw), zal ik hier ook rekening mee moeten houden dan niet iedereen dezelfde kennis heeft over het gebruik van een applicatie. Het moet in een opslag, wellicht met wat tekstuele ondersteuning, duidelijk zijn hoe het gebruikt kan worden, welke opties er zijn en hoe het kan ondersteuning kan bieden bij de vraag van de gebruiker. 


Daarnaast heb ik onderzoek gedaan naar soort gelijke websites/bedrijven die gebruikers nu al inspiratie bieden. Onderstaand een lijstje hiervan. Je ziet ondanks hetzelfde doel, hier en daar wat verschillen. Als je kijkt naar interieurinspiratie.nl en makeover.nl bieden zij naast inspiratie ook artikelen die dit ondersteunen, terwijl je op Pinterest en Westwing dit 'alleen' krijgt door middel van inspirende afbeeldingen die je vervolgens zullen doorsturen.  

* https://www.interieurinspiratie.nl
* https://nl.pinterest.com/interieurinspiratie_nl/interieur-inspiratie-en-woonideeen/ - Pinterest gebruikers die andere inspireren.
* https://makeover.nl
* https://www.westwing.nl/looks/ - Westwing (applicatie)

Binnen mijn applicatie zal ik eerder de aanpak gebruiken van Westwing. Het bieden van inspiratie middels een afbeelding die je dan eventueel door zou kunnen sturen naar producten, soort gelijken (kijkend naar de prijsklasse). Het bieden van artikelen heeft in mijn ogen niet direct een werking voor het concept, de gebruiker vraagt om inspiratie van interieur dus dat zal ik dan ook bieden. 
