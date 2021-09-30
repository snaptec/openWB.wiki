Die Beschreibung bezieht sich auf Smart Home 2.0.

### Dieser Gerätetyp kann nur zur Leistungsmessung und Visualisierung verwendet werden.
### Eine Schaltung o.ä. ist nicht möglich da der SMA Energy Meter lediglich ein per Netzwerk abfragbarer Stromzähler ist.

## Die Vorarbeiten
1. Der SMA Energy Meter muss elektrisch angeschlossen sein.
2. Der SMA Energy Meter muss per Netzwerk angeschlossen sein.
3. Der verwendeten Netzwerkkomponenten müssen die Übertragungsart des SMA Energy Meter unterstützen (IGMP-Protokoll ab Version 2).
4. Die Seriennummer des SMA Energy Meter muss bekannt sein. Diese steht auf dem Typenschild.

Als Basis-Test sollte man prüfen ob die Übersichtsseite des SMA Energy Meter angezeigt wird.

Zitat vom Hersteller ([Dokumentation](https://files.sma.de/downloads/EMETER-20-IA-de-15.pdf)):
1. Webbrowser aufrufen und in die Adresszeile die Adresse http://SMA„Seriennummer“.local eingeben, z. B.: http://SMA7435667356.local
<br>**Tipp:** Die Seriennummer steht auf dem Typenschild des SMA Energy Meters.
2. Benutzergruppe wählen und Passwort eingeben.
<br>**Tipp:** Das Standard-Passwort für Benutzergruppe Benutzer lautet „0000“. Das Standard-Passwort für Benutzergruppe Installateur lautet „1111“.

## Die Einrichtung in der openWB
Die Einrichtung in openWB gestaltet sich sehr einfach, wenn die oberen Vorarbeiten abgeschlossen sind:

1. Einstellungen -> Smart Home 2.0 aufrufen
2. Am einfachsten das oberste Gerät von "Aus" auf "An" ändern
3. Einen Namen vergeben (Vorgaben unter dem Feld beachten, zB keine Umlaute)
4. Gerätetyp "Kein Gerät"
<br>_NOCH NICHT UNTERSTÜTZT - 4. Gerätetyp "http" auswählen (dies dient nur besseren Darstellung)_
<br>_NOCH NICHT UNTERSTÜTZT - 5. Unter Leistungs-URL die dummyurl2 angeben: "127.0.0.1/openWB/modules/smarthome/http/dummyurl2.php"
=> Damit wird das Gerät als eingeschaltet dargestellt. Der Verbrauch wird vom SMA Energy Meter ausgelesen und angezeigt._
6. "Gerät kann schalten": Nein
7. "In Hausverbrauch einrechnen": Je nach Situation
8. "Separate Leistungsmessung für das Gerät": Ja
9. "Gerätetyp": "SMA Energy Meter"
10. "SMA Seriennummer": Seriennummer vom Typenschild eingeben
11. "Alter Return File": Wenn es nur einen SMA Energy Meter gibt, kann hier ein kleinerer Wert verwendet werden, zB 5. Bei mehreren Energy Metern im Netzwerk kann hier ein höherer Wert verwendet werden, zB 15.

### Details zu dieser Einstellung
Wenn mehrere SMA Energy Meter im Netzwerk vorhanden sind, kann es sein das bei der laufenden Auswertung keine Datendatei des gewünschten SMA Energy Meter empfangen wird. Diesen Fall behandelt das Softwaremodul und erstellt dann eine Dummy-Datendatei mit 0 Watt aktuellem Verbrauch und dem letzten Wert des Gesamtverbrauchs. 
Um zu verhindern das fälschlicherweise Dummy-Datendateien erstellt werden, kann hier ein akzeptabler Wert für das Alter der letzten Datendatei (in Sekunden) des SMA Energy Meter (= "Return File") angegeben werden. Wenn eine korrekte Datendatei empfangen wird, wird diese IMMER verwendet und gespeichert.

Ganz nach unten scrollen und "speichern".

Nun kann man auf die Übersichtsseite zurückkehren und sollte dort bereits die Werte des SMA Energy Meters sehen können.<br>
### Hinweise
Die Statistiken sind am ersten Tag der Konfiguration noch nicht aussagefähig da in der openWB nächtlich eine Verarbeitung der Daten für die Statistik stattfindet.<br>
Wenn zum Zeitpunkt der Konfiguration der SMA Energy Meter nicht sendet/ausgeschaltet ist, werden logischerweise keine Werte angezeigt. Dann wird auch noch kein Gesamtverbrauch angezeigt.<br>
Dies kann zB bei einer Wärmepumpe passieren welche zeitweise ausgeschaltet wird.
Analog hierzu ist der Gesamtverbrauch nach einem Neustart der openWB bei ausgeschaltetem SMA Energy Meter nicht aussagekräftig da bei einem Neustart keine historischen Datendateien mehr vorhanden sind.

### Fehleranalyse
Es werden immer Logdateien mitgeschrieben. Falls etwas nicht klappt, kann man hier oft den Fehler erkennen bzw. eingrenzen.<br>
<br>
Es gibt ein generelles Log für alle Smarthome-Module und ein Log für dieses Modul "SMA Energy Meter als Smarthome Modul zur Energiemessung - smaem".<br>
Der Aufruf erfolgt einfach im Browser mit Angabe der IP-Adresse oder des Namens der openWB.<br>
<br>
Beispiel: Die openWB hat die IP-Adresse 192.168.178.123 und den Host-Namen "openwb".<br>
<br>
smarthome.log: http://192.168.178.123/openWB/ramdisk/smarthome.log oder http://openwb/openWB/ramdisk/smarthome.log<br>
smaem.log": http://192.168.178.123/openWB/ramdisk/smaem.log oder http://openwb/openWB/ramdisk/smaem.log