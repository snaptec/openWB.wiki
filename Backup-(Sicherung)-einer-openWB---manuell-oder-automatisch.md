Eine openWB-Installation kann manuell oder automatisch von einem externen System gesichert werden.<br>

## Manuelle Sicherung
Die manuelle Sicherung kann in der openWB-Weboberfläche unter "Einstellungen" - "System" - "Backup erstellen" - "Backup" gestartet werden.<br>
Durch Aufruf des Menüpunkts sammelt die openWB alle relevanten Einstellungen sowie historische Logging-Daten und erstellt eine Sicherungsdatei.<br>
Diese Sicherungsdatei kann lokal auf dem aufrufenden System gespeichert werden.

## Starten einer Sicherung von einem externen System
Diese Sicherungsfunktionalität kann auch von einem externen System aufgerufen werden.<br>
Dies geschieht per http-Aufruf dieses Links (zB in einem Browser):<br>
`http://<IP-Adresse der openWB>/openWB/web/settings/backup.php` bzw. `http://<Hostname der openWB>/openWB/web/settings/backup.php`<br>
Zum Beispiel: `http://192.168.10.123/openWB/web/settings/backup.php` bzw. `http://openwb.fritz.box/openWB/web/settings/backup.php`<br>

## Automatische Sicherung mit Hilfe eines Synology NAS
Wenn man ein Synology NAS im gleichen Netzwerk verwendet, kann die Sicherung einer openWB auch automatisiert werden.<br>
Dies geschieht mit Hilfe einer "geplanten Aufgabe" im "Aufgabenplaner": [Dokumentation Synology](https://kb.synology.com/de-de/DSM/help/DSM/AdminCenter/system_taskscheduler?version=7)

Hier hinterlegt man ein benutzerdefiniertes Script:

#!/bin/bash<br>
WALLBOXBASEURL=http://192.168.10.123<br>
WALLBOXFILE='/openWB/web/backup/backup.tar.gz'<br>
OUTPUTDIR=/volume1/backup/openWB_Wallbox/<br>
OUTPUTFILE=${OUTPUTDIR}openWB_backup_$(date +%Y-%m-%d_%H-%M-%S).tar.gz<br>
<br>
USERNAME=''<br>
PASSWORD=''<br>
<br>
logging() {<br>
        timestamp=`date +"%Y-%m-%d %H:%M:%S"`<br>
        echo "$timestamp: $1 "<br>
}<br>
<br>
<br>
logging "========= Starte openWB Backup ==================="<br>
if [ -z ${USERNAME} ]<br>
then<br>
        curl -sS -o /dev/null $WALLBOXBASEURL/openWB/web/settings/backup.php<br>
        ret=$?<br>
else<br>
        if [ -z ${PASSWORD} ]<br>
        then<br>
                logging "ERROR: Es wurde ein Benutzer aber kein Passwort angegeben: Kein Backup möglich!"<br>
                exit<br>
        fi<br>
        curl -sS -o /dev/null -u ${USERNAME}:${PASSWORD} $WALLBOXBASEURL/openWB/web/settings/backup.php<br>
        ret=$?<br>
fi<br>
if [ ${ret} -eq 0 ]<br>
then<br>
        logging "Download openWB Backupdatei ${OUTPUTFILE}"<br>
        curl -sS -o "${OUTPUTFILE}" ${WALLBOXBASEURL}${WALLBOXFILE}<br>
        logging "Bereinigung alte openWB Backupdateien"<br>
        ls "${OUTPUTDIR}"/openWB_backup_* | head -n -10 | xargs -d '\n' rm<br>
else<br>
        logging "Fehler beim Erzeugen des openWB Backups"<br>
fi<br>
logging "========= openWB Backup beendet ==================="<br>
<br>
<br>
<br>
### Folgende Parameter müssen individuell angepasst werden:<br>
`WALLBOXBASEURL=http://192.168.10.123`: Hier muss die individuelle IP-Adresse oder Hostname der openWB eingetragen werden<br><br>
`OUTPUTDIR=/volume1/backup/Smarthome/openWB_Wallbox/`: Hier muss der individuelle Speicherpfad zum Sicherungsverzeichnis auf dem NAS angegeben werden. Wichtig ist letzte / am Ende! Der Speicherpfad sollte keine Leerzeichen enthalten.<br><br>
Wenn Leerzeichen im Speicherpfad enthalten sind, muss der Speicherpfad anders angegeben werden. Hierbei müssen die Leerzeichen mit einem vorangestellten Backslash-Zeichen \ "entwertet" werden.<br>
Ein Speicherpfad `/volume1/backup/open WB/` wird dann zu `/volume1/backup/open\ WB/`<br><br>
`USERNAME=''`: Wenn in der openWB ein Zugriff per Benutzer und Passwort eingerichtet wurde, muss hier der entsprechende Benutzer eingetragen werden.<br><br>
`PASSWORD=''`: Wenn in der openWB ein Zugriff per Benutzer und Passwort eingerichtet wurde, muss hier das entsprechende Passwort eingetragen werden.<br>
<br>

Dieses Script erstellt eine Sicherungsdatei und legt diese auf dem hinterlegten Speicherpfad ab. Außerdem wird geprüft wie viele Sicherungsdateien im Speicherpfad bereits gespeichert sind. Wenn mehr als 10 Sicherungsdateien vorhanden sind, werden die ältesten Sicherungsdateien gelöscht bis nur noch 10 Sicherungsdateien vorhanden sind.

### Hinweise:<br>
1. Solange weniger als 10 Sicherungsdateien im Speicherpfad existieren, erzeugt das Script einen Fehler "`rm: missing operand`".<br>Einfach abwarten bis mindestens 10 Sicherungsdateien im Speicherpfad existieren. :-)<br>
2. Außerdem muss der hinterlegte Benutzer in der geplanten Aufgabe auch Schreibberechtigungen für den Speicherpfad besitzen.<br>
3. Für die Fehleranalyse ist es hilfreich im Aufgabenplaner die Skriptausgabe zu aktivieren (s. oben verlinkte Synology-Dokumentation).<br>
4. Dieses Script kann auch auf anderen Linux-Betriebssystemen verwendet werden, hierzu sind ggf. umgebungsspezifische Anpassungen notwendig.<br>

## Automatische Sicherung mit einem Windows-Betriebssystem
Wenn man auf einem Windows-Betriebssystem eine automatische Sicherung einrichten möchte, kann man dies zB über ein PowerShell-Script realisieren.<br>
Ein PowerShell-Script kann zB über die Aufgabenplanung auf einem Windows-Betriebssystem automatisch gestartet werden.<br>
Im Reiter Bedingungen noch den Haken bei 'Beenden, wenn Computer in Akkubetrieb wechselt' entfernen und dafür in 'Einstellungen' den Haken bei 'Aufgabe so schnell wie möglich nach einem verpassten Start ausführen' setzen - dann wird das Script auch durchgeführt wenn zum Zeitpunkt des geplanten Backups der Windows-Rechner nicht läuft.

Hier findet sich ein PowerShell Script welches heruntergeladen und in einem beliebigen Ordner als Get-OpenWBBackup.ps1 gespeichert wird: https://openwb.de/forum/viewtopic.php?p=35525#p35525<br>
Beim ersten Aufruf fragt das Script nach der IP Adresse der openWB und erstellt automatisch den geplanten Task im Windows Taskplaner um eine automatische Sicherung alle 30 Tage durchzuführen. Der Rechner muss hierzu nicht laufen, ein verpasstes Backup wird nachgeholt sobald der Rechner wieder eingeschaltet wurde

Eine sofortige Sicherung startet das Script mit dem Parameter -RunOnce. Weitere Optionen finden sich mit `Get-Help Get-OpenWbBackup`

Alternativ kann auch die Basisversion des Scripts verwendet werden, hierzu dieser Anleitung weiter folgen:

In unserem Beispiel wird das PowerShell-Script mit dem Namen "Get-OpenWBBackup.ps1" lokal auf dem aufrufenden Windows-Rechner abgespeichert.

Ausgeführt wird "powershell.exe" mit diesen Parametern: 
"-ExecutionPolicy Bypass <Lokaler Speicherort des PowerShell-Scripts>\Get-OpenWBBackup.ps1"

`# Environmental parameters`<br>
`$OpenWBIP = '192.168.178.51'`<br>
`$LocalBackupFolder = "$Env:UserProfile" + '\Documents\'`<br>
<br>
`# Generate backup file name, change optional`<br>
`$LocalBackupFileName = ("OpenWB-backup-" + (get-date -format u) + ".tar.gz").Replace(":","-")`<br>
`$LocalBackupPath = $LocalBackupFolder + $LocalBackupFileName`<br>
<br>
`# Path definitions, no need to change them unless openWB changes location of those files`<br>
`$OpenWBBackupPath = '/openWB/web/tools/backup.php'`<br>
`$URIToCall = "http://" + $OpenWBIP + $OpenWBBackupPath`<br>
<br>
`$Result = Invoke-WebRequest -uri $URIToCall #create backup`<br>
<br>
`if ($Result.StatusCode -eq '200') # New backup created?`<br>
`{`<br>
    `try {`<br>
        `#$OpenWBBackupDownloadPath = '/openWB/web/backup/backup.tar.gz'` <br>
`# We could also use $Result.Links.href to dynamically fetch location if we wanted to. Does require extra handling if more than one link is provided`<br>
        `if ($Result.Links.Count -gt 1)`<br>
        `{throw "More than one link found in response, cannot proceed."}`<br>
        `$OpenWBBackupDownloadPath = $Result.Links.href`<br>
        `$BackupURI = "http://" + $OpenWBIP + $OpenWBBackupDownloadPath`<br>
        `Invoke-WebRequest -Uri $BackupURI -OutFile $LocalBackupPath # Download backup and store locally`<br>
        `Write-Host "Created backup at $LocalBackupPath" # we're done here`<br>
    `}  `<br>
    `catch `<br>
    `{`<br>
        `Write-Host "Backup created but couldn't be downloaded." `<br>
    `}`<br>
`}`<br>
`else `<br>
`{`<br>
    `Write-Host 'Unexpected return code when asking for backup:' ($Result.StatusCode) ($Result.StatusDescription)   `<br>
`}`<br>
<br>
***
