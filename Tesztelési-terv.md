# Funkcionális tesztelés
A rendszer funkcionalitásainak a tesztelése.
| Teszteset                  | Leírás                                         | Elvárt kimenet              |
| :---                      |    :----                                      |          :---              |
| Felhasználó regisztrációja a rendszerbe.| A felhasználó megadja a regisztrációs adatait a rendszernek.| Felhasználóduplikáció és a helyes adatok ellenőrzése után a rendszer beregisztrálja a felhasználót és ezután logolás is történik.                      |
| Felhasználó bejelentkezése a rendszerbe helytelen adatokkal | Egy felhasználó helytelen felhasználói adatok megadásával bejelentkezik a rendszerbe. | A felhasználó létezése az adatok helyességének ellenőrzése után a rendszer (logolás után) helytelen adatok miatt nem ad vissza tokent. (tehát **semmit** nem ad vissza) |
| Felhasználó bejelentkezése a rendszerbe helyes adatokkal |  Egy felhasználó helyes felhasználói adatok megadásával bejelentkezik a rendszerbe.| A felhasználó létezése az adatok helyességének ellenőrzése után a rendszer logol majd visszaad egy tokent a felhasználónak.                     |
| Felhasználó hitelesítése | Felhasználó által beadott token ellenőrzése. | Token helyességétől függetlenül visszaad egy státuszt. Helyes token esetén engedélyezett a belépés, helytelen token esetén a belépést elutasítja a rendszer. Logolás történik mindeközben.                       |
| Helyes kép feltöltése a felhasználó által (miután bejelentkezett) | Egy felhasználó feltölt egy helyes képet a rendszerbe.| Hitelesítés és a beküldött adat(kép) ellenőrzése után a hitelesítés és az adat is megfelel a követelményeknek, ezért a rendszer feltölti a képet és visszaad egy kép ID-t.       |
| Helytelen kép feltöltése a felhasználó által (miután bejelentkezett) | Egy felhasználó feltölt egy helytelen "képet" a rendszerbe.| Hitelesítés és a beküldött adat ellenőrzése után a rendszer az adat ellenőrzése során nem találta a feltöltött adatot(képet) helyesnek, ezért hibaüzenettel válaszol |

| Felhasználó bejelentkezése | Egy felhasználó bejelentkezik a rendszerbe, helyes adatokkal| Siker                       |
# Statikus tesztelés
Statikus tesztelés a SonarQube felhasználásával.
# Teszteléshez felhasznált módszerek
* Code Review
* Manuális tesztelés
* Félautomata tesztelés Postmannel