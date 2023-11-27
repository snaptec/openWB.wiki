Die Beschreibung bezieht sich auf Smart Home 2.0. 

## Die Vorarbeiten
1. Zuerst muss der Shelly grundlegend eingerichtet werden. Hierfür die Anleitung von Shelly verwenden. Die Cloudanbindung ist für openWB nicht nötig, stört aber auch nicht.
2. Der Shelly braucht immer die selbe IP-Adresse. Es gibt zwar die Möglichkeit, in den Settings des Shellys eine feste IP zu vergeben. Der aus Erfahrungen besser funktionierende Weg ist aber der DHCP-Server des Routers, da alle Geräte, mit denen die openWB kommunizieren soll eine feste IP haben sollten.
3. Die erfolgreiche Einrichtung des Shelly lässt sich ganz einfach über den Browser prüfen. Wenn man die IP (z.B. http://192.168.0.112) im Browser über die Adresszeile aufruft, muss sich die Übersichtsseite des Shelly öffnen. Klappt dies, kann mit der Einrichtung in der openWB begonnen werden.

## Die Einrichtung in der openWB
Die Einrichtung in openWB gestaltet sich sehr einfach, wenn die oberen Vorarbeiten abgeschlossen sind:
1. Einstellungen -> Smart Home 2.0 aufrufen
2. Am einfachsten das oberste Gerät, das noch auf "Aus" steht "An" schalten
3. Einen Namen vergeben (Vorgaben unter dem Feld beachten)
4. Gerätetyp Shelly auswählen
5. Die IP-Adresse aus den Vorarbeiten einfügen (in unserem Beispiel 192.168.0.112)
6. Eine Besonderheit bei Shellys sind die Temperatursensoren. Werden diese über den Parameter Temperatursensoren aktiviert so sind die Temperatur-Werte auf der Startseite und im Logging sichtbar. Achtung, das gilt nur für die beiden ersten Smarthome Geräte. Bei den weiteren Geräten werden die Temperatursensoren nicht dargestellt. 
7. Alle anderen Parameter lassen wir erst einmal so. Diese sind unabhängig vom jeweiligen Gerät und werden in separaten Artikeln beschrieben
8. Ganz nach unten scrollen und speichern

Nun kann man auf die Übersichtsseite zurückkehren und sollte dort bereits die Werte dieses Shellys betrachten können.