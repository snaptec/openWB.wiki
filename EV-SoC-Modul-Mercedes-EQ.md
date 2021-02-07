First Beta of a Mercedes EQ SoC Module using the API at https://developer.mercedes-benz.com/products/electric_vehicle_status.
As every User has to create his own account at developer.mercedes-benz.com (BYOCAR= Bring your own Car), configuration has some traps. Find the step-by-step documentation here.
## Requirements:

* Mercedes Me Account
* FIN (VIN) of own Car
* Make sure that your car has "Schnittstelle Drittanbieter: Fahrzeugdaten" active. Go to Mercedes Me App/Garage/Diensteverwaltung/Komfort.

## Find your FIN
Either use the MercedesMe App and open Menu, click your Car to get to "Garage" / "Fahrzeuginformationen". There you find the FIN
or you login to [MercedesMe](https://www.mercedes-benz.de/passengercars/mercedes-benz-cars/mercedes-me.html) and go to "Meine Fahrzeuge" / "Fahrzeug verwalten". Choose Tab "Fahrzeugdaten" There you find "FahrzeugIdentifizierungsnummer" (FIN).

## Steps to get a API Access:
1. Go to the [Mercedes Developer Site](https://developer.mercedes-benz.com/products/electric_vehicle_status)

    ![](https://user-images.githubusercontent.com/76627235/103206242-afe5db80-48fb-11eb-9ad6-601730c68c52.png)

2. Login (upper right corner) using your MercedesMe Credentials

    ![](https://user-images.githubusercontent.com/76627235/103206314-e02d7a00-48fb-11eb-83f5-e230a3032d81.png)

3. Get Access to The API

    ![](https://user-images.githubusercontent.com/76627235/103206414-1834bd00-48fc-11eb-9e30-1954c9805fa0.png)

4. Choose Purchase Model "Get for free"

    ![](https://user-images.githubusercontent.com/76627235/103206475-3b5f6c80-48fc-11eb-9f85-1b559a6eb23c.png)

5. Choose Package "BYOCAR"

    ![](https://user-images.githubusercontent.com/76627235/103206521-621da300-48fc-11eb-9de3-35ae3e86cbc3.png)

6. Create an App (this looks different, as I still have Apps in MercedesMe)

    ![](https://user-images.githubusercontent.com/76627235/103206605-84afbc00-48fc-11eb-9353-4645b18156b0.png)

7. Fill Application Name and Business Purpose and choose "Create" button

    ![](https://user-images.githubusercontent.com/76627235/103209400-55507d80-4903-11eb-8147-da3c5942e9d5.png)

8. after Confirm you will see your new Application (OPENWBSOC)

    ![](https://user-images.githubusercontent.com/76627235/103206957-6ac2a900-48fd-11eb-96d9-48341dad6397.png)

9. Subscribe an use "View in Console"

    ![](https://user-images.githubusercontent.com/76627235/103207012-8b8afe80-48fd-11eb-88e7-71f3b447b914.png)

10. Change Redirect URLs

    You will get an "App ID", "Client ID" and "Client Secret". You'll have to fill in the Value(s) for rediect URL(s).
The redirect URL must contain the IP Address (marked as IPopenWB) in the picture. You can also add additional Redirect URLs for example with a hostname (place the hostname of your openWB instead of hostname) as you see in the second line.
To use the SoC Api also for the second LP, use a Redirect URL (like in line 3) with the matching callback function (callback_lp2.php)
_**It also exists a universally usable Callback URL (callback_lp.php) that works for LP1 and LP2. **_
Make sure you use same protocol as used by the openWB (here http://).
Note the Values in "Client ID" and "Client Secret". You will need these and the according Redirect URL in the openWB LP Configuration

    ![](https://user-images.githubusercontent.com/76627235/103207884-b9714280-48ff-11eb-858e-8f19246b8ffb.png)

11. Configure openWB LP (Ladepunkt)

    Got to Einstellungen/Modulkonfiguration/Ladepunkte

    ![](https://user-images.githubusercontent.com/76627235/103208153-3d2b2f00-4900-11eb-9fdb-1617bbbdb575.png)

12. Choose Mercedes EQ (BETA!!!) from the List

    ![](https://user-images.githubusercontent.com/76627235/103208287-89766f00-4900-11eb-98e3-a3ac322e8b9a.png)

13. Fill the values "Client ID", "Client Secret", "Fahrzeug Ident", "Callback" with the matching Values from Step 10

    ![](https://user-images.githubusercontent.com/76627235/103208579-4a94e900-4901-11eb-858d-b8c3dd5d08a4.png)

14. Save the Values

    Go tot the Bottom of the page and press "Speichern" Button

    ![](https://user-images.githubusercontent.com/76627235/103208648-7c0db480-4901-11eb-995f-182514d0525a.png)

15. Go back to the Ladepunkt and press the "HIER bei Mercedes Me anmelden" link.

    This will open an new Window, reach out to the Mercedes API (if Asked, log in with your Mercedes Me ID)and save the needed Access token inside the openWB Config.

    ![](https://user-images.githubusercontent.com/76627235/103208775-cd1da880-4901-11eb-93b2-51bb85aa565a.png)

    You can close that empty window.

Finally your configuration is done.