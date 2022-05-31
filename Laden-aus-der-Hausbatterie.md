Die Ladesteuerung der openWB überwacht am EVU-Punkt die anliegende Leistung und regelt entsprechend dieser den Ladestrom nach: Bei Bezug wird weniger geladen, bei Einspeisung wird der Ladestrom erhöht.

Genau so macht es auch die Hausbatterie: Sie schaut auch auf den EVU-Punkt und entlädt die Hausbatterie mit der Leistung die bezogen wird um Netzbezug zu vermeiden.

Das führt im Modus Sofort oder Min+PV zu dem Effekt, dass die Hausbatterie ins Auto geladen wird. Damit man Abends nicht im Dunkeln steht, kann man in Min+PV einen SoC der Hausbatterie vorgeben, bei dem die Autoladung stoppt; auch die maximale Entladeleistung der Batterie kann vorgegeben werden, bei Überschreitung wird die Ladeleistung entsprechend herunter geregelt. Das macht im Modus "Sofort" ja keinen so rechten Sinn, weil man da ja das Auto voll bekommen möchte.

Wenn man das nicht möchte, kann man für Hausbatterie und openWB zwei verschiedene Messpunkte einrichten: Der für die Batterie misst dann nur den Hausverbrauch und der für die openWB wie sonst auch alles gemeinsam. Das hat den Effekt, dass die Hausbatterie nun nicht mehr den in die Wallbox geladenen Strom sieht und dementsprechend nur den Hausverbrauch ausregelt.

