Der einfachste Anwendungsfall nach der reinen Anzeige ist die Nutzung des Überschusses der PV-Anlage. Die Konfiguration hierbei ist auch sehr ähnlich dem Lademodus PV.

# Zweck:
Nutzung des PV-Überschuss mit weiteren Geräten im Haus.

# Die notwendigen Parameter:
* Gerät kann schalten
* Einschaltschwelle
* Einschaltverzögerung
* Ausschaltschwelle
* Ausschaltverzögerung
* Sinnvoll anwendbar ist noch: Bei Autoladen ausschalten

# Beispiele:
## Beispiel: Entfeuchter
Im Keller soll ein kleiner Entfeuchter immer dann laufen, wenn er auf Überschuss laufen kann, um einen Wasserschaden zu trocknen. Wenn nicht täglich getrocknet wird, ist das aber nicht schlimm. Der Entfeuchter benötigt maximal 200W.

### Parametrisierung:
* Gerät kann schalten: Ja
* Mindesteinschaltdauer: 0
* Maximaleinschaltdauer: 1440
* Frühster Start um: 00:00
* Spätester Start um: 00:00
* Spätestens fertig um: 00:00
* Anlauferkennung: Nein
* Bei Autoladen ausschalten: Nein (Ich möchte, dass es auch trocknet, wenn das Auto lädt. 200W mehr oder weniger beim Auto sind mir egal)
* Einschaltschwelle: 200
* Einschaltverzögerung: 1 (1 Minute um ständiges an / und ausschalten in der Grenzregion zu verhindern)
* Ausschaltschwelle: 0
* Ausschaltverzögerung: 0 (Ich möchte nie Netzbezug für dieses Gerät)
* Temperatursensoren: 0
* In Hausverbrauch einrechnen: Nein (Sonderbedarf, den ich nicht im Haus eingerechnet haben möchte)
* Separate Leistungsmessung für das Gerät: Nein (Der verwendete Shelly Plug S liefert die Werte selbst)

### Verhalten:
Den ganzen Tag schält das Gerät ein, sobald mindestens 1 Minute >= 200W Einspeisung vorhanden ist. Sobald auch nur 1W bezogen wird, schält das Gerät wieder ab. Dies kann sich beliebig oft wiederholen.