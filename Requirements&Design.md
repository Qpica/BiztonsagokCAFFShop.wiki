# Specifikáció
A szoftver valósítson meg egy olyan online áruházat, melyben lehetőség van egyedi formátumú animált képeket böngészni, feltölteni, letölteni, megvásárolni valamint a képekhez megjegyzéseket fűzni. A webáruháznak legyen egy webes frontendje, amin keresztül a felhasználók használhatják az alkalmazást. Az alkalmazásban legyen lehetőség felhasználók menedzselésére.
# Követelmények
## Funkcionális követelmények
* A szoftverben legyen lehetőség animált képek megvásárlására
* A szoftvernek támogatnia kell a CAFF (CrySyS Animated File Format) formátumot
* Felhasználóknak kell tudni regisztrálni és belépni
* Felhasználóknak kell tudni CAFF fájlt feltölteni, letölteni, keresni
* Felhasználóknak kell tudni CAFF fájlhoz megjegyzést hozzáfűzni
* A rendszerben legyen adminisztrátor felhasználó, aki tud adatokat módosítani, törölni
## Biztonsági követelmények
* ### Bizalmasság
  * Követelmény leírása:
    * A felhasználók nem láthatják más felhasználók adatait
  * Követelmény teljesítése:
    * Hozzáférések kezelése
    * Adatok titkosítása
* ### Integritás
  * Követelmény leírása:
    * A felhasználók csak olyan adatokat tudnak módosítani, melyhez jogosultságuk van
  * Követelmény teljesítése:
    * Hozzáférések kezelése
* ### Elérhetőség
  * Követelmény leírása:
    * A rendszernek az adminisztrátorok számára mindig elérhetőnek kell lennie
  * Követelmény teljesítése:
    * A rendszer éles környezetben egy DOS támadás elleni védelemmel van ellátva
* ### Autentikáció
  * Követelmény leírása:
    * Minden tevékenységhez be kell jelentkezni a rendszerbe. A rendszer a nem autentikált kéréseket elutasítja.
  * Követelmény teljesítése:
    * Felhasználók azonosítása
    * JWT Tokenek használata
* ### Autorizáció
  * Követelmény leírása:
    * Minden felhasználó csak a neki jogosult műveleteket tudja elvégezni
  * Követelmény teljesítése:
    * Role Based Access Control implementálása
    * "Admin" és "User" szerepű felhasználók
* ### Auditálás
  * Követelmény leírása:
    * A rendszeren végzett összes tevékenységet naplózni kell. A naplót senki nem módosíthatja.
  * Követelmény teljesítése:
    * Műveletek naplózása
    * Napló a rendszer felhasználói számára hozzáférhetetlen helyen való tárolása
## Use Casek
Két speciális actor-t különböztetünk meg a rendszerünkben, ezek az Adminisztrátor ("Admin") és Normál ("User") felhasználók.

### NormalUser
A normál felhasználók regisztrálhatnak, valamint bejelentkezhetnek a rendszerbe. Bejelentkezés után, láthatják a feltöltött CAFF Képeket, kereshetnek közöttük, fel- és letölthetnek képeket, valamint kommenteket fűzhetnek hozzájuk.

### Admin
Az adminisztrátor felhasználók, speciális adminisztratív jogosultságokkal rendelkeznek. Nem lehet regisztrálni adminisztrátori felhasználót, azt csak normál felhasználóként lehet megtenni.
Az adminisztrátor felhasználók a reisztráción kívül minden Normál felhasználói UseCase-el rendelkeznek, valamint képesek a képek árának a módosítására, a kép törlésére, valamint más felhasználóknak a törlésére.

### User
Minden személy (a normál valamint a speciális jogosultságú admin is) animált képeket böngészhet, tölthet fel, valamint tölthet le.

![image](https://user-images.githubusercontent.com/60962491/195909859-69bb4b07-37af-4898-82e6-f4da0a5e09f3.png)


# Threat assessment
A rendszernek a környezetével való kapcsolatát az alábbi ábra szemlélteti.

![image](https://user-images.githubusercontent.com/33380637/196053639-c89d4a2a-1408-44fd-8ee9-d901c706e75e.png)

A rendszer elsődleges hozzáférési pontjait két kontroller (CAFFController és UserController) által publikált API pontok alkotják, melyek az internetről várják a kéréseket. Mivel ezeket az API-kat bárki meghívhatja és használhatja, ezek védelme kiemelten fontos.
A rendszer elsődleges védelméről a Biztonsági Komponensek (Security Components) gondoskodnak. A felhasználók autentikációja és autorizáziója ezen komponensek feladata. A megvalósítás során JWT Tokeneket használunk, mert ezzel a megoldással egyszerűen lehet kezelni ezeket a lépéseket, valamint nagyon kicsi overhead-et jelent az API-k számára.
A Logger komponens, minden a rendszer által elvégzett műveletet elment és egy biztonságos tárhelyre ment. A logokat csak olvasni lehet, módosítani nem. Szintén nincsen lehetőség logok manuális felvételére, azok automatikusan készülnek, minden történés esetén.
A rendszer, az általa használt adatbázisokhoz (ideértve a logok helyét), egy belső hálózaton keresztül fér hozzá. Ez az interfész veszélyes mint a nyílt internet, mivel itt nem kell olyan sokféle támadásra felkészülni (pl. DOS típusú támadások).
## Assetek
### Fizikai Assetek
* Szerver gépek
* Adatbázis gépek
### Emberi Assetek
* Felhasználók
* Adminisztrátorok
* Üzemeltetők
### Logikai Assetek
* Felhasználók adatai
* CAFF fájlok
* Vásárlások
* Kommentek
* Log fájlok
## A támadó modell
STRIDE keretrendszer szerinti veszélyforrás elemzés:
| Veszélyforrás típusa   | Példa a kihasználásra | Lehetséges következmény |
| :---:                  |    :----:         |          :---:              |
| Spoofing               | Egy nem adminisztratív felhasználó, adminisztratív felhasználó szerepében próbál eljárni | A felhasználó hozzáférhet olyan adatokohoz, amikhez nem lenne jogosultsága  |
| Tampering              | Egy támadó ártó szándékkal manipulálja az adatokat | A támadó adatokat szerezhet a rendszerről, ártó adatokat tudhat bevinni |
| Repudiation | Egy támadó ráveszi a rendszert, hogy az általa végzett műveleteket más nevében naplózza | Nem lehetséges a logokból megállapítani ki és mit csinált a rendszerben |
| Information disclosure | A felhasználók hozzáfér mások adataihoz | Egy felhasználó láthatja a másik felhasználó vásárlásait |
| Denial of service      | Egy támadó végtelen ciklusba jutattja az alkalmazást | Egy támadó elérhetetlenné teszi az alkalmazást |
| Elevation of privilege | Normál felhasználó admin jogosultságokat szerez | Admin jogosultságokkal képes a rendszerben tevékenykedni |
# Architektúra tervek
## A rendszer architektúrája
A rendszer architektúráját a következő ábra mutatja be.

![image](https://user-images.githubusercontent.com/71293604/196052471-c003a44b-1e83-4313-855f-be7f712f4104.png)

A rendszer backend és frontend része között egy publikus, az interneten keresztül meghívható API teremt kapcsolatot.
A **PublicApi** címke a következő jelentéssel bír:
* **encrypted** Minden adat titkosított. A titkosítást a HTTPS protokoll biztosítja.
* **integrity** Minden adat integritás védelemmel van ellátva. A HTTPS protokoll biztosítja.
* **authenticity** A szerver azonosítva van az API kommunikációja során. A HTTPS protokoll biztosítja, a rendszer saját tanusítványa álltal.

Az API kéréseket a kérés típusától függően a megfelelő manager komponens dolgozza fel. A kérések minden esetben autentikálva és autorizálva vannak a megfelelő komponensek által. (Az egyetlen kivétel a bejelentkezés, mely esetén nincs értelme az autentikálásnak). Amennyiben a kérés a rendszer által feldolgozandó adatot tartalmaz, azt csak a megfelelő ellenőrzések után végzi el a rendszer, ezzel elkerülve, a különböző injection típusú támadásokat.

## Szekvencia diagrammok

### A felhasználó regisztrál
![image](https://user-images.githubusercontent.com/60962491/195443650-2ac6e4ef-21ff-47bb-8f0a-d60869bb8c76.png)

***

### A felhasználó belépése
![image](https://user-images.githubusercontent.com/60962491/195443438-94212982-696b-4c26-8372-5a01fdf8e19b.png)

***

### A felhasználó hitelesítése
![image](https://user-images.githubusercontent.com/60962491/195911013-d6f20516-9ec4-4ee2-900a-19001ff91783.png)
***

### A felhasználó képeket böngészik
![image](https://user-images.githubusercontent.com/60962491/195911593-3d5ab3e2-2303-42da-a7a9-cc622de88716.png)
***

### A felhasználó képet tölt fel
![image](https://user-images.githubusercontent.com/60962491/195911862-f84af020-8786-4fbf-a7dd-d527c022f765.png)
***

### A felhasználó képet tölt le
![image](https://user-images.githubusercontent.com/60962491/195912909-e849fa69-4563-4a81-a3df-fc3d998ffea8.png)
***

### A felhasználó a képhez megjegyzést ír
![image](https://user-images.githubusercontent.com/60962491/195912713-05cbc78f-e13a-4120-85ef-303440fcecf0.png)
