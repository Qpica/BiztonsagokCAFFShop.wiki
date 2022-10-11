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
    * Pl
  * Követelmény teljesítése:
    * Pl
    * Pl
* ### Elérhetőség
  * Követelmény leírása:
    * Pl
  * Követelmény teljesítése:
    * Pl
    * Pl
* ### Autentikáció
  * Követelmény leírása:
    * Pl
  * Követelmény teljesítése:
    * Pl
    * Pl
* ### Autorizáció
  * Követelmény leírása:
    * Pl
  * Követelmény teljesítése:
    * Pl
    * Pl
* ### Auditálás
  * Követelmény leírása:
    * Pl
  * Követelmény teljesítése:
    * Pl
    * Pl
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