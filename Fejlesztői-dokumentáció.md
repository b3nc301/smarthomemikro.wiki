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
##Áramköri tervrajz:
![Áramkör](https://github.com/b3nc301/smarthomemikro/blob/master/Imgs/aramkor.png?raw=true)

A rajzon balról jobbra haladva: DHT11 szenzor, PIR mozgásérzékelő szenzor, 
Fűtőrelé, Lámpa 1 és 2 LED

### Alternatív áramkör
![Alternatív áramkör](https://github.com/b3nc301/smarthomemikro/blob/master/Imgs/alternativ.png?raw=true)

Itt a 2 LED helyett 2 relé kap helyet, amivel 230 Voltos lámpákat lehet vezérelni.

A projekt működésének feltétele a szenzorok mellett egy Raspberry Pi megléte(Pi 4-en tesztelve, de Pi 3-on is működnie kell.)
## A projekt futtatásához szükséges programok amiket telepíteni kell
* Python 3 `sudo apt install -y python3`
* MariaDB adatbázisszerver `sudo apt install -y mariadb-server`
* Python bővítmények:
    * Flask `sudo pip3 install flask`
    * Adafruit CircuitPython DHT modul `sudo pip3 install adafruit-circuitpython-dht`
    * MySQL Connector `pip3 install mysql-connector`
    * Gunicorn webkiszolgáló `pip3 install gunicorn`

## Használt szoftverek, szoftverkönyvtárak
* Python 3
* Flask
* Jinja2
* CircuitPython
* MariaDB _(használható helyette MySQL adatbázis is)_
* Gunicorn

## A kód részletezése

### Használt főbb változók
* **kapdef**  kapcsolók default állapota oldalbetöltéskor, illetve a különböző eseményeket is a lista módosulása váltja ki
* **tempset** a weboldalon beállított kívánt hőmérséklet, alapértéke 25
* **temp** A szenzorból kiolvasott hőmérséklet
* **hum**   A szenzorból kiolvasott páratartalom
* **datalist,templist,humlist** A weboldal grafikonhoz segédváltozók, ezekbe olvas be az SQL script, ezeket az adatokat jeleníti meg az oldal
* **kapcsolok** Az oldaltól POST kéréssel átjött JOSN objektumról értelmezett információk(kapcsoló állapotok és a beállított hőmérséklet ideiglenes tárolása)
### Használt főbb függvények
* `Lampa1On()` `Lampa1Off()` `Lampa2On()` `Lampa2Off()` Lámpa fel és lekapcsoló függvények(GPIO output HIGH vagy LOW értéket állít csak)
* `meres()` Hő és páratartalom mérő ciklus, CircuitPython DHT könyvtárral (`import adafruit_dht`) olvassa ki a szenzoradatokat, és eltárolja a 2 változóba, ezenfelül berakja az SQL táblába`("INSERT INTO Hopara(Hofok, Para) VALUES (%s,%s)", (temp, hum))` , és tölri az SQL táblából a 3 óránál régebbi bejegyzéesket, 10 másodpercenként fut le
* `riaszt()` Ha a riasztó kapcsoló be van kapcsolva akkor meghívja ezt a függvényt és érzékel mozgást akkor az `import smtplib` könyvtár segítségével e-mailt küld a megadodd kódba beégetett e-mail címről az egy vagy több megadott címzett címre, és kibreakel a függvényből
* `heat()` Ha az automata fűtés be van kapcsolva akokr ez a függvény gondoskodik róla, hogy a beállított hőmérséklet eléréséig, VAGY a kapcsoló kikapcsolásáig be legyen kapcsolva a relé(`GPIO.HIGH`)
* `main()` Ez a program alapfüggvénye, ez végzi a kommunikációt a kliens böngészővel, itt kerül renderelésre az oldal a változók alapján a függvény visszatérési értékében, itt kerülnek kiértékelésre a POST kérésben érkezett adatok, és a döntés hogy elindítsa-e a párhuzamos szálként a `riaszt()` és/vagy `heat()` függvény 
### A program futásának menete
1. Első indításnál az összes kapcsolót lenullázza a `kapdef = ["","","","",""]` deklarációval, és a kezdő hőmérséklet értéket beállítja 25-re
2. Először elindul a `heat()` függvény egy külön programszálon hogy a rendereléstől függetlenül mérje az adatokat
3. Majd a `main()` függvény is elindul, az adatbázisból megtörténik az utolsó 1 óra adatainak lekérdezése(már ha van) és rendereli az oldalt
4. Majd az oldal betöltését követően várja a POST kéréseket a JavaScript függvény felől, POST kérés érkezése esetén tárolja azt egy ideiglenes változóban 


> 
    if request.method == 'POST':
    kapcsolok=request.get_data(as_text=True)
    else: pass

5. Ezek után ezeket kiértékeli és eltárolja


> 
    for i, x in enumerate(kapcsolok):
        if x=="false":
            kapdef[i]=""
        elif x=="true":
            kapdef[i]="checked"
        elif x.isdigit():
            tempset=int(x)


6. Majd kiértékeli a kapcsolók állapotát és ezek függvényében behívja párhuzamos szálon a `heat()` és/vagy a `riaszt()` függvényt

### Személyre szabási beállítások
* **Küldő e-mail cím és emailhez tartozó jelszó illetve szerver beállítása** `sender_email` `password` `smtp_server` változók, alapból gmailt használ küldésre
* **Fogadó e-mail cím beállítása** `receiver_email` változó
* **A program alapból az SQL szerverhez a `raspberry@localhost` felhasználón keresztül `pi` jelszóval csatlakozik a `data` adatbázishoz, ennek a megváltoztatása a `mariadb_connection` átírásával változtatható, amiből 2 található a programban**

### Használt adatbázis szerkezet
* `Data` adatbázis
    * `Hopara` tábla
        * `Idopont` alapértelmezett értéke: jelenlegi időpont
        * `Hofok`
        * `Para`

### A program által használt adatbázisszerkezet létrehozása
* `sudo mariadb -u root`
* `CREATE DATABASE Data;`
* `CREATE USER 'raspberry'@'localhost' IDENTIFIED BY 'pi';`
* `GRANT ALL PRIVILEGES ON Data . * TO 'raspberry'@'localhost';`
* `FLUSH PRIVILEGES;`
* `CREATE TABLE Data.Hopara ( Idopont DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP , Hofok INT NOT NULL , Para INT NOT NULL ) ENGINE = InnoDB;`
* `exit;`

### Az alkalmazás indítása

A program főkönyvtárában ki kell adni a `gunicorn -b 0.0.0.0:4000 app:app` parancsot

## A weboldal részletezése

### Jinja2(weboldal) változók:
* `futauto_default` `futon_default` `riaszt_default` `lampa1_default` `lampa2_default`: weboldal betöltésekor a kapcsolók értéke(fűtés automata, fűtés be, riasztó be, lámpa1, lámpa2)
* `temp_value`: weboldal betöltésekor a beállított hőmérséklet
* `gauge_temp`: hőmérséklet értéke
* `gauge_hum`: páratartalom értéke
* `d_list` `temp_list` `hum_list`: a charthoz a változóértékek(megjelenített időpontok, hőmérséklet lista, páratartalom lista)


### Weboldalhoz használt szoftverkönyvtárak
* Bootstrap
* Chart.JS
* gauge.JS

### A weboldal válaszküldése

Minden weboldalon végzett művelet(kapcsoló átkapcsolás, értékbeírás) egy JavaScript függvényt indít el, ami átküldi POST requestben plain text formátumban a kapcsolók értékeit(bekapcsolva=true, kikapcsolva=false) és a beállított hőmérsékletet vesszőkkel elválasztva. Ezt később a program egy split-el szét tudja szedni listára amivel tud dolgozni.

### **A weboldal az adatok frissítése érdekében a betöltést követően minden 10. másodpercben frissül!**

# Képek a kész rendszerről
![](https://github.com/b3nc301/smarthomemikro/blob/master/Imgs/IMG_20200116_214108.jpg?raw=true)
![](https://github.com/b3nc301/smarthomemikro/blob/master/Imgs/IMG_20200116_214118.jpg?raw=true)
![](https://github.com/b3nc301/smarthomemikro/blob/master/Imgs/IMG_20200116_214149.jpg?raw=true)
![](https://github.com/b3nc301/smarthomemikro/blob/master/Imgs/weblap1.PNG?raw=true)
![](https://github.com/b3nc301/smarthomemikro/blob/master/Imgs/weblap2.PNG?raw=true)