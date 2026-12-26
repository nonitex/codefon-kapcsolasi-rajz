# A kispaneles Codefon központ főpanelje: visszafejtett nyákrajz és működés

A **kispaneles** Codefon kaputábla-központ (PIC16F648A, a proxi olvasóhoz egy ATtiny44A-s kis
lapka, „kispanel” ül a főpanelen) főpaneljét a két oldal összeillesztett fotójára rajzoltuk meg a
[PCB Tracer](https://pcbtracer.com) programban. A rajz minden alkatrészt, sávot és átvezetést
tartalmaz, ebből netlista és alkatrészlista készül. Ez a leírás azt foglalja össze, ami a rajzból
és a közben végzett mérésekből kiderült.

**Melyik panel van a rajzon:** a fotók a **proxi nélküli kispaneles** panelről készültek: ugyanaz a
főpanel és elrendezés, de a kispanel és a proxi alkatrészeinek nagy része hiányzik (a padjaik
megvannak). A rajz viszont a **proxis** változatot is tartalmazza: a csak egyik változaton beültetett
alkatrészek megjegyzése jelzi, melyiken vannak (lásd lent). A mérések nagy része a proxis
kispanelesen készült; ahol a kettő eltér, jelölve. A fotózáskor a hengeres elkók le voltak szedve,
ezért nem látszanak a képen.

**Mért** = multiméterrel vagy szkóppal ellenőrizve; **rajz** = a nyomkövetésből, külön nincs mérve;
**értelmezés** = a rajzból levont működés, méréssel még nincs igazolva.

## A rajz használata

- A `pcbtracer/Codefon-kispaneles/` mappát a PCB Tracerben projektként kell megnyitni (a JSON
  a rajz, az `images/` a fotók, a `netlists/` és a `BOM/` az export). A **proxis** kispaneles
  előlapi fotója (`kepek/proxis_kispaneles_elolap.jpg`) pixelre ugyanabban a helyzetben van, mint a
  rajz előlapi képe; rajta a kispanel és a gyárilag beültetett proxi-alkatrészek.
- **A netek automatikus nevei (N$123) exportonként változnak**, ezért a leírás mindig alkatrészre
  és lábra hivatkozik. A fontos netek nevet kaptak: SDA, SCL, RA1_KERET, DAC, ALAPJEL, VISSZACS,
  Q501_E, VONAL+, VREF_5V, VREF_PROXI, VEVO_Y4, VONALMERES_Y3, HANG_MIC, HANG_HSZ, VIVO,
  ANTENNA, PROXI_ADC, Y7_PROXI.
- **Alkatrészjelek:** a százas a funkcióblokk: 1xx táp, 2xx PIC (U201) + 4051 (U202) + EEPROM,
  3xx léptetőlánc és kijelző, 4xx billentyűzet, 5xx vonalmeghajtó és DAC, 6xx vonali vevő, 7xx
  hangutak, 8xx proxi, 9xx relék és kapcsok; 1000 fölött a később felvett alkatrészek. Az
  U301–U304 a lánc sorrendje az RB7 felől. Az összetartozók azonos számot kapnak (n-edik
  billentyűzetsugár: R40n, Q40n, LED40n, D40nA, PD40n = U303/U304 Qn; számjegy Q30n, n = helyiérték;
  szegmens R31n = U301 Qn). A BAV99 egy tok: `D…A` az 1→3 láb dióda, `D…B` a 3→2 láb dióda.
  PD = fotodióda, LK = számlapvilágítás a gomb jelével (LK0–LK9, LKDEL, LKKULCS). Minden
  alkatrész leírásában ott a funkciója.
- **Beültetés:** a megjegyzés elején `[beültetés: proxis]`, `[beültetés: proxi nélküli]` vagy
  `[beültetés: egyik sem]` áll, ha az alkatrész csak az egyik változaton (vagy egyiken sincs)
  beültetve; címke nélkül mindkettőn megvan.
- **Kondenzátorértékek:** ahol a megjegyzés nem írja, hogy mért (vagy szkópból becsült), az érték
  csak **helykitöltő**, nem ismert (az SMD kondik feliratlanok).
- **Test Pointok** (sárga pontok): a mért feszültségek és szkópos megfigyelések ott, ahol mértük,
  a panelváltozattal és a dátummal.
- **Sávszínek:** GND fekete, +5VDC sárga, +12VDC piros, +15V_RAW magenta, 12 V AC narancs,
  Vonal + fehér, minden más jel felül világoszöld, alul ciánkék.
- A program a power és ground pontokkal a hozzájuk sávval kötött szigetet a busz összes többi
  pontjával egy netbe vonja (buszok: `GND`, `+5VDC`, `+12VDC`, `+15V_RAW`).

## A két változat különbségei (2026.11.19.)

A rajz a **proxi nélküli** panelről készült (több alkatrész hiányzik róla, olcsóbb, könnyebben
beszerezhető, és gyakran cserélik proxisra). A kettő azonos, kivéve:

- **Proxi (8xx):** a kispanel (U801 ATtiny44A, U802 LMV321) és a proxi alkatrészei csak a
  proxison vannak, lásd „A 8xx blokk”.
- **D408 környéke:** a proxi nélkülin utólag, kézzel tákolták, a proxison nyomtatott áramkörön van.
- **Órajel (X201):** a proxi nélkülin **ZTT 20.00 MX** (háromlábú kerámia rezonátor, beépített
  kondikkal). A proxison **„NSK OE 20.000 ALS”** kvarckristály és két külön kondi a PIC felett. A
  frekvencia mindkettőn 20 MHz, tehát a PIC időzítése (a vonal kerete, a 125 kHz-es vivő:
  20 MHz / 160 a CCP1 PWM-jén) ugyanaz. A különbség a pontosság: a rezonátor kb. ±0,5%, a kristály
  kb. ±50 ppm. Az EM-kártyák a vivőből veszik az órájukat, az ATtiny pedig a vivőt kapja (PA3/T0),
  így a proxi a rezonátorral is működhetne. Hogy miért cserélték, nem tudjuk (pontosság, gyártási
  sorozat?). **Más firmware-t a kristály miatt nem kell kapnia**, mert a sebesség ugyanaz. Hogy a két
  PIC-ben ugyanaz a program fut-e (kezeli-e a proxi nélküli PIC a proxit), nincs kipróbálva.
## Táp (rajz + mért)

- J101: 12 V váltóáram a trafóról. Az egyik ág (12VAC_B) a K901 és K902 relé COM-jára és a
  híd D101/D102 pontjára megy, a másik az **F101** biztosítékon át a zárkapocs (J902 1), a
  LED-kapocs (J901) és a híd D103/D104 pontja felé.
- **RV101** („VE09 0500 7K9U”) **varisztor** a két váltóáramú ág között az F101
  után; **RV901** (ugyanilyen) varisztor a két zárkapocs között, a zártekercs
  kikapcsolási tüskéjét vágja le. Mindkettő mérve: varisztor.
- Diódahíd D101–D104 (1N4007): a − ág a **GND**, a + ág a **+15V_RAW** (pufferkondik
  CE101, CE602; 14,95 V nyugalomban, mért 2026.10.17.). A D501 nem a híd része.
- +15V_RAW → **L101** szűrőtekercs → a 78M12 (U101) és a 78M05 (U102) bemenete (közös, CE102).
  Színkódja kék-szürke-fekete-ezüst = 68 µH 10% (az induktivitás nem mért), egyenáramú ellenállása
  1,3 Ω. (A rajz korábbi változataiban ellenállásként, R101 néven szerepelt.)
  Szerepe (a kapcsolásból következtetve): a CE102-vel LC-zavarszűrő, törésponti frekvenciája számolva
  kb. 2 kHz. A gyors tüskéket (hálózat, relék, zár) távol tartja a stabilizátoroktól, visszafelé a
  PIC, a kijelző és a proxi zaját a +15V_RAW-tól, amelyről a vonalmeghajtó (a hang) is jár. A
  100 Hz-es hullámosságot nem szűri, azt a CE101 és a stabilizátorok simítják.
  U101 → **+12VDC** (TL074, K902 tekercse, Q902, Q721, a vonalmeghajtó egy része), U102 →
  **+5VDC** (PIC, 4051, EEPROM, LM324, 4094-ek).
- **U304 (4094) VDD**: az R424-ön (100 Ω, mért: a VDD és az 5 V között 100 Ω, a 12 V felé
  30 kΩ) és a CE421-en át RC-szűrt 5 V-ról megy. Ugyanerre a csomópontra kerül az R437 (az
  LM324 felé), a Q411 kollektora, a C422 és az R422.
- U303 VDD: közvetlen kötés az 5 V-ra (mért; a sáv a kijelző alá fut).
- A **J501 Vonal −** a GND (mért).

## Nyugalmi egyenfeszültségek (mért 2026.11.19., proxis kispaneles)

Multiméterrel a GND-hez képest, táplálva, hívás nélkül, kártya nélkül. A rajzon Test Pointként is
szerepelnek.

| Pont | Mért | Várt / megjegyzés |
|---|---|---|
| CE101 + (+15V_RAW) | 15,11 V | 2026.10.17-én 14,95 V volt (hálózatfüggő) |
| U101 kimenet (+12VDC) | 12,06 V | ✓ |
| U102 kimenet (+5VDC) | 5,07 V | ✓ |
| CE701 + (TL074 referencia) | 5,07 V | az R701-en szűrt +5 V, nem külön referencia |
| R811–R812 találkozása (Vref, 8xx) | 2,53 V | az 5 V fele ✓ |
| CE521 + (DAC, R525/R526) | 3,115 V | a számolt 1,96–3,38 V tartomány felső részén |
| Q503 bázis (alapjel) | 3,108 V | ≈ DAC ✓ |
| Q504 bázis (visszacsatolás) | 3,018 V | 90 mV-tal kisebb, mint az alapjel: a szabályzókör **nem szabályoz**, lásd lent |
| Q501 emitter (D501 anód) | 14,50 V | az osztó mért aránya 14,50 / 3,018 = 4,80 (számolva 4,70) |
| J501 Vonal + | 14,21 V | a D501-en csak 0,29 V esik, lásd lent |
| Q502 bázis | 14,29 V | 0,82 V-tal a +15V_RAW alatt: a Q502 erősen nyitva |
| Q601 emitter / bázis / kollektor | 14,5 / 13,94 / 0,444 V | Ueb 0,56 V, az emitteráram (15,11 − 14,5) / 1k ≈ 0,6 mA |
| TL074 1 / 7 / 8 (kimenetek) | 5,074 / 4,996 / 5,071 V | a referencián ✓ |
| TL074 14 (4-es erősítő kimenete) | 5,758 V | 0,69 V-tal a referencia felett: a végfok bázisát hajtja, a visszacsatolás (R716) a végfok kimenetéről jön, így egy Ube-vel magasabban áll |
| TL074 4 (táp) | 12,04 V | ✓ |
| Q602 kollektor (4051 Y4) | 0 V | nyugalomban alacsony ✓ |
| R531–R532 találkozása (4051 Y3) | 2,507 V | Vonal + / 5,67 ✓ |
| D408 katód / anód | 0,232 / 0 V | a proxison nyomtatott áramkörön van; lásd „Billentyűzet” |
| U303 VDD | 5,07 V | ✓ |
| U304 VDD (= C422 meleg vége) | 4,894 V | 0,18 V esik az R424-en (100 Ω): ≈ 1,8 mA |
| U802 kimenet (→ ATtiny PA0) | 2,524 V | ≈ Vref, kártya nélkül ✓ |
| U801 (ATtiny) Vcc | 5,071 V | ✓ |

**Mit mutat:**
- **Nyugalomban a vonalmeghajtó a táp határán áll.** A 3,108 V-os alapjelhez 4,8 × 3,108 ≈ 14,9 V
  emitterfeszültség kellene, de a Q501 emittere csak 14,50 V-ig jut (+15V_RAW − sönt − Q502 telítés −
  Q501 Ube). Ezért a visszacsatolás (3,018 V) az alapjel alatt marad, a Q503 a Q502-t teljesen
  kinyitja. A nyugalmi vonalfeszültség tehát a +15V_RAW-t követi (vagyis a hálózatot és a trafót),
  nem a DAC-ot. A DAC csak akkor szabályoz, ha 14,5 / 4,8 ≈ 3,0 V alá viszik (beszéd, keret).
- **A D501-en 0,29 V esik** kb. 9 mA-nél (Vonal + / R541–R543 1,57k): Schottky. A tokfelirat
  „1N5…9” (a másik panelen teljesen olvasható): **1N5819** (1 A, 40 V Schottky), ehhez illik a
  0,29 V.
- **D408:** sárga üvegtok, fekete katódcsík, mögötte egy vékonyabb csík; felirat egyik panelen sem
  látszik. Diódateszt áramkörben 0,269 V: **Schottky** (vagy germánium) kisjelű dióda, nem zener
  (lásd „Billentyűzet”).

## Relék (mért + rajz)

- K901, K902: GSLE-1 12 V-os kockarelé. Felülről nézve a hármas oldalon tekercs – COM
  (középen) – tekercs, a kettesen NO és NC. Kiszerelve mérve mindkettő NC érintkezője
  nyugalomban szakadt (a COM–NC között OL, mágnessel meghúzva a COM–NO között 0 Ω).
  A panel csak a NO-t használja.
- **K901 = alkonykapcsoló, nem a PIC vezérli** (rajz, 2026.11.18.): COM = 12VAC_B, NO →
  J901 (névtábla-LED). A **Q901** (BC846B) bázisán R901 470k felhúzás a +12 V-ról, R902 100k
  a relé tekercsének meleg végéről (pozitív visszacsatolás = hiszterézis, Schmitt-
  trigger) és a **Q904 fototranzisztor** (az alsó, előlapi oldalon, kollektor a bázison, emitter a GND-n). Sötétben az R901
  nyitja a Q901-at → R903 10k → **Q902** (BC856B, PNP, emitter a +12 V-on) nyit → a K901
  meghúz → ég a névtábla. Világosban a fototranzisztor lehúzza a bázist. Szabadonfutó dióda:
  D901A. A D901 BAV99-nek csak az A fele dolgozik (anód a GND-n, katód a tekercs meleg végén); a
  D901B a tok kihasználatlan fele, a katódja (2-es láb) jogosan lóg.
  **A Q904 mérve (2026.11.19.):** diódateszt táp nélkül: piros csúcs a GND-vián OL, fordítva
  0,74 V. Táplálva a J901-en sötétben 12 V AC, világosban ~1 V (a relé nyitva, a maradék szórt
  feszültség): **jó alkonykapcsoló**, sötétben ég a névtábla. A K901 NO/NC-je is a rajz szerinti
  (COM ↔ 4-es láb csipog, COM ↔ 3-as láb szakadás). Egy fotodióda ezt nem tudná: anóddal a bázison
  fényben nyitná a Q901-et, katóddal a bázison pedig a diódateszt a GND felől vezetne, nem OL. A
  0,74 V a Q901 bázis–emitter átmenete (párhuzamosan van vele). Mindez egy **NPN fototranzisztorral**
  egyezik (kollektor a Q901 bázisán, emitter a GND-n): sötétben (és táp nélkül) mindkét irányban
  szakadás, fényben a kollektor felől vezet, lehúzza a bázist.
- **K902 (zár)**: COM = 12VAC_B, NO → J902 2 (a J902 1 az F101 utáni ágon). Vezérlés: **U303 Q8**
  (11-es láb) → R904 4,7k → **Q903** (BC846B, NPN) → a tekercs alsó vége, a felső a +12 V-on.
  Az U303 kimeneteit a PIC a RA3-mal engedélyezi (Output Enable), így bekapcsoláskor,
  amíg a PIC nem engedélyezi, a zár nem nyithat. Az U303 Q8 netjén korábban a rajz
  szerint az LK5/LK8 pont is rajta volt: rajzhiba volt, 2026.11.18-án javítva.
- **U303 többi kimenete**: Q1–Q7 a billentyűzet IR-adói (lent, „Billentyűzet”). A Q8 a zár.

## A PIC lábai a rajz szerint

A PIC lábain logikai analizátorral és szkóppal végzett korábbi mérésekkel egyezik.

| láb | név | hova |
|---|---|---|
| 1 | RA2 | 4051 C (9) |
| 2 | RA3 | U303 Output Enable (az U303 a billentyűzet IR-adóit és a zár reléjét hajtja) |
| 3 | RA4 | R924 1k felhúzás (a RA4 nyitott nyelőelektródás) + R923 4,7k → Q921 bázis (SZINKRON-meghajtó) |
| 4 | MCLR | R201 10k az 5 V-ra, tüskesor |
| 6 | RB0 | R741 4,7k → **Q741** bázis; R742 10k → **Q742** bázis; magas = hangutak némák, alacsony = beszéd (lásd „Hangutak”) |
| 7 | RB1 | C731 → R731 → a hangszóró felé (billentyűhang) |
| 8 | RB2 | U303 + U304 Strobe (R321 lehúzás) |
| 9 | RB3/CCP1 | **Q801** bázis: a 125 kHz-es vivő meghajtója |
| 10 | RB4 | SDA (R202 2,7k felhúzás), EEPROM, tüskesor |
| 11 | RB5 | SCL (R203 2,7k), EEPROM, tüskesor |
| 12 | RB6 | a 4094-lánc órajele + 4051 A (11) |
| 13 | RB7 | 4051 B (10) + a lánc adata (U301 Data) |
| 15/16 | OSC | X201 (ZTT 20.00 MX kerámia rezonátor, a középső lába GND; a proxison 20 MHz-es kristály + 2 kondi) |
| 17 | RA0 | 4051 Z (3) |
| 18 | RA1 | BAV99 (D511A) → a vonalmeghajtó visszacsatoló osztója, lásd lent |

**Tartalék PIC-hely (SSOP-20, 2026.11.28.):** a PIC alatt egy 20 pados, sűrűbb (fele akkora
osztású) footprint van (a rajzon **U1001**, `[beültetés: egyik sem]`). A padok netjei
lábról lábra a PIC16F648A **SSOP-20** kiosztását adják: 1 RA2, 2 RA3, 3 RA4, 4 MCLR, 5–6 VSS,
7 RB0 … 10 RB3, 11 RB4 (SDA) … 14 RB7, 15–16 VDD (mindkettő +5 V), 17 OSC2, 18 OSC1, 19 RA0,
20 RA1. Tehát ugyanaz a PIC másik tokban is beültethető (alkatrészhiányra).

4051-csatornák a rajzon: Y0 → R204 (2,7k felhúzás, reset pont), Y1 → R914 (nyitógomb),
Y2 → R927 (SZINKRON), Y3 → R531/R532 osztó a Vonal +-ról, Y4 → Q602 kollektora (vonali vevő),
Y5 → LM324 1-es kimenet (billentyűzet), Y6 bekötetlen, Y7 → ATtiny.

A kijelzőlánc: RB7 → **U301 → U302 → U303 → U304** (a Qs kimenetek a következő Data-ra). Az U302
Q1–Q4 a vonalfeszültség DAC-ja is (lent).

## 125 kHz-es proxivivő (rajz)

RB3 → **Q801** (BC846B; emitterében R801 330 Ω) → **Q802** (BCP53, PNP; R802 1k a
+12 V-ra) → **L801** antenna a C801–C804 kondenzátorokkal (antennakör; a C805–C807 a demodulátor felé). A Q802 bázisán R803 22 Ω a +12 V-ról és R804. A D802A (BAV99) az antennáról
a demodulátor felé visz, a vevő a kispanel U802-jén és ATtinyjén át az Y7-re (lásd lent). Ez
megerősíti, hogy a vivőt a PIC adja.

### A 8xx blokk (proxi nélküli: 2026.11.18., kispanel berajzolva: 2026.11.19.)

A proxi nélküli panelen a 8xx-ből csak az **R803, R804, R808, R810, C806, C809** van beültetve, a többi
csak pad (a rajz a sávokat követi). A proxis kispaneles előlapi fotója
(`kepek/proxis_kispaneles_elolap.jpg`) ugyanakkora és ugyanott van, mint a proxi nélkülié, a lap síkjában pár pixel pontos, a magas alkatrészeknél parallaxis.

- **Adó (rajz, javítva 2026.11.18. este):** a Q802 bázisa és emittere a rajzon fel volt
  cserélve, a kollektora lógott; most: emitter az R803/R804-en a +12 V-ról, bázis a Q801
  kollektorán (R802 1k felhúzás), a D801 két diódája a bázist a +12 V alatt legfeljebb 1,2 V-ra
  engedi: **áramgenerátoros antennameghajtó** (≈ 0,6 V / 11 Ω ≈ 55 mA csúcs). A kollektor (2-es
  láb, fül) az antennán (L801 + C801–C804), a másik vége a GND.
- **Vevő (rajz a kispanel szerint, 2026.11.19.):** D802A negatív csúcsegyenirányító az antennáról
  (R806 33k, C805), R805 4,7k + C807 aluláteresztő, C806 csatolás, majd **egy** invertáló fokozat
  lágy diódás korláttal: R807 4,7k → **U802** (LMV321) R808 470k ∥ C808 ∥ D803 a visszacsatolásban
  (≈ 100×), IN+ a Vref (R811/R812, 2,5 V); a kimenet ≈ 2,5 ± 0,6 V, ezt olvassa az ATtiny PA0
  (ADC0, VCC-referencia), és a firmware egy ≈ 4 ms-os csúszóátlaghoz hasonlítja. A PB2 → HEF4051
  Y7 → PIC RA0. A vivő (RB3, CCP1) a Q801 bázisán és az ATtiny PA3-on (T0) közös háló, a PA3
  bemenet, nincs ütközés. Mindez egyezik a PIC lábain mért jelekkel.
- **A kispanelen csak az U801 (ATtiny44A), az U802 (LMV321) és a C811** (az ATtiny hidegítése,
  csipogva +5 V ↔ GND) van, minden más a főpanelen. A rajz az U801/U802-t a kispanel szerinti
  logikai bekötéssel mutatja, nem a főpanel padjeit (azok egy LM324-kiosztású SOIC-14 helyé, pl.
  az 1-es pad az Y7). Az ATtiny RESET-je csak a belső felhúzáson van (a gyári panelen is), a PB0
  (a firmware szerint állandóan alacsony kimenet) sehová nem kötött.
- **Az R809/R810/C810/D804** (az U401/2-vel együtt második proxi-vevőfokozatnak látszik, talán egy korábbi, ATtiny-kispanel
  nélküli kivitelé) a kispanelesen bekötetlen (mért),
  a D802B katódja lóg (a pozitív csúcsegyenirányító fele, nem kell).
- **A Vref-nek nincs szűrőkondija:** a helye megvan (a 309-es via a Vref-en, a 310-es a GND-n),
  de egyik panelen sincs beültetve (a rajzon **C1000**, érték nélkül). A zaj a 300 Hz–3 kHz-es sávban ≈ 100× erősítéssel jutna a
  PA0-ra, de az ATtiny csúszóátlaga a lassú tápzajt kiszűri; ha zajos lenne a proxi, ide 1–10 µF.
- **Kondenzátorértékek:** a C805–C807 értéke a lenti szkópmérésből becsült, a többié helykitöltő.

### Proxi szkóppal, kártyával (proxis kispaneles, 2026.11.19.)

CH1 az ATtiny PA0-n (`PROXI_ADC`), CH2 a C805 meleg végén, 2 ms/osztás, 31 MSa/s; a 125 kHz-et
8 µs-os átlagolással szűrve. Egy EM-kártya nyugodtan az olvasón tartva, három felvétel, egyformák.

| | Kártya nélkül | Kártyával |
|---|---|---|
| C805 (antenna negatív csúcsa) | −8,01 V | −7,94 V, rajta ±28 mV-os négyszög (≈ 0,7%-os moduláció) |
| PA0 | 2,52 V (+0,05 V eff. 125 kHz-es maradék) | **2,28 ↔ 2,78 V** négyszög, középen 2,53 V |
| PA0 impulzusszélesség | – | **256 / 504 µs** (fél és egész bit): Manchester, 512 µs/bit = 64 vivőperiódus (EM4100, RF/64) |

**Mit mutat:**
- **A kimenet ±0,25 V, nem ±0,6 V:** a D803 kettős dióda a 470k-s R808 mellett már ~0,25 V-nál
  átveszi a visszacsatolást (kis áramon a szilíciumdióda is vezet), tehát a fokozat gyakorlatilag
  határoló: a ±28 mV-os bemenetből ±0,25 V-os, lapos tetejű négyszöget csinál. Az ATtiny ezt a
  2,53 V-os középhez (csúszóátlag) hasonlítja.
- **C805:** a demodulátor kimenete egy-két 16 µs-os lépésen belül követi a modulációt; az R806
  (33k) mellett ez ≈ 20–40 µs-os időállandó, vagyis a C805 inkább **≈ 1 nF** (10 nF-dal
  330 µs lenne, az elmosná a 256 µs-os félbiteket).
- **C807:** a PA0 élei ≈ 40 µs alatt futnak fel, ebben a C805 is benne van; az R805 (4,7k) mellett a
  C807 legfeljebb **≈ 1–2 nF** (10 nF-dal 47 µs-os időállandó, ≈ 100 µs-os él lenne).
- **C806:** a lapos részek csak lassan esnek vissza a közép felé (≈ 1 ms-os vagy hosszabb
  időállandó, a határolás miatt csak alsó becslés); az R807 (és az R805) mellett ez **≈ 100–220 nF**,
  nem 10 nF. Ezzel a felüláteresztő 100–300 Hz-en van, a 2 kHz-es jelet nem deriválja.

## A vonalmeghajtó (rajz + értelmezés)

Zárt szabályzókörös soros stabilizátor, a vonal + erén:

- **Áramút:** +15V_RAW → R501–R503 (3 × 3,3 Ω párhuzamosan, 1,1 Ω) → R504–R506 (1,1 Ω) →
  **Q501** (J31C, NPN teljesítménytranzisztor, DPAK; a kollektor és a fül az R504–R506 alsó
  vége, mért) → emitter → **D501** → J501 Vonal +.
- **Q502** (BC856B, PNP, emitter a +15V_RAW-on, R507 1k felhúzás a bázison) hajtja a Q501
  bázisát, az R508 10k lehúzza. A **C501** (≈ 8–10 nF, mérve, lent) a Q502 bázisa és kollektora
  között a szabályzókör Miller-kompenzációja: stabilan tartja a kört, és ez adja a keretek
  éleinek meredekségét.
- **Q503 + Q504 differenciálerősítő**, közös emitter, R509 1k a GND-re. A Q503 kollektora a
  Q502 bázisa.
  - Q503 bázisa = **alapjel**: R510 1k-n át a DAC és R706 1,5k + C704-on át a hang
    (a TL074 1-es erősítője, mikrofon).
  - Q504 bázisa = **visszacsatolás**: a Q501 emittere (a D501 előtt) R511 10k / R512 2,7k
    osztóval (≈ 1/4,7). A Q504 kollektora a +15V_RAW.
  - Tehát a Q501 emittere ≈ 4,7 × U(Q503 bázis), a vonal ennél a D501-en eső ~0,7 V-tal
    kevesebb.
- **DAC (a CE521 + pontja, net: DAC):** az U302 Q1–Q4 kimenetei 82k / 43k / 20k / 10k ellenálláson át (bináris
  súlyozás), R525 3,9k az 5 V-ra, R526 4,7k a GND-re, **CE521 100 µF** simít (kb. 0,15–0,2 s
  időállandó). Az értékekből számolva a DAC 1,96–3,38 V között állítható, a vonalra
  ez kb. 8,5 V-tól a tápfeszültség határáig, ~0,44 V-os lépésekben jutna. Lassú, tehát
  szintállítás, nem keretadás. Szkóppal mérve hívás közben, lásd lent.
- **Áramkorlát:** a **Q505** (BC856B) az R513 1k-n át az R501–R503-en eső feszültséget figyeli
  (emitterében R514 39 Ω, R515 43k az előfeszítés a GND felé). Túláramnál a Q502 bázisát a
  +15 V felé húzza, és lezárja a meghajtót.
- **Terhelés, védelem:** R541–R543 (3 × 4,7k = 1,57k) a Vonal + és a GND között (kisütés),
  **F501** („82Z2 0508”) a vonal két ere között, valószínűleg túlfeszültség-levágó.
- **Mérés a PIC felé:** R531 4,7k / R532 1k (≈ 1/5,7) a Vonal +-ról a 4051 Y3-ra.

### A C501 értéke és a gerjedés (szkóp, 2026.11.28.)

A proxi nélküli panel C501-e a többszöri kiforrasztás és újraforrasztás után megrepedt (a
multiméter kb. 10 pF-ot mért, a DSO-TC2 nem ismerte fel; az átvezetés jó volt). Visszaforrasztva
a meghajtó **gerjedt: kb. 1,9 MHz, 1,7–1,9 V csúcstól csúcsig a Vonal +-on**, a búgás csúcsain
(a vonal kb. 14,03 V fölött), a völgyben nem; a keretben a magas szakaszokon igen, a 0,4 V-os
alacsonyakon nem. Mérőfej-hegy a Vonal −-on: néhány mV, tehát valódi. Mérés: CH1 ×10 a J501
Vonal +-on, föld a Vonal −-on, egy lakáskészülék a vonalon, 20 ms 312 MSa/s-mal; a keret
billentyűzetes lakásszám-beütésből (a proxi nélkülin saját fejlesztésű PIC-firmware, a proxison a gyári).

| C501 | felfutó él (10–90 %) | lefutó él (90–10 %) | 1,9 MHz-es gerjedés |
|---|---|---|---|
| repedt (≈ 10 pF) | – | – | van |
| 22 pF (THT kerámia) | 0,2 µs | 51 µs | van (a 20 ms kb. 80 %-ában) |
| 1 nF | 6,7 µs | 57 µs | nincs |
| 10 nF | 73 µs | 246 µs | nincs |
| **proxis, gyári** | **59 µs** | **215 µs** | nincs |

- A felfutó él arányos a C501-gyel (kb. 7–9 ns/pF); a lefutót 1 nF-ig a vonal terhelése szabja
  meg, utána már a kondi. A proxis éleiből a gyári C501 **≈ 8–9 nF** (59/73 × 10 nF és
  215/246 × 10 nF), vagyis valószínűleg 8,2 nF vagy 10 nF (a tűrésen belül).
- A proxi nélkülin most **10 nF** van: nem gerjed, az élek kb. 20 %-kal lassabbak a gyárinál.
- A tanulság: a 22 pF-nál 1 nF már stabil, de a gyári élmeredekséghez kb. 8–10 nF kell. A rajz korábbi
  helykitöltője (1 nF) és a repedt kondi 10 pF-ja is félrevitt.

### A RA1 és a D511A: a keretek forrása (mért 2026.11.18.)

A BAV99 kiosztása (a „JG” jelölésű tokokra): 1-es láb = az egyik dióda
anódja, 3-as (a magányos) láb = ennek katódja és a másik dióda anódja, 2-es láb = a
másik dióda katódja. A D511A/D511B-nél a rajz szerint a 3-as láb a **RA1**, az 1-es láb (D511A anód) az
**R512/R511 találkozása** (de lásd lent), a 2-es láb (D511B katód) semmivel sem csipog, a földdel sem.
Egy korábbi exportban a D511A/D511B fordítva szerepelt, a 2026.11.18. 02:09-es exporttól így áll.

Dióda állásban mérve: **piros a PIC 18-as lábán, fekete az R512/R511 találkozásánál
1,2 V; fordítva 0,6 V**. Ezt korábban úgy értelmeztem, hogy a dióda az osztó felől vezet a
RA1 felé; beépítve azonban mindkét irányban vezet valami, így ez nem döntő.

**A keretek forrása: a RA1 (értelmezés, 2026.11.18. délután).** A meghajtó minden más
bemenetét végignézve a vonalat csak két PIC-jel éri el: a DAC (R510-en át a Q503 bázisára, a
CE521 100 µF miatt lassú, legalacsonyabb értéke is ~8,5 V-os vonalat ad) és a RA1 (a D511A-n át
a Q504 bázisára, a visszacsatolásra). A vonal a bitek alatt 0,42 V-ig esik (a vonalprotokoll mérése),
a lefutó él lassú (13 → 1,8 V 228 µs), a felfutó gyors (59 µs). Ez a **kikapcsolt meghajtó**
képe: a vonal a R541–R543 (1,57k) és a készülékek terhelésén passzívan sül ki (τ ≈ 115 µs, ehhez
~70 nF vonalkapacitás kell), visszakapcsoláskor a szabályzó aktívan húzza fel. A meghajtót csak
úgy lehet kikapcsolni, ha a Q504 bázisa a Q503-é fölé kerül: a Q504 viszi el a farokáramot, a
Q503, a Q502 és a Q501 lezár. Egy korábbi szkópos mérés (2026.10.18.) pontosan ezt
mutatja a RA1-en: nyugalomban és beszéd alatt **0,1 V**, a hívás keretének minden bitje alatt
**5 V-os, ≈1,6 ms-os impulzus**, és a SZINKRON rövidzárakor (a vonal lekapcsolva) végig 5 V. A
RA1 tehát **kimenet**: magasan a D511A-n át a visszacsatolást ≈4,4 V-ra húzza (ez ~20 V-os
vonalnak felelne meg), a meghajtó lezár, a vonal leesik; alacsonyan a dióda zár, és a vonal a
DAC szintjére áll vissza (nyugalomban 13,9 V, beszédben 9,8 V, lásd lent).

**Mérve (2026.11.18.):** az R511/R512 találkozásán nyugalomban **3 V** (a 0,1 V-os RA1
mellett). A dióda tehát nem fogja le a visszacsatolást: a **D511A anódja a RA1-en, katódja az
R511/R512 találkozásán** van (a rajz korábban fordítva állt). Ezzel **a keretek forrása igazolt: a PIC RA1 kimenete a meghajtó
visszacsatolását felhúzva kapcsolja le a vonalat a bitek idejére**, a nyugalmi és beszédszintet
a DAC adja. A dióda állású mérés (1,2 V / 0,6 V) beépítve félrevezető volt.

### A DAC és a vonal egy hívás alatt (szkóp, proxis kispaneles, 2026.11.19.)

CH1 a CE521 +-on (DAC, a netlistában `DAC`), CH2 a J501 Vonal +-on, föld a Vonal −-on, 10 s/osztás,
100 kSa/s. Hívás a kapuról, csengetés, felvétel, beszéd (a padon gerjedt), letevés.

| Szakasz | DAC | Vonal (medián) | Megjegyzés |
|---|---|---|---|
| nyugalom (0–19 s) | 3,115 V | 13,85 V | 100 Hz-es hullámosság 0,19 V eff. |
| hívás kezdete (19,45 s) | – | keret | 8 impulzus, 1,57 ms-ig ~3,3 V-ra le, 4,2 ms-onként |
| csengetés (19,5–48 s) | 3,115 V, nem változik | 13,55 V a csengetés alatt, 13,8 V között | 1,5 s be / 1,5 s ki, 10 csengetés |
| felvétel (48,9 s) | keret, utána 0,5 s alatt 2,253 V-ra | 10,47 V | hullámosság 0,03 V eff., a 100 Hz eltűnik |
| beszéd (63–66 s) | 2,253 V | 9,0–12,6 V között leng | |
| ajtónyitás (75,15 s) | 2,253 V, nem változik | 10,5 V | a lakáskészülék két 29,3 kHz-es csomagja (~100 ms, 25 ms szünet, ~75 ms), utána **1480 Hz-es hang** ±0,5 V-tal kb. 1 s-ig (75,28–76,3 s), a végén egy kattanás |
| letevés (80,56 s) | keret, utána vissza 3,115 V-ra | 13,95 V | |

**Mit mutat:**
- **A DAC két kódot használ:** a nyugalmi `1100`-t (számolva 3,104 V × 5,07/5 = 3,15 V, mért
  3,115 V) és a beszédbeli `0011`-et (számolva 2,229 × 5,07/5 = 2,26 V, mért 2,253 V). A váltás a
  **felvételkor** történik, nem a hívás kezdetén; csengetés alatt a DAC nyugalmi kódon marad. A
  CE521 miatt a váltás kb. 0,5 s alatt áll be.
- **Beszéd alatt a meghajtó szabályoz:** 4,8 × 2,253 V = 10,8 V a Q501 emitterén, a D501 után
  ≈ 10,5 V, mért 10,47 V. A 100 Hz-es hullámosság ilyenkor eltűnik (0,19 → 0,03 V eff.).
  **Nyugalomban nem szabályoz** (lásd „Nyugalmi egyenfeszültségek”): a vonal a +15V_RAW-t követi,
  a hálózati hullámossággal együtt.
- **Csengetés:** a központ a vonalfeszültséget nem kapcsolgatja. A csengetés alatt 0,3 V-os
  mélyebb esés és nagyobb 100 Hz-es hullámosság látszik, ez a lakáskészülék csengőjének
  áramfelvétele a szabályozatlan tápon.
- **A lakáskészülék 29,3 kHz-es válaszai** a vonalfeszültségen is látszanak (az áramfelvétel a
  söntön és a meghajtón át): 19,50 s (a hívókeretre), 48,85 s (felvétel), 75,15–75,40 s (ajtónyitás),
  80,5 s (letevés).
- **Ajtónyitás:** a nyitásra a központ a saját hangszóróján kb. 1 s-os, 1480 Hz-es hangot ad
  és ezt a központ mikrofonja akusztikusan
  visszaveszi: így kerül a vonalra, beszéd üzemmódban, a DAC nem vált.
- **Keretek:** a hívás kezdetén, felvételkor és letevéskor egy-egy 8 impulzusos keret (1,57 ms
  alacsony, ~3,3 V-ig, 4,2 ms-onként); ezt a RA1 → D511A adja (lásd lent).
- A DAC-on látszó 25 kHz-es jel mintavételi álnév: a 125 kHz-es proxivivő 100 kSa/s-nál 25 kHz-re
  tükröződik. A DAC net tehát kapja a vivő egy kis részét (kb. 0,02 V eff.).

## A vonali vevő (rajz + értelmezés)

A lakáskészülékek áramfelvétellel jeleznek (29,4 kHz); a központ ezt a meghajtó
tápágában lévő söntön látja:

1. A vonal teljes árama átfolyik az R504–R506 és R501–R503 ellenállásokon (összesen 2,2 Ω).
2. **CE601** (10 µF) a Q501 kollektoráról (R504–R506 alsó vége) leválasztja a váltakozó
   részt → **R601** 100 Ω → **Q601** (BC856B) emittere. A Q601 földelt bázisú: a bázist a
   CE602 (100 µF) a +15 V-ra köti, a munkapontot R602 8,2k és R603 100k / R604 1k adja. Az
   R605 1k a +15 V-ról az emitterkör egyenárama.
3. A Q601 kollektora (munkaellenállás R604 1k a GND-re) → **C601** (997 pF, mért) → **R606** 2,7k
   → **TL074 2-es erősítő** invertáló bemenete. Visszacsatolás R607 33k ∥ **C602** (89 pF, mért), a
   D601A/D601B (BAV99) **egyutas precíziós egyenirányító**. Sávközépen az erősítés
   R607 / (R604 + R606) ≈ 9 (lásd lent: a vevő sáváteresztő). A + bemenet a VREF_5V = 5 V-os referencia (R701 1k + CE701 100 µF).
4. Kimenet (D601A anód) → **R608** 10k → **C603** (107 nF, mért; az 5 V-ra), burkológörbe-szűrő
   (felfutás R608·C603 ≈ 1,1 ms) → **R609** 43k
   → **Q602** (BC856B, emitter a +5 V-on) → kollektor, R610 43k a GND-re → **4051 Y4**.
   Vivő alatt a Q602 nyit, a Y4 magas (a PIC felől mérve: nyugalomban alacsony, keret és nyitójel
   alatt magas).

### A vevő szkóppal (proxis kispaneles, 2026.11.21.)

CH1 a burkolón (R608/R609 találkozása; nyugalomban 4,92 V), CH2 a Q602 kollektorán
(VEVO_Y4, az R610 nem földelt lába). Jel: egy saját mérőeszköz áramimpulzusai a vonalon, 54 mA-es
négyszög, 35 ms, a frekvencia és a kitöltés állítható. A CE601 felirata
10 µF 50 V. (A C601, C602, C603 értékét 2026.11.27-én a proxi nélküliről kiforrasztva mértük, lent.)

| jel (35 ms) | a burkoló esése | Y4 magasan |
|---|---|---|
| 3 kHz | 0,23 V | – |
| 5 kHz | 0,33–0,35 V | – |
| 8 kHz | 0,48 V | – |
| 10 kHz | 0,53 V | 25,4 ms |
| 12 kHz | 0,60 V | 30,4 ms |
| 15 kHz | 0,67–0,68 V | 32,3 ms |
| 20 kHz | 0,77 V | |
| 29,4 kHz, 50 % | 0,96–1,02 V | 35,5 ms |
| 29,4 kHz, 5 % | 0,53 V | 24,8 ms |
| 29,4 kHz, 7 % | 0,59 V | 31,3 ms |
| 29,4 kHz, 10 % | 0,66 V | 32,9 ms |
| 50 kHz | 1,24 V | |
| 100 kHz | 1,13 V | |

- **A vevő frekvenciamenete sima felüláteresztő**, éles határ nincs benne: 10 és 12 kHz között
  csak 0,07 V a különbség. A Y4 kb. 0,5 V-os esésnél billen.
- **A központ elfogadási határa a Y4 hosszán múlik:** egy korábbi mérésben (2026.10.16., csengetés közben) elutasított jelek (10 kHz, 29,4 kHz 5 %) itt 24,8–25,4 ms-ig
  tartják magasan a Y4-et, az elfogadottak (12 kHz, 29,4 kHz 7 %) 30,4–31,3 ms-ig. Lépésenként
  (4,1 ms) mintavételezve ez 6, illetve 7 minta: csengetés közben kb. 7 egymás utáni magas
  Y4-minta kell (értelmezés; a gyári PIC kódját nem ismerjük).
- **A mért kondikkal (proxi nélküli, 2026.11.27.: C601 997 pF, C602 89 pF, C603 107 nF) a vevő sáváteresztő:** a C601 a R604 + R606 (3,7k) mellett ≈ 43 kHz-es
  felüláteresztő, a C602 a R607 mellett ≈ 54 kHz-es aluláteresztő, a közép ≈ 48 kHz. Ez egyezik
  a táblázattal (a csúcs 50 kHz körül, 100 kHz-en már kisebb). A 29,4 kHz a felső-közép alatt
  van, ott az erősítés számolva ≈ 4,4 (a sávközépi 9 fele); a beszéd (300 Hz–3 kHz) 20 dB-nél
  jobban el van nyomva, a R711-es hangszóró-út ugyanarról a kollektorról indul.
- Szimulációval a korábbi helykitöltő értékekkel is hasonló jött ki (kb. 10 % eltérés): a határt a
  küszöb adja, nem a szűrő.
- **Egy lassított élű, lehúzással adott keret a vevőn nem látszik:** a burkoló a zajban marad
  (4,78–4,84 V), a Y4 nem billen. A tartalék tehát nagy: az elfogadáshoz kb. 0,55 V-os esés és ~28 ms kell.
- **Ha a meghajtó a SZINKRON-nal le van kapcsolva** és a vonalat kívülről táplálják, a vevő vak: a
  Q501-en nem folyik áram (mért, 2026.11.21.).

## Hangutak (rajz + értelmezés)

- **Mikrofon → vonal:** MIC + → C703 → R703 1k → **TL074 1-es** invertáló erősítő
  (R704 100k visszacsatolás, ≈ 100×, referencia az 5 V-os VREF_5V, ezen van a 3-as és a 4-es erősítő + bemenete is) → R705 1k → a D701 pontja. Itt a
  **D701A/D701B** (BAV99) mindkét vége az 5 V-on van, ellentétes irányban: az 5 V-os
  munkapont körül ±0,6 V-os határoló (szándékosnak tűnik). → C704 → R706 → a Q503 bázisa
  (a vonalfeszültséget modulálja). A **C704 1 µF** (mért, lent): az R706 1,5k + R510 1k-val
  ≈ 65 Hz-es felüláteresztő, a beszédsávot nem vágja; a hangjel kb. 0,4-szerese jut a bázisra
  (R510 / (R706 + R510), ha a DAC kimenete merev). Erre a pontra a **C705** a **VR702**-ről (10k trimmer)
  is jelet visz: a vett hang (R711/C711 pont, R707 100k-n át) a VR702 **csúszkájára** jut, a pálya egyik vége a GND-n,
  a másik a C705-ön van; a VR702 így állítható osztóként adagolja a vett hang egy részét a
  mikrofonjelhez. (A trimmerek talpán a magányos pad a csúszka: a VR711-en mérve, 2026.12.07.;
  a KiCad-rajz addig mindhárom trimmernél a 2-es padot rajzolta csúszkának. A VR711 ezen a panelen
  maximumra volt tekerve, a csúszka az R712 felőli végen.) Valószínűleg visszhang- vagy hibridkiegyenlítés.
- **Vonal → hangszóró:** Q601 kollektora → R711 10k → (C711 a GND-re, aluláteresztő) →
  C712 → R712 10k → (R731, **VR711** hangerő-trimmer) → C713 → R713 10k → **TL074 3-as**
  (invertáló, R714 20k ∥ C714) → R715 10k → **TL074 4-es** (R716 100k visszacsatolás a
  végfok kimenetéről) → végfok.
- **Végfok (rajz, javítva 2026.11.18. este):** szokásos egytápos, kimeneti kondenzátoros
  AB-osztályú komplementer pár. **Q721** (BC846B, kollektor a +12 V-on) és **Q722** (BC856B,
  kollektor a GND-n) emitterei R721 / R722 (3,3 Ω) át a középpontban találkoznak; a bázisok
  között a **D721A + D721B** soros dióda (előfeszítés), a Q721 bázisa a 4OUT, a Q722 bázisa a
  CE722-n át is a 4OUT-on, R723 1k a Q722 bázisáról a GND-re. A középpontról az R716 100k a
  visszacsatolás (a 4IN−-re). Középpont → **CE721 470 µF** (csatolás) → hangszóró → GND; a
  hangszórón párhuzamosan az R724 (3,3 Ω) + C723 Zobel-tag. A hangszóró − lába (1051-es via) a GND-n,
  a + lába (1050-es via) a CE721 felől kapja a jelet (fényképről ellenőrizve). C724 + R725 (100 Ω) a GND-ről egy csavarfurat fémezett peremére megy,
  ami nem a GND, és sáv sem visz tovább: a kaputábla fémházára. (A korábbi
  rajzon a Q722 kollektora és a CE721 bekötése hibás volt.)
- **A C704, C711, C712 kiforrasztva mérve (2026.11.28.):** C704 = 1 µF, C711 = 1 nF, C712 = 100 nF
  (a rajzon mindhárom helyén addig a 100 nF-os helykitöltő állt). Ebből:
  - **C711 + R711 10k:** ≈ 16 kHz-es aluláteresztő a hangszóró út elején (100 nF-tal 160 Hz
    lenne, az a beszédet elvágná). A jelzővivőt csak kicsit csillapítja (29,4 kHz-en
    ≈ −6 dB, 48 kHz-en ≈ −10 dB); a többit az U701/3 R714 ∥ C714 tagja (a helykitöltő 1 nF-tal
    ≈ 8 kHz) és a Q741-es némítás végzi.
  - **C712 + R712 + VR711 (10k + 10k):** ≈ 80 Hz-es felüláteresztő.
  - Figyelem: a rajzon a nem mért kondik értéke (100 nF, 1 nF, 100 pF, a C431/C432 10 nF-ja)
    csak helykitöltő, nem becslés; a C704 és a C711 is ilyen volt. A **C703** (mikrofon → R703 1k az U701/1 − bemenetére) 100 nF-tal 1,6 kHz-es
    felüláteresztő lenne, ami a beszéd alját levágná: valószínűleg nagyobb (≥ 1 µF), érdemes
    lemérni. Ugyanígy a C705 és a C713.
  - **Kétséges a VR702-es keverés értelmezése:** a D701 pontja (a C705 ide köt) az U701/1 visszacsatolási
    pontja (az R704 innen megy vissza), ezért a hurok kis impedanciásan tartja (≈ R705 / hurokerősítés,
    néhányszor 10 Ω beszédfrekvencián). A VR702-ről a C705-ön át érkező jel így erősen
    (beszédfrekvencián ≈ 30–40 dB-lel) csillapodik, amíg a D701 nem korlátoz. Szkóppal ezen a ponton, a VR702
    állításával lehetne eldönteni, hat-e egyáltalán.
- **Billentyűhang:** RB1 → C731 → R731 → a VR711 felső vége (a hangszóró útja).
- **Kapcsolók az RB0-n:** **Q741** (BC846B, kollektor a GND-n, emitter az R711/C711 ponton,
  bázis R741-on át az RB0-ról) inverz üzemben a vett hangot némítja, ha az RB0 magas.
  **Q742** (**BC846B**, NPN, tokjelölés `1B`; korábban tévesen BC856B-nek rajzolva; emitter a GND-n,
  kollektor a MIC +-on, bázis R742-on át az RB0-ról) a mikrofont zárja rövidre, ha az RB0 magas
  (mért: MIC + nyugalomban 0 V).
- **Az RB0 szkóppal (proxis, 2026.11.19., hívás közben, a vonallal együtt):** nyugalomban és
  csengetés alatt **magas**, a felvételi keret után 0,23 s-mal **alacsony**, és a letevési keretig
  az is marad. Beszéd közben (központ, csend, lakáskészülék, központ) **egyszer sem vált**. Tehát nem
  fél-duplex irányváltó, hanem a beszéd engedélyezése: nyugalomban a hangutak némák (a vonali zaj, a
  keretek és a csengetés nem szól a hangszóróból, a mikrofon nem modulálja a vonalat), beszéd alatt
  mindkét irány egyszerre él (teljes duplex; ezt mutatja a padon a gerjedés is). A Q741 és a Q742
  ehhez illik: magas RB0-nál (nyugalom) a Q741 a vett hangot, a Q742 a mikrofont némítja.
## A léptetőlánc bitjei és a rajz (2026.11.18.)

A lánc RB7 → **U301 → U302 → U303 → U304**. A PIC lépésenként 4 bájtot léptet ki
(a tüskesoron mérve). A rajz szerint az első bájt kerül a lánc végére
(U304), az utolsó az elejére (U301), és bájton belül az MSB megy előre, tehát **`b7` → Q8 …
`b0` → Q1**. Ezt a buszfelvétel mintái egymástól függetlenül igazolják:

| bájt | 4094 | buszfelvétel (nyugalom) | rajz |
|---|---|---|---|
| 1. | U304 | körbejáró 0, 8 helyen | Q1–Q7 a billentyűzet vevőit választja (alacsony = kiválaszt), Q8 bekötetlen |
| 2. | U303 | körbejáró 1, 7 helyen, `b7` = 0 | Q1–Q7 az IR-adók (magas = világít), **Q8 (`b7`) a zár reléje** |
| 3. felső fele | U302 Q5–Q8 | körbejáró 0, 4 helyen (számjegyválasztás) | R301–R304 2,7k → a Q301–Q304 számjegy-tranzisztorok (BC856B, alacsony = ég) |
| 3. alsó fele | U302 Q1–Q4 | `1100` nyugalomban, `0011` hívásban („valami állapot”) | **a vonalfeszültség DAC-ja** (R521–R524) |
| 4. | U301 | szegmensek, alacsony = ég | R311–R318 330 Ω → a kijelző szegmenslábai |

**A DAC ellenőrzése a mért vonalfeszültséggel.** `1100` = U302 Q4 és Q3 magas (R524 10k,
R523 20k) → a DAC ≈ 3,10 V → a Q501 emittere ≈ 14,6 V → a vonal ≈ 13,9 V. Mért nyugalmi
vonalfeszültség: 14,0–14,2 V. `0011` = Q2 és Q1 magas (R522 43k, R521 82k)
→ a DAC ≈ 2,23 V → ≈ 10,5 V → a vonal ≈ 9,8 V. Mért beszéd alatt: 9,9–10,5 V. Tehát **a PIC a hívás állapotát a vonalfeszültséggel jelzi, és ezt
a lánc 3. bájtjának alsó fele állítja**. A számolás közelítő (a Q503 bázisáramát és az R510-t
elhanyagoltam).

**Számjegyek** (a 3. bájt felső fele, az `1110` a jobb szélső helyiérték):
U302 Q5 (`b4`) → R301 → **Q301** = egyesek; Q6 (`b5`) → R302 → **Q302** = tízesek; Q7 (`b6`) → R303 →
**Q303** = százasok; Q8 (`b7`) → R304 → **Q304** = ezresek. A Q301–Q304 kollektora a kijelző
közös anódjaira megy (DS301–DS304).

**A kijelző (rajz + mért, 2026.11.18.):** 4 db **Kingbright SA52-11EWA** (0,52"-os, egyjegyű,
közös anódú, piros) az alsó (előlapi) oldalon, a rajzon **DS301–DS304**: a DS30n közös anódja
(3-as vagy 8-as láb, a tokon belül összekötve) a Q30n kollektora, DS301 = egyesek … DS304 =
ezresek. Kiosztás az adatlap szerint: 1 e, 2 d, 3 közös anód, 4 c, 5 pont, 6 b, 7 a, 8 közös
anód, 9 f, 10 g. A szegmenslábak a négy kijelzőn párhuzamosan mennek az R311–R318-ra. A rajzon
eredetileg tükrözve számozott lábakat az adatlap szerintire javítottam. Szegmenskigyújtással
mérve (dióda állás, piros a Q301 kollektorán, fekete az R315 szabad végén): a **pont** gyullad,
tehát a lenti táblázat és a kiosztás egyezik.

**Szegmensek** (a 4. bájt, a tüskesoron mért bit–szegmens kapcsolatból levezetve; a rajz
szerint minden szegmens a táblázat szerinti kijelzőlábra megy, a pont kigyújtva ellenőrizve):

| U301 | Q1 | Q2 | Q3 | Q4 | Q5 | Q6 | Q7 | Q8 |
|---|---|---|---|---|---|---|---|---|
| bit | `b0` | `b1` | `b2` | `b3` | `b4` | `b5` | `b6` | `b7` |
| szegmens | f | d | b | a | pont | g | e | c |
| ellenállás | R311 | R312 | R313 | R314 | R315 | R316 | R317 | R318 |

## Billentyűzet (rajz, 2026.11.18.)

IR-sorompós billentyűzet: **4 sor és 3 oszlop sugár**, a keresztezésük adja a 12 gombot
Az adók az IR-LED-ek (LED401–LED407), a vevők a fotodiódák
(PD401–PD407). Az alsó oldali LK* diódák (LK0–LK9, LKDEL, LKKULCS) a számlap világítása, nem a sorompó részei.

**Adók:** +5 V → R413 100 Ω → CE411 10 µF (puffer) → R411 **39 Ω** a 4 soros csoport (LED401–LED404)
közös anódjára, R412 **150 Ω** a 3 oszlopos csoport (LED405–LED407) közös anódjára. Minden LED
katódja egy BC846B kollektorán van (emitter a GND-n), a bázisokat az **U303** kimenetei hajtják
1k-n át. Az U303 kimeneteit a PIC RA3-ja engedélyezi.

**Vevők:** a PD401–PD407 katódja közös, az R421 100 Ω-on át a **Q411** (BC846B)
emitterére megy (kollektor az R424/CE421-gyel szűrt 5 V, bázis R422 100k / R423 100k osztóról
ugyanerről, C421 a közös katódpontról a bázisra). Értelmezés: a Q411 adja a fotodiódák záróirányú
feszültségét és a környezeti fény egyenáramát, a C421 miatt a lüktető fotoáramra nagy
impedanciát mutat. Minden fotodióda anódja egy BAV99 felén át (anód a fotodiódán, katód
a 4094-en) az **U304** egy kimenetére megy: az alacsony kimenet választja ki azt a vevőt. A
BAV99-ek másik fele (a 2-es láb) sok helyen bekötetlen.

| csoport | adó: U303 kimenet → tranzisztor → LED | vevő: U304 kimenet → BAV99 → PD |
|---|---|---|
| 4 sor (R411 39 Ω) | Q1 → Q401 → LED401 | Q1 → D401A → PD401 |
| | Q2 → Q402 → LED402 | Q2 → D402A → PD402 |
| | Q3 → Q403 → LED403 | Q3 → D403A → PD403 |
| | Q4 → Q404 → LED404 | Q4 → D404A → PD404 |
| 3 oszlop (R412 150 Ω) | Q5 → Q405 → LED405 | Q5 → D405A → PD405 |
| | Q6 → Q406 → LED406 | Q6 → D406A → PD406 |
| | Q7 → Q407 → LED407 | Q7 → D407A → PD407 |

A párosítás a panelen ellenőrizve (2026.11.18.): **ugyanaz a kimenetszám az U303-en és az U304-n ugyanaz a sugár**, ezért az
átszámozás után az n-edik sugár minden alkatrésze n-re végződik (R40n, Q40n, LED40n, D40nA,
PD40n). Hogy melyik sugár melyik gombokat fedi, azt a LED-ek és a számlap-LED-ek helyzetéből
vezettem le (rajz, nem mérve): 1 = „kulcs 0 DEL” sor, 2 = „7 8 9”, 3 = „4 5 6”, 4 = „1 2 3”;
5 = „1 4 7 kulcs” oszlop, 6 = „2 5 8 0”, 7 = „3 6 9 DEL”. A két szélső oszlop korábban fel volt cserélve a rajzon
(az LK-jelekkel együtt); a 7. sugár mérve: a PD407 takarása a „3 6 9 DEL” oszlopot szakítja meg (2026.12.25.). A számlapon a 0-tól balra a kulcs gomb.

**Erősítés:** a közös katódpont → R431 43k → **LM324 3-as** + bemenete. Visszacsatolás R432
270k, a − bemenet R433 10k-n és C431-n át (váltóáramra ≈ 28×, egyenáramra 1×; az R434/C432 a
+ oldalon a munkapontot követi), vagyis csak a lüktető jel erősödik, a környezeti fény
nem. → C433 → R435 10k → **LM324 1-es**, komparátorként (R436 100k a kimenetről a − bemenetre, a D408 a − bemenet és a GND
között, a + bemenet ≈ 0,18 V az R437/R438 osztóról, lásd lent) → **4051 Y5**. Ez egyezik a PIC felől mért jellel
(Y5: szabad sugár magas, takart alacsony, 42 µs-os ablak). Az LM324 2-es erősítője
bekötetlen (lásd a proxinál), a 4-es nem használt (+ a GND-n, − a kimeneten).

**A D408 és az U401/1 (mért a proxison, 2026.11.19.; a régi, 5 V-os munkaponttal számoló
értelmezés téves volt).** A rajz stimmel: az U401 3-as lába (+) az R437 2,7k-n át az RC-szűrt
5 V-ról (4,894 V) és az R438 100 Ω-on át a GND-ről kapja a munkapontját, a D408 anódja közvetlenül a
GND-n, a katódja a 2-es lábon (−).

| Mérés (proxis, szabad sugarak) | Érték | Jelentés |
|---|---|---|
| U401 3 (+) | 0,175 V | = 4,894 × 100 / 2800: az R437/R438 osztó |
| U401 2 (−) | 0,229 V | a + fölött: a kimenet alacsonyban áll |
| U401 1 (kimenet → Y5) | 0,213 V | alacsony; gomb letakarásakor rövid ideig felugrik (DC-műszer csak átlagot lát) |
| D408 anód ↔ GND | csipog | |
| U401 3 ↔ GND | 100 Ω | R438 |
| D408 katód ↔ U401 2 | 0 Ω | |
| D408 diódateszt (áramkörben) | 0,269 V | a párhuzamos út (R436 100k) elhanyagolható: **Schottky** (vagy germánium), nem zener |

**Működés:** az U401/1 komparátor kb. 0,18 V-os küszöbbel. Nyugalomban a − bemenet az R436-on át a
kimenet közelében, a + fölött áll, a kimenet alacsony. A sugár impulzusa a C433-on át negatív
irányban rántja a − bemenetet, ilyenkor a + alá kerül, és a kimenet felbillen (szabad sugár =
impulzus = **Y5 magas**, takart = alacsony; ez egyezik a PIC felől mért jellel, a régi
ellentmondás megszűnt). A − bemenet így a GND alá menne, az LM324 bemenete viszont −0,3 V alatt
már nem megbízható (abszolút határérték, a bemenet parazita diódája nyit, a kimenet fázist
fordíthat). A D408 ezt fogja meg: a Schottky ~0,27 V-on a − bemenetet a GND alatt legfeljebb
ennyire engedi (bemenetvédelem), és mellékesen szintet is visszaállít (az impulzussor alja
fogva van, a küszöb nem vándorol a kitöltéssel). A proxi nélkülin ez utólagos, kézi javítás, a
proxison nyomtatott áramkörön van: a gyártó a hibát a későbbi kiadásban beépítette.
**A proxi nélkülin ugyanez (mért kikapcsolva, 2026.11.19.):** D408 anód ↔ GND csipog, U401 3 ↔ GND
100 Ω, D408 katód ↔ U401 2 csipog, diódateszt ≈ 0,27 V. A kapcsolás tehát azonos, csak a dióda
helye kézi.

**Számlapvilágítás (rajz, 2026.11.18.):** három, egyenként 4 LED-es soros füzér a +12 V-ról,
gombsoronként: R441 220 Ω → LK3 → LK6 → LK9 → LKDEL → GND; R442 → LK2 → LK5 → LK8 → LK0 → GND;
R443 → LK1 → LK4 → LK7 → LKKULCS → GND (az LKKULCS és az LKDEL GND-kötése és az LK5/LK8 pont
téves zárkötése 2026.11.18-án javítva). 4 LED soros és 220 Ω 12 V-ról piros vagy zöld LED-nek
felel meg (≈ 20 mA), fehérnek nem.

## Nyitógomb és SZINKRON kapocs (rajz, 2026.11.18.)

- **J903 nyitógomb:** +12 V → R911 4,7k → a kapocs (a másik kapocs a GND), → R912 270k →
  R913 270k / C911 a GND-re (felezés + szűrés) → R914 2,7k → **4051 Y1**. Nyugalomban
  ≈ 6 V (a 4051 védődiódája 5 V-ra fogja, a 135k-s osztón ez néhány µA), megnyomva 0 V.
  A PIC felől mérve: nyugalomban magas, rövidre zárva alacsony.
  Az **S1** (nyomógomb a panelen) a J903-mal párhuzamos: ugyanaz a nyitógomb.
- **J904 SZINKRON:** +12 V → R921 33k → a kapocs (nyugalomban 10,9 V, mért 2026.10.18.).
  Meghajtás: PIC RA4 (R924 1k felhúzással) → R923 4,7k → **Q921** (BC846B) bázis, a
  kollektor R922 100 Ω-on át a kapocsra húz. Visszaolvasás: a kapocs → **R925 270k** →
  R926 100k / C921 a GND-re → R927 2,7k → **4051 Y2**. Ez a 2026.10.18-án keresett „104 a
  kapocs netjén”: a 100k az osztó alsó tagja.
  A Q921 emittere a GND-n (rajz, 2026.11.18. 02:30-as export).

## Megjegyzések a rajzhoz

- **BAV99-ek:** mindegyik pár a fenti kiosztás szerint van rajzolva (a közös 3-as láb
  az egyik katódja és a másik anódja), a D511A-en mérve is stimmel. A D701A/D701B-nál a 3-as
  láb az 5 V, az 1-es és a 2-es láb is az R705/C704 ponton van: ellentétes irányú diódapár.
- **D901B** lógó katódja nem hiba: a BAV99 két soros diódájából itt csak az egyik kell
  (D901A, a K901 szabadonfutója, anód a GND-n, katód a Q902 kollektorán), a másik fél szabad vége
  bekötetlen. Ugyanígy a D902B (zárrelé), a D40nB (billentyűzet), a D511B és a D802B.
- **Kijelzőrész (javítva 2026.11.18.):** az U301 Data (RB7) és az U301/U302 Strobe (RB2) a rajzon
  hiányzott, csipogtatva mindkettő megvan (a Strobe útvonala nem látszik, valószínűleg a kijelzők
  alatt fut), berajzolva. A kijelzők a, f, g szegmense és a DS304 közös anódja szintén pótolva.
  Az U301/U302 OE (15) a +5 V-on: a kijelzőlánc mindig engedélyezve, az U303-mal ellentétben.
- **ATtiny44A (U801), LMV321 (U802):** 2026.11.19. óta a kispanel szerint bekötve (lásd „A 8xx
  blokk”); a proxi nélkülin egyik sincs beültetve.
- **D408** kisjelű Schottky, nem zener (lásd „Billentyűzet”); a D501 (1N5819) is Schottky.
- **Q904** NPN fototranzisztor (nem fotodióda, lásd „Relék”); a bázisa nincs kivezetve.
- **U203** foglalatban van, bármilyen 24xx EEPROM mehet bele, amit a PIC kezel (a rajzon
  24LC64 áll); a tokfelirat nem számít.
- **Nyitott kérdések:** a proxi nélküli panel nyugalmi feszültségei (a fotózáshoz leszedett
  alkatrészek visszaforrasztása után); kezeli-e a proxi nélküli panel PIC-je a proxit; a nem mért
  kondik értéke (elsőként a C703, a mikrofon csatolókondija).
- **PCB Tracer:** a varisztoroknál (RV101, RV901) az export „Missing: Resistance” figyelmeztetést
  ad (a program a varisztort ellenállásként kezeli); „Proceed”, értéket nem kell beírni.
