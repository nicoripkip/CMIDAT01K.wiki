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

Dit zijn 3 opties aan sensoren. Ik ben gegaan voor de thermoresistor. Ik heb deze keuze gemaakt omdat deze sensor zelf te calibreren is en daardoor zelf een berekening voor kan schrijven, die ervoor zorgt dat de temperatuur klopt met de omgeving.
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
<img src="https://user-images.githubusercontent.com/35970881/164085462-40bf84c7-74e7-4e70-a657-da30b5b62518.png" />
<br><br>
Het uitgebreide proces is <a href="https://github.com/nicoripkip/CMIDAT01K/wiki/Proces#hardware">hier</a> te vinden in de wiki.
</p>

## Software
Voor software gold voornamelijk dat de programmeertaal die gekozen moest worden. Daarnaast golden er nog een aantal software technieken over hoe ik de data ging opslaan. Allereerst moest ik kiezen uit een goed ondersteunde programmeertaal om het proces te versimpelen. Ikzelf heb gekozen voor de programmeertaal: C++. Deze programmeertaal heeft goede support rondom microcontrollers. Ook vereist deze programmeertaal weinig processorkracht en weinig systeemresources. Hierdoor is de programmeertaal zeer krachtig op low end devices. <br><br>
Daarnaast moest er gekozen worden voor verschillende software technieken om de software goed te laten functioneren. Qua software technieken heb ik gekozen voor onder andere arrays, custom calibratie functie met eigen berekening en heb ik gebruik gemaakt van functies uit de arduino bibliotheek. <br><br>
Het uitgebreide proces is <a href="https://github.com/nicoripkip/CMIDAT01K/wiki/Proces#software">hier</a> te vinden in de wiki.

## Middleware
<p>
Ook heb ik voor het project een middleware moeten kiezen. Ik heb naar een aantal opties gekeken, die mij trokken. Deze opties zijn:
<ul>
 <li>Thingspeak</li>
 <li>Blynk</li>
 <li>TheThingsNetwork</li>
</ul>
</p>

### Thingspeak
<p>
Allereerst heb ik naar het Thingspeak platform gekeken. Dit is een betaald, maar basis IOT platform waar via wifi data naartoe gestuurd kan worden. Dit platform heeft support voor plots, maar daar houdt het ook bij op. Qua functionaliteiten was het niet spannend genoeg voor mijn project, omdat de functionaliteiten ontbraken voor het aansturen van verschillende devices.
</p>

### Blynk
<p>
Blynk is net zoals Thingspeak een middleware op basis van wifi verbinding, alhoewel Blynk ook support heeft voor protocollen zoals, Bluetooth, GSM en USB. Blynk biedt een veel bredere support aan functionaliteiten aan dan Thingspeak. Dit geld voornamelijk voor functionaliteiten zoals besturing van apparaten, type plots die ingesteld kunnen worden, en het gebruik van verschillende type manieren voor het presenteren van data op het platform. Ook biedt Blynk een mobiele app aan voor het bekijken van de data. <br> <br>
Het nadeel van Blynk tegenover Thingspeak is, dat Blynk veel moeilijker te implementeren is. Je voegt data toe via Thingspeak via een rest api. Hierdoor heeft Thingspeak oneindig support aan apparaten wat data kan toevoegen aan het platform. In tegenstelling tot Blynk waarbij het platform maar support heeft voor een handjevol aan microcontrollers. Ook is Blynk moeilijker te implementeren en is er meer technische kennis nodig van het platform. Maar daarentegen biedt Blynk veel meer functionaliteiten.
<br><br>
<img src="https://user-images.githubusercontent.com/35970881/164081775-699deb43-b1eb-432f-9fb6-dfd59c7aedfa.png" />
<br><br>
Voor implementatie van Blynk, kunt u <a href="https://github.com/nicoripkip/CMIDAT01K/wiki/Blynk">hier</a> op de wiki vinden.
</p>

### The Things Network
<p>
The Things Network is een middleware specifiek voor LoRa devices. The Things Network is een middleware en Netwerk van duizenden LoRa devices over de gehele wereld. Om dit te gebruiken, moet er gebruik gemaakt worden van een GateWay & een Node. De Gateway is poort naar het netwerk en de node is de sensor die de data verzamelt. De Node wordt gekoppeld aan de gateway en deze kan dan vervolgens data naar The Things Network sturen. <br><br>
Om dit toe te passen is wel een hoop technische kennis nodig. Je hebt een speciale netwerkchip nodig die kan opereren op de frequentie van het netwerk. <br/>
</p>
<img src="https://user-images.githubusercontent.com/35970881/164081316-5e21521f-807f-4d43-813c-e34630eafcdf.png" />

# Demonstratie
<p>
Klik <a href="https://1drv.ms/v/s!AhJhZx6Iw1arj_51r0_kGp7k49iYeg?e=R1lVih">hier</a> voor het bekijken van een demo video
</p>
<br><br>

# Toekomst
<p>
Als toekomstplannen wil ik zelf, een goede gateway aansluiten. Dit wordt een officiele gateway van LoRa zelf en geen zelf in elkaar geknutselde gateway. Dit geeft meer stabiliteit en dat vind The Things Network ook leuker. <br><br>
Vervolgens wil verschillende ventilator nodes maken. Nu heb ik 1 ventilator draaiende, maar ik wil ervoor zorgen dat er meerdere netwerk gestuurde ventilators samen in een ruimte de temperatuur gaan meten en daaruit een gemiddelde trekken, om vervolgens de kamer te verkoelen. Ook wil ik gaan berekenen, hoe lang het gemiddeld duurt voordat een kamer verkoelt is. Deze gegevens wil ik vervolgens plotten
</p>

# Credit
<p>
- Nico van Ommen | 1030808 | 1030808@hr.nl
</p>