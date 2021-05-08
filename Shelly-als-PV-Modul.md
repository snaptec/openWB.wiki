# Was ist ein Shelly?
[Shelly](https://shelly.cloud/) ist ein Hersteller von verschiedensten Wlan-Zwischensteckern. Neben den typischen Zwischensteckern gibt es auch Modelle die direkt, also ohne Stecker, verkabelt werden. Es gibt einphasige und dreiphasige Modelle sowie Modelle mit und ohne Leistungsmessung. <br>
Im folgenden soll erklärt werden, wie ein solcher Shelly mit Leistungsmessung in openWB als PV-Modul konfiguriert werden kann, z.B. um eine Klein-PV oder auch nur ein Balkonmodul einbinden und visualisieren zu können.
Getestet wurde die folgende Anleitung mit dem einphasigen [Shelly Plug S](https://shelly.cloud/products/shelly-plug-s-smart-home-automation-device/) und dem ebenfalls einphasigen [Shelly 1PM](https://shelly.cloud/products/shelly-1pm-smart-home-automation-relay/).

# Anleitung:
### 1. unter `Einstellungen —> Modulkonfiguration —> PV` das `PV-Modul 1` oder das `PV-Modul 2` auswählen
### 2. unter `PV-Modul` aus der Liste `Json` (bei PV-Modul 1) oder `Json Abfrage` (bei PV-Modul 2) auswählen
### 3. bei `WR Url` `http://dieIPdeinesShelly/status` eintragen
### 4. bei `Json Abfrage für Watt` `.meters[0].power` eintragen
### 5. bei `Json Abfrage für Wh` nichts eintragen bzw. alles entfernen
Das ganze Formular sollte jetzt wie folgt aussehen:<br>
<img src="https://user-images.githubusercontent.com/74502558/117540319-0b914580-b00f-11eb-970e-23d65487c712.png" alt="Formular" width="500x">

### 6. unten auf `Speichern` drücken
openWB ist jetzt fertig eingerichtet und verwendet die Leistungsmessung vom Shelly als PV-Modul.