# Was ist RFID?
RFID (Radio Frequency Identification) bedeutet „Identifizierung mit Hilfe elektromagnetischer Wellen“.
Dabei können kontaktlos RFID-Chips oder -Karten an der openWB eingelesen werden. Jeder Chip und jede Karte enthält eine einmalige Kennzahl, welche durch das System erkannt wird.

# Wozu kann RFID bei der openWB verwendet werden?
Mittels RFID-Chips und -Karten können Ladepunkte (LP) aktiviert werden, verschiedene Benutzer einer openWB getrennt abgerechnet werden sowie der aktuelle Lademodus geändert werden.

# Allgemeines
Die RFID-Einstellungen finden sich in den Einstellungen unter `Einstellungen —> Verschiedenes`. Hier kann zwischen `An Modus 1` und `An Modus 2` gewählt werden.<br>
Unter `Zuletzt gescannter RFID Tag` wird in beiden Modi eine Nummer für den zuletzt gescannten RFID-Tag angezeigt. Diese kann anschließend in das Feld mit der gewünschten Funktion eingetragen werden.<br>

# RFID `An Modus 1`
In `An Modus 1` können alle [oben](https://github.com/snaptec/openWB/wiki/RFID#wozu-kann-rfid-bei-der-openwb-verwendet-werden) genannten Funktionen verwendet werden, allerdings nur mit einer begrenzten Anzahl an RFID-Tags.<br>
Die eigentlichen Optionen sollten selbsterklärend sein, Tags können dabei auch mehrfach verwendet werden:<br>
<img src="https://user-images.githubusercontent.com/74502558/117550262-ad308b00-b03f-11eb-81ae-f55e224082f3.jpeg" alt="An Modus 1" width="500x">

# RFID `An Modus 2`
In `An Modus 2` dagegen können nur Ladepunkt aktiviert werden, dafür können aber beliebig viele RFID-Tags hinterlegt werden.<br>
Der Infotext sollte alle weiteren Fragen beantworten:<br>
<img src="https://user-images.githubusercontent.com/74502558/117550261-ab66c780-b03f-11eb-9490-c49d2b9cce38.jpeg" alt="An Modus 2" width="500x">

# Ladepunkt automatisch sperren
Damit das Aktivieren eines Ladepunkts auch wirklich vor unbefugten Ladevorgängen schützt, muss noch die Option `Ladepunkt sperren nach Abstecken` in den Einstellungen unter `Einstellungen —> Allgemein` aktiviert werden:<br>
<img src="https://user-images.githubusercontent.com/74502558/117550189-398e7e00-b03f-11eb-96d5-74382e30736c.jpeg" alt="Ladepunkt automatisch sperren" width="500x">