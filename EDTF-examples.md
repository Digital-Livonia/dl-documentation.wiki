# EDTF (ISO 8601-2:2019) formaatide viide

EDTF on rahvusvaheline standard ajalooliste ja ebakindlate kuupäevade kodeerimiseks.

---

## Avatud ja teadmata otsaga intervallid (Level 1)

Standard eristab kahte asja: **avatud** ots (`..` kaldkriipsu kõrval) ja **teadmata** ots (kaldkriipsu kõrval pole midagi).

| Tähendus | EDTF | Kuvatakse |
|----------|------|----------|
| **Algus avatud, lõpp teada** | `../1700` | kuni 1700 |
| **Algus teada, lõpp avatud** | `1700/..` | alates 1700 |
| **Algus teadmata, lõpp teada** | `/1700` | ... – 1700 |
| **Algus teada, lõpp teadmata** | `1700/` | 1700 – ... |

> `../YYYY` ja `/YYYY` **ei ole** samaväärsed, samuti `YYYY/..` ja `YYYY/`.
> **Need on perioodid** (rollid, ametid, sündmused). Sünni, surma ja tehingute "enne"/"pärast" on ajahetk ja kirjutatakse hulgana, vt allpool ja [Kuupäevade sisestamine](User-documentation#enne--pärast-ja-kuni--alates).

---

## Enne ja pärast (ajahetk, Level 2 hulk)

Standardil pole välistavat "enne". Hulga algus või lõpp `..` tähendab "või varasem" / "või hilisem" (LoC: *on or before / on or after*). Kasutame seda sünni, surma ja tehingute puhul.

| Tähendus | EDTF | Selgitus |
|----------|------|----------|
| **Enne** | `[..1700]` | Üks ajahetk, 1700 või varasem. |
| **Pärast** | `[1700..]` | Üks ajahetk, 1700 või hilisem. |

---

## Ebakindlus ja ligikaudsus (Level 1)

Kvalifikaatoreid saab lisada üksikule kuupäevale või intervalli kummale otsale.

| Tähendus | EDTF | Selgitus |
|----------|------|----------|
| **Ligikaudne** | `1700~` | Ligikaudu 1700 (mõni aasta varem/hiljem). |
| **Ebakindel** | `1700?` | Võib-olla 1700, kuid pole kindel. |
| **Ebakindel ja ligikaudne** | `1700%` | Ligikaudu 1700, täpsus samuti ebakindel. |

---

## Intervallid kvalifikaatoritega (Level 1)

| Tähendus | EDTF | Selgitus |
|----------|------|----------|
| **Mõlemad otsad ligikaudsed** | `1700~/1800~` | Ligikaudu 1700 – ligikaudu 1800. |
| **Algus ebakindel, lõpp ligikaudne** | `1700?/1800~` | Võib-olla 1700 – ligikaudu 1800. |
| **Algus ligikaudne, lõpp avatud** | `1700~/..` | Alates ligikaudselt 1700. |
| **Algus avatud, lõpp ebakindel** | `../1800?` | Kuni võib-olla 1800. |
| **Märk aasta ees (Level 2)** | `~1700` | Sama mis `1700~`. |

---

## Hulgad (Level 2)

| Tähendus | EDTF | Selgitus |
|----------|------|----------|
| **Üks täpne valik** | `[1556,1557]` | Täpne aasta on **1556 või 1557** – üks neist, kuid täpset ei tea. |
| **Kõik loetletud** | `{1556,1557}` | Aasta hõlmab **nii 1556 kui 1557** (mitu kehtivat väärtust). |
| **Hulk ligikaudsete väärtustega** | `[1556~,1557~]` | Ligikaudu 1556 **või** ligikaudu 1557. |

---

## Mittestandardsed vormid

Järgmised vormid **ei ole** ISO 8601-2 standard ja võivad puruneda teistes EDTF-tööriistades:

| Mittestandard | Korrektne EDTF | Probleem |
|--------------|----------------|----------|
| `..1700` | `[..1700]` | `..YYYY` ilma nurksulgudeta pole EDTF süntaks. |
| `1700..` | `[1700..]` | `YYYY..` ilma nurksulgudeta pole EDTF süntaks. |
| `..1700/`, `/..1700` | otsene vaste puudub | `..YYYY` intervalli otspunktina pole standard. |
| `1541-07-23/[1556,1557]` | (kaks eraldi välja) | Hulk intervalli otspunktina pole standard. |

> **Märkus:** üksik `..YYYY` kuvatakse muutmata kujul. Kirjuta `[..YYYY]` ("või varem") või `../YYYY` (periood).

---

## Sümbolite tähendused

| Sümbol | Tähendus | Näide |
|--------|----------|-------|
| `..` | Avatud piir: `/` kõrval periood, `[ ]` sees "või varem" / "või hiljem" | `../1700`, `1700/..`, `[..1700]` |
| `/` | Intervalli eraldaja | `1700/1800` |
| `~` | Ligikaudne (approximate) | `1700~` |
| `?` | Ebakindel (uncertain) | `1700?` |
| `%` | Ebakindel ja ligikaudne | `1700%` |
| `[a,b]` | Üks väärtus hulgast | `[1556,1557]` |
| `{a,b}` | Kõik väärtused hulgast | `{1556,1557}` |

---

## Näited renderdamisest

| EDTF | Eestikeelne kuva | Ingliskeelne kuva |
|------|------------------|-------------------|
| `../1700` | kuni 1700 | until 1700 |
| `1700/..` | alates 1700 | from 1700 |
| `/1700` | ... – 1700 | ... – 1700 |
| `1700/` | 1700 – ... | 1700 – ... |
| `[..1700]` | 1700 või varem | 1700 or earlier |
| `[1700..]` | 1700 või hiljem | 1700 or later |
| `1700~`, `~1700` | umbes 1700 | around 1700 |
| `1700?` | 1700 (?) | 1700 (?) |
| `1700%` | umbes 1700 (?) | around 1700 (?) |
| `1700~/1800~` | umbes 1700 – umbes 1800 | around 1700 – around 1800 |
| `[1556,1557]` | 1556 või 1557 | 1556 or 1557 |
| `[1674..1677]` | 1674–1677 vahel | between 1674 and 1677 |
| `[1300..1500,1720..1809]` | 1300–1500 või 1720–1809 vahel | between 1300 and 1500 or between 1720 and 1809 |
| `170X` | 1700. aastad | 1700s |
| `17XX` | 18. sajand | 18th century |
| `1700-06-05` | 5. juuni 1700 | 5. June 1700 |

---

## Kiire valideerimisnipp (Python)

```python
# pip install edtf

from edtf import parse_edtf

samples = [
    "../1700",
    "1700/..",
    "1700~",
    "1700?",
    "1700%",
    "[1556,1557]",
    "{1556,1557}",
    "1700~/1800~",
    "../1800?",
    "1700?/1800~",
]

for s in samples:
    obj = parse_edtf(s)
    print(f"{s:20} -> {obj}")
```
