| Ebakindlus | EDTF | Selgitus |
|------------|-------------|---------------------------|
| **Enne** (enne antud aastat) | `..1700` | Mis tahes aeg **enne 1700** (täpne aasta teadmata). |
| **Enne** (avaneb algus, lõpp on 1700) | `../1700` | **Enne 1700** – avatud algus, lõpp on 1700. |
| **Pärast** (alates antud aastast) | `1700/` | **Alates 1700** (või “pärast 1700”). |
| **Mitte enne** (on/after) | `1700/` | **Alates 1700** – sama kui “pärast 1700”. |
| **Mitte pärast** (on/before) | `/1700` | **Enne 1700** – avatud algus, lõpp on 1700. |
| **Umbes** (algus) | `1700~` | Ligikaudu 1700 (võib olla paar aastat varem või hiljem). |
| **Umbes** (lõpp) | `1800~` | Ligikaudu 1800. |
| **Ebakindel** (algus) | `1700?` | Võib‑olla 1700, kuid pole kindel. |
| **Ebakindel** (lõpp) | `1800?` | Võib‑olla 1800, kuid pole kindel. |
| **Hulk** – üksikvalik | `[1556,1557]` | Täpne aasta on **1556 või 1557** (üks neist, kuid täpset ei tea). |
| **Hulk intervallis** – algus teada, lõpp on hulk | `1541-07-23/[1556,1557]` | Algus 23 juuli 1541, lõpp **1556 või 1557**. |
| **Hulk koos ligikaudsusega** | `[1556~,1557~]` | Ligikaudu 1556 **või** ligikaudu 1557. |
| **“Mitte enne” + ligikaudne** | `1700~/` | **Alates ligikaudselt 1700** (algus võib olla veidi varasem või hilisem). |
| **“Mitte pärast” + ebakindel** | `/1800?` | **Enne võib‑olla 1800** – “kuni võib‑olla 1800”. |
| **Segatud kvalifikaatorid** | `..1700?/1800~` | Enne või võib‑olla 1700 (avaldatud algus) kuni **ligikaudu 1800**. |
| **Avatud algus, hulk lõpp, ebakindel** | `..1700/[1800?,1801?]` | Enne 1700 (algus teadmata) ja lõpp **1800 või 1801**, mõlemad ebakindlad. |
| **Avatud lõpp, hulk algus, ligikaudne** | `[1590~,1592~]..` | Algus **ligikaudselt 1590 või 1592**, lõpp teadmata (kestab edasi). |
| **Mõlemad otsad ligikaudsed** | `1700~/1800~` | **Ligikaudu 1700 – ligikaudu 1800**. |

---

## UI‑renderdamise juhised

| Sümbol | Soovitatav silt (tooltip) |
|--------|--------------------------|
| `..`   | “enne …” |
| `..YYYY` | “enne YYYY” |
| `YYYY..` | “pärast YYYY” |
| `YYYY/` | “alates YYYY” |
| `/YYYY` | “enne YYYY” |
| `~`    | “≈” (ligikaudne) |
| `?`    | “võib‑olla” |
| `[a,b]`| “a või b (tuletatud)” |
| `/`    | intervalli eraldaja |

**Näited renderdamisest**

| EDTF | UI‑kuva | Tooltip |
|------|---------|---------|
| `..1700` | **enne 1700** | `..1700` |
| `1700~/1800~` | **≈ 1700 – ≈ 1800** | `1700~/1800~` |
| `[1556,1557]` | **1556 või 1557** | `[1556,1557]` |

---

## Kiire valideerimisnipp (Python)

```python
# Paigalda raamatukogu:
# pip install edtf

from edtf import parse_edtf

samples = [
    "..1700",
    "../1700",
    "1700/",
    "/1700",
    "1700~",
    "1800?",
    "[1556,1557]",
    "1541-07-23/[1556,1557]",
    "..1700?/1800~",
    "1700~/1800~",
]

for s in samples:
    obj = parse_edtf(s)
    print(f"{s:20} -> {obj}")