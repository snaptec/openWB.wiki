Eine openWB-Installation kann manuell oder von einem externen System gesichert werden.<br>
Die manuelle Sicherung kann in der Weboberfläche unter "Einstellungen" - "System" - "Backup erstellen" veranlasst werden.<br>
Durch Aufruf des Menüpunkts sammelt die openWB alle relevanten Einstellungen sowie historische Logging-Daten und erstellt eine Sicherungsdatei.<br>
Diese Sicherungsdatei kann lokal auf dem aufrufenden System gespeichert werden.

Diese Sicherungsfunktionalität kann auch von einem externen System aufgerufen werden.<br>
Dies geschieht per http-Aufruf dieses Links (zB in einem Browser): `http://<IP-Adresse der openWB>/openWB/web/settings/backup.php`<br>
Zum Beispiel: `http://192.168.10.123/openWB/web/settings/backup.php`<br>

### Automatische Sicherung mit Hilfe eines Synology NAS
Wenn man ein Synology NAS im Einsatz hat, kann diese Sicherung auch automatisiert werden.
Dies geschieht mit Hilfe einer "geplanten Aufgabe" im "Aufgabenplaner". [Dokumentation Synology](https://kb.synology.com/de-de/DSM/help/DSM/AdminCenter/system_taskscheduler?version=7)

Hier hinterlegt man ein benutzerdefiniertes Skript:

`#!/bin/bash`<br>
`WALLBOXBASEURL=http://123.123.123.123`<br>
`OUTPUTDIR=/volume1/backup/Smarthome/openWB_Wallbox`<br>
<br>
`curl -sS -o /dev/null $WALLBOXBASEURL/openWB/web/settings/backup.php`<br>
`if [ $? -eq 0 ]`<br>
`then`<br>
  `curl -sS -o $OUTPUTDIR/openWB_backup_$(date +%Y-%m-%d_%H-%M-%S).tar.gz $WALLBOXBASEURL/openWB/web/backup/backup.tar.gz`<br>
`ls "$OUTPUTDIR"/openWB_backup_* | head -n -10 | xargs -d '\n' rm`<br>
`else`<br>
  `echo "Failed to create backup"`<br>
`fi`<br>

Folgende Parameter müssen individuell angepasst werden:<br>
`WALLBOXBASEURL=http://123.123.123.123` - hier muss die individuelle IP-Adresse der openWB eingetragen werden<br>
OUTPUTDIR=/volume1/backup/Smarthome/openWB_Wallbox` - hier muss der individuelle Speicherpfad zum Sicherungsverzeichnis angegeben werden<br>

Dieses Skript erstellt eine Sicherungsdatei und legt diese auf dem hinterlegten Speicherpfad ab. Außerdem wird geprüft wie viele Sicherungsdateien im Speicherpfad bereits gespeichert sind. Wenn mehr als 10 Sicherungsdateien vorhanden sind, werden die ältesten Sicherungsdateien gelöscht bis nur noch 10 Sicherungsdateien vorhanden sind.

### Hinweis:
Solange weniger als 10 Sicherungsdateien im Speicherpfad existieren, erzeugt das Skript einen Fehler. Einfach abwarten bis mindestens 10 Sicherungsdateien im Speicherpfad existieren.