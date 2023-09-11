# Kuupäevade sisestamine

Kuupäevade sisestamisel kasutame [EDTF formaati](https://www.loc.gov/standards/datetime/).

## Formaat ja näited

Kuupäeva eraldaja on sidekriips.

Näide: **29. mai 1383** esitatakse kujul **1383-05-29**

Märk | Kirjeldus | Näide
-- | -- | --
/ | kuupäeva vahemik | 1234/1355 - 1234 kuni 1355
.. | enne või pärast | ../1355 - enne 1355
| | |1234/.. - pärast 1234
? | ebakindel (uncertain) | 1234?
~ | umbes (approximate) | 1234~
% | ebakindel ja umbes | 1234%

### Veel teostamata

Märk | Kirjeldus | Näide
-- | -- | --
[ ] | mitu kuupäeva | [1234,1334] - 1234 või 1334
