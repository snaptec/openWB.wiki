# Was es alles braucht
Sicherlich kann eine openWB auch ohne PV-Anlage betrieben werden - es gibt durchaus Funktionen, die andere Wallboxen nicht bieten - aber so richtig ihre Stärken ausspielen kann sie erst in Verbindung mit Strom vom Dach. Damit sie eine möglichst große Kompatibilität bieten kann, wird verschiedenste Hardware mittels sogenannter Module mit der openWB verknüpft. Eine Liste aller verfügbaren Module kann [hier auf der openWB-Website](https://openwb.de/main/?page_id=31) eingesehen werden. Für alle Module existieren auch generische Module, mit denen die benötigten Werte per eigener Programmierung in die openWB gespeist werden können.

## EVU
Das EVU-Modul liefert den Netzbezug bzw. Einspeisung am Hausanschluss. Damit erkennt die openWB, ob und wieviel PV-Überschuss aktuell vorhanden ist und kann dementsprechend die Ladung der Autos steuern - Es ist also das entscheidende Modul für die Regelung. Viele mit der PV installierten Smartmeter können direkt von OpenWB ausgelesen werden, ansonsten kann das von openWB angebotene EVU-Kit hier eingesetzt werden (Das EVU-Kit ist eigentlich nur ein Stromflusszähler mit Netzwerkanschluss).

## PV
Das PV-Modul liefert die aktuelle Leistung der PV-Anlage. Es können aktuell zwei Wechselrichter direkt angesprochen werden. Mit der Kenntnis der PV-Produktion durch das PV Modul und der Einspeisung/Bezug durch das EVU-Modul kann die OpenWB den Hausverbrauch ermitteln. Ein PV-Modul ist dabei nicht unbedingt für die Regelung nötig, nur einige PV-bezogene Funktionen sowie das Logging von PV und Hausverbrauch benötigen ein PV-Modul. Falls der verwendete Wechselrichter nicht direkt von OpenWB unterstützt wird, kann das OpenWB PV-Kit verwendet werden, um diese Werte zu erfassen.

## Speicher
Ist eine Hausbatterie vorhanden, kann durch dieses Modul der openWB der Ladezustand und Lade- bzw. Entladeleistung mitgeteilt werden. Damit kann die EV-Ladung (oder andere Verbraucher) feiner angesteuert werden. Z.B. kann das EV erst geladen werden, wenn der Hausakku einen bestimmten Ladestand erreicht hat. Oder es können Verbraucher eingeschaltet werden, weil der PV-Überschuss so groß ist, dass die maximale Ladeleistung der Batterie überschritten ist.

## Ladepunkte
Hat man mehrere Wallboxen, wird eine openWB als "Master" konfiguriert und diese steuert dann die anderen. Dadurch gibt es nur eine zentrale Stelle, an der man alle Wallboxen steuern und konfigurieren kann.

## EV-SoC
Die openWB kann die EV-Ladung auch in Abhängigkeit des Ladezustands des EVs steuern. Da die meisten aktuellen EVs eine App-Steuerung bieten, wird diese Schnittstelle genutzt, so sie denn vom Hersteller für Dritte freigegeben ist. Da die Autohersteller durchaus ohne Ankündigung diese Schnittstellen verändern oder gar diesen Dienst einstellen, wird hierfür kein direkter Support von openWB geboten.

## Smarthome
Die openWB kann darüber hinaus auch netzwerkfähige Geräte schalten. Das können Wärmepumpen, Heizstäbe zur Warmwasserbereitung oder ganz generisch Funksteckdosen sein.
 