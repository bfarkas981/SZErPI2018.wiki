Az alkalmazás indításához szükséges az alábbi komponensen telepítése illetve az eszközök csatlakoztatása.

# DHT22 hő- és páratartalommérő
Csatlakoztassa a hőmérőt a 22-es pinre.

![](https://github.com/bfarkas981/SZErPI2018/blob/master/docs/Images/DHT22.jpg)

Parancssorban futtassa az alábbi parancsokat:

* **sudo apt-get update**

* **sudo apt-get install python3-pip**

* **sudo python3 -m pip install --upgrade pip setuptools wheel**

* **sudo pip3 install Adafruit_DHT**

# 16×2 LCD Kijelző
Csatlakoztassa a kijelzőt az alábbiak szerint:
![](https://github.com/bfarkas981/SZErPI2018/blob/master/docs/Images/lcd16x2.jpg)


# Apache
Parancssorban futtassa az alábbi parancsokat:

* **sudo apt-get install apache2 -y**

Alapérelmezetten az telepítő készít egy html fájlt. A raspberry böngészőjében írja be az alábbi url-t: **http://localhost**

Az alábbi felületnek kell megjelennie:

![](https://github.com/bfarkas981/SZErPI2018/blob/master/docs/Images/apache-it-works.png)

Másolja a webes fájlokat a alábbi mappába: **/var/www/html/**
Az index.html-t törölje le.
# MariaDB - Adatbázis telepítése
Parancssorban futtassa az alábbi parancsokat:

* **sudo apt-get install mariadb-server**

MariaDB konzolban futtassa az alábbi sql parancsokat:

* mysql> mysql> CREATE DATABASE `db1`;
* mysql> CREATE USER user1 IDENTIFIED BY '';
* mysql> GRANT ALL privileges ON `db1`.* TO 'user1'@localhost;
* mysql> CREATE TABLE mensuration(
   mensuration_id INT NOT NULL AUTO_INCREMENT   
   sender_id varchar(100),
   mensuration_TS DATETIME,
   temperature numeric(12,2) NOT NULL,
   humidity numeric(12,2) NOT NULL,
   PRIMARY KEY ( product_id )
   );



