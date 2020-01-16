# A projekt alapjai
A projekttel egy okosotthon rendszer létrehozása a cél, ami automatizálva,
illetve telefonos vagy számítógépes felületről a lakásban található
eszközök vezérlését teszi lehetővé.
## A rendszer funkciói
* Hő- és páaratartalom mérése és tárolása
* Mozgásérzékelés riasztással
* Webes felületről történő világításvezérlés
* Fűtésvezérlés a hőérzékeléssel
* ~~Alkonyatvezérlés~~

## Használt szoftverek, szoftverkönyvtárak
* Python 3
* Flask
* Jinja2
* CircuitPython
* MariaDB _(használható helyette MySQL adatbázis is)_
* Gunicorn

### Weboldalhoz használt szoftverkönyvtárak
* Bootstrap
* Chart.JS
* gauge.JS

## Használt szenzorok
* DHT11 hő- és párazérzékelő
* HC-SR501 mozgásérzékelő szenzor _(gombbal helyettesítve nem jött meg időben)_
* ~~Fotoellenállás~~
### GPIO lábkiosztás
* GPIO 4(7. láb) DHT11 hő- és párazérzékelő
* GPIO 17(11. láb) HC-SR501 mozgásérzékelő szenzor _(gombbal helyettesítve nem jött meg időben)_
* GPIO 22(15. láb) Fűtéskapcsoló (LED-el helyettesítve)
* GPIO 18(12. láb) Lámpa 1 relé (LED-el helyettesítve)
* GPIO 23(16. láb) Lámpa 2 relé (LED-el helyettesítve)

## Áramköri tervrajz:
![Áramkör](https://i.ibb.co/F5zz2c6/Untitled-Sketch-bb.png)

A rajzon balról jobbra haladva: DHT11 szenzor, PIR mozgásérzékelő szenzor, 
Fűtőrelé, Lámpa 1 és 2 LED
### Alternatív áramkör
![Alternatív áramkör](https://i.ibb.co/z6wzBNr/Untitled-Sketch-bb2.png)

Itt a 2 LED helyett 2 relé kap helyet, amivel 230 Voltos lámpákat lehet vezérelni

A projekt működésének feltétele a szenzorok mellett egy Raspberry Pi megléte(Pi 4-en tesztelve, de Pi 3-on is működnie kell.)


### Jinja2 változók:
* *_default: weboldal betöltésekor a kapcsolók értéke
* gauge_temp: hőmérséklet értéke
* gauge_hum: páratartalom értéke
* *_list: a charthoz a változóértékek
