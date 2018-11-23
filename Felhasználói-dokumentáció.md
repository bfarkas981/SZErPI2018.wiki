# Felhasználói kézikönyv Időjárás állomáshoz

## Bekapcsolás

A Raspberry Pi-t a hálózati áramra kötés előtt a mellékelt fotónak megfelelően le kell ellenőrizni a vezetékek és csatlakozások helyességét.

![](https://github.com/bfarkas981/SZErPI2018/blob/master/docs/Images/userdocimage001.jpg) 

Amennyiben mindent rendben talált a Raspberry Pi-t csatlakoztassa a hálózati áramra a melléket adapter és USB kábel segítségével.

## Hálózati kapcsolat beállítása Raspberry Pi Desktop-ban

Annak érdekében, hogy a mért adatokat le tudja kérdezni távolról a hálózatot konfigurálni kell.
Két lehetőség áll rendelkezésre. Vagy a Raspberry Pi LAN adapterén keresztül vagy wifi hálózathoz csatlakoztatva.

1.	A LAN adapteren történő csatlakozáshoz nincs más dolga mit csatakozni a saját hálózatához LAN kábel segítségével.

2.	A Raspberry Pi Desktop segítségével a vezeték nélküli kapcsolatok beállításához grafikus felhasználói felület áll rendelkezésre.

A vezeték nélküli kapcsolatok a hálózati ikonon keresztül érhetők el a menüsor jobb oldalán. Ha Pi beépített vezeték nélküli kapcsolattal rendelkezik, vagy ha a vezeték nélküli csatlakozódugó csatlakoztatva van, a bal kattintással megjelenítheti az elérhető vezeték nélküli hálózatok listáját, az alábbiak szerint. Ha nem találhatók hálózatok, megjelenik az "Nincs AP-keresés - letapogatás ..." üzenet. Várjon néhány másodpercet a menü bezárása nélkül, és keresse meg a hálózatot.

Ne feledje, hogy a Pi 3B +, amely támogatja az 5G protokollt, a vezeték nélküli hálózatok szabályozási okokból le vannak tiltva, amíg az országkódot nem állították be. Az országkód beállításához nyissa meg a Raspberry Pi Configuration alkalmazást a Beállítások menüből, válassza a Localization lehetőséget, és állítsa be a megfelelő kódot.

 ![](https://github.com/bfarkas981/SZErPI2018/blob/master/docs/Images/userdocimage002.jpg) 

A jobb oldalon látható ikonok jelzik, hogy a hálózat védett-e vagy sem, és jelzi annak jelerősségét. Kattintson arra a hálózatra, amelyhez csatlakozni szeretne. Ha ez meg van erősítve, a párbeszédpanel megkérdezi a hálózati kulcs megadását:
 
![](https://github.com/bfarkas981/SZErPI2018/blob/master/docs/Images/userdocimage003.jpg) 

Adja meg a kulcsot, majd kattintson az OK gombra, majd várjon néhány másodpercet. A hálózati ikon röviden villogni látszik, hogy a kapcsolat létrejött. Ha készen áll, az ikon abbahagyja a villogást és jelzi a jelerősséget.

## LCD panel fényerő és kontraszt beállítása.

Egyéni igényeknek megfelelően lehetősége van beállítani az LCD panel fényerő és kontrasztjának mértékét a mellékelt fotó segítségéve.
 
![](https://github.com/bfarkas981/SZErPI2018/blob/master/docs/Images/userdocimage004.jpg) 
 
## Használatbavétel

A beállítások elvégzését követően kérem indítsa újra a Raspberry Pi-t.
Bekapcsolást követően a program futását és a ledek működését mindkét led együttes felvillanása jelzi.

A felfutást követően az időjárás állomás már működésre kész állapotban van.

Helyes működést méréskor a zöld led 1x felvillanása jelzi.
Hiba esetén a piros led többszöri felvillanása és a LCD kijelzőre kiírt hibák jelzik.

Hiba típusok:
•	LCD kijelzőn False data felirat olvasható.
Ebben az esetben ellenőrizze a hőmérő szenzor helyes csatlakozását.
•	LCD kijelzőn Error felirat olvasható
Ebben az esetben kérem ellenőrizzen le minden csatlakozási pontot és indítsa újra a Raspberry Pi-t.
Amennyiben a hiba még mindig fennáll, forduljon hozzám bizalommal és megoldjuk a problémát.

## Időjárási adatok lekérdezése

Azonos hálózathoz csatlakoztatva egyéb eszközről egyszerűen le tudja kérdezni az eddig mért adatokat.
Csatlakozzon a hálózathoz és a Raspberry Pi IP címét használva már meg is jelennek az adatok:

![](https://github.com/bfarkas981/SZErPI2018/blob/master/docs/Images/userdocimage005.jpg) 

![](https://github.com/bfarkas981/SZErPI2018/blob/master/docs/Images/userdocimage006.jpg)     

Köszönjük, hogy a mi termékünket választotta.

