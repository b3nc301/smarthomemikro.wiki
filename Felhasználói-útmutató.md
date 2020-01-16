# Az összeépítéshez szükséges elemek
* 3 relémodul
* 1 DHT11 hő- és páraérzékelő
* 1 PIR mozgásérzékelő
* 1 Raspberry Pi

# A rendszer összekötése
**Mindegyik elemnek kell VCC(3V3) és GND csatlakozás is!**
* **GPIO 4(7. láb)** DHT11 hő- és párazérzékelő
* **GPIO 17(11. láb)** HC-SR501 mozgásérzékelő szenzor
* **GPIO 22(15. láb)** Fűtéskapcsoló relé
* **GPIO 18(12. láb)** Lámpa 1 relé
* **GPIO 23(16. láb)** Lámpa 2 relé

![Áramkör](https://github.com/b3nc301/smarthomemikro/blob/master/Imgs/alternativ.png?raw=true)

A GPIO kiosztásról bővebb infót [itt](https://www.raspberrypi.org/documentation/usage/gpio/) találhat.

# A rendszer telepítése
* Jelentkezzünk be a Raspberryre SSH-n keresztül, vagy indítsunk egy terminált
* `$ sudo apt install -y mariadb-server python3`
* `$ sudo pip3 install flask adafruit-circuitpython-dht mysql-connector gunicorn`
* `$ sudo mariadb -u root`
* `> CREATE DATABASE Data;`
* `> CREATE USER 'raspberry'@'localhost' IDENTIFIED BY 'pi';`
* `> GRANT ALL PRIVILEGES ON Data . * TO 'raspberry'@'localhost';`
* `> FLUSH PRIVILEGES;`
* `> CREATE TABLE Data.Hopara ( Idopont DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP , Hofok INT NOT NULL , Para INT NOT NULL ) ENGINE = InnoDB;`
* `> exit;`
* `$ git clone https://github.com/b3nc301/smarthomemikro.git`
* `$ cd smarthomemikro`
## Az e-mail kiszolgáló beállítása
* `sudo nano app.py`
* Keressük meg a következő sorokat: `sender_email`  `password` `smtp_server` `receiver_email` , a `sender_email` a küldő e-mail címe, a `password` a küldő e-mail címének jelszava, az `smtp_server` a küldő szerver címe(ha gmailt használunk akkor nem kell változtatni), a `receiver_email`a fogadó e-mail címe(k), egy esetén a második adattag elhagyható, több esetén vesszővel lehet hozzáadni adattagokat
* Mentsük el és lépjünk ki(`CTRL+s` majd `CTRL+X`)
# A rendszer indítása
### `$ gunicorn -b 0.0.0.0:4000 app:app`

# A weboldal elérése
### **Távoli gépről:** http://raspberrypi:4000/ VAGY http://<raspberry-ip-címe>:4000/
### **Helyi gépről:** http://localhost:4000/

# Használat:
* A fűtés lehet automata(ekkor a beállított érték alapján kapcsolja ki illetve be a fűtőtestet) és manuális(mi kapcsoljuk be és ki)
* A riasztó ha be van kapcsolva mozgás esetén e-mailt küld
* A lámpák fel és lekapcsolhatók
* A hőmérsékletet és a páratartalmat 1 óra intervallumban vissza lehet követni