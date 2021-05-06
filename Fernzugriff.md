# Allgemeines
Grundsätzlich kann nur aus dem lokalen Heimnetz auf die Weboberfläche der OpenWB zugegriffen werden.
Es gibt aber mehrere Möglichkeiten, um auch von unterwegs per Fernzugriff auf die OpenWB zugreifen zu können. Die einfachste ist die [OpenWB-Cloud](https://github.com/snaptec/openWB/wiki/Fernzugriff#openwb-cloud), diese kann mit nur wenigen Klicks eingerichtet werden.

# Portfreigabe
Diese Möglichkeit sollte unter keinen Umständen in Verbindung mit OpenWB verwendet werden! Sicherheit lag bei der gewachsenen Struktur von openWB 1.9.xxx nicht unbedingt im Fokus, in Kombination mit der quelloffenen Software lassen sich schnell ein paar Schlupflöcher finden. Deswegen bitte auf eine der folgenden Möglichkeiten zurückgreifen, bis die Sicherheit durch Version 2.x verbessert wurde.

# VPN
Eine weitere Möglichkeit ist die Einrichtung eines VPN-Tunnels vom mobilen Gerät ins Heimnetz. Dadurch ist ein sicherer Zugriff auf alle Geräte im lokalen Heimnetz möglich, natürlich auch auf die openWB.

# OpenWB-Cloud
Dieser Weg ist für die meisten Anwendungsfälle der wahrscheinlich sinnvollste. Hierbei kann nach einer kurzen  und einfachen Einrichtung über [web.openwb.de](https://web.openwb.de) auf die Wallbox zugegriffen werden. Das geht allerdings nur lesend, eine Veränderung von Einstellungen ist also nicht möglich. 

### 1. Website der openWB unter `IPderWallbox/openWB` öffnen (geht natürlich nur im Heimnetz)

### 2. In den Einstellungen zu `Einstellungen —> openWB Cloud` navigieren
<img src="https://user-images.githubusercontent.com/74502558/117347849-d4edea80-aea9-11eb-9db0-48723fca8488.jpeg" alt="2. Schritt" width="500x">

### 3. Jetzt entweder oben (blau) einen schon bestehenden OpenWB-Cloud Account mit der Wallbox verknüpfen oder unten (rot) mit Email und Benutzername einen neuen Account anlegen.
<img src="https://user-images.githubusercontent.com/74502558/117348322-5c3b5e00-aeaa-11eb-9754-72b8e30fb051.jpeg" alt="3. Schritt" width="500x">

### 4. Erneut zu dieser Seite navigieren, jetzt werden hier die Zugangsdaten (Benutzername und Passwort) angezeigt, mit denen man sich auf ‪web.openwb.de‬ anmelden kann.
<img src="https://user-images.githubusercontent.com/74502558/117348328-5e052180-aeaa-11eb-84b9-635eaa5a3467.jpeg" alt="4. Schritt" width="500x">

### 5.‪ [web.openwb.de](https://web.openwb.de)‬ aufrufen und den Benutzernamen und das Passwort eingeben.
<img src="https://user-images.githubusercontent.com/74502558/117348832-fef3dc80-aeaa-11eb-8711-b6229762b1e6.jpeg" alt="5. Schritt" width="500x">

### 6. Die OpenWB-Cloud ist jetzt eingerichtete. Auch diese Seite lässt sich analog zum [hier Beschriebenen](https://github.com/snaptec/openWB/wiki/openWB-%22App%22) mit einer Homebildschirm-Verknüpfung wie eine App verwenden, die dann aber auch außerhalb des eigenen Heimnetzes funktioniert.