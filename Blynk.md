# Omschrijving
<p>
 Blynk is een middleware voor IOT. In dit programma
</p>

# Installatie
<p>
 Om de interface van Blynk te gebruiken, kan op 2 manieren gedaan worden. Allereerst is via de webinterface en de andere manier is via de mobiele interface. Er is ook de mogelijheid om deze interfaces tegelijk te gebruiken. 
</p>

## Account
<p>
 Allereerst moet er een account aangemaakt worden om de Blynk services te maken. Dit kan gedaan worden via de website van <a href="https://blynk.io/">Blynk</a>
<br>
<br>
1) Via de site moet er worden genavigeerd naar het inloggen scherm.
<img src="https://user-images.githubusercontent.com/35970881/163865961-43b385fb-f865-44dd-ae4e-6edef8ac8072.png" />
<br>
<br>
2) Druk op de knop van een nieuw account aanmaken.
<img src="https://user-images.githubusercontent.com/35970881/163866527-a93445ec-a89b-404b-9d9a-1283cf353a61.png" />
<br>
<br>
3) Voer in de balk met email een email-address in en ga vervolgens akkoord met de Terms and Conditions.
<img src="https://user-images.githubusercontent.com/35970881/163867266-b32afb78-1c36-428f-8472-d8e138174694.png" />
<br>
<br>
4) Vervolgens krijgt u een email met een bevestiging in uw inbox. Bevestig uw account en uw account is aangemaakt. U heeft nu de mogelijkheid om
in te loggen op het Blynk platform. Dit kan zowel in de app als in de webinterface.
</p>

## Template toevoegen
<p>
Voordat u een apparaat kan koppelen aan het Blynk platform moet er eerst een template worden aangemaakt. Dit template zorgt ervoor dat data die naar de middleware wordt verzonden, op een bepaalde manier wordt verwerkt en tentoon gesteld. Ook kan via de template verschillende acties worden toegevoegd in de vorm van widgets. Binnen Blynk zijn betaalde en gratis widgets. In deze uitleg wordt gebruik gemaakt van de gratis widgets. 
<br>
<br>
Deze widgets zijn:
<ul>
 <li>Switch</li>
 <li>Slider</li>
 <li>LED</li>
 <li>Label</li>
 <li>Gauge</li>
 <li>Chart</li>
 <li>Text input</li>
</ul>

<br>
<br>

Maar voordat we hier mee gaan spelen, gaan we eerst een nieuwe template toevoegen. <br><br>

### Template toevoegen
1) Dit kan gedaan worden, te navigeren met de knop met de 9 bollen en door rechtsboven op de knop met + New Template te drukken
<img src="https://user-images.githubusercontent.com/35970881/163869352-ffaab166-5857-49cd-96c5-fad5e7ad5c94.png" />
<br>
<br>
2) Vervolgens voeren we de informatie in de velden die we moeten invullen. Geef de template een passende naam, zodat de template makkelijk terug te vinden is. Voer bij Hardware de esp32 in en bij connection type WiFi. Een beschrijving van de template is niet nodig, maar kan voor andere mensen verklaren wat de template inhoud. Druk vervolgens op de knop "Done".
<img src="https://user-images.githubusercontent.com/35970881/163869753-421d13a4-8243-42fa-b575-196aef747bef.png" />
<br>
<br>

### Datastreams toevoegen
3) Vervolgens gaat u een datastream toevoegen. De datastreams zorgen ervoor dat er wegen worden geopend om data te kunnen versturen en opvragen via het platform. Deze datastreams kunt u openzetten door naar het tapje datastreams te navigeren. En vervolgens rechtsboven op + New Datastreams te drukken en voor Virtual Pin te kiezen. Hiermee kunt u een virtuele dataweg openzetten om vervolgens data via te versturen.
<img src="https://user-images.githubusercontent.com/35970881/163870962-1525eb4e-3b2c-4be3-a2e2-02139dd6bc68.png" />
<br>
<br>
4) Vervolgens is het de bedoeling dat u al deze datastreams gaat toevoegen om ervoor te zorgen dat de ventilator een verbinding kan maken met het platform. al deze datastreams zullen worden gebruikt voor het regelen van data tussen de middleware en de ventilator.
<img src="https://user-images.githubusercontent.com/35970881/163871260-2f377464-e520-4926-9761-0043d2823fff.png" />
<br>
<br>

### Widgets toevoegen
5) Nadat u deze datastreams heeft toegevoegd is het tijd om widgets te maken. Via deze widgets kunt u activiteiten gaan toevoegen aan uw middleware. Via de widgets kunt u data plotten in uw middleware, maar het is ook mogelijk om data vanuit het middleware te versturen naar de ventilator. <br>
Om een widget toe te voegen aan de middleware moet er worden genavigeerd naar het kopje Web Dashboard. Vanuit hier kan de webinterface worden ingericht. Sleep vervolgens een widget vanuit de zijbalk naar het scherm.
<img src="https://user-images.githubusercontent.com/35970881/163872234-f6343b89-56fb-418d-b491-2cc881207e26.png" />
<br>
<br>
6) 


</p>

## Device toevoegen

# Implementatie
