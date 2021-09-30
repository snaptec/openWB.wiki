## Wo ist die Einstellung?
Unter Einstellungen -> Verschiedenes -> Allgemeine Funktionen gibt es die Einstellung "Geschwindigkeit Regelintervall".

Diese kennt 3 Einstellungen:
* Normal (Default-Wert)
* Langsam
* Sehr langsam

## Was ist ein Regelintervall?

Das Regelintervall ist der Zeitraum, den die openWB wartet, bis sie erneut die Werte beim PV-Laden (Sowohl PV wie auch Min+PV) überprüft und nachregelt. Bei Normal ist das 10 Sekunden. 

Ein Beispiel:
1. EVU meldet 2 kW Einspeisung
2. Einschaltschwelle 1-phasig mit 1,5 kW und die Einschaltverzögerung von 60 Sekunden ist erreicht
3. Die openWB gibt 9 A Ladestrom frei (220 V * 9 A = 1,98 kW)
4. Das Fahrzeug verarbeitet die Freigabe und beginnt zu laden
5. EVU meldet eine Einspeisung von 20 W

Anhängig von der Einstellung "Geschwindigkeit Regelintervall" wartet die openWB nach Schritt 3 bei "Normal" 10 Sekunden und beginnt dann mit Schritt 1 erneut. Schritt 4 und 5 läuft in der Zwischenzeit im Hintergrund ab.

## Warum benötigt es jetzt die Einstellung?

In den meisten Fällen ist nach den 10 Sekunden bereits Schritt 5 aus dem Beispiel passiert worden. In dem Fall ist alles gut und der Parameter sollte nicht verstellt werden.

Es gibt aber Konstellationen wo das nicht klappt. Manche Fahrzeuge sind eher träge bis sie reagieren oder wie schnell sie die volle Watt-Zahl abnehmen. Manchmal liegt es auch an der weiteren Hardware. Mancher EVU-Zähler sendet nur alle paar Sekunden zum Beispiel. Hierdurch kann folgendes passieren:
Ein Beispiel:
1. EVU meldet 2 kW Einspeisung
2. Einschaltschwelle 1-phasig mit 1,5 kW und die Einschaltverzögerung von 60 Sekunden ist erreicht
3. Die openWB gibt 9 A Ladestrom frei (220 V * 9 A = 1,98 kW)
4. Das Fahrzeug verarbeitet die Freigabe und beginnt zu laden
5. Die 10 Sekunden sind bereits abgelaufen. Die openWB sieht im EVU immer noch die 2 kW. Also hat sie rechnerisch die bereits freigegebenen 1,98 kW + 2 kW EVU zur Verfügung. Dadurch kann 3 Phasig 6 A ((220 V * 6 A * 3 Phasen = 3,96 kW) freigegeben werden.
6. Das Fahrzeug verarbeitet die Freigabe und erhöht die Lademenge
7. Der EVU meldet plötzlich Netzbezug von 1,96 kW
8. openWB regelt wieder runter auf 9 A Ladestrom
9. ...

Man sieht hier das Problem. Die openWB wird in so einer Konstellation bei 10 Sekunden wild hin und her regeln und nicht den richtigen Wert treffen.

Die 10 Sekunden werden mit der Einstellung "Geschwindigkeit Regelintervall" verändert:
* Normal - 10 Sekunden (Default-Wert)
* Langsam - 20 Sekunden
* Sehr langsam - 60 Sekunden

## Wie muss man die Einstellung anwenden?

Wenn alles läuft einfach auf "Normal" belassen und alles ist gut.

Wenn man aber wie weiter oben beschrieben das ständige Hin- und Herregeln hat, kann man versuchen, "Langsam" zu verwenden. "Sehr langsam" sollte nur verwendet werden, wenn absolut nötig.

Der Parameter wirkt sich auch auf andere Einstellungen aus, die entsprechend angepasst werden müssen. Diese sind:
* Einstellungen -> Verschiedenes -> Web-Theme Optionen -> Zeitintervall für den Live Graphen der Hauptseite
* Ladeeinstellungen -> PV & Min+PV -> Allgemeine PV-Laden-Einstellungen -> Einschaltverzögerung
* Ladeeinstellungen -> PV & Min+PV -> Allgemeine PV-Laden-Einstellungen -> Abschaltverzögerung

Dies sind Zeitwerte, die sich im Verhältnis des Regelintervalls anders als angezeigt verhalten:
* Bei Langsam benötigen sie doppelt so lange wie angezeigt um zu greifen
* Bei Sehr langsam benötigen sie sechs mal so lange wie angezeigt um zu greifen

Am Beispiel Einschaltverzögerung. Der Nutzer möchte, dass nach 10 Minuten Verzögerung geladen wird:
* Bei Normal müssen 600 Sekunden eingegeben werden
* Bei Langsam müssen 300 Sekunden eingegeben werden
* Bei Sehr langsam müssen 100 Sekunden eingegeben werden
um jeweils die gleiche Zeitdauer zu erreichen.

Auf die Zeitangaben bei Smart Home 2.0 gibt es keine Auswirkungen, da diese mit einem komplett eigenen Intervall laufen.