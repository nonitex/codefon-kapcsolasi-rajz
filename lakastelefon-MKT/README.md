# MKT lakástelefon (SC-AP1122, ANDALUZIA(MKT) 1.3): visszafejtett nyákrajz

Analóg, MKT (1+n) rendszerű lakáskészülék panelje. Codefon központon csak [MKT illesztő modullal](../mkt-modul/) működik.
A rajz két igazított fotó alapján készült: az első változatot (padok, sávok, alkatrészek) AI (Claude) rajzolta
a képekről, utána kézzel javítva és részben kicsipogva.

| Hely | Tartalom |
|---|---|
| [`pcbtracer/MKT-lakaskeszulek/`](pcbtracer/MKT-lakaskeszulek/) | a [PCB Tracer](https://pcbtracer.com) projekt (nyisd meg projektként ezt a mappát) |
| [`images/`](pcbtracer/MKT-lakaskeszulek/images/) | a két oldal igazított fotója: [előlap](pcbtracer/MKT-lakaskeszulek/images/front_DSCN0480_aligned.jpg), [hátlap, tükrözve](pcbtracer/MKT-lakaskeszulek/images/back_DSCN0478_mirrored_aligned.jpg) |
| [`netlists/`](pcbtracer/MKT-lakaskeszulek/netlists/) | netlista |
| [`aquincum_andaluzia_szerelesi_segedlet.pdf`](aquincum_andaluzia_szerelesi_segedlet.pdf) | szerelési segédlet a két bekötés rajzával (nem saját anyag, a repó licence nem vonatkozik rá) |

[![Előlap](pcbtracer/MKT-lakaskeszulek/images/front_DSCN0480_aligned.jpg)](pcbtracer/MKT-lakaskeszulek/images/front_DSCN0480_aligned.jpg)

## Bekötés

| Kapocs (CN1) | Régi TESLA készüléken | Szerep |
|---|---|---|
| Z | 1 | segédvezeték a zárnyitáshoz, minden lakásnál közös |
| A | A | ajtócsengő, a lakásajtónál lévő nyomógombon át; a panelen közvetlenül a hangszóróra megy |
| K- | 6 | közös |
| L+ | 3 | a lakás egyedi vezetéke |

**A J1 jumper (2H)** a K- és a Z kapcsot köti össze:

| | 1+n (nincs Z vezeték) | külön Z vezetékkel |
|---|---|---|
| J1 | feltéve | **le kell húzni** |
| Bekötve | K-, L+ | Z, K-, L+ |
| A zárnyitó gomb | az L+ és a K- vezetéket zárja rövidre | az L+ vezetéket a Z-re köti |

Ha a Z vezeték be van kötve és a jumper fent marad, a közös Z és K vezeték az egész házban összezáródik.
Codefon MKT modulhoz az 1+n bekötés való. A kapcsok és a két bekötés forrása a
[szerelési segédlet](aquincum_andaluzia_szerelesi_segedlet.pdf).

**A kagyló vezetékei (CN2):** piros = m+, fekete = m-, zöld = sp+, sárga = sp-.

## Kapcsolók

- **SW1, kagylókapcsoló:** felemelt kagylónál zár, és az L+ vezetéket a BR1 hídra köti; letett kagylónál bont.
- **SW2, zárnyitó gomb:** amíg le van nyomva, az L+ vezetéket a Z-re köti.
- **SW3, hangerő:** felső állásban (1-2) rövidre zárja az R6-ot, ez a hangosabb; alsó állásban (2-3) az R6
  (1,5 kΩ) sorban marad, ez a halkabb.

## Működés (a rajzból, szkóppal nincs mérve)

- **Hallgató és csengetés:** L+ → C5 → SW3 vagy R6 → C4 → hangszóró (CN2 sp) → K-. Ez az út a kagylókapcsolótól
  független, így letett kagylónál is szól.
- **Mikrofon:** felemelt kagylónál a BR1 hídról az R2 és az R1 táplálja (szűrés: C1), a jele a C2-n át a T2, T1
  erősítőre jut, ami a vonal áramát változtatja (R4, 22 Ω).

## Mi biztos és mi nem

- **Kicsipogva:** a BR1 és a T1 teste alatt futó, takart sáv, mindhárom kapcsoló, a BR1 (−) hálózata (R3, R4, C1, CN2 m-),
  a T2 bázisa (R3, R5, C2), és a T1 kollektora, a T2 emittere és az R4 közös pontja. A többi sáv a fotóról van.
- **Mérve:** R1, R2, R4 értéke; T1 és T2 bázis-emitter átmenete diódateszttel.
- **Csak feliratról vagy tokjelölésről:** az R3, R5, R6 értéke, a T1 (5BW: BC807-25), a T2 (1FW: BC847B) és a BR1 (MB6F) típusa.
- **Méret:** az R4 (22 Ω) nagyobb a többinél, a fotó alapján 1206-os; a többi SMD ellenállás 0805-ös.
- **Ismeretlen:** a C2 értéke. A C1 és a C5 jelölése a panelen takarva van, a számuk feltételezett.
