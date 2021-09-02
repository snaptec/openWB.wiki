Ergänzend zu den vorherigen Punkten gibt es auch noch die Anlauferkennung.

# Zweck:
Ein Gerät soll einfach gestartet werden können. Abhängig vom Stromüberschuss soll das Gerät dann loslaufen, wenn genug Strom vorhanden ist. Gleichzeitig muss sichergestellt sein, dass das Gerät aber auch läuft. Z.B. eine Spülmaschine, die morgens vor dem Verlassen des Hauses gestartet wird und spätestens nach Feierabend fertig sein soll.

# Voraussetzung:
Die entscheidende Frage: Wie erkenne ich, ob sich ein Gerät für die Anlauferkennung eignet?

Antwort: Ganz einfach. Das Gerät starten und loslaufen lassen. Dann während es läuft den Stecker ziehen. Zur Sicherheit dann einfach 5-10 Minuten warten. Dann wieder einstecken. Wenn das Gerät ohne weiteres Zutun an derselben Stelle weiterläuft, ist das Gerät geeignet. Muss erst ein Knopf oder ähnliches gedrückt werden, dann nicht.

# Die notwendigen Parameter:
* Anlauferkennung
* Verbrauch im Standby
* Zeit im Standby
* Mindesteinschaltdauer
* Spätestens fertig
* Einschaltschwelle
* Einschaltverzögerung
* Ausschaltschwelle
* Ausschaltverzögerung

# Beispiele:
## Beispiel: Die Spülmaschine klassisch
Die Spülmaschine soll soweit möglich mit PV-Überschuss laufen. Die Daten der Spülmaschine:
* Standby-Verbrauch während man die Maschine programmiert aber noch nicht gestartet hat max. 8W
* Maximale Leistung im Programm 2.200 Watt
* Das Spülprogramm dauert 3 Stunden
* Spätestens um 18 Uhr soll die Maschine fertig sein, damit sie vor dem Abendessen ausgeräumt werden kann

### Parametrisierung:
* Gerät kann schalten: Ja
* **Mindesteinschaltdauer: 210** (3 Stunden Spülprogramm + 30 Minuten Puffer damit nicht zu früh abgeschaltet wird)
* Maximaleinschaltdauer: 1440
* Frühster Start um: 00:00
* Spätester Start um: 00:00
* **Spätestens fertig um: 18:30** (Gewünscht ist 18 Uhr, da ja aber 30 Minuten Puffer in der Mindesteinschaltdauer enthalten sind wird der Puffer auf die gewünschte Uhrzeit aufgeschlagen)
* **Anlauferkennung: Ja**
* **Verbrauch im Standby: 10** (Maschine braucht 8W, bei 10 ist sie gestartet)
* **Zeit im Standby: 5** (Nach 5 Sekunden Programm losgelaufen soll sie ausgehen)
* Bei Autoladen ausschalten: Nein
* **Einschaltschwelle: 2200**
* **Einschaltverzögerung: 10** (10 Minuten um sicherzugehen, dass es nicht nur eine einzige kleine Wolkenlücke war)
* **Ausschaltschwelle: 2190** (Siehe "Besonderheit Ausschaltparameter" weiter unten)
* **Ausschaltverzögerung: 0** (Siehe "Besonderheit Ausschaltparameter" weiter unten)
* Temperatursensoren: 0
* In Hausverbrauch einrechnen: Ja (Gehört für mich klassisch zu Haushalt)
* Separate Leistungsmessung für das Gerät: Nein (Der verwendete Shelly Plug S liefert die Werte selbst)

### Verhalten:
* Maschine wird gestartet. openWB erkennt daran, dass 5 Sekunden mehr als 10 Watt bezogen wurde, dass sie gestartet wurde
* Wenn gerade mehr als 2200W vorhanden sind, läuft sie direkt los
* Wenn gerade weniger als 2.200W vorhanden sind, geht die Maschinen aus und wartet
* Sobald nun für 10 Minuten mind. 2200W Einspeisung vorliegen startet die Maschine und läuft für 3,5h, egal was sonst passiert. Danach geht die Maschine aus
* Ist die Maschine um 15 Uhr (18:30 Uhr - 3,5h) noch nicht losgelaufen startet die Maschine und läuft für 3,5h, egal was sonst passiert. Danach geht die Maschine auf PV-Steuerung und läuft nur weiter, wenn die Einschaltschwelle überschritten wird.

## Beispiel: Die Spülmaschine extended
Grundsätzlich gilt das Beispiel von "Spülmaschine klassisch" weiter. Es ist nur eine Änderung gewünscht. Wenn die Maschine einmal gelaufen ist, soll noch ein zweiter Start (dann ohne Anlauferkennung) möglich sein, z.B. wenn man abends Besuch hat.

### Parametrisierung:
Hierfür müssen nur 2 Parameter verändert werden:

* **Spätestens fertig um: 23:59** (Um 0 Uhr geht ja der neue Tag los mit neuer Anlauferkennung, solange soll die Maschine aber an bleiben)
* **Mindesteinschaltdauer: 539** (Maschine muss ja wie wir im Beispiel davor gelernt haben spätestens um 15 Uhr loslaufen. 23:59 Uhr - 15:00 Uhr = 539 Minuten)


### Verhalten:
Das Verhalten ist analog dem aus dem Beispiel "Spülmaschine klassisch). Einziger Unterschied: Die Steckdose schält erst nach rund 9 Stunden ab und ermöglicht so einen zweiten Lauf ohne manuellen Eingriff.

# Besonderheit Ausschaltparameter
Wenn die Maschine gleich morgens gestartet wird bevor die Sonne scheint sind die Ausschaltparameter egal. Wenn man aber später am Tag die Maschine startet, ist es das nicht.

Ursache: Die Einschaltschwelle aktiviert das Gerät, sobald die Einspeisung vorhanden ist, egal ob das Gerät gestartet wurde. Wenn nun weniger Sonne scheint, bleibt das Gerät aber aktiv, bis die Ausschaltschwelle erreicht wird.

Lösung: Ausschaltverzögerung 0 Sekunden und eine Ausschaltschwelle minimal niedriger wie die Einschaltschwelle sorgt dafür, dass die Maschine von "An" auf "Anlauferkennung" geht, wenn weniger Sonne da ist und die Maschine noch nicht gestartet wurde. Sobald die Maschine läuft, ist die Ausschaltschwelle dann eh egal dank der Mindestlaufzeit.