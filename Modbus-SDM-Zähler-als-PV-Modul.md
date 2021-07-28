## SDM 630 als 3-phasiges PV-Modul
Der SDM 630 kommt im [PV-Kit](https://github.com/snaptec/openWB/wiki/EVU--und-PV-Kit) zur Anwendung.


## SDM 120 als 1-phasiges PV-Modul
Die Grundvoreinstellungen des SDM 120 werden per Taste im Menü des SDM vorgenommen. Dazu im Menü Taste lang drücken, zuerst die entspr. Modbus- ID `id xxx` einstellen, dann Baudrate auf `b 9600` stellen und Parity `Prty n (none)` belassen oder auswählen. Die Übernahme der Einstellungen erfolgt automatisch nach kurzer Wartezeit.<br>
Zur Einbindung des SDM 120 in die openWB-PV-Module gibt es aktuell zwei Möglichkeiten:

### 1. 1x SDM 120 in Kombination mit EVU- und/oder PV-Kit
Dafür wird der SDM 120 auf Baudrate `9600`, die Modbus-ID `116` und Parity `n (none)` eingestellt.<br>
Im PV1- oder PV2-Modul wird die Auswahl `Zähler an openWB EVU Kit` ausgewählt und gespeichert.<br>
Der SDM 120 ist damit fertig konfiguriert und in openWB einsatzfähig.

### 2. eigenständiger Betrieb eines oder zweier SDM 120 in den PV- Modulen
Zusätzlich sind ein Modbus-Netzwerk-Adapter Elfin EE 11 + Netzteil oder ein Protoss PE 11 H/ 230V (inkl. Netzteil) erforderlich.<br>
Im SDM 120 ist die Baudrate auf `9600`, die Modbus- ID `001` für den 1. Zähler bzw. `002` für den 2. Zähler und Parity `n (none)` einzustellen.<br>
Die Konfiguration des Modbus-Adapters ist unter [Modbus-Netzwerk-Adapter](https://github.com/snaptec/openWB/wiki/SDM-Modbus-Zähler#modbus-netzwerk-adapter) erläutert.<br>
Wenn alle Voreinstellungen abgeschlossen sind, erfolgt im PV1- oder PV2-Modul die Auswahl `SDM 120 an Modbus Netzwerk/ LAN-Adapter` unter Angabe der gewählten IP-Adresse sowie der Modbus-ID `001` für den ersten Zähler am Modbus und ggf. der ID `002` für den 2. Zähler am gleichen Modbus. Für den 2. Zähler gilt die gleiche IP-Adresse.<br>

Damit ist/ sind der/ die SDM 120 fertig konfiguriert und einsatzfähig.
<img src="https://user-images.githubusercontent.com/74502558/124283379-22a26e80-db4c-11eb-9311-16b197b4bdd1.png" alt="Screen 3" width="500x">

