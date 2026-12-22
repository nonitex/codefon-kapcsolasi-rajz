# Codefon kispaneles központ: visszafejtett nyákrajz

[![A főpanel a PCB Tracerben, rétegenként](kepek/pcbtracer_retegek.webp)](kepek/pcbtracer_retegek.webp)

A **Codefon** kaputelefon-rendszer központjának "kispaneles" néven ismert verziója (PIC16F648A, fényhidas billentyűzet, 125 kHz-es proxi olvasó)
fénykép és mérések alapján visszafejtve, átrajzolva, netlist-el.

## Mi van benne

| Hely | Tartalom |
|---|---|
| [`pcbtracer/Codefon-kispaneles/`](pcbtracer/Codefon-kispaneles/) | a [PCB Tracer](https://pcbtracer.com) projekt: a rajz (JSON), a két oldal igazított fotója ([`images/`](pcbtracer/Codefon-kispaneles/images/): [előlap](pcbtracer/Codefon-kispaneles/images/front_DSCN0440_aligned.jpg), [hátlap, tükrözve](pcbtracer/Codefon-kispaneles/images/back_DSCN0429_mirrored_aligned.jpg)), netlista ([`netlists/`](pcbtracer/Codefon-kispaneles/netlists/)), alkatrészlista ([`BOM/`](pcbtracer/Codefon-kispaneles/BOM/)) |
| [`leiras/kozpont_kispaneles.md`](leiras/kozpont_kispaneles.md) | a működés blokkonként (táp, PIC, kijelzőlánc, billentyűzet, vonalmeghajtó, vonali vevő, hangutak, proxi, relék), mérési táblázatokkal |
| [`kicad/kispaneles.pdf`](kicad/kispaneles.pdf) | **kapcsolási rajz** PDF-ben: blokkvázlat + 12 lap (lásd lent) |
| [`kicad/`](kicad/) | ugyanez KiCad 9 projektként (`kispaneles.kicad_pro`, a lapok `.kicad_sch`, a szimbólumok `kispaneles.kicad_sym`) |
| [`kepek/proxis_kispaneles_elolap.jpg`](kepek/proxis_kispaneles_elolap.jpg) | a **proxis** panel előlapja, pixelre ugyanabban a helyzetben, mint a rajz előlapi fotója: rajta a kispanel és a gyárilag beültetett proxi-alkatrészek |
| [`kepek/kapuegyseg_atalakitas.jpg`](kepek/kapuegyseg_atalakitas.jpg) | **saját átalakítás**, gyárilag nincs a panelen, ezért a rajzon sem: hová kell forrasztani az R1000-et (2,2 kΩ, átvágott sáv fölött) és az R1001-et (100 kΩ), hogy a tüskesorra kötött kapuegység gépelni tudjon a billentyűzeten és lássa a HEF4051 kimenetét |
| [`lakastelefon-digitalis/`](lakastelefon-digitalis/)<br><a href="lakastelefon-digitalis/"><img src="kepek/lakastelefon-digitalis_belyeg.webp" width="240" alt="A digitális lakástelefon kapcsolási rajza"></a> | a **lakástelefon** (digitális lakáskészülék) kapcsolási rajza két változatban, PDF-ben ([fotó alapján](lakastelefon-digitalis/lakastelefon_foto_alapjan.pdf), [gyári rajz alapján](lakastelefon-digitalis/lakastelefon_rajz_alapjan.pdf)) és [KiCadben](lakastelefon-digitalis/kicad/), plusz két átalakítás ([128-as lakás](lakastelefon-digitalis/README.md#128-as-lakás), [csengőhang halkítása](lakastelefon-digitalis/README.md#a-csengőhang-halkítása)) |
| [`lakastelefon-MKT/`](lakastelefon-MKT/)<br><a href="lakastelefon-MKT/"><img src="kepek/lakastelefon-MKT_belyeg.webp" width="240" alt="Az MKT lakástelefon nyákrajza"></a> | egy **MKT lakástelefon** (analóg, 1+n rendszerű, Andalúzia) visszafejtett nyákrajza PCB Tracer projektként, [bekötéssel és a kapcsolók leírásával](lakastelefon-MKT/README.md) |
| [`mkt-modul/`](mkt-modul/)<br><a href="mkt-modul/"><img src="kepek/mkt-modul_belyeg.webp" width="240" alt="Az MKT modul nyákrajza"></a> | az **MKT modul** visszafejtett nyákrajza PCB Tracer projektként és [leírása](mkt-modul/README.md): ezzel működnek a régi MKT lakástelefonok a Codefon központon |

## Megnyitás

A <https://pcbtracer.com> oldalon nyisd meg projektként a [`pcbtracer/Codefon-kispaneles/`](pcbtracer/Codefon-kispaneles/) mappát
(a böngésző engedélyt kér a mappához; a program percenként ment bele, a régi mentéseket a
`history/` mappába teszi). Az alkatrészre kattintva látszik az értéke, a funkciója és a
megjegyzése, a sárga Test Pointokon a mért értékek.

## Kapcsolási rajz

**[A kapcsolási rajz PDF-ben (kicad/kispaneles.pdf)](kicad/kispaneles.pdf)**, és KiCad 9 projektként a
[`kicad/`](kicad/) mappában (`kispaneles.kicad_pro`).

> **A kapcsolási rajz AI-val készült** (Claude), a kézzel visszafejtett nyákrajz (a PCB Tracer
> projekt netlistája) alapján: a program generálta a lapokat és a vezetékezést, majd a rajz
> netlistáját visszaellenőrizte a nyákrajzéval (minden alkatrész, láb és net egyezik, a KiCad ERC
> hiba nélkül fut). A hiteles forrás a nyákrajz; ha a kettő eltér, az a rajz hibája.

Az első lap a blokkvázlat, alatta 12 lap az alkatrészjelek százasai szerint: táp, PIC/4051/EEPROM,
léptetőlánc, kijelző, IR-adók, IR-vevők, vonalmeghajtó, vonali vevő, mikrofon, hangszóró, proxi,
relék. A lapon belül vezeték köt, a lapok között globális címke (mellette a `[lap]` hivatkozás). A
kijelző lapon a szegmenssínek keresztezésében a pont jelent kötést. A BAV99-ek két külön diódaként
szerepelnek (`D401A`, `D401B`), és megmaradtak a betűs nevek (LKDEL, MIC stb.), ezért KiCadben
**ne futtasd az Annotate-et**, mert átnevezné őket.

## Digitális lakástelefon

A Codefon digitális lakáskészülék (PIC12F508 + 4051) kapcsolási rajza a
[`lakastelefon-digitalis/`](lakastelefon-digitalis/) mappában van: a valódi panelről fotók és mérések alapján
rajzolt változat ([PDF](lakastelefon-digitalis/lakastelefon_foto_alapjan.pdf)), a neten keringő gyári
rajz újrarajzolva ([PDF](lakastelefon-digitalis/lakastelefon_rajz_alapjan.pdf)), a kettő eltérései, és két
átalakítás. A rajzok kézzel készültek, a két rajz netlistájának összevetése AI-val (Claude).

## MKT lakástelefon

Egy régi rendszerű, analóg MKT lakáskészülék (SC-AP1122, ANDALUZIA(MKT) 1.3) panelje a
[`lakastelefon-MKT/`](lakastelefon-MKT/) mappában: nyákrajz, netlista, a Z / A / K- / L+ kapcsok és a „2H”
jumper magyarázata. Codefon központon csak MKT illesztő modullal használható.

## MKT modul

A Codefon központ digitális vonalát a régi, analóg MKT lakástelefonoknak fordító panel (PIC16F505, 16 vagy 32 lakás)
az [`mkt-modul/`](mkt-modul/) mappában: nyákrajz, netlista, a PIC lábainak szerepe és egy hívás menete szkóppal mérve.

## Fontos tudnivalók

- **Két változat:** a fotók a proxi nélküli panelről készültek, de a rajz már a proxis változatot is
  tartalmazza. Ha egy alkatrész csak az egyik változaton van beültetve, a megjegyzése
  `[beültetés: proxis]`, `[beültetés: proxi nélküli]` vagy `[beültetés: egyik sem]` címkével kezdődik.
- **Fotóról hiányoznak:** Elkók, 2 db relé, a kispanel az ATtiny44A-val és a többi proxi-alkatrész, a tüskesor, mert a sávok így jobban láthatóak. A rajzon már mind ott van, csak a fotóról hiányoznak. 
- **Alkatrészjelek blokkonként:** 1xx táp, 2xx PIC, 3xx kijelzőlánc, 4xx billentyűzet,
  5xx vonalmeghajtó, 6xx vonali vevő, 7xx hang, 8xx proxi, 9xx relék és kapcsok.
- **Kondenzátorértékek:** az SMD kondik feliratlanok. Ahol a megjegyzés nem írja, hogy mért vagy
  szkópból becsült, az érték csak helykitöltő.
- **Mért / rajz / értelmezés:** a leírás jelöli, mi van mérve, mi jön csak a nyomkövetésből, és mi
  a rajzból levont, méréssel nem igazolt működés.

## Licensz

[CC BY-SA 4.0](LICENSE): szabadon felhasználható és átdolgozható a forrás megnevezésével; az
átdolgozott változat is ugyanezzel a licenccel adható tovább.
A Codefon név a jogtulajdonosáé. Ez egy független, nem hivatalos munka, a gyártóhoz nincs köze.