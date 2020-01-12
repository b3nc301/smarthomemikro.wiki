# A projekt alapjai
## A rendszer célja
* Hő- és páaratartalom mérése és tárolása
* Mozgásérzékelés riasztással
* Webes felületről történő világításvezérlés
* Alkonyatérzékelés
* Fűtésvezérlés a hőérzékeléssel

## Használt szoftverek
* Python
* Flask
* Bootstrap
* Jinja2
* CircuitPython

## Használt szenzorok
* DHT11 hő- és párazérzékelő
* HC-SR501 mozgásérzékelő szenzor
* Fotoellenállás

### GPIO kiosztás
* GPIO 4(7. láb) DHT11 DHT11 hő- és párazérzékelő
* GPIO 17(11. láb) HC-SR501 mozgásérzékelő szenzor
* GPIO 27(13. láb) Fotoellenállás
* GPIO 22(15. láb) Fűtéskapcsoló (LED-el helyettesítve)
* GPIO 18(12. láb) Lámpa 1 relé (LED-el helyettesítve)
* GPIO 23(16. láb) Lámpa 2 relé (LED-el helyettesítve)
### Jinja2 változók:
* daytime: nappal vagy éjszaka van, 2 értéke lehet: sun, moon
* lampa1_default: weboldal betöltésekor lámpa1 kapcsoló értéke
* lampa2_default: weboldal betöltésekor lámpa2 kapcsoló értéke
* gauge_temp: hőmérséklet értéke
* gauge_hum: páratartalom értéke

