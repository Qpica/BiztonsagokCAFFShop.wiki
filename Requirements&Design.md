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

![image](https://user-images.githubusercontent.com/60962491/195909859-69bb4b07-37af-4898-82e6-f4da0a5e09f3.png)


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
## A rendszer architektúrája
![image](https://user-images.githubusercontent.com/71293604/196052471-c003a44b-1e83-4313-855f-be7f712f4104.png)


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
