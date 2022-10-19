# Funkcionális tesztelés
A rendszer funkcionalitásainak a tesztelése. A tesztesetek a fejlesztés során bővülhetnek még.
| Teszteset                  | Leírás                                         | Elvárt kimenet              |
| :---                      |    :----                                      |          :---              |
| Felhasználó regisztrációja a rendszerbe.| A felhasználó megadja a regisztrációs adatait a rendszernek.| Felhasználóduplikáció és a helyes adatok ellenőrzése után a rendszer beregisztrálja a felhasználót és ezután logolás is történik.                      |
| Felhasználó bejelentkezése a rendszerbe helytelen adatokkal | Egy felhasználó helytelen felhasználói adatok megadásával bejelentkezik a rendszerbe. | A felhasználó létezése az adatok helyességének ellenőrzése után a rendszer (logolás után) helytelen adatok miatt nem ad vissza tokent. (tehát **semmit** nem ad vissza) |
| Felhasználó bejelentkezése a rendszerbe helyes adatokkal |  Egy felhasználó helyes felhasználói adatok megadásával bejelentkezik a rendszerbe.| A felhasználó létezése az adatok helyességének ellenőrzése után a rendszer logol majd visszaad egy tokent a felhasználónak.                     |
| Felhasználó hitelesítése | Felhasználó által beadott token ellenőrzése. | Token helyességétől függetlenül visszaad egy státuszt. Helyes token esetén engedélyezett a belépés, helytelen token esetén a belépést elutasítja a rendszer. Logolás történik mindeközben.                       |
| Helyes kép feltöltése a felhasználó által. (miután bejelentkezett) | Egy felhasználó feltölt egy helyes képet a rendszerbe.| Hitelesítés és a beküldött adat(kép) ellenőrzése után a hitelesítés és az adat is megfelel a követelményeknek, ezért a rendszer feltölti a képet és visszaad egy kép ID-t.       |
| Helytelen kép feltöltése a felhasználó által. (miután bejelentkezett) | Egy felhasználó feltölt egy helytelen "képet" a rendszerbe.| Hitelesítés és a beküldött adat ellenőrzése után a rendszer az adat ellenőrzése során nem találta a feltöltött adatot(képet) helyesnek, ezért hibaüzenettel válaszol. |
| Létező kép letöltése a felhasználó által. | A felhasználó bejelentkezés után letölt egy, a rendszerben létező képet. | A felhasználó bejelentkezik. Ha helytelen a bejelenkezés akkor a rendszer nem enged képet letölteni. Felhasználó a hitelesítési tokennel és az imageId-val képet tölt le. Ha a token valid és az imageId létezik, a válasz tartalmazza a képet raw adat formában. |
| Nem létező kép letöltése a felhasználó által. | A felhasználó bejelentkezés után le szeretne tölteni egy nem létező ID-val rendelkező képet. | A felhasználó bejelentkezik. Ha helytelen a bejelenkezés akkor a rendszer nem enged képet letölteni. Felhasználó a hitelesítési tokennel és az imageId-val képet szeretne letölteni, azonban a rendszer nem talál ilyen ID-val rendelkező képet, így hibaüzenettel visszatér.|
| Megjegyzés írása. | A felhasználó bejelentkezés után megjegyzést ír egy adott képhez. | A felhasználó bejelentkezik. Ha helytelen a bejelenkezés akkor a rendszer nem enged megjegyzést írni. Felhasználó a megjegyzéssel és az imageId-val megjegyzést szeretne írni az adott ID-val rendelkező képhez. Ha létezik kép ilyen ID-val akkor feltölti a megjegyzést a képhez és válasszal visszatér. |
# Statikus tesztelés és Coding Standard
A statikus tesztelési feladatokat a SonarQube segítségével végezzük el. Ez nem csak a coding rule-ok betartását segíti, de a beépített security check segítségével sok olyan sérülékenységet is előre kijavíthatunk (bele se implementálunk), melyek később komoly biztonsági kockázatokat hordoznak magukban.
Ilyen pl. SQL Injection sérülékenység, broken authentication vagy insecure logging. A dependencyk vizsgálatával, pedig kiszűrhetjük az olyan modulok használatát, melyek ismert sérülékenységeket tartalmaznak. Ebben az esetben vagy frissebb verziójú vagy más modult használunk.
# Teszteléshez felhasznált módszerek
* Code Review
* Manuális tesztelés
* Félautomata tesztelés Postmannel
# C++Parser dinamikus tesztelése
