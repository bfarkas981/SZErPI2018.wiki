## Vízió
Az egyetemi feladatban keretében megfogalmazódott igény,  Raspberry PI 3 eszközre egy olyan alkalmazás fejlesztése, amely megismerteti a feladatot végző hallgatókkal a Raspberryben rejlő lehetőségeket illetve bevezeti őket python programozás rejtelmeibe. 
Az alkalmazással szembeni fontosabb igények:
* Elvárás Raspberry PI 3 egység megismerése, telepítése.
* Elvárás egy külső szenzor csatlakoztatása (pl.: DHT22 nagypontosságú digitális hőmérséklet és páratartalom mérő szenzor * Raspberry PI-hez)
* Mért adatok tárolása sd kártyán, esetleg adatbázisban.
* Tárolt adatok megjelenítése webes felületen.
* Önállóan képes legyen működni, tehát csak a tápegységet kelljen csatlakoztatni. (a raspberry és minden indul is, nem kell egér, billentyűzet, monitor, csak megy).
* Eszközhöz csatlakoztatott kijelzőn jelenjenek meg az adatok.

## Telepítési modell
A telepítés optimális esetben 1 szerver és 1 kliens gépet vesz igénybe. A kliens gépen csak egy böngésző telepítése szükséges. Az szerveren fut az alkalmazás, a web szerver és az adatbázis szerver. Ezek a komponensek akár külön eszközre is telepíthetők. A szerver jelen esetben egy raspberry PI 3 eszköz, de akármilyen linux operációs rendszerre telepíthető.
Az adatok méréséhez csatlakoztatni kell az eszközhöz egy DHT22-es hő- és páratartalom mérőt (pin 22). 
Az adatok kijelzéséhez csatlakoztatni kell egy kijelzőt.

![](https://github.com/bfarkas981/SZErPI2018/blob/master/docs/DrawIO/deploy.png)

## Követelmények
### Funkcionális követelmények
* Az alkalmazás sd kártyára rögzítse a hőmérséklet és páratartalom adatokat megadatott mintavételezéssel.
* Az alkalmazás sql adatbázisba rögzítse a hőmérséklet és páratartalom adatokat megadatott mintavételezéssel.
* A fájlírási és egyéb (pl szenzoros) hibákat a lehető legalaposabban kezelni kell.
* A mért adatokat Webes felületen lehessen megtekinteni.
* Twitterre írjon ha a hőmérséklet a -20 - +40*C tartományon kívül van vagy ha a páratartalom a 30%-70% tartományon kívül van.
* A legutoljára mért adatokat jelenítse meg az eszközhöz csatlakoztatott kijelzőn.
* Önállóan képes legyen működni, tehát csak a tápegységet kelljen csatlakoztatni. (a raspberry és minden indul is, nem kell egér, billentyűzet, monitor, csak megy)

### Nem funkcionális követelmények
* A rendszer ingyenes futtatási környezetben is működjön (esetleg ingyenes fejlesztői).
* A rendszert futtató szerver gyengébb / olcsóbb típus is lehet, a kliens gép pedig „bármilyen” teljesítményű lehet.
* A rendszer tartalmazzon 20-50 referencia adatot, 
* Az adatok nyíltan megtekinthetők legyenek, tehát ne kelljen felhasználóval, jelszóval authentikálni.

## Használati eset
Szerepkörök és a hozzájuk tartozó funkciók áttekintése.
![](https://github.com/bfarkas981/SZErPI2018/blob/master/docs/DrawIO/UseCase.png)



## Funkcionális terv
Az alkalmazás funkcionális tervét az alábbi aktívitás diagram mutatja be.

![](https://github.com/bfarkas981/SZErPI2018/blob/master/docs/DrawIO/activity_1.png)

![](https://github.com/bfarkas981/SZErPI2018/blob/master/docs/DrawIO/activity_7.png)

![](https://github.com/bfarkas981/SZErPI2018/blob/master/docs/DrawIO/activity_2.png)

![](https://github.com/bfarkas981/SZErPI2018/blob/master/docs/DrawIO/activity_3.png)

![](https://github.com/bfarkas981/SZErPI2018/blob/master/docs/DrawIO/activity_4.png)

![](https://github.com/bfarkas981/SZErPI2018/blob/master/docs/DrawIO/activity_5.png)

![](https://github.com/bfarkas981/SZErPI2018/blob/master/docs/DrawIO/activity_6.png)

