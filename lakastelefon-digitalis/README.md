# Codefon lakástelefon (digitális lakáskészülék): kapcsolási rajz

A Codefon digitális lakáskészülék (PIC12F508 + 4051-es multiplexer, BC846/BC856 tranzisztorok)
kapcsolási rajza KiCadben, két változatban, és két bevált átalakítás.

| Fájl | Tartalom |
|---|---|
| [`lakastelefon_foto_alapjan.pdf`](lakastelefon_foto_alapjan.pdf) | **a valódi panelről** (fotók és mérések alapján) rajzolt kapcsolás, a mért alkatrészértékekkel |
| [`lakastelefon_rajz_alapjan.pdf`](lakastelefon_rajz_alapjan.pdf) | a neten keringő gyári kapcsolási rajz KiCadben újrarajzolva |
| `kicad/` | mindkettő KiCad-rajzként (`.kicad_sch`, KiCad 10) és netlistaként (`.net`) |
| `kepek/` | a két átalakítás képe |

## A két rajz

- **Fotó alapján** (`lakastelefon_foto_alapjan`): a panel két oldaláról készült fotókból
  visszafejtve, az alkatrészértékek a panel feliratai és mérések szerint (a diódák
  diódateszttel, a zenerek feszültsége mérve). A fotók a rajzlapon kívül, a KiCad-fájlban vannak.
  **Ez a hiteles.**
  Diódák (2K2-n át záróirányban mérve): a D1-en és a D2-n 30 V mérve, a D4
  3,2 V-os, a D5 5,5 V-os zener. A D5 helyén néha MMBZ5232B (5,6 V, jelölése 8GK) van.
- **Rajz alapján** (`lakastelefon_rajz_alapjan`): a neten keringő gyári rajz
  ([CODEFON EVKT100 LAKASKESZULEK, elektrotanya.com](https://elektrotanya.com/codefon_evkt100_lakaskeszulek.pdf/download.html))
  átrajzolva, az értékek a gyári rajz SMD-kódjaival (pl. 473 = 47 kΩ). A gyári rajz képe a
  KiCad-fájlokban (mindkettőben) a rajzlap mellett látható, alatta a forrása.

A két rajz alkatrészjelei eltérnek (pl. a PIC az egyiken U2, a másikon U1). Az alkatrészeket a
bekötésük alapján párosítottuk össze, és a két netlistát így vetettük össze. A rajzok
kézzel készültek; a párosítás és az összevetés AI-val (Claude) készült.

### Eltérések (a fotó alapján készült rajz jelöléseivel, zárójelben a rajz alapján készült jelei)

1. **Hangszóró (TEL 4):** a fotó alapján a D1 katódja, a Q2 emittere és a Q3 kollektora egy
   külön csomópont (sárga ér, póthangszóró), a hangszóró ez és a GND között van. A rajz alapján
   ez a csomópont a GND-n van, így a D1 (D5) rövidre zárva. Az ok: a rajz alapján készült
   változatban a hangszóró csak grafika, és a vezeték átfut rajta a GND-ig. A gyári rajzon a
   hangszóró a TEL 4 és a GND között van, ez tehát átrajzolási hiba.
2. **Mikrofon (TEL 2):** a fotó alapján a C5 (1 nF) a piros ér (R13) és a GND között van. A rajz
   alapján ugyanígy a mikrofon-grafikán átfutó vezeték a TEL 2-t a GND-re köti, így a C5 (C3)
   mindkét lába a GND-n van. Ez is átrajzolási hiba.
3. **A PIC és a 4051 címvezetékei:**
   - fotó alapján: PIC 3. láb → 4051 11-es láb (A), R2 270 kΩ és R1 470 kΩ; a 4051 9-es lába (C)
     az R1 másik végén, a C1 (1 nF) innen megy a GND-re. A PIC 2. lába → 4051 10-es láb (B), R27, D4.
   - rajz alapján: PIC 3. láb → 4051 9-es láb (C), R4 (R2) és R5 (R1); a 4051 11-es lába (A) csak az
     R5 (R1) másik végén van. A C2 (C1) a PIC 2. lábán (4051 10-es láb) van, nem a 9-esen.
4. **R1:** a panelen 474 a felirata (470 kΩ), a gyári rajzon 473 (47 kΩ).
5. **Lakásszám-jumperek:** a fotó alapján hét jumper (JP1–JP7, súlyuk 1, 2, 4 … 64) a 4051
   2, 1, 4, 12, 13, 14, 15-ös lábán; az 5-ös láb szabad (lásd lent a 128-as átalakítást). A rajz
   alapján egy 8-as DIP-kapcsoló van, az 5-ös lábon is.
6. **Csak a fotó alapján készült rajzon:** négy mérőpont (TP1–TP4) és a kondenzátorok mért
   értékei (a rajz alapján üresek, `C`). A C3 140 nF-ja kiforrasztva mért érték, a névleges
   valószínűleg 150 nF.

Minden más bekötés egyezik.

### Ellenőrző mérések (a fotó alapján készült rajz jelöléseivel)

Két részletet működő készüléken is megmértünk, mert egy másik, független visszafejtés
ezeket másképp rajzolta. Mindkettő a fotó alapján készült rajzot igazolta.

1. **A PIC tápja** (2026-12-09, a készülék a padi vonalon, a kagyló a helyén, hívás nélkül).
   A Q1 (BC846, 1 = bázis, 2 = emitter, 3 = kollektor) emitterkövető, a D5 5,5 V-os zener a
   bázisán, a kollektora és az R26 100k a védett vonalon (a D2 katódján).
   - A Q1 kollektora **13,65 V** (a nyugalmi vonal mínusz a D2 esése), a bázisa **5,55 V** (a D5).
   - Egy készülék nyugalmi áramfelvétele **0,81 mA** (multiméterrel, sorban a vonal +
     vezetékével; csengetés alatt kb. 43 mA, beszéd alatt 45 mA). Ennyi csak úgy jöhet ki, ha
     a PIC nyugalomban is folyamatosan tápot kap a Q1-en át: az érzékelő ágon (R12 47k,
     D4, GP5) nyugalomban legfeljebb kb. 0,1 mA folyhat.
   - A D5 nyitóirányban diódateszten ugyanúgy kb. 0,7 V-ot mutat, mint egy 1N4148. Zenert
     csak a záróirányú mérés (pl. tápról 2K2-n át) mutat ki.
2. **A 4051 9-es lába (C)** (2026-12-10, szkóppal, egy hívás elején). A 9-es láb az R1 470k
   és a C1 1 nF csomópontja, a PIC 3-as lábáról (GP4) kapja a jelet, a GP0-hoz nincs köze.
   - A GP4 kb. 1 ms-ra magasra megy. A 9-es láb ezt lassan követi (felfutás τ ≈ 0,50 ms,
     az R1 · C1 = 0,47 ms), a GP4 közbeni 60 µs-os lehúzásaira csak kicsit mélyed be
     (4,0 → 3,5 V).
   - A GP0-n kb. 40 ms-tól kb. 2 kHz-es csengőjel szól, a 9-es láb közben végig 0 V.
   - A PIC tehát két lábából három címvonalat csinál: a GP4 hosszú szintje állítja a lassú
     C-t (9-es láb), a rövid váltásai a gyors A-t (11-es láb), a GP5 a B-t (10-es láb).

## Átalakítások

Saját felelősségre: a panel a kaputelefon-vonalról kap tápot, forrasztás előtt húzd ki.

### 128-as lakás

[![128-as lakás jumper](kepek/mod_128_lakas_jumper.png)](kepek/mod_128_lakas_jumper.png)

A 128-as vagy afölötti lakásszámhoz a 4051 5-ös lábát a GND-re kell kötni (pl. a 6-os lábhoz,
ahogy a képen). Kipróbálva, működik. Van olyan telefon is, amelyen ez a láb ki van vezetve
jumperre, ott nem kell forrasztani.

### A csengőhang halkítása

[![Csengőhang halkítás](kepek/mod_csengo_hangero.png)](kepek/mod_csengo_hangero.png)

0–300 kΩ-os trimmer potméter. A pirossal jelölt helyen egy vezetősávot át kell vágni, és a
trimmert a két vége közé kötni. A beszédhangot nem befolyásolja. Fogorvosi panelnél az
automatikus zárnyitás így nem működik, ha nagyon le van halkítva (300 kΩ körüli az
ellenállás).
