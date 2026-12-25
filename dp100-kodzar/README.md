# DP100 kódzár (DK2, PR.4, V1.3): visszafejtett nyákrajz

Önálló digitális kódzár 125 kHz-es kártyaolvasóval, PIC16F883-mal és optikai (infra) billentyűzettel. Fényhidas billentyűzet, I2C EEPROM, 125 kHz-es kártyaolvasó.

| Hely | Tartalom |
|---|---|
| [`pcbtracer/DP100-kodzar/`](pcbtracer/DP100-kodzar/) | a [PCB Tracer](https://pcbtracer.com) projekt (nyisd meg projektként ezt a mappát) |
| [`images/`](pcbtracer/DP100-kodzar/images/) | a két oldal igazított fotója: [előlap](pcbtracer/DP100-kodzar/images/front_DSCN0487_aligned.jpg), [hátlap, tükrözve](pcbtracer/DP100-kodzar/images/back_DSCN0489_mirrored_aligned.jpg) |
| [`netlists/`](pcbtracer/DP100-kodzar/netlists/) | netlista |
| [`adatlap_dp100.pdf`](adatlap_dp100.pdf) | gyári adatlap: bekötés, jumperek, EEPROM-másolás (YLI Síkmágnesek) |
| [`programozasi_utmutato_dp100_pr4.pdf`](programozasi_utmutato_dp100_pr4.pdf) | gyári programozási útmutató, PR4 (YLI Síkmágnesek) |

A két gyári PDF nem saját anyag, a repó licence nem vonatkozik rájuk.

<div align="center">

| Számlap | Mögötte a 125 kHz-es antenna | LED-es oldal, antenna nélkül |
|:---:|:---:|:---:|
| <a href="../kepek/dp100-kodzar_szamlap.webp"><img src="../kepek/dp100-kodzar_szamlap.webp" width="270" alt="A DP100 kódzár számlapja"></a> | <a href="../kepek/dp100-kodzar_antenna.webp"><img src="../kepek/dp100-kodzar_antenna.webp" width="270" alt="A DP100 panel LED-es oldala a nyomtatott RFID antennával"></a> | <a href="../kepek/dp100-kodzar_led_oldal.webp"><img src="../kepek/dp100-kodzar_led_oldal.webp" width="270" alt="A DP100 panel LED-es oldala antenna nélkül"></a> |

| Alkatrészoldal | A rajz a PCB Tracerben |
|:---:|:---:|
| <a href="../kepek/dp100-kodzar_alkatresz_oldal.webp"><img src="../kepek/dp100-kodzar_alkatresz_oldal.webp" width="400" alt="A DP100 panel alkatrészoldala"></a> | <a href="../kepek/dp100-kodzar_rajz.webp"><img src="../kepek/dp100-kodzar_rajz.webp" width="400" alt="A DP100 nyákrajza, az alkatrészoldal felől"></a> |

</div>

A felső három kép elölről, ugyanabban az állásban mutatja a készüléket, az alsó kettő a panel hátuljáról, fekve. Az antenna a J8-ra
csatlakozik; a rajzhoz készült fotókhoz le lett forrasztva. A biztosíték az 1-es gomb felőli sarokban van.

- Az alkatrészeket és a lábaikat AI (Claude) rajzolta be a két fotó alapján, a sávok és a viák kézzel, kicsipogva kerültek bele.
- **A panelen nincs pozíciószám, a számozás a rajzé.** A fontos hálózatoknak neve van (`SCL_MAIN`, `CIM_A`, `IR_JEL`,
  `KARTYA_JEL`, `NYITAS`, …).
- Ami bizonytalan (típus, érték vagy szerep), annak a megjegyzése a rajzon `BIZONYTALAN:` szóval kezdődik.
- Az ellenállások értéke a feliratukból való, a kerámia kondenzátoroké ismeretlen.
- Az előlapi fotón a panelre írt resetkód ki van takarva.
- Mérve 2026.12.23-án, egy példányon, multiméterrel és szkóppal. Ami a sávokból vagy a gyári adatlapból jön, ott ez szerepel.
- Gyári források: a DP100 [adatlapja](adatlap_dp100.pdf) és a [PR4 programozási útmutató](programozasi_utmutato_dp100_pr4.pdf).

## Csatlakozók és jumperek

| hely | szerep | forrás |
|---|---|---|
| J1 OPEN | nyitógomb, rövidzárra nyit; 1 → R51, R43 (10k, 10k) → RB6, 2 = GND | sávok, adatlap |
| J2 DOOR | 1 = K1 érintkező (gyárilag NO), 2 = K1 COM = 12 V~ a biztosíték után, 3 = a 12 V~ másik ága | sávok, az NO csipogtatva |
| J3 MAGN | síkmágnes, 12 V DC, legfeljebb 1 A; 1 = −, 2 = + | mérve, adatlap |
| J4 AC12V | táp, 12–14 V~ | adatlap |
| J5 | 2×5 ICSP: 1 MCLR, 2 RB7, 4 +5 V, 7 GND, 10 RB6, a többi üres | mérve |
| J6 (1, 2, 4, 8, 16) | mágneszár-idő, ha a programozott idő 0; RA1–RA5 GND-re. Jumper nélkül 2 s | adatlap, a bekötés csipogtatva |
| J7 | gyári visszaállítás: jumperrel kell tápra tenni; RA0 GND-re | adatlap, sávok |
| J8 | a 125 kHz-es antenna | mérve, sávok |
| U8 MAIN, U9 COPY | EEPROM-foglalatok, két külön busz (RC3/RC4 és RC1/RC2) | sávok |
| S1 | másolás MAIN → COPY (RC6) | adatlap, sávok |

- A jumperek felirata kettes számrendszerre utal (összeg 1–31), de hogy ez másodperc-e, nincs mérve.
- **Az OPEN gomb és az RB7 a programozólábakon ül**, ezért ICSP közben a relé kattanhat.
- **Feszültségmentes kimenet:** az adatlap szerint a relé mellett kell elvágni a fóliát. A rajzon ott
  csatlakozik a K1 COM a biztosítékos 12 V~-ra; elvágva a J2 1–2 marad a relé puszta érintkezője.
  Az adatlap a J2-t „M NO C”-nek írja, ez a feliratozás a mért bekötéssel nem egyértelmű: a kapcsok
  sorszáma számít.
- JP1: NO/NC választó. NC-hez a gyári szűkületet el kell vágni, és a JP1-et forrasztani.
- F1: a beültetett biztosíték 3,15 A. Az adatlap egyik helyen 3,15 A-t, másikon 1,6 A-t ír.
- JP2, JP3 szerepe feltételezés. JP2: a vivő osztásválasztója más órajelhez. JP3: a csipogó tápja
  +5 V-ról; beültetett U11 mellett nem szabad zárni (összekötné a 10 V-ot az 5 V-tal).

## Tápok

| pont | mért | honnan |
|---|---|---|
| nyers táp (CE4 +) | 16,73 V | híd (D1–D4), 4700 µF, D5 szupresszor |
| +5 V | – | U10 (78M05); logika, infra adók |
| U11 kimenete (CE3 +) | 9,96 V | U11 (78M05), a **GND-lába a +5 V-on ül**; antennameghajtó, csipogó |
| MAGN+ | 12,18 V | U12 kapcsolóüzemű táp (AX0V felirat, típusa ismeretlen), L1, D8 |
| U7 3-as láb | 2,49 V | R39/R38, a kártyaerősítő referenciája |

Az U11 hűtőfüle ezért nem GND: szkóp vagy multiméter földjét ne arra tedd.

## Nyitás

Az RB7 felmenő szintje (sávokból): a Q2 meghúzza a K1 relét, a Q5 pedig lehúzza az U12 EN lábát, vagyis
**egyszerre húz a relé és áll le a mágnes tápja**.

**A MAGN+ nyitáskor, az OPEN bemenettel, szkóppal (2026.12.23., mágnes nélkül):** 12,11 V-ról azonnal esni
kezd, de terhelés nélkül csak a kondenzátora sül ki: 0,24 s múlva 6 V, 0,62 s múlva 3 V, a kikapcsolás végén 1,1 V.
A kikapcsolás végén 3 ms alatt visszatér 12,1 V-ra, túllövés nélkül. Rákötött mágnessel az esés
gyorsabb, ez nincs mérve.

**OPEN-re a zár addig van nyitva, amíg a gombot nyomják, és az elengedés után még 1,02 s-ig** (a J1 1-es és a
MAGN+ két csatornán, 2026.12.23.; J6-jumper nélkül, a beállított záridő nem ismert):

| gomb nyomva | MAGN+ kikapcsolva | elengedéstől a visszatérésig |
|---|---|---|
| 0,638 s | 1,646 s | 1,019 s |
| 3,206 s | 4,217 s | 1,022 s |
| 3,408 s | 4,416 s | 1,020 s |

A J1 1-es nyugalomban 4,98 V, nyomva 0 V; a MAGN+ a nyomás után legfeljebb pár ms-mal esni kezd. Hogy az 1,02 s rögzített-e, vagy a beállított záridőt követi, nincs mérve.

## Billentyűzet

7 infra sugár, 4 gombsor × 3 oszlop (elölről: 1 2 3 / 4 5 6 / 7 8 9 / kulcs 0 Del): egy gomb két sugarat
szakít meg, egy sorét és egy oszlopét.

| lépés az üres után | cím (RB2 RB1 RB0) | sugár | gombok |
|---|---|---|---|
| 1. | 0 | LED4–PD4 | kulcs 0 Del |
| 2. | 1 | LED5–PD5 | 7 8 9 |
| 3. | 2 | LED6–PD6 | 4 5 6 |
| 4. | 3 | LED7–PD7 | 1 2 3 |
| 5. | 4 | LED1–PD1 | 3 6 9 Del |
| 6. | 5 | LED2–PD2 | 2 5 8 0 |
| 7. | 6 | LED3–PD3 | 1 4 7 kulcs |
| 8. | 7 | üres | – |

- Ugyanaz a cím választja az adót (U3 14051 → U5 ULN2003) és a vevőt (U2 14051).
- RB5: az U3 INH lába, magas szintje minden adót tilt; R22 (47k) húzza +5 V-ra.
- A vevők közös pontja (U2 X) az R8-on (33k) kap felhúzást, a jel a C12-n át az U6 4. erősítőjére megy
  (kb. 22×), onnan a C20-on át az 1. erősítőre (10×, fordít), a kimenete az **RB4**.
- **Nyugalomban, szkóppal (2026.12.23.):** 3,974 ms-onként egy 45 µs-os alacsony RB5-impulzus, 8 lépés egy
  kör (31,8 ms). Hét lépésben az RB4 4–5 µs alatt 3,7–3,8 V-ra ugrik (szabad sugár), a nyolcadikban az impulzus
  végéig 0 V marad: ez az üres 7-es cím. Az RB4 nyugalmi szintje 0,05 V.
- **Gombnyomással, az RB4-en (2026.12.23.):** a szabad sugár impulzusa 55–65 µs széles, az üres vagy takart
  lépésé rövid (az üresé 12 µs, és 58 µs-mal később jön). Mind a 12 gomb a fenti két lépést takarta, a címek
  tehát növekvő sorrendben jönnek. A két sugár
  takarása többnyire egy körön (32 ms) belül követi egymást, de ujjtól függően az egyik sugár magában is
  takarva lehet (a 3-asnál 0,4 s-ig csak az oszlopé).
- Háttérvilágítás: két hatos LED-lánc a nyers tápról, a Q1 kapcsolja (RC5).
- Csipogó: Q3, RB3.

## Kártyaolvasó (az út a sávokból, a jelek szkóppal, 2026.12.23.)

- Vivő: 16 MHz (X1) → U4 két számlálója sorban, /128 = **125 kHz** → Q4 → Q6 (FZT751) → antenna
  (J8 1-es), vele párhuzamosan C14–C16.
- Vétel: D10 burkoló-egyenirányító → C23/R41 → U7 3. és 2. erősítője (R47, R46 = 470k, D12 és D11 vágó)
  → U7 1. mint komparátor (2,5 V) → **RC0**, itt már digitális jel.

| pont | kártya nélkül | EM4100-as kártyával az antennán |
|---|---|---|
| J8 1-es (antenna) | 125,0 kHz-es szinusz, amplitúdó 8,15 V (16 Vpp), ingadozás 0,2 % | 7,84 és 7,94 V között vált: 0,1 V (1,3 %) moduláció |
| RC0 (U7 1-es láb) | **zaj**: a komparátor összevissza billeg (~4500 él/s, 0,4 µs–4 ms) | 0 / 3,9 V, tiszta Manchester-jel |

- Az RC0 kerete: 64 bites EM4100, bitidő 512 µs (RF/64), szünet nélkül ismétlődik (32,8 ms). Az 1-es bit
  első fele magas. A magas fél 250 µs, az alacsony 264 µs. 0,4 s alatt 11 hibátlan, azonos keret.
- Kártya jelenlétét ezért az RC0 mozgása nem jelzi, csak a keret fejléce és paritása.

## A PIC (U1) lábai

| láb | szerep | láb | szerep |
|---|---|---|---|
| RA0 | J7 | RB0–RB2 | sugárcím |
| RA1–RA5 | J6 | RB3 | csipogó |
| RA6, RA7 | 16 MHz kvarc | RB4 | infra vevő jele |
| RC0 | kártyajel | RB5 | infra adók tiltása |
| RC1, RC2 | COPY SCL, SDA | RB6 | OPEN gomb |
| RC3, RC4 | MAIN SCL, SDA | RB7 | nyitás |
| RC5 | háttérvilágítás | RC6 | S1 másolás |
| RC7 | üres | RE3 | MCLR |

## Programozás ([PR4 útmutató](programozasi_utmutato_dp100_pr4.pdf))

Belépés: `000` → resetkód. A menü: `0` lakáskód, `1` resetkód, `2` mágneszár-idő (0 = a J6 dönt),
`3` kártyatanuló mód (0 = be, 1 = ki; alap 1), `5` kódok (0 = csak kártya, 1 = kód és kártya),
`90` kártya hozzáadása, `91` kártya törlése. Kilépés: `del`. Az útmutató szerint 24LC64-gyel 1194,
24LC128-cal 2560 kártya fér el; a mért felső határ 2559.

## A rajz ellenőrzése (2026.12.23.)

- Kicsipogva: COPY SCL/SDA (U9 6, 5 → U1 12, 13), J6 öt helye → RA1–RA5, J7 → RA0, S1 → RC6 (csak nyomva zár
  GND-re). Az RC7 a GND-hez, az U5 COM lába a +5 V-hoz és a nyers táphoz nincs kötve. A J2 1–2 nyugalomban nyitott.
- D10 iránya jó: az R41-en (R40 felőli vége) −6,12 V DC, EEPROM-mal és anélkül is.
- J2 1–3, terhelés nélkül: OPEN-re 12,45–12,47 V~; nyugalomban 1,2 és 3 V~ (nyitott érintkező, a multiméter
  valószínűleg szórt feszültséget mér).
- **EEPROM nélkül** a számlapvilágítás folyamatosan villog, OPEN-re a relé meghúz, és a gomb elengedése után is
  úgy marad, a csipogó is szól (hogy meddig, nincs mérve).

## Hibakeresés (a kapcsolásból; ami mért, ott jelölve)

| tünet | első gyanúsított | ellenőrzés |
|---|---|---|
| semmi sem él | F1, D1–D4, CE4, U10 | CE4 + 16,7 V, U10 kimenet 5 V |
| villogó világítás, a relé OPEN után húzva marad (mérve, EEPROM nélkül) | U8 vagy a foglalata | U8 kiemelése, foglalat tisztítása |
| hat gomb egyszerre sötét | egy LED a láncban: R17: Del 0 kulcs 7 8 9; R14: 3 2 1 4 5 6 | a LED-ek egyenként |
| minden gomb sötét | Q1, R11, RC5 | Q1 kollektor |
| egy gombsor vagy oszlop halott | egy LED–PD pár (Billentyűzet táblázata), kosz, víz | RB4 szkóppal, a 8 lépés |
| egy gomb sem megy | R49, U5, U3, U2, U6 | RB4 szkóppal |
| kártyát nem olvas, a gombok jók | antenna, J8, U11, Q6 | J8 1-es 16 Vpp, CE3 + 10 V, R41 −6 V |
| a relé húz, a J2 nem kapcsol | K1 érintkező | J2 1–3 OPEN-re 12 V~ |
| a mágnes nem tart | U12, D8, L1, C11, Q5 | MAGN+ 12,1 V |

**Diódák cseréje** (dióda állásban mérve, 2026.12.23.; a pontos gyári típus egyiknél sem ismert):

| dióda | mért nyitófeszültség | cseréhez megfelel |
|---|---|---|
| D1–D4, híd (felirat S6) | 0,22 V (D1, D3): Schottky | 3 A, 60 V Schottky, SMB: B360B, SK36B |
| D6, relétekercs | bekötve nem mérhető | LL4148 |
| D7, infra erősítő | 0,6 V: szilícium | LL4148 |
| D8, az U12 szabadonfutója (felirat AD) | 0,22 V: Schottky | 1 A, 40 V Schottky, SOD-123: B140HW, MBR140SF |

- A K1 érintkezőjén nincs szikraoltó: induktív zárnál az érintkező ég vagy letapad.
- A J2 kapcsai a híd váltóáramú oldalán vannak. A J2 bármelyik kapcsát GND-re kötni (J1 2, J3 1) rövidzár a D1 vagy D3
  diódán át; a két kör földjét nem szabad közösíteni.

## Nyitott

- Az OPEN elengedése utáni 1,02 s függ-e a beállított záridőtől.
- Nem azonosított alkatrészek: U12, a diódák pontos típusa, L1 értéke, kerámia kondenzátorok, az infra
  vevők fajtája. A működéshez nem kellenek.
