Text u.a. von [skyflying](https://openwb.de/forum/memberlist.php?mode=viewprofile&u=2895)
Um die openWB steuern zu können, wird das mqtt Protokoll eingesetzt. Hiermit lässt sich die openWB fern steuern.

**Was wird hierfür benötigt?**
- openWB mit mind. Software Stand 1.9.244 (https://openwb.de/forum/viewtopic.php?f=3&t=3547)
- iobroker --> https://github.com/ioBroker/ioBroker
  - mqtt client/server Adapter
  - eine Visualisierung basierend auf iobroker, um die Steuerung zu realisieren
  - ein paar Blockly Skripte

**Vorgehen**

a) Verbindung zwischen openWB & iobroker
Auf der openWB Seite muss keine MQTT Brücke zusätzlich eingerichtet werden. Auf der iobroker Seite nur der Adapter "MQTT Broker/Client" deren Instanz dann als "Client/Subscriber" plus IP-Adresse von der openWB und dem Port 1883 als Verbindungsparameter hinterlegt werden.

**<mqtt adapter screenshot>**
**<mqtt adapter config screenshot>**

Unter den MQTT Einstellungen in der Instanz sind die beiden Punkte "Nuer bei Änderungen publizieren" & "Eigene States beim Verbinden publizieren" aktiv gesetzt.

**<mqtt adapter mqtt einstellungen screenshot>**

Damit besteht die Verbindung und die Daten von openWB werden im iobroker unter Objekte aufgeführt.

_Hinweis_: es kann vorkommen, dass der mqtt Adapter nicht auf Status grün geht. So lange der Verbindungstest aber erfolgreich ist, ist das nach aktuellem Wissensstand kein Problem

b) Daten lesen (und damit auch der Rückkanal von gesendeten Änderungen)
Alles ausser der Pfad /openWB/set bildet den Stand der Einstellungen und der aktuellen Daten aus der openWB ab. D.h. set wird nur zum Schreiben der Werte benutzt, alle anderen zum Abrufen des Status.

c) Daten schreiben
Je nach was man der Wallbox übergeben möchte, bedarf es eine entsprechende Ansprechadresse.
Z.B. Für Änderung des Ladestatus
Pfad: ~~openWB/set/lp/1/ChargeMode~~ openWB/global/ChargeMode

Der Wert: Werte die eingestellt werden können( 0 = Sofort Laden (Direct), 1 = Min und PV, 2 = Nur PV, 3 = Stop, 4 = Standby)

Also wenn ich nun den Charge Mode z.B. auf "Nur PV" einstellen möchte, dann schreibe ich "manuell" in den Pfad ~~openWB/set/lp/1/ChargeMode~~ openWB/global/ChargeMode den Wert: 2 rein und sende ihn ab. Ob das nun übertragen wurde und angekommen ist, ist in diesem Fall bei mir (da ich nur einen Ladeport habe) unter: openWB/global/ChargeMode wieder zu finden.

WICHTIG:
Hinweis 1: Den Pfad zum Schreiben muss ggf. selber einmalig in iobroker als neues Objekt angelegt werden
Hinweis 2: Nach dem schreiben des Wertes, wird dieser "übertragen" und direkt danach als Wert in dem Pfad gelöscht.