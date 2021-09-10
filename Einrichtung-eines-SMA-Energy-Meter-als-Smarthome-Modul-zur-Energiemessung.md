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
Tipp: Die Seriennummer steht auf dem Typenschild des Energy Meters.
2. Benutzergruppe wählen und Passwort eingeben.Tipp: Standard-Passwort für Benutzergruppe Benutzer lautet „0000“. Standard-Passwort für Benutzergruppe Installateur lautet „1111“.


## Die Einrichtung in der openWB
Die Einrichtung in openWB gestaltet sich sehr einfach, wenn die oberen Vorarbeiten abgeschlossen sind:

1. Einstellungen -> Smart Home 2.0 aufrufen
2. Am einfachsten das oberste Gerät, das noch auf "Aus" steht "An" schalten
3. Einen Namen vergeben (Vorgaben unter dem Feld beachten)
4. Gerätetyp "http" auswählen (dies dient nur besseren Darstellung)
5. Unter Leistungs-URL die dummyurl2 angeben: "127.0.0.1/openWB/modules/smarthome/http/dummyurl2.php"
=> Damit wird das Gerät als eingeschaltet dargestellt.
6. "Gerät kann schalten": Nein
7. "In Hausverbrauch einrechnen": Je nach Situation
8. "Separate Leistungsmessung für das Gerät": Ja
9. "Gerätetyp": SMA Energy Meter"
10. "SMA Seriennummer": Seriennummer vom Typenschild eingeben
11. "Alter Return File": Wenn es nur einen SMA Energy Meter gibt, kann hier ein kleinerer Wert verwendet werden, zB 5. Bei mehreren Energy Metern im Netzwerk kann hier ein höherer Wert verwendet werden, zB 15.

Wenn mehrere SMA Energy Meter im Netzwerk vorhanden sind, kann es sein das bei der laufenden Auswertung keine Datendatei des gewünschten SMA Energy Meter empfangen wird. Diesen Fall behandelt das Softwaremodul und erstellt dann eine Dummy-Datendatei mit 0 Watt aktuellem Verbrauch und dem letzten Wert des Gesamtverbrauchs. 
Um zu verhindern das fälschlicherweise Dummy-Datendateien erstellt werden, kann hier ein akzeptabler Wert für das Alter der letzten Datendatei (Sekunden) des SMA Energy Meter (= "Return File") angegeben werden. Wenn eine korrekte Datendatei empfangen wird, wird diese IMMER verwendet und gespeichert.

Ganz nach unten scrollen und "speichern".

Nun kann man auf die Übersichtsseite zurückkehren und sollte dort bereits die Werte des SMA Energy Meters sehen können.