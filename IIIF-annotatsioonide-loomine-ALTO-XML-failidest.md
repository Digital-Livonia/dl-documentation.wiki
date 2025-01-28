## 1. Mis on ALTO XML failid ja IIIF annotatsioonid?
ALTO (Analyzed Layout and Text Object) XML failid sisaldavad skaneeritud dokumentide tekstisisu ja paigutuse andmeid. IIIF (International Image Interoperability Framework) annotatsioonid võimaldavad dokumentide kuvamist ja tekstide esitlemist IIIF standardi järgi.

Siin käsitleme protsessi, kuidas ALTO XML failidest luua IIIF annotatsioone, kasutades olemasolevaid tööriistu ja protseduure.

## 2. Failide struktuur ja nimetamine
Kuna tegemist on dokumentide ja nende metainformatsioonide haldamisega, on oluline, et failide nimed oleksid järjepidevad, et neid saaks õigesti siduda.

**Näide failide nimedest**:
- Kujutis: `tla0230_001_0000ae2_00001_t.jpg`
- ALTO XML fail: `tla0230_001_0000ae2_00001_t.xml`
- IIIF annotatsioonide JSON fail: `tla0230_001_0000ae2_00001_t.json`

Kõik failid peavad olema samade nimedega, et neid oleks võimalik korrektselt ühendada ja töödelda.

## 3. ALTO XML failide töötlemine ja IIIF annotatsioonide loomine
Alustame ALTO XML failide töötlemisest IIIF annotatsioonide loomiseks.

### 3.1 ALTO XML failide analüüsimine
- ALTO XML fail sisaldab dokumentide paigutust ja tekstisisu. Selle analüüsimiseks on vajalik eriline tööriist, mis suudab neid lugeda ja tõlgendada.
- Kasutame tööriista [ALTO to IIIF annotations converter](https://glenrobson.github.io/iiif_stuff/alto2annotations/), mille abil saame ALTO XML failidest luua IIIF annotatsioone.

### 3.2 ALTO failide teisendamine IIIF annotatsioonideks
- Mine lehele: [ALTO to IIIF annotations converter](https://glenrobson.github.io/iiif_stuff/alto2annotations/).
- Laadi üles ALTO XML fail ja valida väljundiks IIIF annotatsioonide JSON formaat.
- Pärast teisendamist saad JSON faili, mis sisaldab kõiki vajalikke annotatsioone, et kuvada teksti IIIF raamistikus.

### 3.3 IIIF annotatsioonide ja kujutiste ühendamine
- Veendu, et iga ALTO XML failiga oleks seotud vastav kujutis ja annotatsioonide JSON fail.
- Failide nimed peavad olema identsed, nagu eelnevalt näidatud, et neid oleks lihtne omavahel siduda ja töödelda.

## 4. Failide üleslaadimine Directusesse
Directuse süsteemis on hetkel piirang, et korraga saab üles laadida vaid kuni 50 faili. 

### 4.1 Failide üleslaadimine
- Failide üleslaadimise ajal seosta need õigesti, et Directus saaks neid õigesti töödelda ja kuvada.
- Kui sul on rohkem kui 50 faili, tuleb need jagada mitmeks üleslaadimisprotsessiks.

### 4.2 Failide seostamine
- Veendu, et kõik failid on õiges vormingus (pilt, XML ja JSON) ning õigete nimedega.
- Failide üleslaadimise ajal seosta need õigesti, et Directus saaks neid õigesti töödelda ja kuvada.

## 5. Kujutiste ja annotatsioonide kuvamine
Kui failid on üles laaditud ja seostatavad, saad neid kasutada dokumendis, et kuvada kujutisi koos vastavate IIIF annotatsioonidega.

### 5.1 Kujutiste kuvamine
- IIIF-protokolli järgi saad kasutada selliseid tööriistu nagu [IIIF Viewer](https://iiif.io/) või [Mirador Viewer](https://projectmirador.org/), et kuvada oma dokumentide pilte koos annotatsioonidega.

### 5.2 Tekstide kuvamine
- IIIF annotatsioonid võimaldavad kuvada täpset teksti, kasutades ALTO XML failides esitatud paigutusandmeid.

## 6. Kokkuvõte
- ALTO XML failidest IIIF annotatsioonide loomine on lihtne, kui järgid õigeid tööriistu ja üleslaadimisprotseduure.
- Failide nimede järjepidevus on oluline, et neid saaks õigesti siduda ja töötlema hakata.
- Directusesse üleslaadimise ajal pea meeles faili koguse piirmäärat ja vajadusel üleslaadi faile väiksemates gruppides.

Kui sul on veel küsimusi või vajad täiendavat abi, anna teada!
