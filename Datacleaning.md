# Survey data

To show that I am able to clean data, I'm going to clean a row of the CMD survey data. Specifically the row with student hobbys.

I put the row I'm going to clean as a string in my Javascript file.
<details>
<summary>Raw data</summary>
  Gamen, uitgaan
handbal
Tekenen; ukelele spelen; schilderen; koken; bakken; haken; films; video's maken; fotografie
Sporten; muziek luisteren; series kijken; films kijken; met vrienden uithangen
Netflix; Tekenen; Eten
voetbal;muziek;vakantie;strand;vrienden
bier drinken; muziek luisteren; sporten;
Voetbal, Gamen, Design, Schoenen verzamelen
Voetbal; Gamen; Bioscoop;

Series kijken; Sporten; Lezen
pianospelen; films kijken; simsen; voetballen; tennissen; sporten
Honkbal; Auto's; 
Varen; zwemmen; pianospelen; dansen
Muziek maken; muziek produceren; uitgaan met vrienden
Skien, surfen, kitesurfen, wielrennen
voetbal, gezelligheid, kleding
Muziek;Games;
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
rollerskaten;snowboarden;tekenen;tv kijken;drankjes doen
Gamen;
relaxen;hockey;biertjedrinken
Coderen; Tennis; Voetbalwedstrijden analyseren
Tekenen, gamen, lezen, schrijven
Fotografie; plantenverzorging; slapen; festivalbezoeken
Chillen, sporten, uitgaan
gamen; leven
Gamen; Serie kijken; terrass pakken
hockey;netflix;uitgaan
voetballen, feesten
Netflixen, vrienden meeten, reizen
vliegvissen; programmeren; reizen; netflix; dansen; uit gaan; wandelen
eten, bios pakken, muziek luisteren, dansen op festivals, rijden
Fotografie;DJ
Netflix, fitness
Netflix; borrelen; slapen
muziek; slapen; films; chillen
Voetbal
gamen; wandelen; fietsen door mooie gebieden; leuke dingen met vrienden; festival bezoeken; koffie drinken; veel planten verzamelen
voetballen, boxen, tekenen, dansen, zingen
Voetbal;Mountainbiking;Computer-hardware;Handel in technologie;Video-gamen;Meubel-restoraties;Sci-Fi boeken lezen;Japanse cultuur;
Tekenen; muziek maken
slapen, films kijken
Gamen, afspreken met vrienden, uitgaan
Wielrennen; Voetballen; Gitaarspelen
Voetballen;netflixen:fifa
Series kijken ; Muziek luisteren ; Afspreken met mensen ; Festivallen bezoeken ; Lekker eten
gamen; netflix kijken; sporten
Schilderen; computeren
Sporten;computeren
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
Basketbal;uitgaan
skateboarden, fotograferen, filmen, drummen
Hobbies zijn voor de delusionals
Gitaar spelen; gamen; waterpolo; wandelen; reizen
Feesten ; borrelen ; netflixen ; vakantie 
Motorrijden;Gamen
Fitness, 
Dichten ; blowen
Games, tekenen, gitaar, muziek maken
Films en series
</details>

---

I started off by creating a main function in which I clean all my data.

I then began splitting the entries at every linebreak;
```
let splitData = enqueteData.split("\n")
```
Some people used `;` to seperate their entries, others used a `,`, a couple others even just used the word "en".
I used the map method to go through every entry in the survey, replacing all `,`'s with `;`'s
`.map(entry => entry.replace(',', ';')`

I then started a method chain by following up the replace with a split to seperate one person's multiple hobby's. I used a regular expression with two cases to split on;
`.split(/;| en /)`

---

The next thing I wanted to tackle was to capitalize the first letter of each entry. I want to create a seperate function for this, to practice put reusable code in a seperate function. It is also in line with functional programming.

```
function cleaningData(enqueteData){
    let splitData = enqueteData.split("\n")
        .map(entry => entry.replace(',', ';')
                            .split(/;| en /)
                            .map(hobby => capitalizeFirstLetter(hobby)))
    console.log(splitData);
}

function capitalizeFirstLetter(hobby){
    hobby.charAt(0).toUpperCase()
}

cleaningData(enqueteData)
```

I tried to add a function that changes every first letter to uppercase, since a lot of entries are all in lowercase. This does not work as it turns all entries into undefined. 

---

I wanted to set all characters to lowercase so I can easily filter out invalid entries and to set the first letter to uppercase.

```
function entryToLowerCase(splitData) {
    let lowerCaseData = splitData.map(entry => entry.toLowerCase())
    console.log(lowerCaseData);
}
```
---

I removed the second split; `.split(/;| en /)`. I did this because this created seperate arrays in the main data array. I wanted to try and make it so the data can be used again in a similar format.

```
function capitalizeFirstLetter(lowerCaseData){
    let capitalizedData = lowerCaseData.map(entry => entry.charAt(0).toUpperCase())
    console.log(capitalizedData)
}
```

I continued with capitalizing the first letter of every entry. I tried using the map method to loop through all the entries and the `charAt(0)` to get the first letter of each entry. I set that letter to uppercase.

When I log the result, I only get the single changed letter in uppercase. I have to join the rest of the entry somehow.

```
function capitalizeFirstLetter(lowerCaseData){
    let capitalizedLetters = lowerCaseData.map(entry => entry.charAt(0).toUpperCase())
    let joinableData = lowerCaseData.map(entry => entry.slice(1))
    let capitalizedData = []
    capitalizedData.push(capitalizedLetters+joinableData)

    console.log(capitalizedData)
}
```
I tried pushing the two arrays I want to combine in a single new array. This does not work, as it just pastes the arrays one after another. It doesn't combine them.


```
function capitalizeFirstLetter(lowerCaseData){
    let capitalizedData = lowerCaseData.map(entry => entry.charAt(0).toUpperCase() + entry.slice(1))
    console.log(capitalizedData)
}
```

I have to add the rest of the string to it to combine them. If I slice the original entry from the second character, I get the part of the entry I want to combine with the capitalized first letter. (This took me way too long to figure out)

---

## Week 2

Firstly, I made my code a lot more functional by having all the functions return something to the main function, instead of having a waterfall of functions.

```
let filterTrash = {
    seperators: [";", " ; ", " ;", ","],
    trash: ["hobbies zijn voor de delusionals", "geen", "nvt", "n.v.t"]
}
```


```
async function cleaningData(data, filterTrash){
    regexBuilder(filterTrash)
    data = await splittingEntries(data)
    data = await replacingCharacters(data)
    data = await entryToLowerCase(data)
    data = await filterEntries(data, regexps)
    data = await capitalizeFirstLetter(data)
    console.log(data)  
}
```


```
function splittingEntries(data){
    return data.split("\n")
}
```


```
function replacingCharacters(data){
    return data.map(entry => entry.replace(/;/g, ','))
}
```



```
function entryToLowerCase(data) {
    return data.map(entry => entry.toLowerCase())
}
```



```
function replacingCharacters(data){
    return data.map(entry => entry.replace(/;/g, ','))
}
```



```
function regexBuilder(filterTrash) {
    let trashEntryRegex = new RegExp(filterTrash.trash.join("|"), 'gi')
    let seperatorRegex = new RegExp(filterTrash.seperators.join("|"), 'gi')
    return regexps = {trashEntryRegex, seperatorRegex}
}
```




```
function filterEntries(data, regexps) {
    data = data.filter(entry => entry.replace(regexps.trashEntryRegex, ''))
    return data = data.filter(entry => entry.replace(regexps.seperatorRegex, ', '))
}
```




```
function capitalizeFirstLetter(data) {
    return data.map(entry => entry.charAt(0)
                .toUpperCase() + entry.slice(1))
}
```

<details>
<summary>Opgeschoonde data</summary>
```
0: "Gamen, uitgaan"
1: "Handbal"
2: "Tekenen, ukelele spelen, schilderen, koken, bakken, haken, films, video's maken, fotografie"
3: "Sporten, muziek luisteren, series kijken, films kijken, met vrienden uithangen"
4: "Netflix, tekenen, eten"
5: "Voetbal,muziek,vakantie,strand,vrienden"
6: "Bier drinken, muziek luisteren, sporten,"
7: "Voetbal, gamen, design, schoenen verzamelen"
8: "Voetbal, gamen, bioscoop,"
9: "Series kijken, sporten, lezen"
10: "Pianospelen, films kijken, simsen, voetballen, tennissen, sporten"
11: "Honkbal, auto's, "
12: "Varen, zwemmen, pianospelen, dansen"
13: "Muziek maken, muziek produceren, uitgaan met vrienden"
14: "Skien, surfen, kitesurfen, wielrennen"
15: "Voetbal, gezelligheid, kleding"
16: "Muziek,games,"
17: "Tekenen, gamen(nintendo), lezen, wandelen,  "
18: "Schilderen en winkelen"
19: "Netflix, festival, shoppen"
20: "Tennis"
21: "Chillen"
22: "Lopen"
23: "Volleybal, graphic design, basketbal"
24: "Reizen, zwemmen, muziek luisteren"
25: "Vormgeven, gamen, tafeltennis, bioscoop"
26: "Graffiti, snowboarden, films kijken, koken, reizen"
27: "Gamen, lezen"
28: "Rollerskaten,snowboarden,tekenen,tv kijken,drankjes doen"
29: "Gamen,"
30: "Relaxen,hockey,biertjedrinken"
31: "Coderen, tennis, voetbalwedstrijden analyseren"
32: "Tekenen, gamen, lezen, schrijven"
33: "Fotografie, plantenverzorging, slapen, festivalbezoeken"
34: "Chillen, sporten, uitgaan"
35: "Gamen, leven"
36: "Gamen, serie kijken, terrass pakken"
37: "Hockey,netflix,uitgaan"
38: "Voetballen, feesten"
39: "Netflixen, vrienden meeten, reizen"
40: "Vliegvissen, programmeren, reizen, netflix, dansen, uit gaan, wandelen"
41: "Eten, bios pakken, muziek luisteren, dansen op festivals, rijden"
42: "Fotografie,dj"
43: "Netflix, fitness"
44: "Netflix, borrelen, slapen"
45: "Muziek, slapen, films, chillen"
46: "Voetbal"
47: "Gamen, wandelen, fietsen door mooie gebieden, leuke dingen met vrienden, festival bezoeken, koffie drinken, veel planten verzamelen"
48: "Voetballen, boxen, tekenen, dansen, zingen"
49: "Voetbal,mountainbiking,computer-hardware,handel in technologie,video-gamen,meubel-restoraties,sci-fi boeken lezen,japanse cultuur,"
50: "Tekenen, muziek maken"
51: "Slapen, films kijken"
52: "Gamen, afspreken met vrienden, uitgaan"
53: "Wielrennen, voetballen, gitaarspelen"
54: "Voetballen,netflixen:fifa"
55: "Series kijken , muziek luisteren , afspreken met mensen , festivallen bezoeken , lekker eten"
56: "Gamen, netflix kijken, sporten"
57: "Schilderen, computeren"
58: "Sporten,computeren"
59: "Tekenen, serie's kijken, drankje drinken"
60: "Series kijken, tekenen"
61: "Films, muziek, games"
62: "Fitness, voetbal, tennis, uitgaan, tekenen"
63: "Muziek luisteren en zoeken"
64: "Gamen"
65: "Hockey"
66: "Drummen, gamen, chillen"
67: "Gamen, karten"
68: "Tekenen, voetballen "
69: "Zingen, gitaar spelen, fotograferen"
70: "Basketbal,uitgaan"
71: "Skateboarden, fotograferen, filmen, drummen"
72: "Gitaar spelen, gamen, waterpolo, wandelen, reizen"
73: "Feesten , borrelen , netflixen , vakantie "
74: "Motorrijden,gamen"
75: "Fitness, "
76: "Dichten , blowen"
77: "Games, tekenen, gitaar, muziek maken"
78: "Films en series"
```
</details>