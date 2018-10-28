Az alkalmazás indításához szükséges az alábbi komponensen telepítése illetve az eszközök csatlakoztatása.

# DHT22 hő- és páratartalommérő
Csatlakoztassa a hőmérőt a 22-es pinre.

![](https://github.com/bfarkas981/SZErPI2018/blob/master/docs/Images/DHT22.jpg)

Parancssorban futtassa az alábbi parancsokat:

* **sudo apt-get update**

* **sudo apt-get install python3-pip**

* **sudo python3 -m pip install --upgrade pip setuptools wheel**

* **sudo pip3 install Adafruit_DHT**

# Apache
Parancssorban futtassa az alábbi parancsokat:

* **sudo apt-get install apache2 -y**

Alapérelmezetten az telepítő készít egy html fájlt. A raspberry böngészőjében írja be az alábbi url-t: **http://localhost**

Az alábbi felületnek kell megjelennie:

![](https://github.com/bfarkas981/SZErPI2018/blob/master/docs/Images/apache-it-works.png)

Másolja a webes fájlokat a alábbi mappába: **/var/www/html/**
Az index.html-t törölje le.

