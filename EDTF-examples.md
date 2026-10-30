# EDTF (ISO 8601-2:2019) formaatide viide

EDTF on rahvusvaheline standard ajalooliste ja ebakindlate kuupäevade kodeerimiseks.

---

## Avatud intervallid (Level 1)

Avatud intervall tähendab, et üks ots on teadmata. Standard kasutab ``..`` avatud otsa tähistamiseks **koos kaldkriipsuga**.

| Tähendus | EDTF | Selgitus |
|----------|------|----------|
| **Algus avatud, lõpp teada** | `../1700` | Kuni 1700 (periood, mis lõpeb 1700). Lühend: `/1700` |
| **Algus teada, lõpp avatud** | `1700/..` | Alates 1700 (periood, mis algab 1700). Lühend: `1700/` |

> `../YYYY` ja `/YYYY` on samaväärsed; `YYYY/..` ja `YYYY/` samuti.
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
| **Algus ebakindel, lõpp ligikaudne** | `1700?/1800~` | Võib-olla 1700 kuni ligikaudu 1800. |
| **Algus ligikaudne, lõpp teadmata** | `1700~/..` | Alates ligikaudselt 1700 (lõpp teadmata). |
| **Algus teadmata, lõpp ebakindel** | `../1800?` | Kuni võib-olla 1800 (algus teadmata). |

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
| `..1700` | `../1700` | `..YYYY` ilma kaldkriipsuta pole EDTF süntaks. |
| `1700..` | `1700/..` | `YYYY..` ilma kaldkriipsuta pole EDTF süntaks. |
| `..1700?/1800~` | `../1700?` | Kvalifikaator avatud otsa `..` kõrval ei ole standardne. |
| `1541-07-23/[1556,1557]` | (kaks eraldi välja) | Hulk intervalli otspunktina pole standard. |

> **Märkus:** See parser toetab `..YYYY` käsitlusena "kuni YYYY" mugavuse pärast, kuid andmetes eelistada standardset `../YYYY` (periood) või `[..YYYY]` (enne).

---

## Sümbolite tähendused

| Sümbol | Tähendus | Näide |
|--------|----------|-------|
| `..` | Avatud piir: `/` kõrval periood, `[ ]` sees enne/pärast | `../1700`, `1700/..`, `[..1700]` |
| `/` | Intervalli eraldaja | `1700/1800` |
| `~` | Ligikaudne (approximate) | `1700~` |
| `?` | Ebakindel (uncertain) | `1700?` |
| `%` | Ebakindel ja ligikaudne | `1700%` |
| `[a,b]` | Üks väärtus hulgast | `[1556,1557]` |
| `{a,b}` | Kõik väärtused hulgast | `{1556,1557}` |

---

## Näited renderdamisest

| EDTF | Eestikeelne kuva |
|------|-----------------|
| `../1700` | kuni 1700 |
| `1700/..` | alates 1700 |
| `[..1700]` | enne 1700 |
| `[1700..]` | pärast 1700 |
| `1700~` | ligikaudu 1700 |
| `1700?` | arvatavasti 1700 |
| `1700%` | ligikaudu arvatavasti 1700 |
| `1700~/1800~` | ligikaudu 1700 – ligikaudu 1800 |
| `[1556,1557]` | 1556 või 1557 |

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
