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
    * A rendszer az adminisztrátorok számára egy dedikált, nem publikus API-t kínál, melyhez más nem férhet hozzás
    * A rendszer éles környezetben egy DOS támadás elleni védelemmel van ellátva
* ### Autentikáció
  * Követelmény leírása:
    * A CAFF fájlok böngészésén kívül, minden tevékenységhez be kell jelentkezni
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
### User
### Admin
# Threat assessment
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
UML diagrammok az architekturáról
# Szekvencia diagrammok
Pl