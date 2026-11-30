# AutoRent – Autókölcsönző cég ügyviteli REST API és webalkalmazás

> **Projektterv:** bérautók flottakezelése, foglalások ütemezése, bérleti szerződések és ügyfélnyilvántartás támogatása MySQL, Node.js, Express és React segítségével.

![MySQL](https://img.shields.io/badge/MySQL-adatbázis-4479A1?logo=mysql&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-backend-339933?logo=nodedotjs&logoColor=white) ![React](https://img.shields.io/badge/React-frontend-149ECA?logo=react&logoColor=white) ![Állapot](https://img.shields.io/badge/%C3%A1llapot-tervez%C3%A9s_alatt-orange)

## 📑 Tartalomjegyzék

1. [A projekt célja](#a-projekt-célja)
2. [Funkcionális követelmények](#funkcionális-követelmények)
3. [Rendszerarchitektúra](#rendszerarchitektúra)
4. [Adatmodell](#adatmodell)
5. [Egyed–kapcsolat diagram](#egyedkapcsolat-diagram)
6. [Adatbázistáblák](#adatbázistáblák)
7. [REST API terv](#rest-api-terv)
8. [React felület](#react-felület)
9. [Projektstruktúra](#projektstruktúra)
10. [Fejlesztési ütemterv](#fejlesztési-ütemterv)
11. [Üzleti szabályok](#üzleti-szabályok)
12. [Tesztelési terv](#tesztelési-terv)
13. [Dokumentáció és források](#dokumentáció-és-források)
14. [Projektcsapat és feladatmegosztás](#projektcsapat-és-feladatmegosztás)
15. [Telepítés és futtatás](#telepítés-és-futtatás)
16. [Átadási feltételek](#átadási-feltételek)

---

## A projekt célja

Az AutoRent egy autókölcsönző cég belső ügyviteli és ügyfélkiszolgáló alkalmazásának **tervezett** megoldása. Kezeli a gépjárműflottát, a kölcsönzői telephelyeket, a bérlőket, a foglalásokat, valamint a járművek kiadását és visszavételét. A React a felhasználói felületet, a Node.js + Express a REST API-t, a MySQL pedig az adatok tartós tárolását biztosítja.

### Célcsoport és oktatási célok

Az alkalmazás tervezett felhasználói az autókölcsönző ügyintézői, flottakezelői és vezetői (valamint opcionálisan a foglalást leadó ügyfelek). A fejlesztési projekt az 5. éves szoftverfejlesztő és -tesztelő technikus vizsgaremekeként gyakoroltatja a relációs adatbázis-tervezést, az összetett SQL-lekérdezéseket (időintervallum-ütközések vizsgálata), a REST API készítését, a modern React komponenseket, az automatizált és manuális tesztelést, valamint a szakmai dokumentálást.

**Tervezett végeredmény:** az ügyintéző rögzíthet és kezelhet járműveket, ellenőrizheti az autók adott időszakra vonatkozó elérhetőségét, rögzítheti az ügyfél adatait (beleértve a jogosítvány számát), kiadhatja a járművet bérbe, majd a visszavételkor lezárhatja a bérlést a kilométeróra-állás és az esetleges plusz díjak rögzítésével. A vezető megtekintheti a flotta kihasználtsági és bevételi statisztikáit.

> [!NOTE]
> Ez a README jelenleg a projekt **tervét** dokumentálja. A backend, a frontend, az adatbázis-scriptek és a Docker-konfiguráció későbbi megvalósítási lépések; jelenleg nem állítjuk, hogy futtatható alkalmazás tartozik a csomaghoz.

## Funkcionális követelmények

| Modul | Elvárt funkció |
|---|---|
| Járműflotta | Bérautók felvitele, szerkesztése, műszaki adatok és napi bérleti díj kezelése |
| Keresés és elérhetőség | Márka, kategória, váltó típusa, napi díj és dátumintervallum szerinti szűrés |
| Flottastátusz | Elérhető, lefoglalt, kiadva (bérlés alatt), szervizben státuszok kezelése |
| Telephelyek | Átvételi és leadási pontok (telephelyek) nyilvántartása |
| Ügyfelek | Bérlők személyes adatainak és vezetői engedélyének kezelése |
| Kölcsönzés / Foglalás | Bérlés rögzítése, átadás-átvétel dokumentálása, díjkalkuláció |
| Statisztika | Flotta kihasználtság, legnépszerűbb kategóriák, havi árbevétel |
| Felhasználók | Adminisztrátor és kölcsönzői ügyintéző szerepkörök |

## Rendszerarchitektúra

```mermaid
flowchart TD
    R["React frontend"] -->|"HTTP / JSON"| N["Node.js + Express REST API"]
    N -->|"SQL"| M[("MySQL")]
    P["phpMyAdmin"] --> M
```

A frontend nem csatlakozik közvetlenül az adatbázishoz. A backend ellenőrzi a kéréseket (pl. dátumok helyessége, jogosultságok), végrehajtja az üzleti szabályokat (ütközésvizsgálat, díjszámítás), majd JSON-választ ad.

## Adatmodell

Az adatmodell a táblák fontosabb oszlopait, adattípusait, valamint az elsődleges (`PK`) és idegen (`FK`) kulcsokat mutatja.

![AutoRent MySQL adatmodell](docs/images/adatmodell.png)

**[Adatmodell megnyitása teljes méretben](docs/images/adatmodell.png)**

## Egyedkapcsolat diagram

Az ER-diagram a rendszer üzleti egyedeit és a közöttük lévő kapcsolatokat mutatja. Egy autóhoz az élettartama során több (`0..N`) kölcsönzési rekord is tartozhat, de ezek időben nem fedhetik át egymást.

![AutoRent egyed-kapcsolat diagram](docs/images/egyed_kapcsolat.png)

**[Egyed–kapcsolat diagram megnyitása teljes méretben](docs/images/egyed_kapcsolat.png)**

## Adatbázistáblák

<details>
<summary><strong>autok</strong> – bérelhető járműflotta</summary>

`id` (PK), `telephely_id` (FK), `rendszam`, `marka`, `tipus`, `evjarat`, `kategoria`, `uzemanyag`, `valto`, `napi_dij`, `kaució`, `kilometer`, `statusz`.

- `rendszam`: egyedi azonosító (`UNIQUE`).
- `kategoria`: pl. `gazdasagos`, `kompakt`, `suv`, `premium`, `kisbusz`.
- `valto`: `manualis` vagy `automata`.
- `statusz`: `elerheto`, `kiadva`, `szervizben`, `inaktiv`.

</details>

<details>
<summary><strong>telephelyek</strong> – átvételi és leadási pontok</summary>

`id` (PK), `megnevezes`, `varos`, `cim`, `nyitvatartas`. Egy telephelyhez több autó és több kiadás/visszavétel is tartozhat.

</details>

<details>
<summary><strong>ugyfelek</strong> – bérlők nyilvántartása</summary>

`id` (PK), `nev`, `telefon`, `email`, `lakcim`, `jogositvany_szam`, `szuletesi_datum`.

- `jogositvany_szam`: egyedi azonosító, a bérlés megkezdésének feltétele.
- Egy ügyfél több különböző időpontban is bérelhet járművet.

</details>

<details>
<summary><strong>kolcsonzesek</strong> – foglalások és aktív/lezárt bérlések</summary>

`id` (PK), `auto_id` (FK), `ugyfel_id` (FK), `felhasznalo_id` (FK), `atvetel_telephely_id` (FK), `leadas_telephely_id` (FK), `kezdet_datum`, `vege_datum`, `tenyleges_leadas_datum`, `kezdo_km`, `zaro_km`, `vegosszeg`, `statusz`.

- `statusz`: `foglalt`, `aktiv` (kiadva), `lezart`, `torolt`.
- Az `atvetel_telephely_id` és `leadas_telephely_id` lehetővé teszi az egyirányú (másik városban történő) leadást is.

</details>

<details>
<summary><strong>felhasznalok</strong> – rendszerhasználók (munkatársak)</summary>

`id` (PK), `nev`, `email`, `jelszo_hash`, `szerepkor`.

- `szerepkor`: `admin` vagy `ugyintezo`.
- A jelszót csak ellenőrzésre alkalmas, korszerű hash formájában (pl. `bcrypt`) szabad tárolni.

</details>

## REST API terv

| Metódus | Végpont | Feladat |
|---|---|---|
| `GET` | `/api/autok` | Bérautók listázása |
| `GET` | `/api/autok/:id` | Egy jármű részletes adatlapja |
| `POST` | `/api/autok` | Új autó felvitele a flottába |
| `PUT` | `/api/autok/:id` | Jármű adatainak teljes módosítása |
| `PATCH` | `/api/autok/:id/statusz` | Jármű státuszának módosítása (pl. szervizbe küldés) |
| `DELETE` | `/api/autok/:id` | Jármű törlése / inaktiválása, ha nincs aktív foglalása |
| `GET` | `/api/autok/elerheto` | Szabad autók keresése `kezdet` és `vege` dátum alapján |
| `POST` | `/api/kolcsonzesek` | Új foglalás / kölcsönzés rögzítése |
| `PATCH` | `/api/kolcsonzesek/:id/kiadas` | Jármű átadása az ügyfélnek (`foglalt` -> `aktiv`) |
| `PATCH` | `/api/kolcsonzesek/:id/visszavetel` | Jármű visszavétele, záró km és végösszeg rögzítése |

Későbbi végpontcsoportok: `/api/ugyfelek`, `/api/telephelyek`, `/api/statisztikak`, `/api/auth`.

<details>
<summary><strong>Példa HTTP-kérés és tervezett válasz (szabad autók lekérdezése)</strong></summary>

```http
GET /api/autok/elerheto?kezdet=2026-06-10&vege=2026-06-15&kategoria=kompakt
```

```json
[
  {
    "id": 4,
    "rendszam": "AA-BC-123",
    "marka": "Skoda",
    "tipus": "Octavia",
    "evjarat": 2023,
    "kategoria": "kompakt",
    "valto": "automata",
    "napi_dij": 18500,
    "kaucio": 100000,
    "statusz": "elerheto"
  }
]
```

</details>

## React felület

A tervezett oldalak: **vezérlőpult (mai kiadások/visszavételek)**, **járműflotta lista**, **autó adatlap és naptár**, **új autó felvitele**, **ügyfelek**, **kölcsönzések kezelése**, **statisztikák** és **bejelentkezés**. A felületek külön jelezzék a betöltés, mentés, sikertelen kérés és üres találat állapotát.

## Projektstruktúra

```text
AutoRent/
├── Backend/
│   └── src/
│       ├── config/
│       ├── routes/
│       ├── controllers/
│       ├── services/
│       ├── models/
│       ├── middleware/
│       └── app.js
├── Frontend/
│   └── src/
├── database/
│   ├── schema.sql
│   └── seed.sql
├── docs/
│   └── images/
│       ├── adatmodell.png
│       └── egyed_kapcsolat.png
├── compose.yaml
└── README.md
```

*A fenti fa a későbbi teljes alkalmazás célstruktúrája. A most átadott dokumentációs csomag a README-t és a két képet tartalmazza.*

## Fejlesztési ütemterv

| Szakasz | Tanóra |
|---|---:|
| Követelmények és specifikáció | 3 |
| Adatbázis-tervezés (ER-modell, normalizálás) | 6 |
| MySQL és SQL-lekérdezések (időintervallum-szűrés) | 6 |
| Express előkészítése és struktúra kialakítása | 3 |
| Bérautók és telephelyek REST API | 9 |
| Elérhetőség-keresés és szűrési logika | 6 |
| Ügyfelek és kölcsönzési folyamat (kiadás/visszavétel) | 9 |
| React alapok és komponensstruktúra | 6 |
| React–API integráció és foglalási űrlapok | 9 |
| Hitelesítés (JWT) és szerepkör-alapú jogosultságok | 6 |
| Docker és automatizált / manuális tesztelés | 6 |
| Dokumentáció és vizsgaremek védés előkészítése | 6 |
| **Összesen** | **75** |

## Üzleti szabályok

- Egy járművet nem lehet kétszer lefoglalni vagy kiadni ugyanarra az időintervallumra (átfedő dátumok tiltása).
- A bérlés kezdő dátuma nem lehet korábbi a mai napnál, a végdátumnak pedig későbbre kell esnie a kezdő dátumnál.
- Szervizben lévő (`szervizben`) vagy inaktív autó nem foglalható és nem adható ki.
- A bérleti díj kalkulációja a megkezdett napok száma és az autó aktuális `napi_dij` értéke alapján történik, amely késedelmes visszavétel esetén módosulhat.
- Visszavételkor a `zaro_km` nem lehet kisebb a `kezdo_km` értéknél.
- A backend minden bemeneti adatot ellenőriz, és paraméterezett SQL-lekérdezéseket használ az SQL injection ellen.
- A jármű kiadása/visszavétele és a kapcsolódó autó-státusz, illetve kilométeróra-állás frissítése **egy adatbázis-tranzakcióban** történik.
- A lezárt kölcsönzési szerződések adatainak megőrzése elsőbbséget élvez; bérlési előzménnyel rendelkező autó vagy ügyfél nem törölhető fizikailag, csak inaktiválható.

## Tesztelési terv

- [ ] Az adatbázis táblái, megszorításai és idegen kulcsai hibátlanul létrejönnek.
- [ ] `GET /api/autok` visszaadja a flottát.
- [ ] Hibás vagy nem létező azonosítóra `404` státuszkód érkezik.
- [ ] Új jármű felvitele után `201` státuszkód érkezik, duplikált rendszám esetén `409` (Conflict).
- [ ] Ütköző dátumintervallumra leadott foglalási kérést a backend elutasítja (`400` vagy `409`).
- [ ] Visszavételkor a kezdőnél kisebb záró kilométeróra-állásra validációs hiba érkezik.
- [ ] A React felület helyesen megjeleníti az adott időszakra szabad autókat.
- [ ] Sikertelen tranzakció (pl. megszakadt visszavételi folyamat) után az adatbázis állapota változatlan marad.
- [ ] A Docker Compose szolgáltatásai (MySQL, backend, frontend) sikeresen elindulnak.

## Dokumentáció és források

- [Express útvonalkezelés](https://expressjs.com/en/guide/routing/)
- [React hivatalos oktatóanyag](https://react.dev/learn)
- [MySQL tranzakciók (InnoDB)](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-model.html)
- [Docker Compose dokumentáció](https://docs.docker.com/compose/gettingstarted/)

## Projektcsapat és feladatmegosztás

Háromfős vizsgaremek-csoport esetén az alábbi felelősségi körök alkalmazhatók. A tervezés és a tesztelés közös feladat; a szerepkörök a fejlesztés során rugalmasan támogathatják egymást.

| Szerepkör | Elsődleges feladat |
|---|---|
| Adatbázis-fejlesztő | ER-modell, SQL-scriptek, indexek, kulcsok, tesztadatok generálása |
| Backend-fejlesztő | Express API, ütközésvizsgálati logika, tranzakciók, hitelesítés, API-tesztek |
| Frontend-fejlesztő | React felület, foglalási naptár és űrlapok, API-integráció, E2E/felhasználói tesztek |

### Verziókezelési munkamenet

1. Egy feladathoz külön fejlesztői ág (`feature/...`) készül.
2. A módosítást a fejlesztő teszteli és dokumentálja.
3. Pull requestben történik a kódellenőrzés a csapattársak által.
4. A jóváhagyott változtatás a `main` ágba kerül.
5. A projekt készültségi állapota a README tesztelési ellenőrzőlistájában követhető.

## Telepítés és futtatás

> [!IMPORTANT]
> **Ez a fejezet előkészítés.** A jelenlegi dokumentációs csomag még nem tartalmazza a futtatáshoz szükséges backend- és frontend-projektet, illetve a `compose.yaml` fájlt. Az alábbi eljárás csak a megvalósítás után lesz használható.

### Tervezett fejlesztői környezet

- Node.js (LTS verzió) és npm
- MySQL 8.x adatbázis-szerver
- Visual Studio Code
- Postman vagy Insomnia (API-végpontok teszteléséhez)
- Docker Desktop és Docker Compose (konténeres futtatáshoz)

### Tervezett indítási folyamat

1. A GitHub-repozitórium klónozása.
2. Környezeti változók beállítása a `.env.example` fájl alapján.
3. A MySQL-adatbázis inicializálása a `database/schema.sql` és `database/seed.sql` fájlokkal.
4. A Node.js backend függőségeinek telepítése (`npm install`) és a szerver indítása.
5. A React frontend függőségeinek telepítése (`npm install`) és a fejlesztői szerver indítása.
6. A REST API végpontok és a böngészős felület működésének ellenőrzése.

A pontos parancsokat a tényleges projektfájlok elkészítése után dokumentáljuk, hogy a README ne tartalmazzon nem működő utasításokat.

## Átadási feltételek

Az 1.0-s verzió (vizsgaremek) akkor tekinthető elkészültnek, ha:

- [ ] Az adatbázis új környezetben létrehozható és feltölthető tesztadatokkal.
- [ ] A REST API összes tervezett végpontja dokumentált és tesztelt.
- [ ] A React felület támogatja a szabad bérautók keresését, a foglalást, valamint a kiadás-visszavétel folyamatát.
- [ ] A kölcsönzés során az ütközésvizsgálat és az adatbázis-tranzakció megakadályozza a dupla foglalást és a félkész állapotot.
- [ ] A jogosulatlan hozzáférést a backend visszautasítja.
- [ ] Az alkalmazás dokumentált módon elindítható.
- [ ] Elkészült a tesztjegyzőkönyv és a vizsgaremek-bemutató prezentáció.

### Értékelés

| Terület | Pont |
|---|---:|
| Adatbázis és SQL | 20 |
| Node.js REST API | 25 |
| React frontend | 20 |
| Integráció | 15 |
| Tesztelés és hibakezelés | 10 |
| Dokumentáció és projektvédés | 10 |
| **Összesen** | **100** |

---

[⬆ Vissza a tartalomjegyzékhez](#tartalomjegyzék)
