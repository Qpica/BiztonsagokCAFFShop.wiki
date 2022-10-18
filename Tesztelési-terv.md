# Funkcionális tesztelés
A rendszer funkcionalitásainak a tesztelése.
| Teszteset                  | Leírás                                         | Elvárt kimenet              |
| :---                      |    :----                                      |          :---              |
| Felhasználó regisztrációja a rendszerbe| A felhasználó megadja a regisztrációs adatait a rendszernek.| Felhasználóduplikáció és a helyes adatok ellenőrzése után a rendszer beregisztrálja a felhasználót és ezután logolás is történik.                      |
| Felhasználó bejelentkezése | Egy felhasználó bejelentkezik a rendszerbe, helyes adatokkal| Siker                       |
| Felhasználó bejelentkezése helytelen adatokkal | Egy felhasználó bejelentkezik a rendszerbe, rossz email/jelszóval| Fail                       |
| Felhasználó bejelentkezése | Egy felhasználó bejelentkezik a rendszerbe, helyes adatokkal| Siker                       |
| Felhasználó bejelentkezése | Egy felhasználó bejelentkezik a rendszerbe, helyes adatokkal| Siker                       |
| Felhasználó bejelentkezése | Egy felhasználó bejelentkezik a rendszerbe, helyes adatokkal| Siker                       |
# Statikus tesztelés
Statikus tesztelés a SonarQube felhasználásával.
# Teszteléshez felhasznált módszerek
* Code Review
* Manuális tesztelés
* Félautomata tesztelés Postmannel