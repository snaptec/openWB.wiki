Ergänzend zur Nutzung des Überschusses der PV-Anlage gibt es auch noch die Einschaltdauer. Hierbei kann Mindesteinschaltdauer und Maximaleinschaltdauer jeweils alleine oder auch zusammen angewandt werden.

# Zweck:
Geräte sollen maximal eine bestimmte Zeit und/oder mindestens eine bestimmte Zeit laufen

# Die notwendigen Parameter:
Mindesteinschaltdauer:
* Mindesteinschaltdauer
* Spätestens fertig um

Maximaleinschaltdauer:
* Maximaleinschaltdauer

# Beispiele:
## Beispiel: Entfeuchter extended
Im Keller soll ein kleiner Entfeuchter immer dann laufen, wenn er auf Überschuss laufen kann, um einen Wasserschaden zu trocknen. Der Entfeuchter benötigt maximal 200W.
Ergänzend soll der Trockner jeden Tag mindestens 3 Stunden laufen. Mehr als 5 Stunden macht aus Erfahrung keinen Sinn, da dann die Luft zu trocken ist zu trocknen. Da es sonst zu laut ist, soll er nur bis 20 Uhr laufen, da dann die Kinder im Bett sind.

### Parametrisierung:
* Gerät kann schalten: Ja
* **Mindesteinschaltdauer: 180**
* **Maximaleinschaltdauer: 300**
* Frühster Start um: 00:00
* Spätester Start um: 00:00
* **Spätestens fertig um: 20:00**
* Anlauferkennung: Nein
* Bei Autoladen ausschalten: Nein (Ich möchte, dass es auch trocknet, wenn das Auto lädt. 200W mehr oder weniger beim Auto sind mir egal)
* Einschaltschwelle: 200
* Einschaltverzögerung: 1 (1 Minute um ständiges An / und Ausschalten in der Grenzregion zu verhindern)
* Ausschaltschwelle: 0
* Ausschaltverzögerung: 0 (Ich möchte nie Netzbezug für dieses Gerät)
* Temperatursensoren: 0
* In Hausverbrauch einrechnen: Nein (Sonderbedarf, den ich nicht im Haus eingerechnet haben möchte)
* Separate Leistungsmessung für das Gerät: Nein (Der verwendete Shelly Plug S liefert die Werte selbst)

### Verhalten:
* Sobald mindestens 1 Minute 200W Überschuss vorhanden ist, läuft das Gerät los. Es läuft ab diesem Zeitpunkt mindestens 3 Stunden am Stück. 
* Wenn nach 3 Stunden kein Bezug vorhanden ist, läuft der Entfeuchter weiter. Spätestens nach 5 Stunden Laufzeit schaltet das Gerät ab.
* Sollte um 17 Uhr (20 Uhr - 3 Stunden) das Gerät noch gar nicht gelaufen sein, wird es angeschaltet und läuft bis 20 Uhr.