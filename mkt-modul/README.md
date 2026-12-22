# MKT modul (régi MKT lakáskészülékek Codefon központon): visszafejtett nyákrajz

A modul a Codefon központ digitális vonalát fordítja le a régi, analóg MKT (1+n)
lakáskészülékeknek. Akkor építik be, ha a régi MKT központot Codefonra cserélik, de a
lakáskészülékek maradnak. A központ felé úgy viselkedik, mint egy Codefon készülék.

- Ez a példány **16 lakásos**; ugyanez a panel 32 lakásosra is beültethető (U8, U9 és a
  hozzájuk tartozó lakáskörök). A 32 lakásos nincs mérve.
- Mérve 2026. decemberében, szkóppal, **proxis kispaneles** központon, J6 = 1, az 1-es lakást hívva.

| Hely | Tartalom |
|---|---|
| [`pcbtracer/MKT-modul/`](pcbtracer/MKT-modul/) | a [PCB Tracer](https://pcbtracer.com) projekt (nyisd meg projektként ezt a mappát) |
| [`images/`](pcbtracer/MKT-modul/images/) | a két oldal igazított fotója: [előlap](pcbtracer/MKT-modul/images/front_DSCN0469_aligned.jpg), [hátlap, tükrözve](pcbtracer/MKT-modul/images/back_DSCN0468_mirrored_aligned.jpg) |
| [`netlists/`](pcbtracer/MKT-modul/netlists/) | netlista |

A rajz első változatát (padok, alkatrészek, a látható sávok egy része) AI (Claude) készítette a két fotóból, a többi
bekötés kézzel, mérések alapján került bele.
A csak a 32 lakásos változatban beültetett alkatrészek megjegyzése `[beültetés: csak 32 lakásos]` címkével kezdődik.

[![Előlap](pcbtracer/MKT-modul/images/front_DSCN0469_aligned.jpg)](pcbtracer/MKT-modul/images/front_DSCN0469_aligned.jpg)

## Bekötés

| kapocs | hova megy |
|---|---|
| J1 L+, L− | a Codefon vonal két ága; a modul innen kap tápot is, az L− a GND |
| J1 K | az MKT készülékek közös kapcsa |
| J1 I | két modul összekötése (I–I) |
| J2, J3 (L1–L16) | a lakások egyéni vezetékei |
| J4, J5 (L17–L32) | ugyanez a 32 lakásos változatban, forrasztási padokon |
| J6 | jumper: hányas lakásszámtól számoz a modul (1-es állásban az L1 az 1-es lakás) |

Az MKT készülék kapcsai a Comelit Kaputelefon Szerviz rajza szerint (Tesla MKT-LC): **3** = egyéni
(→ L1…), **6** = közös (→ K), **1** = zárnyitó. Külön nyitóvezeték nélkül az 1-est és a 6-ost össze
kell kötni, a gomb ilyenkor a vonalat zárja rövidre. (Egy ilyen készülék rajza: [`lakastelefon-MKT/`](../lakastelefon-MKT/).) A csengőkör 470 nF sorban a hallgatóval,
és a hallgató a kagylóban van: **kagyló nélkül a modul nem találja meg a készüléket** (OFF, mérve).

## A PIC (U5, PIC16F505) lábai

| láb | netnév | szerep |
|---|---|---|
| RC1 (9) | `VONAL_VETEL` | a vonal bitjei, a vonallal azonos irányban |
| RC2 (8) | `VONAL_ADAS` | adás a központnak (29,46 kHz); beszéd alatt állandó magas: él a beszéderősítő |
| RC3 (7) | `UM66_TAP` | az UM66T19L csengődallam tápja (a rajzból és a dallamból, nem mérve) |
| RC4 (6) | `LAKAS_LEHUZAS` | a Q4-en át a lakásvezetékeket a GND-re húzza |
| RC5 (5) | `KESZULEK_VALASZ` | áram a Q4-en (küszöb számolva kb. 2,9 mA): a készülék válasza a keresésre |
| RB4 (3) | `KAGYLO` | alacsony = felvéve; csak akkor érvényes, amikor a lakás tápot kap |
| RB5 (2) | `NYITOGOMB` | alacsony = nyomva (a lakások tápja számolva kb. 1,2 V alatt) |
| RC0, RB2, RB1, RB0 | `STROBE`, `DATA`, `CLOCK`, `OE_4094` | a 4094 (U4), ami a lakást választja a 4051-eseken át |

A 4094 hívásonként előbb 9 bájtot kap, ebből arra következtetünk, hogy a modul a J6-ot minden
hívásnál újra leolvassa. Az OE nyugalomban magas.

Az RB5-ön a vonal bitjei és csengetés alatt a dallam is megjelenik. A PIC ezekre nem küld nyitójelet.

## Egy hívás menete

Az idők a központ keretének **kezdetétől** számítanak (a keret vége 29,3 ms).

| idő | mi történik | hol látszik |
|---|---|---|
| 32–58 ms | a Q4 a GND-re húzza a lakásvezetékeket | RC4 |
| 58–83 ms | a lakás tápot kap, kb. 13,7 V | L1 |
| 83 ms | a Q4 megint húz, a készülék 470 nF-ja kisül: kb. 0,18 ms-os impulzus = **van készülék** | RC5 |
| 83–118 ms | **jelenlét** a központnak | RC2, L+ |
| 345 ms-tól | csengetés (UM66T19L, Für Elise) | RC5, RB5 |
| felvétel | az RB4 leesik, 1 ms-on belül indul a felvétel jele; a központ `0`-s kerete kb. 27 ms-mal a jel vége után jön | RB4, RC2 |
| beszéd | a vonal 10,5 V, az RC2 magas | L+, RC2 |
| nyitógomb | egy nyitójel nyomásonként, a nyomva tartás nem ismétli; az RC2 utána kb. 0,45 s-ig alacsony volt | RB5, RC2 |
| letétel | az RB4 visszamegy, 1 ms-on belül indul a letétel jele | RB4, RC2 |

A küldött jelek ugyanazok, mint a Codefon készüléké:

| jel | hossz |
|---|---|
| jelenlét, felvétel, letétel | 1024 periódus, 34,8 ms |
| nyitás | 3072 periódus, 104,3 ms |

**Nincs készülék a lakáson:** az RC5 néma, az RC4 83 ms-tól még 573 ms-ig húz, aztán az OE 51 ms-ra
leesik. Jelenlét nincs, a központ OFF-ot ír ki.

## Túl korai felvétel

A felvétel legkorábbi jó ideje a mérésekben 0,48 s volt. Előtte két eltérő hibát láttunk:

- **A kagyló már a hívás előtt fel van véve** (1 felvétel): jelenlét megy, felvételjel nem, csengetés
  sincs. Az RB4 0,70 s-nál visszamegy magasra, a modul valószínűleg elengedi a lakást. A nyitógomb és
  a letétel ezután hatástalan, a hívást a készülékről nem lehet bontani.
- **Felvétel a jelenlét alatt vagy közvetlenül utána** (2 felvétel; a felvételjel 118, illetve 161 ms-nál
  indult): a központ nem válaszol rá, a nyitójeleket sem veszi figyelembe. A későbbi letételt **felvételnek
  érti** (a `0`-s keret bitjei 1,60 ms-osak, mint felvételkor; letételkor 1,66–1,68 ms), és a vonal
  beszédbe megy át. Hogy ilyenkor a kagylót vették-e fel ennyire korán, vagy a villa érintkezője mozdult meg,
  nem tudjuk.

A mérőszonda nem ok: az U5 2-es lábán lévő szondával is volt hibátlan hívás.

## Nyitott

- Az RC3 szkóppal.
- Két modul az I kapcson összekötve; a 32 lakásos változat.
