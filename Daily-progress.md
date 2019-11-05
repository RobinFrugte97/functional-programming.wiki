## 4-11-19

Today I started off with concepting. The geolocations of all the museum objects are being published very soon, so I'm thinking about using them in my visualisation. I had a couple of idea's I liked, but the museum objects didn't really allow me to continue with those. I had some difficulties with coming up with an idea that I liked and one that I could make work with the museum data available.

We had a lecture from Laurens about Strings and Arrays and how to edit them, using array functions like slice, split and join.

Towards the end of the day I thought of doing something with all the prints the museum has in their collection. There is a all sorts of prints in the collection, from different dates and parts of the world. I want to show on a spatial charts where in the world these prints come from.

I have an interactive idea;
- Clicking on a region with prints allows you to see them all and have them sorted by for example date, size or material.


## 5-11-19

Today I started off with sketching my concept in order to later pitch it to Richard for some feedback. We had a lecture about [D3](d3js.org) and gathering data. We can start using D3, although I'm still focused on getting my concept right.

I started writing the SPARQL query that I need for all the Japanese prints. I'm still waiting on the endpoints to update so I can retrieve the coordinates as in longitude and latitude. 

I started to practise cleaning some data with JavaScript. The data I'm using is a row with students' hobby's as gathered with a previous survey. This is how the data looks at the moment, before any cleaning is done:

<details>
<summary>Dirty survey data</summary>
```
Voetbal, Gamen, Design, Schoenen verzamelen
Voetbal; Gamen; Bioscoop;

Series kijken; Sporten; Lezen
pianospelen; films kijken; simsen; voetballen; tennissen; sporten
Honkbal; Auto's; 
Varen; zwemmen; pianospelen; dansen
Muziek maken; muziek produceren; uitgaan met vrienden
Skien, surfen, kitesurfen, wielrennen
voetbal, gezelligheid, kleding
Muziek; Games;
Tekenen; gamen(nintendo); lezen; wandelen;

Schilderen en winkelen
netflix; festival; shoppen
tennis
Chillen
Lopen
Volleybal; graphic design; basketbal
Reizen; zwemmen; muziek luisteren
vormgeven; gamen; tafeltennis; bioscoop
Graffiti, snowboarden; films kijken; koken; reizen
Gamen; Lezen
rollerskaten; snowboarden; tekenen; tv kijken; drankjes doen
Gamen;
relaxen; hockey; biertjedrinken
Coderen; Tennis; Voetbalwedstrijden analyseren
Tekenen, gamen, lezen, schrijven
Fotografie; plantenverzorging; slapen; festivalbezoeken
Chillen, sporten, uitgaan
gamen; leven
Gamen; Serie kijken; terrass pakken
hockey; netflix; uitgaan
voetballen, feesten
Netflixen, vrienden meeten, reizen
vliegvissen; programmeren; reizen; netflix; dansen; uit gaan; wandelen
eten, bios pakken, muziek luisteren, dansen op festivals, rijden
Fotografie; DJ
Netflix, fitness
Netflix; borrelen; slapen
muziek; slapen; films; chillen
Voetbal
gamen; wandelen; fietsen door mooie gebieden; leuke dingen met vrienden; festival bezoeken; koffie drinken; veel planten verzamelen
voetballen, boxen, tekenen, dansen, zingen
Voetbal; Mountainbiking; Computer - hardware; Handel in technologie; Video - gamen; Meubel - restoraties; Sci - Fi boeken lezen; Japanse cultuur;
Tekenen; muziek maken
slapen, films kijken
Gamen, afspreken met vrienden, uitgaan
Wielrennen; Voetballen; Gitaarspelen
Voetballen; netflixen: fifa
Series kijken; Muziek luisteren; Afspreken met mensen; Festivallen bezoeken; Lekker eten
gamen; netflix kijken; sporten
Schilderen; computeren
Sporten; computeren
Tekenen; Serie's kijken; Drankje drinken
Series kijken; Tekenen
Films, muziek, games
Fitness; Voetbal; Tennis; Uitgaan; Tekenen
Muziek luisteren en zoeken
Gamen
Hockey
Drummen; Gamen; Chillen
Gamen, karten
tekenen; voetballen
Zingen; Gitaar spelen; Fotograferen
Basketbal; uitgaan
skateboarden, fotograferen, filmen, drummen
Hobbies zijn voor de delusionals
Gitaar spelen; gamen; waterpolo; wandelen; reizen
Feesten; borrelen; netflixen; vakantie
Motorrijden; Gamen
Fitness,
    Dichten; blowen
Games, tekenen, gitaar, muziek maken
Films en series
```
</details>