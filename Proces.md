# Hardware
## Schema
<p>
Bij het het maken van de hardware is het een en ander vanaf gegaan. Allereerst heb ik een elektrisch schema gemaakt over hoe de ventilator in elkaar komt te zitten. Hieraan kan ikzelf en anderen namelijk zien, hoe de ventilator in elkaar is gezet. Het elektrisch schema bestaat uit een microcontroller, een relay, een transformator en aantal sensoren. Het is niet een heel spannend schema.
<img src="https://user-images.githubusercontent.com/35970881/164085462-40bf84c7-74e7-4e70-a657-da30b5b62518.png" />
<br><br>
</p>

## Ventilator
<p>
Allereerst heb ik gewoon een keukenventilator uit de Karwei gehaald. Ik had voor zo'n ventilator gekozen omdat deze aardig goedkoop zijn. Daarna heb ik de onderkant van de ventilator eraf gehaald en heb ik bekeken hoe de binnenkant van de ventilator eruit zag. Het is een heel simpel design met een paar switches en een stekker die direct op het net wordt aangesloten.
<img src="https://user-images.githubusercontent.com/35970881/164086727-6a598534-7bd6-4e85-a8af-81b6692a3c90.png" />
<br><br>
</p>

## Computer
<p>
Vervolgens ben ik aan de slag gegaan met het bouwen van de computer die het systeem aan moet sturen. Hierbij moest ik allereerst voor een computer kiezen die de mogelijkheid heeft voor het aansturen van sensoren en het communiceren met het internet. Ikzelf heb gekozen voor de Heltec ESP32 LoRa V2. Deze heeft internet en LoRa support. Ook is de processor snel en heeft deze support voor het aansturen van hardware. <br><br>
Vervolgens heb ik een printplaatje gemaakt. Hierop heb ik een power supply gezet voor het omzetten van 12VDC naar 5VDC. Ook heb ik een aantal pinnen gemaakt voor het verzetten van interface pinnen. Hierdoor was het makkelijker om sensoren en andere dingen aan te sluiten. Ik heb een I2C lijn opgezet en een GPIO lijn.
<img src="https://user-images.githubusercontent.com/35970881/164154423-915adaa5-5f8d-46d7-a91a-6a4937964cbb.png" />
<br><br>
</p>


## Totaal plaatje
<p>
Zodra de computer klaar was, was het tijd voor het bouwen van de ventilator. Ik heb uit plywood 3MM onderdelen gesneden die als basis dienen. Vervolgens heb ik alle elektronica erin gezet en heb ik de ventilator aan gesloten op de transformator en de relais. De relais heb ik vervolgens aan de computer gehangen, samen met de sensor. Nadat ik alles heb samengevoegd, was het tijd om de ventilator te testen. Ik heb de ventilator een dag lang laten draaien met Blynk open. Hierbij heb ik gekeken, of de temperatuur goed gemonitord werd en of de ventilator aan en uit geschakeld kan worden aan de hand van de ventilator. Ook heb ik getest of de ventilator netwerk geschakeld kan worden. Dit was ook mogelijk.
<img src="https://user-images.githubusercontent.com/35970881/164155484-99f2b26a-e6e8-4cb7-9049-29b8df26b160.png" />
<br><br>
</p>

# Software
<p>
Qua software ben ik begonnen met het aansturen van de relais. Om te kijken of ik uberhaupt wel wisselspanning kon aansturen met gelijkspanning. Sinds dit lukte ben ik verder gegaan met het opzetten van een I2C lijn. Aan de hand van deze lijn kan ik eventueel meerdere sensoren hangen. Ook is er de mogelijkheid om andere componenten aan te hangen. Vervolgens heb ik bezig geweest met een manier om verbinding te maken met de middleware Blynk. Aan de hand van deze middleware kan ik over wifi mijn ventilator monitoren en uitlezen. <br>
Het opzetten van Blynk was best wel irritant. Allereerst, moesten bepaalde variabelen op bepaalde plekken in het document staan, anders herkende Blynk de variabelen niet. Vervolgens had ik een verbinding, klopte mijn datastreams niet. Daarentegen was dat wel mijn eigen schuld. Vervolgens kreeg ik met Blynk een bug, dat het platform mijn switches om de zoveel keer omgooien, waardoor het achterste voren werkt. <br><br>
Ook heb ik met LoRa geprobeert te spelen. Dat was moeilijker dan met Blynk aangezien ik geen officiele LoRa Gateway tot mijn beschikking had. (Die dingen zijn prijzig). Ik heb met een andere ESP32 LoRa versie geprobeerd een gateway te maken, maar moet zeggen dat het niet super werkt. Het verbindt tot de The Things Network, maar qua data verstuurd het de ene keer wel en de andere keer niet. Dus heb de focus voornamelijk op Blynk gelegd en niet op LoRa.
<br><br>
In mijn toekomst plan wil ik wel een officiele LoRa gateway aanschaffen. Dan wil ik kijken of ik dan goed via The Things Network kan communiceren.
</p>