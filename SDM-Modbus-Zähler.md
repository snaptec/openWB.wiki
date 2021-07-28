## Allgemeines
In der openWB kommen die 1- und 3- phasigen geeichten (MID) Messzähler [SDM 120](https://github.com/snaptec/openWB/wiki/SDM-Modbus-Zähler#sdm-120)  und [SDM 630 V2](https://github.com/snaptec/openWB/wiki/SDM-Modbus-Zähler#sdm-630) zur Anwendung, wobei der SDM 630 V2 als 3-phasiger Zähler hauptsächlich im EVU- und PV-Modul verwendet wird. Der SDM 120 wird zur 1-phasigen PV-Leistungserfassung eingesetzt.


## Modbus-Netzwerk-Adapter
Um Modbus-Daten der Zähler in die openWB übertragen zu können, sind Modbus-Netzwerk-Adapter erforderlich. Hauptsächlich kommen dafür der Protoss PE 11 H/ 230V (inkl. Netzteil) oder der [Elfin EE 11](https://openwb.de/shop/?product=netzwerk-modbus-adapter-v2) nebst [5V- Netzteil](https://github.com/snaptec/openWB/wiki/SDM-Modbus-Zähler#netzteil) zum Einsatz.<br>
Die Konfiguration des EE 11 oder PE 11 erfolgen über die Browser-Weboberfläche unter Eingabe der gewählten IP-Adresse. Die Anmeldedaten lauten für Benutzer `admin` und für Kennwort `admin`.<br>
Die entsprechende IP-Adresse lässt sich im Router herausfinden und festlegen. Eine feste IP ist zu bevorzugen.<br>
Im Webinterface des Adapters sind die Einstellungen lt. der folgenden  Screenshots vorzunehmen.<br>

<img src="https://user-images.githubusercontent.com/74502558/124283383-233b0500-db4c-11eb-968e-42af656bd76a.png" alt="Screen 1" width="500x">
<img src="https://user-images.githubusercontent.com/74502558/124283388-246c3200-db4c-11eb-90df-e4c05efa8c13.png" alt="Screen 2" width="500x">
<img src="https://user-images.githubusercontent.com/74502558/124283372-21714180-db4c-11eb-84ba-549e607a00de.png" alt="Screen 3" width="500x"><br>
<br>
<img src="https://user-images.githubusercontent.com/74502558/127299738-fe46aa95-f173-43f5-b714-8a9cbd2e9f17.PNG" alt="Anschlussplan" width="500x">

## Netzteil
Zur Spannungsversorgung des Modbus-Netzwerk-Adapters EE 11 wird das [5V- Netzteil als Reiheneinbaugerät für den Verteilerschrank](https://openwb.de/shop/?product=netzteil-5v) aus dem openWB-Shop benötigt.


## SDM 630
Auf den [SDM 630](https://openwb.de/shop/?product=sdm-630-modbus-v2) wird hier nicht näher eingegangen, da er als vorkonfigurierter Kit im openWB-Shop erhältlich ist.<br>
Bei Selbstkonfiguration gelten im Prinzip die Voreinstellungen in den o. a. Kit bzw. analog die [ggf. angepassten Einstellungen des SDM 120](https://github.com/snaptec/openWB/wiki/SDM-Modbus-Zähler#sdm-120).


## SDM 120
Um ältere 1-phasige Bestands- Wechselrichter in die openWB einzubinden, bieten sich die 1-phasigen Zähler [SDM 120](https://openwb.de/shop/?product=sdm-120-modbus) an. Diese bieten im Gegensatz zu Shelly’s den Vorteil, dass sie nicht nur die aktuelle Erzeugung bis max. 45 A messen können, sondern auch permanent die Zählerstände an openWB liefern können und openWB daraus Summen für Tages-, Monats- und Jahresauswertungen errechnen und anzeigen kann.<br>
Die SDM 120 können sowohl als PV1-, als auch PV2- Modul eingerichtet und betrieben werden.