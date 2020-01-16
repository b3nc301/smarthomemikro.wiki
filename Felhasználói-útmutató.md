# Szükséges elemek
* 3 relémodul
* 1 DHT11 hő- és páraérzékelő
* 1 PIR mozgásérzékelő
* 1 Raspberry PI

# A rendszer bekötése
* GPIO 4(7. láb) DHT11 hő- és párazérzékelő
* GPIO 17(11. láb) HC-SR501 mozgásérzékelő szenzor
* GPIO 22(15. láb) Fűtéskapcsoló relé
* GPIO 18(12. láb) Lámpa 1 relé
* GPIO 23(16. láb) Lámpa 2 relé


A GPIO kiosztásról bővebb infót [itt](https://www.raspberrypi.org/documentation/usage/gpio/) találhat.

# A rendszer telepítése
* Jelentkezzünk be a Raspberryre SSH-n keresztül
* git clone https://github.com/b3nc301/smarthomemikro.git
* cd smarthomemikro
* sudo sh install.sh
* sudo mariadb -u root
* CREATE DATABASE Data;
* CREATE USER 'raspberry'@'localhost' IDENTIFIED BY 'pi';
* GRANT ALL PRIVILEGES ON Data . * TO 'raspberry'@'localhost';
* FLUSH PRIVILEGES;
* CREATE TABLE `Data`.`Hopara` ( `Idopont` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP , `Hofok` INT NOT NULL , `Para` INT NOT NULL ) ENGINE = InnoDB;
* exit;
# A rendszer indítása
### gunicorn -b 0.0.0.0:4000 app:app
# A weboldal elérése
### http://raspberrypi:4000/ VAGY http://<raspberry-ip-címe>:4000/
# Használat:
* A fűtés lehet automata(ekkor a beállított érték alapján kapcsolja ki illetve be a relét) és manuális(mi kapcsoljuk be és ki)
* A riasztó ha be van kapcsolva mozgás esetén e-mailt küld
* A lámpák fel és lekapcsolhatók
* A hőmérsékletet és a páratartalmat 1 óra intervallumban vissza lehet követni