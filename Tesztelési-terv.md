# Funkcionális tesztelés
A rendszer funkcionalitásainak a tesztelése. A tesztesetek a fejlesztés során bővülhetnek még.
| Teszteset                  | Leírás                                         | Elvárt kimenet              |
| :---                      |    :----                                      |          :---              |
| Felhasználó regisztrációja a rendszerbe.| A felhasználó megadja a regisztrációs adatait a rendszernek.| Felhasználóduplikáció és a helyes adatok ellenőrzése után a rendszer beregisztrálja a felhasználót és ezután logolás is történik.                      |
| Felhasználó bejelentkezése a rendszerbe helytelen adatokkal | Egy felhasználó helytelen felhasználói adatok megadásával bejelentkezik a rendszerbe. | A felhasználó létezése az adatok helyességének ellenőrzése után a rendszer (logolás után) helytelen adatok miatt nem ad vissza tokent. (tehát **semmit** nem ad vissza) |
| Felhasználó bejelentkezése a rendszerbe helyes adatokkal |  Egy felhasználó helyes felhasználói adatok megadásával bejelentkezik a rendszerbe.| A felhasználó létezése az adatok helyességének ellenőrzése után a rendszer logol majd visszaad egy tokent a felhasználónak.                     |
| Felhasználó hitelesítése | Felhasználó által beadott token ellenőrzése. | Token helyességétől függetlenül visszaad egy státuszt. Helyes token esetén engedélyezett a belépés, helytelen token esetén a belépést elutasítja a rendszer. Logolás történik mindeközben.                       |
| Helyes kép feltöltése a felhasználó által. (miután bejelentkezett) | Egy felhasználó feltölt egy helyes képet a rendszerbe.| Hitelesítés és a beküldött adat(kép) ellenőrzése után a hitelesítés és az adat is megfelel a követelményeknek, ezért a rendszer feltölti a képet és visszaad egy kép ID-t. Az eseményeket logolja.       |
| Helytelen kép feltöltése a felhasználó által. (miután bejelentkezett) | Egy felhasználó feltölt egy helytelen "képet" a rendszerbe.| Hitelesítés és a beküldött adat ellenőrzése után a rendszer az adat ellenőrzése során nem találta a feltöltött adatot(képet) helyesnek, ezért hibaüzenettel válaszol. A hiba logolása megtörténik. |
| Létező kép letöltése a felhasználó által. | A felhasználó bejelentkezés után letölt egy, a rendszerben létező képet. | A felhasználó bejelentkezik. Ha helytelen a bejelenkezés akkor a rendszer nem enged képet letölteni. Felhasználó a hitelesítési tokennel és az imageId-val képet tölt le. Ha a token valid és az imageId létezik, a válasz tartalmazza a képet raw adat formában. A letöltés logolásra kerül. |
| Nem létező kép letöltése a felhasználó által. | A felhasználó bejelentkezés után le szeretne tölteni egy nem létező ID-val rendelkező képet. | A felhasználó bejelentkezik. Ha helytelen a bejelenkezés akkor a rendszer nem enged képet letölteni. Felhasználó a hitelesítési tokennel és az imageId-val képet szeretne letölteni, azonban a rendszer nem talál ilyen ID-val rendelkező képet, így hibaüzenettel visszatér. A hibáról log készül.|
| Megjegyzés írása. | A felhasználó bejelentkezés után megjegyzést ír egy adott képhez. | A felhasználó bejelentkezik. Ha helytelen a bejelenkezés akkor a rendszer nem enged megjegyzést írni. Felhasználó a megjegyzéssel és az imageId-val megjegyzést szeretne írni az adott ID-val rendelkező képhez. Ha létezik kép ilyen ID-val akkor feltölti a megjegyzést a képhez és válasszal visszatér. Az eseményekről log készül. |
# Statikus tesztelés és Coding Standard
A statikus tesztelési feladatokat a SonarQube segítségével végezzük el. Ez nem csak a coding standar betartását segíti, de a beépített security check segítségével sok olyan sérülékenységet is előre kijavíthatunk (bele se implementálunk), melyek később komoly biztonsági kockázatokat hordoznak magukban.
Ilyen pl. SQL Injection sérülékenység, broken authentication vagy insecure logging. A dependencyk vizsgálatával, pedig kiszűrhetjük az olyan modulok használatát, melyek ismert sérülékenységeket tartalmaznak. Ebben az esetben frissebb verziójú vagy más modult használunk.
Az implementáció során a statikus elemző által kimutatott összes biztonsági sérülékenységet, bugot javítunk, nem kerülhet ki éles környezetbe olyan kód, mely ilyen típusú, ismert hibákat tartalmaz. A "code smell" típusú hibák manuális elemzés után, megfelelő indok esetén benne maradhatnak, amennyiben a rendszer biztonságát nem veszélyeztetik.
## Sonarqube eredménye
A Sonarqube-t egyszerűen futtattuk docker segítségével majd pedig a projektben apró konfigurálások után (build.gradle) lehetett is használni. Az eredmény a következő lett:
![](https://github.com/Qpica/BiztonsagokCAFFShop/blob/main/Docs/wikiImages/sonarResultOverview.JPG)
Látszódik, hogy 27 bugot talált a sonar illetve egy vulnerability-t, ami számunkra különösen fontos. Ezen kívül 114 Code Smells-t talált. Mindezt 1800 kódsoron belül.

Az összes bug egy "figyelmetlenséghez" köthető: Egy változó értéke nem lett ellenőrizve, hogy null-e, mielőtt hivatkoztak annak a változó értékére:
![](https://github.com/Qpica/BiztonsagokCAFFShop/blob/main/Docs/wikiImages/oneBug.JPG)
Ezt valóban érdemes megtenni, hiszen null érték esetén komoly gondokat okozhat. Többfajta bug-ot nem talált a sonar.

Egy vulnerability volt, mégpedig egy hardcoded secret:
![](https://github.com/Qpica/BiztonsagokCAFFShop/blob/main/Docs/wikiImages/vulnerability.JPG)
![](https://github.com/Qpica/BiztonsagokCAFFShop/blob/main/Docs/wikiImages/vulnerability2.JPG)
A sonar erre egy bővebb leírást is ad, miért tartja sebezhetőnek a programot emiatt:
![](https://github.com/Qpica/BiztonsagokCAFFShop/blob/main/Docs/wikiImages/why.JPG)

A megoldás erre a problémára az lenne, hogy egy külön fájlban tároljuk a titkot (jelszót). Aki pedig szeretne ehhez a jelszóhoz hozzáférni, hozzáférést kell biztosítani a fájlhoz.

Végezetül 114db Code Smells-t talált a sonar. Ezeknek a megítélése elég szubjektív, viszont van egy két javaslat amit érdemes megfogadni, viszont hiba általában nem származik belőle. Például jelezte a sonar, hogy feleslegesen hívtunk .toString() metódust egy változón, ugyanis a Formatter ezt elvégzi helyettünk:
![](https://github.com/Qpica/BiztonsagokCAFFShop/blob/main/Docs/wikiImages/codeSmell.JPG)

Összességében nagy hibát szerencsére nem talált a sonar, de mindenképpen hasznos volt lefuttatni és ellenőrizni. 


# Natív CAFF Parser dinamikus tesztelése
A natív komponens dinamikus analíziséhez a **Valgrind** elemző szoftvert fogjuk használni. Segítségével különböző memória menedzsment hibákat tudunk felfedezni, melyek adott esetben a program összeomlásához vezetnek, vagy lehetővé tehetik rosszindulatú kódok futtatását. (pl. Nem felszabadított területre injektált kód futtatása)
A fejlesztés során a dinamikus tesztelés által kimutatott összes memória kezelési hibát javítjuk, csak az elemző szoftver által biztonságosnak mutatott kód kerülhet ki éles környezetbe.

# Integrációs tesztelés

Az integrációs tesztelést a Postman segítségével végeztük. A következő táblázatban az egyes endpointok láthatók, a típusával, a hozzájuk tartozó paraméterekkel és az visszaadott válasszal együtt.

| Teszteset                  | Leírás                                         | Elvárt kimenet              |
| :---                      |    :----                                      |          :---              |
| Felhasználó regisztrációja a rendszerbe.| A felhasználó megadja a regisztrációs adatait a rendszernek.| Felhasználóduplikáció és a helyes adatok ellenőrzése után a rendszer beregisztrálja a felhasználót és ezután logolás is történik.                      |
| Felhasználó bejelentkezése a rendszerbe helytelen adatokkal | Egy felhasználó helytelen felhasználói adatok megadásával bejelentkezik a rendszerbe. | A felhasználó létezése az adatok helyességének ellenőrzése után a rendszer (logolás után) helytelen adatok miatt nem ad vissza tokent. (tehát **semmit** nem ad vissza) |
| Felhasználó bejelentkezése a rendszerbe helyes adatokkal |  Egy felhasználó helyes felhasználói adatok megadásával bejelentkezik a rendszerbe.| A felhasználó létezése az adatok helyességének ellenőrzése után a rendszer logol majd visszaad egy tokent a felhasználónak.                     |
| Felhasználó hitelesítése | Felhasználó által beadott token ellenőrzése. | Token helyességétől függetlenül visszaad egy státuszt. Helyes token esetén engedélyezett a belépés, helytelen token esetén a belépést elutasítja a rendszer. Logolás történik mindeközben.                       |
| Helyes kép feltöltése a felhasználó által. (miután bejelentkezett) | Egy felhasználó feltölt egy helyes képet a rendszerbe.| Hitelesítés és a beküldött adat(kép) ellenőrzése után a hitelesítés és az adat is megfelel a követelményeknek, ezért a rendszer feltölti a képet és visszaad egy kép ID-t. Az eseményeket logolja.       |
| Helytelen kép feltöltése a felhasználó által. (miután bejelentkezett) | Egy felhasználó feltölt egy helytelen "képet" a rendszerbe.| Hitelesítés és a beküldött adat ellenőrzése után a rendszer az adat ellenőrzése során nem találta a feltöltött adatot(képet) helyesnek, ezért hibaüzenettel válaszol. A hiba logolása megtörténik. |
| Létező kép letöltése a felhasználó által. | A felhasználó bejelentkezés után letölt egy, a rendszerben létező képet. | A felhasználó bejelentkezik. Ha helytelen a bejelenkezés akkor a rendszer nem enged képet letölteni. Felhasználó a hitelesítési tokennel és az imageId-val képet tölt le. Ha a token valid és az imageId létezik, a válasz tartalmazza a képet raw adat formában. A letöltés logolásra kerül. |
| Nem létező kép letöltése a felhasználó által. | A felhasználó bejelentkezés után le szeretne tölteni egy nem létező ID-val rendelkező képet. | A felhasználó bejelentkezik. Ha helytelen a bejelenkezés akkor a rendszer nem enged képet letölteni. Felhasználó a hitelesítési tokennel és az imageId-val képet szeretne letölteni, azonban a rendszer nem talál ilyen ID-val rendelkező képet, így hibaüzenettel visszatér. A hibáról log készül.|
| Megjegyzés írása. | A felhasználó bejelentkezés után megjegyzést ír egy adott képhez. | A felhasználó bejelentkezik. Ha helytelen a bejelenkezés akkor a rendszer nem enged megjegyzést írni. Felhasználó a megjegyzéssel és az imageId-val megjegyzést szeretne írni az adott ID-val rendelkező képhez. Ha létezik kép ilyen ID-val akkor feltölti a megjegyzést a képhez és válasszal visszatér. Az eseményekről log készül. |