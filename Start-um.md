Ergänzend zu den vorherigen Punkten gibt es auch noch die Parameter "Frühester Start um" und "Spätester Start um". Hierbei kann "Frühester Start um" und "Spätester Start um" jeweils alleine oder auch zusammen angewandt werden.

# Zweck:
Ein Gerät soll nicht zu früh am Tag laufen und/oder nicht zu spät am Tag loslaufen.

# Die notwendigen Parameter:
* Frühester Start um
* Spätester Start um

# Beispiele:
## Beispiel: Die Monoblock-Klima im Schlafzimmer
Im Schlafzimmer soll eine Monoblock-Klimaanlage (Verbrauch max. 1000W) immer vor dem Schlafengehen laufen, damit die Temperatur bei Einschlafen angenehmer ist. Dies aber nur bei PV-Überschuss (An heißen Tagen hat es ja zum Glück auch meistens Sonne).

### Parametrisierung:
* Gerät kann schalten: Ja
* Mindesteinschaltdauer: 10 (Damit nicht ständig an- und ausgeschaltet wird, läuft sie mindestens 10 Minuten pro Anschalten)
* Maximaleinschaltdauer: 1440
* **Frühster Start um: 16:00** (Früher ist nicht gewünscht, da das noch zu weit vor dem ins BEtt gehen liegt und sich wieder aufheizen würde)
* **Spätester Start um: 20:00** (Nach 20 Uhr muss die Klima dann auch nicht mehr anlaufen, das lohnt isch nicht mehr, da gehen die Kinder dann eh bald ins Bett)
* Spätestens fertig um: 00:00
* Anlauferkennung: Nein
* Bei Autoladen ausschalten: Ja (1 kW ist doch recht viel um es dem Auto vorzuenthalten)
* Einschaltschwelle: 1000
* Einschaltverzögerung: 5 (5 Minute um ständiges An / und Ausschalten in der Grenzregion zu verhindern)
* Ausschaltschwelle: 0
* Ausschaltverzögerung: 0 (Ich möchte nie Netzbezug für dieses Gerät, zu kurzes Einschalten verhindert ja bereits die Mindesteinschaltdauer)
* Temperatursensoren: 0
* In Hausverbrauch einrechnen: Nein (Sonderbedarf, den ich nicht im Haus eingerechnet haben möchte)
* Separate Leistungsmessung für das Gerät: Nein (Der verwendete Shelly Plug S liefert die Werte selbst)

### Verhalten:
* Ab 16 Uhr, davor kein Einschalte.
* Sobald mindestens 10 Minuten 1000W Überschuss vorhanden ist, läuft das Gerät los. Es läuft ab diesem Zeitpunkt mindestens 10 Minuten am Stück. 
* Nach den 10 Minuten bleibt das Gerät an, wenn kein Strombezug stattfindet. Wird Strom bezogen geht das Gerät aus und wartet auf das nächste Mal 1000W Überschuss.
* 20 Uhr: Wenn das Gerät an ist, bleibt es an, bis das erste Mal Strombezug stattfindet. Wenn um 20 Uhr das Gerät aus ist, bleibt es für de restlichen Tag aus.