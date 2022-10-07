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
| Spoofing               | Pl                | Pl                          |
| Tampering              | Pl                | Pl                          |
| Repudiation            | Pl                | Pl                          |
| Information disclosure | Pl                | Pl                          |
| Denial of service      | Pl                | Pl                          |
| Elevation of privilege | Pl                | Pl                          |
# Architektúra tervek
UML diagrammok az architekturáról