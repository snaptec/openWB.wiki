# Was ist ein Shelly?
[Shelly](https://shelly.cloud/) ist ein Hersteller von verschiedensten Wlan-Zwischensteckern. Neben den typischen Zwischensteckern gibt es auch Modelle die direkt, also ohne Stecker, verkabelt werden. Es gibt einphasige und dreiphasige Modelle sowie Modelle mit und ohne Leistungsmessung. <br>
Im folgenden soll erklärt werden, wie ein solcher Shelly mit Leistungsmessung in openWB als PV-Modul konfiguriert werden kann, z.B. um eine Klein-PV oder auch nur ein Balkonmodul einbinden und visualisieren zu können.<br>
Getestet wurde die Anleitung mit dem einphasigen [Shelly Plug S](https://shelly.cloud/products/shelly-plug-s-smart-home-automation-device/) und ebenfalls einphasigen [Shelly 1PM](https://shelly.cloud/products/shelly-1pm-smart-home-automation-relay/) sowie mit dem dreiphasigen [Shelly 3EM](https://shelly.cloud/products/shelly-3em-smart-home-automation-energy-meter/).

# Hinweis:
Zur Zeit erfolgt noch keine Summenbildung des Tages-, Monats- und Jahreswerts. Dies wird eventuell später analog den Verbrauchern unter SmartHome 2.0 nachgepflegt.

# Anleitung:
### 1. unter `Einstellungen —> Modulkonfiguration —> PV` das `PV-Modul 1` oder das `PV-Modul 2` auswählen
### 2. unter `PV-Modul` aus der Liste `Json` (bei PV-Modul 1) oder `Json Abfrage` (bei PV-Modul 2) auswählen
### 3. bei `WR Url` `http://dieIPdeinesShelly/status` eintragen
Ist die Abfrage des Shelly mittels Passwort geschützt, die Notation `http://user:passwort@dieIPdeinesShelly/status` verwenden.
### 4. `Json Abfrage für Watt` je nach verwendetem Shelly eintragen
Bei **Shelly 1PM**, **Shelly Plug S** und **Shelly 2.5** auf dem **1. Kanal**: `.meters[0].power`<br>
Bei **Shelly 2.5** auf dem **2. Kanal**: `.meters[1].power`<br>
Bei **Shelly 3EM**: `.emeters[0].power+.emeters[1].power+.emeters[2].power`
### 5. bei `Json Abfrage für Wh` nichts eintragen bzw. alles entfernen
Das ganze Formular sollte je nach verwendetem Shelly jetzt wie folgt aussehen:<br>
Bei **Shelly 1PM** und **Shelly Plug S**:<br>
<img src="https://user-images.githubusercontent.com/74502558/117543257-45b51400-b01c-11eb-85c7-048ddfa0448f.png" alt="Formular_1" width="500x"><br>
Bei **Shelly 3EM**:<br>
<img src="https://user-images.githubusercontent.com/74502558/121820656-58aeaa00-cc94-11eb-9c10-2df4062b77a6.png" alt="Formular_2" width="500x"><br>


### 6. unten auf `Speichern` drücken
OpenWB ist jetzt fertig eingerichtet und verwendet die Leistungsmessung vom Shelly als PV-Modul.