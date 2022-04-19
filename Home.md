# Over
<p>
Deze ventilator is gemaakt aan de hand van het vak DataScience voor IOT. Voor dit project moest er een device worden gemaakt, wat data via een sensor verzameld en deze verstuurd naar een middleware. Via de middleware wordt de data tentoongesteld die verzameld is. <br><br>
Het project is opgezet nadat ik door de winkel liep en een willekeurige ventilator in het schap zag staan. Toen dacht ik van: Het zou leuk zijn om deze ventilator op een sensor aan te sluiten. En nadat ik de ventilator had gekocht, is dit project geboren. <br><br>
</p>
<br>

# Het probleem
<p>
In de zomer kan het soms vrij warm zijn. Om voor verkoeling te zorgen is het handig om een ventilator aan te zetten die de ruimte verkoelt. Soms kan het handig zijn, om op een afstand de ventilator aan te zetten en te monitoren hoe de huidige temperatuur en luchtvochtigheid in de kamer is. 
<br><br>
Hierdoor is het IOT probleem gekomen: Hoe stuur ik een ventilator aan via het netwerk en kan ik deze uitlezen aan de hand van sensoren?
<br><br>
De ventilator representeerd een airco systeem. In een groot gebouw kunnen allemaal aircosystemen zijn geinstalleerd. Het probleem is echter dat deze systemen automatisch moeten kunnen worden aangestuurd. Ook moeten deze systemen automatisch kunnen worden aangepast aan de omgeving en de informatie moet worden uitgelezen via het netwerk.
</p>
<br>

# Methodes
## Oplossingen
<p>
Voordat ik kon beginnen met het bouwen van het IOT project, moest ik eerst nadenken over verschillende oplossingen van het probleem. De eerste vragen die in mij opkwamen waren: Hoe ga ik de ventilator aansturen, aangezien het gewoon een keukenventilator was, zonder enige vorm van intelligentie. De oplossing die ik hier voor bedacht heb is het aansturen via een microcontroller, aangezien dat de eenvoudigste en efficientste 
<br><br>
Vervolgens moest ik nadenken over hoe ik de temperatuur en luchtvochtigheid ging uitlezen. Dit moet precies gebeuren omdat, anders de ventilator de kamer bij een te lage temperatuur gaat verkoelen of hij gaat pas bij een veel te hoge temperatuur de kamer verkoelen. Hiervoor moest ik kiezen uit een aantal sensoren. Deze sensoren waren:
<ul>
 <li>TC74 I2C temperatuur sensor</li>
 <li>ThermoResistor</li>
 <li>BMP280 temperatuur sensor</li>
</ul>

Dit zijn 3 opties aan sensoren
</p>

## Hardware
<p>
Voor het samenstellen van de ventilator moest ik kiezen tussen een aantal hardware componenten. De componenten hebben allemaal een verschillende taak die ze in het project moeten volbrengen, zodat het project goed blijft functioneren. De componenten die ik gebruikt heb zijn:
<ul>
 <li>Willekeurige keukenventilator</li>
 <li>Heltec ESP32 LoRa V2</li>
 <li>Plywood 3mm</li>
 <li>TC74 Temperatuur sensor</li>
 <li>LCD display</li>
 <li>Relay</li>
 <li>230VAC -> 12VDC Transformator</li>
 <li>Raspberry Pi 4B</li>
</ul>
<br><br>

In de ventilator bevindt zich een AC motor. Deze motor stuurt de bladen aan van de ventilator om ervoor te zorgen dat hierdoor lucht wordt verplaatst. Om ervoor te zorgen dat de ventilator via de ESP32 en het LoRa netwerk aangestuurd kan worden, moesten er een aantal dingen aangepast gaan worden. De challange hierbij is: Hoe ga ik ervoor zorgen, dat de ventilator aan en uit gaat op basis van de temperatuur van de sensor. Dit is mede een challange omdat ik via DC voltage een AC voltage motor ga aansturen. De oplossing die ik hiervoor heb gevonden, is een relay. Een relay is een switch, die op basis van een magneet aan/uit gezet kan worden. Hierdoor kan ik via de switch de AC stroom laten lopen en de magneet aansturen met DC stroom.
<br>
<br>
Ook moest ervoor gezorgt worden dat de computer in de ventilator zijn voeding kan krijgen via de voedingsadapter aan de ventilator. Hiervoor heb ik een transformator gebruikt. De transformator die ik heb gebruikt zet 230VAC om naar 12VDC. Hierdoor kan ik een printplaat van stroom voorzien via een power supply en de computer voeden in de ventilator. <br>
Dit probleem wil ik thuis recreeren met een ventilator. Vervolgens wil ik deze via het netwerk kunnen bedienen en uitlezen.

<br><br>
Het uitgebreide proces is <a href="https://github.com/nicoripkip/CMIDAT01K/wiki/Proces#hardware">hier</a> te vinden in de wiki.
</p>

## Software
Voor software gold voornamelijk dat de programmeertaal die gekozen moest worden. Daarnaast golden er nog een aantal software technieken over hoe ik de data ging opslaan. Allereerst moest ik kiezen uit een goed ondersteunde programmeertaal om het proces te versimpelen. Ikzelf heb gekozen voor de programmeertaal: C++. Deze programmeertaal heeft goede support rondom microcontrollers. Ook vereist deze programmeertaal weinig processorkracht en weinig systeemresources. Hierdoor is de programmeertaal zeer krachtig op low end devices. <br><br>
Daarnaast moest er gekozen worden voor verschillende software technieken om de software goed te laten functioneren. Qua software technieken heb ik gekozen voor onder andere arrays, custom calibratie functie met eigen berekening en heb ik gebruik gemaakt van functies uit de arduino bibliotheek. <br><br>
Het uitgebreide proces is <a href="https://github.com/nicoripkip/CMIDAT01K/wiki/Proces#software">hier</a> te vinden in de wiki.

## Middleware

## Technieken
<p>

</p>
<br>

# Software
<p>
Om de hardware te kunnen aansturen is er ook software nodig. Deze software is beschikbaar op de github repository onder code en kan door iedereen gecloned worden, die het wil gebruiken. <br><br>
De taal waarin de software is geschreven is: C++. De reden waarom er in deze taal is geschreven is, omdat deze taal een grote hoeveelheid aan microcontrollers ondersteunt en als developer heel dicht bij de hardware programmeert. Daarnaast is deze taal ook bloedjesnel en verijst het vrij weinig resources op de microcontroller. <br><br>
Het software pakket is opgedeelt in 2 onderdelen. Allereerste onderdeel is de node, oftewel het IOT device. De software voor dit device zorgt ervoor, dat alle data via de sensor verzamelt kan worden. Het 2e onderdeel van de software is de Gateway. Deze software zorgt ervoor dat het IOT device zich aan het LoRa netwerk kan verbinden. Alletwee de codepakketten staan onder code in de github repository.
<br><br>
Voor installatie ga naar het kopje installatie in de <a href="https://github.com/nicoripkip/CMIDAT01K/wiki/Installatie">wiki</a>.
</p>
<br>

# Demonstratie


# Toekomst
<p>
Als toekomstplannen wil ik zelf, een goede gateway aansluiten. Dit wordt een officiele gateway van LoRa zelf en geen zelf in elkaar geknutselde gateway. Dit geeft meer stabiliteit en 
</p>

# Credit
<p>
- Nico van Ommen | 1030808 | 1030808@hr.nl
</p>