# Kuupäevade sisestamine

Kuupäevade sisestamisel kasutame [EDTF formaati](https://www.loc.gov/standards/datetime/).

## Formaat ja näited

Kuupäeva eraldaja on sidekriips.

Näide: **29. mai 1383** esitatakse kujul **1383-05-29**

Märk | Kirjeldus | Näide
-- | -- | --
/ | kuupäeva vahemik | 1234/1355 - 1234 – 1355
| | tühi ots = teadmata | /1355 - ... – 1355
| | |1234/ - 1234 – ...
.. | avatud ots (kuni / alates) | ../1355 - kuni 1355
| | |1234/.. - alates 1234
[..X] [X..] | antud aasta või varem / hiljem (ajahetk) | [..1355] - 1355 või varem
| | |[1234..] - 1234 või hiljem
? | ebakindel (uncertain) | 1234? - 1234 (?)
~ | umbes (approximate) | 1234~
% | ebakindel ja umbes | 1234% - umbes 1234 (?)
[ ] | üks mitmest kuupäevast | [1234,1334] - 1234 või 1334
| | vahemik, millest üks aasta kehtib | [1674..1677] - 1674–1677 vahel

## Sündmuse võimalik aeg või kestus?

Enne kuupäeva kirjutamist otsusta, kumb see on:

| | Küsimus | Näide | Sisesta | Kuvatakse |
|---|---|---|---|---|
| **Ühe sündmuse võimalik aeg** | Sündmus toimus üks kord, aga me ei tea täpselt millal | köide valmis millalgi aastail 1674–1677 | `[1674..1677]` | 1674–1677 vahel |
| **Tegevuse või seisundi kestus** | Miski kestis kogu selle aja | oli omanik 1674–1677 | `1674/1677` | 1674 – 1677 |

Nurksulud tähendavad "üks nendest", kaldkriips "kogu vahemik".

## Proveniendil on eraldi Algus ja Lõpp

Raamatute proveniendi juures ei kirjutata vahemikku ühele väljale. Algus ja lõpp sisestatakse eraldi väljadele, kumbki EDTF-kujul. Kaldkriipsu ega `..` märki seal ei kasutata. Kui allikas annab ainult ühe ajahetke (nt kinkimise või ostmise aasta), sisesta see väljale **Aeg** ning jäta Algus ja Lõpp tühjaks.

| Allikas ütleb | Algus | Lõpp |
|---|---|---|
| omanik 1594–1619 | `1594` | `1619` |
| omanik alates 1611 | `1611` | |
| omanik mitte pärast 1522 | | `[..1522]` |
| omanik mitte enne 1525 | `[1525..]` | |
| omand lõppes mingil aastal 1674–1677 | | `[1674..1677]` |

## Enne / pärast ja kuni / alates

Kui kuupäeva üks ots on teadmata, on sellel kaks eri tähendust. Kumba kasutada, sõltub sellest, **mille** kuupäev see on.

| | Tähendus | Kirjuta | Kuvatakse |
|---|---|---|---|
| **Enne** | üks ajahetk jääb antud aasta ette (või sellele) | `[..1448]` | 1448 või varem |
| **Pärast** | üks ajahetk jääb antud aasta taha (või sellele) | `[1262..]` | 1262 või hiljem |
| **Kuni** | periood, mis lõpeb antud ajal | `../1525` | kuni 1525 |
| **Alates** | periood, mis algab antud ajal | `1478/..` | alates 1478 |

### Sünd ja surm: alati enne / pärast

Sünnil ja surmal on üks ajahetk. Kui täpset kuupäeva ei tea, kirjuta **hulk**.

| Allikas ütleb | Sisesta | Kuvatakse |
|---|---|---|
| sündinud enne 1448 | `[..1448]` | 1448 või varem |
| surnud pärast 1262 | `[1262..]` | 1262 või hiljem |
| surnud enne 13. märtsi 1473 | `[..1473-03-13]` | 13. märts 1473 või varem |
| surnud pärast juunit 1409 | `[1409-06..]` | juuni 1409 või hiljem |
| surnud enne 1480, ebakindel | `[..1480?]` | 1480 või varem (?) |
| surnud pärast u 1500, ebakindel | `[1500%..]` | umbes 1500 või hiljem (?) |

Ära kirjuta sünni/surma kohta `../1448` ega `1262/..`: need loetakse perioodiks ("kuni", "alates").

### Rollid, ametid ja muud sündmused: kuni / alates

Kui rolli või ameti algus või lõpp on teada (nt "oli Vogt kuni 1322", "toomhärra alates 1478"), on see periood. Sündmuste kuupäeva väljale kirjuta **avatud vahemik**.

| Allikas ütleb | Sisesta | Kuvatakse |
|---|---|---|
| toomhärra, tegutses kuni 1525 | `../1525` | kuni 1525 |
| kantor, viimati mainitud 1472 | `../1472` | kuni 1472 |
| sekretär alates 1477 | `1477/..` | alates 1477 |
| varahoidja kuni 11. jaanuarini 1411 | `../1411-01-11` | kuni 11. jaanuar 1411 |
| üliõpilane 1403–1415 | `1403/1415` | 1403 – 1415 |

Ära kirjuta rolli kuupäevaks `[..1525]`: see tähendaks üht ajahetke "1525 või varem", mitte rolli perioodi.

### Tehingud ja omand (kinnisvara, pärusraamat): alati enne / pärast

Ostu, müügi või omandamise kuupäev on üks ajahetk, nagu sünd ja surm.

| Allikas ütleb | Sisesta | Kuvatakse |
|---|---|---|
| omandatud enne 1543 | `[..1543]` | 1543 või varem |
| omandatud pärast 1511 | `[1511..]` | 1511 või hiljem |

### Teadmata algus või lõpp

Standard eristab **avatud** otsa (`..`: perioodil pole lõppu või seda ei märgita) ja **teadmata** otsa (tühi: ots on olemas, aga me ei tea seda).

| Tähendus | Sisesta | Kuvatakse |
|---|---|---|
| algus teadmata | `/1551` | ... – 1551 |
| lõpp teadmata | `1552/` | 1552 – ... |
| algus avatud | `../1551` | kuni 1551 |
| lõpp avatud | `1552/..` | alates 1552 |

Ingliskeelses veebis on vahemikus samuti kriips: `1556/1572` kuvatakse "1556 – 1572".

### Kiire valik

- Üks sündmus ajas (sünd, surm, ost, müük): **enne / pärast**, kirjuta `[..X]` / `[X..]`.
- Midagi, mis kestab (roll, amet, ametiaeg, omand): **kuni / alates**, kirjuta `../X` / `X/..`.
- Kui sul on algus **ja** lõpp: tavaline vahemik `1403/1415`.
