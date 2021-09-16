## Wo ist die Einstellung?
Unter Einstellungen -> Verschiedenes -> Allgemeine Funktionen gibt es die Einstellung "CP Unterbrechung".

Diese kann je Ladepunkt Ein- oder Ausgeschaltet werden. Ist sie eingeschaltet, kann noch eingestellt werden, wie lange die Unterbrechung sein soll.

## Wozu dient die CP-Unterbrechung?
Um die Batterie zu schonen und den Ruheenergieverbrauch zu senken, "schlafen" Elektroautos nach einer gewissen Zeit ein und reagieren nur noch auf wenige Signale von außen. Übliche Signale sind z.B. die zum Auto gehörige App oder ganz simpel der Türgriff oder auch anliegender Ladestrom. Reagiert das Auto nicht von sich aus auf letzteres, ist Überschussgesteuertes PV-Laden nicht reibungslos möglich wenn z.B. das Auto zu einem Zeitpunkt ohne Überschuss eingesteckt wird und dementsprechend das Laden nicht beginnen kann. Wenn dann das Auto "einschläft" bevor Überschuss vorhanden ist, "wacht" es nicht auf und damit lädt es nicht. Hier hilft die CP-Unterbrechung, die ein Ab- und wieder Anstecken des Ladekabels simuliert.


## Wie geht das technisch?
Der "Control Pilot" oder abgekürzt CP ist einer der beiden Steuerungspins in einem Typ2-Stecker. Über ihn wird der vom Auto angeforderte und von der Wallbox angebotene Ladestrom verhandelt.
Ist die CP-Unterbrechung für den Ladepunkt aktiviert wird nach erteilter Ladefreigabe 50s gewartet ob eine Ladung begonnen wird. Ist das nicht der Fall wird CP für die eingestellte Zeit auf Masse gelegt. Dies simuliert das Abstecken des Ladekabels und weckt dann die allermeisten Autos aus dem Schlaf aus und sorgt für den Ladestart. 

## Was bedeutet Ladung nach "Ladung nach CP-Unterbrechung aktiv halten"?
Diese Funktion braucht man nur dann, wenn ein Auto sich nach dem Ladestart Zeit lässt, um mit der eigentlichen Ladung zu starten. Bei Fahrzeugen des französischen Herstellers PSA (Peugeot, Citroen, Opel & Co) ist das leider so - hier vergehen nach der CP-Unterbrechung nochmal 30-40s bis dann die Ladung wirklich startet. Diese Option verhindert, dass in dieser Zeit die Ladung wieder unterbrochen wird, weil z.b. der notwendige Überschuss mittlerweile nicht mehr vorhanden ist. Das ist eigentlich nur bei PSA Modellen notwendig. 


