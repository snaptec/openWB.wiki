_Text u.a. von [skyflying](https://openwb.de/forum/memberlist.php?mode=viewprofile&u=2895)_<br>


## Was wird hierfür benötigt?
- openWB mit mind. Software Stand 1.9.244 (siehe [hier](https://openwb.de/forum/viewtopic.php?f=3&t=3547))
- [iobroker](https://github.com/ioBroker/ioBroker)
  - mqtt client/server Adapter
  - eine Visualisierung basierend auf iobroker, um die Steuerung zu realisieren
  - ein paar Blockly Skripte

## Vorgehen
Um die openWB steuern zu können kann das [MQTT-Protokoll](https://mqtt.org/) verwendet werden. Hiermit lässt sich die openWB auch von iobroker steuern.

### a) Verbindung zwischen openWB & iobroker
Auf der openWB Seite muss **keine MQTT Brücke** zusätzlich eingerichtet werden, da iobroker nur aus dem Heimnetz auf openWB zugreift.<br>
Auf der iobroker Seite muss nur der Adapter `MQTT Broker/Client` verwendet werden, deren Instanz dann als `Client/Subscriber` plus `IP-Adresse der openWB` und dem Port `1883` als Verbindungsparameter eingerichtet wird.

Folgender Adapter sollte genutzt werden:<br>
![MQTT Adapter](https://user-images.githubusercontent.com/65028008/127337306-d62b2847-80c9-4d1a-9e99-ef83592beb79.PNG)

Beispiel-Konfiguration:
![](https://user-images.githubusercontent.com/65028008/127337538-fd29e03c-bf7e-4c1d-b5ae-76b055f0efd1.PNG)

![](https://user-images.githubusercontent.com/65028008/127337544-162c1f94-17ab-4b37-808d-9836bcdd130d.PNG)

Unter den MQTT Einstellungen in der Instanz sind die beiden Punkte `Nur bei Änderungen publizieren` & `Eigene States beim Verbinden publizieren` aktiv gesetzt.

Damit besteht die Verbindung und die Daten von openWB werden im iobroker unter Objekte aufgeführt.

_Hinweis_: es kann vorkommen, dass der mqtt Adapter nicht auf Status grün geht. So lange der Verbindungstest aber erfolgreich ist, ist das nach aktuellem Wissensstand kein Problem

Nun auf "Objekte" wechseln, u.a. sollten folgende Ordner und Datenpunkte erstellt worden sein:<b>
![](https://user-images.githubusercontent.com/65028008/127338180-32b3c145-fc96-4f8b-ab21-ff361e56ecb3.PNG)


### b) Daten lesen (und damit auch der Rückkanal von gesendeten Änderungen)
Alles außer der Pfad `/openWB/set` bildet den Stand der Einstellungen und der aktuellen Daten aus der openWB ab. D.h. `set` wird nur zum Schreiben der Werte benutzt, alle anderen zum Abrufen des Status.

Eine Erklärung zu den verschiedenen Werten ist hier gelistet: [MQTT Thread](https://openwb.de/forum/viewtopic.php?t=577)

### c) Daten schreiben
Je nach was man der Wallbox übergeben möchte, bedarf es eine entsprechende Ansprechadresse (= MQTT-Topic).<br>
Z.B. Für Änderung des Ladestatus<br>
Pfad: ~~openWB/set/lp/1/ChargeMode~~ `openWB/global/ChargeMode`

Der Wert: Werte die eingestellt werden können( 0 = Sofort Laden (Direct), 1 = Min und PV, 2 = Nur PV, 3 = Stop, 4 = Standby) - Achtung: Das Webinterface hat ggf. eine andere Reihenfolge!

Also wenn ich nun den Charge Mode z.B. auf `Nur PV` einstellen möchte, dann schreibe ich "manuell" in den Pfad ~~openWB/set/lp/1/ChargeMode~~ `openWB/global/ChargeMode` den Wert: `2` und sende ihn ab. Ob das nun übertragen wurde und angekommen ist, ist in diesem Fall bei mir (da ich nur einen Ladepunkt habe) unter: `openWB/global/ChargeMode` wieder zu finden.

**WICHTIG:**<br>
_Hinweis 1_: Der Pfad zum Schreiben muss ggf. manuell einmalig in iobroker als neues Objekt angelegt werden, da openWB die `/set/`-Topics nicht selbst published sondern nur liest.<br>
_Hinweis 2_: Nach dem Schreiben des Wertes wird dieser "übertragen" und direkt danach als Wert in dem Pfad gelöscht.

Für die Steuerung der openWB aus iobroker/ vis heraus sind einige Blockly Skripte notwendig. Aktuell funktioniert nur ein Teil der mqtt /set topics. Daher ist es aktuell schwierig hier fertige Infos bereit zu stellen. 