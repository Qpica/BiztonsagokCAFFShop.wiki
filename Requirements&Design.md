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
    * "Admin" és "NormalUser" szerepű felhasználók
* ### Auditálás
  * Követelmény leírása:
    * A rendszeren végzett összes tevékenységet naplózni kell. A naplót senki nem módosíthatja.
  * Követelmény teljesítése:
    * Műveletek naplózása
    * Napló a rendszer felhasználói számára hozzáférhetetlen helyen való tárolása
## Use Casek
Két speciális actor-t különböztetünk meg a rendszerünkben, ezek az admin és normál felhasználók.

### NormalUser
A normál felhasználók regisztrálhatnak, valamint bejelentkezhetnek a rendszerben.
### Admin
Az adminisztrátori jogkörökkel, mint például adat törlés, módosítás csak az admin rendelkezik. 
Fontos, hogy admin felhasználóként nem lehet a rendszerbe regisztrálni, ugyanis így adminisztrátori jogosultságokat bárki szerezhetne a rendszerben.
### User
Minden személy (a normál valamint a speciális jogosultságú admin is) animált képeket böngészhet, tölthet fel, valamint tölthet le.

![image](https://user-images.githubusercontent.com/60962491/195444494-bf5d4fc7-aa08-45f6-a1ef-a13661339409.png)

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
## Szekvencia diagrammok

### A felhasználó regisztrál
![image](https://user-images.githubusercontent.com/60962491/195443650-2ac6e4ef-21ff-47bb-8f0a-d60869bb8c76.png)

***

### A felhasználó belépése
![image](https://user-images.githubusercontent.com/60962491/195443438-94212982-696b-4c26-8372-5a01fdf8e19b.png)

***

### A felhasználó hitelesítése
![image](https://user-images.githubusercontent.com/60962491/195443147-c68c4445-b1c5-43b3-bbf3-617441f8644c.png)

***

### A felhasználó képeket böngészik
![image](https://user-images.githubusercontent.com/60962491/195442882-2946ed6d-f409-4082-8b4c-3d8bd3acf1dc.png)

***

### A felhasználó képet tölt fel
![image](https://user-images.githubusercontent.com/60962491/195442644-c41db68f-4223-4af9-af36-1d4d21b4b165.png)

***

### A felhasználó képet tölt le
![image](https://user-images.githubusercontent.com/60962491/195442351-1b44e22f-0f87-40eb-81d1-c80aafa7dd41.png)

***

### A felhasználó a képhez megjegyzést ír
![image](https://user-images.githubusercontent.com/60962491/195441872-74e6420d-4c31-4e13-aa96-5a7bcb387987.png)

