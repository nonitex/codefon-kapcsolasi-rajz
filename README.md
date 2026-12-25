# Codefon kaputelefon: visszafejtett nyákrajzok

<p align="center"><a href="kepek/pcbtracer_retegek.webp"><img src="kepek/pcbtracer_retegek.webp" alt="A főpanel a PCB Tracerben, rétegenként"></a></p>

<p align="center"><a href="kepek/codefon_szamlap.webp"><img src="kepek/codefon_szamlap.webp" width="260" alt="A kispaneles Codefon központ számlapja"></a></p>

A **Codefon** kaputelefon-rendszer központjának "kispaneles" néven ismert verziója (PIC16F648A, fényhidas billentyűzet, 125 kHz-es proxi olvasó)
fénykép és mérések alapján visszafejtve, átrajzolva, netlist-el.

A repóban ott van a hozzá tartozó digitális lakástelefon, egy régi MKT lakástelefon, az MKT modul és a DP100 kódzár rajza is.

**Saját firmware a központhoz:** a panel PIC16F648A-jára írt nyílt forrású firmware és a gyári működés leírása külön repóban van:
**[codefon-kispaneles-firmware](https://github.com/nonitex/codefon-kispaneles-firmware)** ([részletek lent](#saját-firmware)).

**Tartalom:** [A központ nyákrajza](#a-központ-nyákrajza) · [Kapcsolási rajz](#kapcsolási-rajz) · [A működés leírása](#a-működés-leírása) ·
[Saját firmware](#saját-firmware) · [Digitális lakástelefon](#digitális-lakástelefon) · [MKT lakástelefon](#mkt-lakástelefon) ·
[MKT modul](#mkt-modul) · [DP100 kódzár](#dp100-kódzár) · [Licensz](#licensz)

## A központ nyákrajza

A [PCB Tracer](https://pcbtracer.com) projekt a [`pcbtracer/Codefon-kispaneles/`](pcbtracer/Codefon-kispaneles/) mappában van:

- a rajz (JSON), [netlista](pcbtracer/Codefon-kispaneles/netlists/) és [alkatrészlista](pcbtracer/Codefon-kispaneles/BOM/);
- a két oldal igazított fotója: [előlap](pcbtracer/Codefon-kispaneles/images/front_DSCN0440_aligned.jpg),
  [hátlap, tükrözve](pcbtracer/Codefon-kispaneles/images/back_DSCN0429_mirrored_aligned.jpg);
- a [**proxis** panel előlapja](kepek/proxis_kispaneles_elolap.jpg), pixelre ugyanabban a helyzetben, mint a rajz előlapi
  fotója: rajta a kispanel és a gyárilag beültetett proxi-alkatrészek.

**Megnyitás:** a <https://pcbtracer.com> oldalon nyisd meg projektként a mappát (a böngésző engedélyt kér hozzá; a program
percenként ment bele, a régi mentéseket a `history/` mappába teszi). Az alkatrészre kattintva látszik az értéke, a funkciója
és a megjegyzése, a sárga Test Pointokon a mért értékek.

### Fontos tudnivalók a rajzhoz

- **Két változat:** a fotók a proxi nélküli panelről készültek, de a rajz már a proxis változatot is
  tartalmazza. Ha egy alkatrész csak az egyik változaton van beültetve, a megjegyzése
  `[beültetés: proxis]`, `[beültetés: proxi nélküli]` vagy `[beültetés: egyik sem]` címkével kezdődik.
- **Fotóról hiányoznak:** Elkók, 2 db relé, a kispanel az ATtiny44A-val és a többi proxi-alkatrész, a tüskesor, mert a sávok így jobban láthatóak. A rajzon már mind ott van, csak a fotóról hiányoznak. 
- **Alkatrészjelek blokkonként:** 1xx táp, 2xx PIC, 3xx kijelzőlánc, 4xx billentyűzet,
  5xx vonalmeghajtó, 6xx vonali vevő, 7xx hang, 8xx proxi, 9xx relék és kapcsok.
- **Kondenzátorértékek:** az SMD kondik feliratlanok. Fontosabb kondik lemérve, ahol a megjegyzés nem írja, hogy mért vagy
  szkópból becsült, ott az érték csak helykitöltő.

### Saját átalakítás: gépelés a tüskesorról

[A képen](kepek/kapuegyseg_atalakitas.jpg) látszik, hová kell forrasztani az R1000-et
(2,2 kΩ, átvágott sáv fölött) és az R1001-et (100 kΩ), hogy a tüskesorra kötött ESP32-re épülő kapuegység gépelni tudjon a billentyűzeten
és lássa a HEF4051 kimenetét.

## Kapcsolási rajz

<p align="center"><a href="kicad/kispaneles.pdf"><img src="kepek/kapcsolasi_rajz_belyeg.webp" alt="A kapcsolási rajz egyik lapja: a vonalmeghajtó"></a></p>

Blokkvázlat + 12 lap (a képen a vonalmeghajtó), **[PDF-ben](kicad/kispaneles.pdf)** és KiCad 9 projektként a
[`kicad/`](kicad/) mappában (`kispaneles.kicad_pro`, a lapok `.kicad_sch`, a szimbólumok `kispaneles.kicad_sym`).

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

## A működés leírása

A [`leiras/kozpont_kispaneles.md`](leiras/kozpont_kispaneles.md) blokkonként végigmegy a panelen (táp, PIC, kijelzőlánc,
billentyűzet, vonalmeghajtó, vonali vevő, hangutak, proxi, relék), mérési táblázatokkal. Jelöli, mi van mérve, mi jön csak a
nyomkövetésből, és mi a rajzból levont, méréssel nem igazolt működés.

## Saját firmware

A **[codefon-kispaneles-firmware](https://github.com/nonitex/codefon-kispaneles-firmware)** repóban van:

- nyílt forrású firmware a panel PIC16F648A-jára, amely a gyári központ viselkedését másolja (kezelés, szervizmenü,
  EEPROM-tartalom, vonali protokoll), a gyári programkód nélkül;
- a gyári működés mérésekből készült leírása: [kezelés, időkorlátok, szervizmenü, EEPROM-térkép](https://github.com/nonitex/codefon-kispaneles-firmware/blob/main/docs/gyari_mukodes.md),
  [a lakásvonal jelei](https://github.com/nonitex/codefon-kispaneles-firmware/blob/main/docs/vonal.md),
  [a PIC lábai és időzítései](https://github.com/nonitex/codefon-kispaneles-firmware/blob/main/docs/idozites.md).

> ⚠️ A firmware eddig **csak asztalon futott**, éles rendszerben, épületben még nem, a kártyás belépés pedig valódi kártyával nincs
> kipróbálva. A gyári firmware nem menthető le a PIC-ből mert CP-védett, az égetés végleg törli: égetés előtt olvasd el az ottani README-t.

## Digitális lakástelefon

<p align="center"><a href="lakastelefon-digitalis/"><img src="kepek/lakastelefon-digitalis_belyeg.webp" width="640" alt="A digitális lakástelefon kapcsolási rajza"></a></p>

A Codefon digitális lakáskészülék (PIC12F508 + 4051) kapcsolási rajza a [`lakastelefon-digitalis/`](lakastelefon-digitalis/) mappában,
két változatban, PDF-ben és [KiCadben](lakastelefon-digitalis/kicad/):

- [fotó alapján](lakastelefon-digitalis/lakastelefon_foto_alapjan.pdf): a valódi panelről, fotók és mérések alapján rajzolva;
- [blokkábra alapján](lakastelefon-digitalis/lakastelefon_rajz_alapjan.pdf): a neten keringő gyári rajz újrarajzolva.

A [leírásban](lakastelefon-digitalis/README.md) benne van a kettő eltérése és két átalakítás:

<div align="center">

| [128-as lakás](lakastelefon-digitalis/README.md#128-as-lakás) | [A csengőhang halkítása](lakastelefon-digitalis/README.md#a-csengőhang-halkítása) |
|:---:|:---:|
| <a href="lakastelefon-digitalis/kepek/mod_128_lakas_jumper.png"><img src="lakastelefon-digitalis/kepek/mod_128_lakas_jumper.png" width="320" alt="128-as lakás: a 4051 5-ös lába a GND-re kötve"></a> | <a href="lakastelefon-digitalis/kepek/mod_csengo_hangero.png"><img src="lakastelefon-digitalis/kepek/mod_csengo_hangero.png" width="320" alt="A csengőhang halkítása trimmer potméterrel"></a> |

</div>

## MKT lakástelefon

<p align="center"><a href="lakastelefon-MKT/"><img src="kepek/lakastelefon-MKT_belyeg.webp" width="800" alt="Az MKT lakástelefon nyákrajza"></a></p>

Egy régi, analóg, 1+n rendszerű MKT lakáskészülék (SC-AP1122, ANDALUZIA(MKT) 1.3) panelje a [`lakastelefon-MKT/`](lakastelefon-MKT/)
mappában: visszafejtett nyákrajz PCB Tracer projektként, netlista, és a [leírás](lakastelefon-MKT/README.md) a bekötéssel, a kapcsolókkal,
a Z / A / K- / L+ kapcsokkal és a „2H” jumperrel. Codefon központon csak [MKT modullal](#mkt-modul) használható.

## MKT modul

<p align="center"><a href="mkt-modul/"><img src="kepek/mkt-modul_belyeg.webp" width="800" alt="Az MKT modul nyákrajza"></a></p>

Ezzel működnek a régi, analóg MKT lakástelefonok a Codefon központon: a központ digitális vonalát fordítja le nekik
(PIC16F505, 16 vagy 32 lakás). Az [`mkt-modul/`](mkt-modul/) mappában: visszafejtett nyákrajz PCB Tracer projektként, netlista,
és a [leírás](mkt-modul/README.md) a PIC lábainak szerepével és egy hívás szkóppal mért menetével.

## DP100 kódzár

<p align="center">
  <a href="dp100-kodzar/"><img src="kepek/dp100-kodzar_szamlap.webp" height="360" alt="A DP100 kódzár számlapja"></a>
  <a href="dp100-kodzar/"><img src="kepek/dp100-kodzar_rajz.webp" height="360" alt="A DP100 kódzár nyákrajza"></a>
</p>

Önálló digitális kódzár 125 kHz-es kártyaolvasóval (DK2 V1.3, PR.4, PIC16F883), nem a Codefon rendszer része. A [`dp100-kodzar/`](dp100-kodzar/)
mappában: visszafejtett nyákrajz PCB Tracer projektként, netlista, és a [leírás](dp100-kodzar/README.md) a csatlakozókkal és jumperekkel,
a mért tápfeszültségekkel, a billentyűzet és a kártyaolvasó működésével, hibakeresési táblázattal, a diódák cseretípusaival, valamint a gyári adatlappal és programozási útmutatóval.

## Licensz

[CC BY-SA 4.0](LICENSE): szabadon felhasználható és átdolgozható a forrás megnevezésével; az
átdolgozott változat is ugyanezzel a licenccel adható tovább.
A Codefon név a jogtulajdonosáé. Ez egy független, nem hivatalos munka, a gyártóhoz nincs köze.