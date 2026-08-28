## 0. Uus (soovitatud) töövoog: automaatne teisendus Directuses

> **Praegu saadaval ainult dev keskkonnas (`dev.db.dl.tlu.ee`), `magistraat` kollektsioonil.** Prod'i pole veel viidud. Kui kirje kollektsioon pole selleks seadistatud (vt allpool), siis nuppu ei kuva või see ebaõnnestub.

Käsitsi XSLT/Pythoni skripti jooksutamine (sektsioonid 1-5 allpool) on endiselt olemas varumeetodina, aga tavakasutuse jaoks on nüüd olemas Directuse-sisene nupp, mis teeb kogu protsessi (teisendus + üleslaadimine + sidumine + otsingu indekseerimine) automaatselt.

### 0.1 Ekspordi ALTO XML Transkribusest

- Ava dokument/kollektsioon Transkribuses.
- Kasuta **Export** funktsiooni ja vali väljundformaadiks **ALTO XML** (mitte PAGE XML).
- Lae alla tekkinud fail(id) — tavaliselt üks ALTO XML fail lehekülje kohta, zip-arhiivina kogu dokumendi jaoks.

### 0.2 Laadi ALTO failid Directusesse kirje juurde

- Ava kirje (nt `magistraat` kollektsioonis) Directuse admin liideses.
- Laadi Transkribusest saadud ALTO XML failid kirje **`alto_files`** väljale (mitte `files` ega `annotations` väljale — need on eraldi).
- **Failinimed on olulised**: iga ALTO XML faili nimi peab täpselt vastama sellele lehekülje pildifaili nimele, millega see seondub (nt pilt `0001_001.jpg` ↔ ALTO `0001_001.xml`). See on sama nõue, mis kehtib ka vanas käsitsi-meetodis (vt sektsioon 2 allpool) — süsteem sobitab annotatsioonid piltidega failinime järgi.

### 0.3 Vajuta nuppu "Annotator: run alto2anno"

- Kirje vaates (action-bar/külgpaneel) on nupp **"Annotator: run alto2anno"**.
- Vajuta seda. See käivitab Directus Flow, mis:
  1. Loeb kirje küljest kõik `alto_files`.
  2. Saadab need teisendusteenusele (loob IIIF annotatsiooni JSON-failid).
  3. Laeb tekkinud failid Directusesse tagasi.
  4. **Lingib** need kirje `annotations` väljale — **vanad annotatsioonifailid ainult eemaldatakse seosest, neid ei kustutata** (turvalisuse pärast, kuna dev ja prod jagavad sama failihoidlat).
  5. Indekseerib teksti automaatselt uuesti otsingu jaoks (`/iiif/search/...`).

Nupu vajutamine on **sünkroonne** — brauser ootab, kuni kõik lehed on läbi töödeldud (võib võtta aega, kui lehekülgi on palju).

### 0.4 Kontrolli tulemust

- Ava kirje IIIF manifest Mirador'is ja klõpsa mõnel annotatsioonil — pildile peaks ilmuma värviline highlight-kast.
- Proovi otsingut: `https://dev.db.dl.tlu.ee/iiif/search/magistraat/{id}?q=mõni-sõna-tekstist`.

### 0.5 Kui kollektsioon pole veel seadistatud

Nupp/automatsioon eeldab, et Directuse `IIIF_settings` kollektsioonis on antud kollektsiooni jaoks määratud väljanimed `alto_files` ja `annotation_files`. Tehniline detail ja seadistuse ehitamine (Directus Flow'd, teenus, tokenid) on dokumenteeritud repos [`Digital-Livonia/alto2anno`](https://github.com/Digital-Livonia/alto2anno), failis `service/FLOWS.md`.

---

## Käsitsi meetod (varumeetod / teistes keskkondades)

Allolev kirjeldab käsitsi XSLT/Pythoni-skripti teisendust — kasulik, kui automaatika (ülal) pole veel saadaval sinu keskkonnas/kollektsioonil, või teisendust on vaja teha väljaspool Directust.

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

### 3.1 ALTO failide teisendamine IIIF annotatsioonideks
- Lae alla [ALTO2IIIF annotations stiil](https://glenrobson.github.io/iiif_stuff/alto2annotations/annotationListNoArt.xsl).
- Kasuta [lehel](https://glenrobson.github.io/iiif_stuff/alto2annotations/) olevat juhist faili protsessimisks

Kui kasutad versioon 3 annotatsioonie, siis:
- Lae alla [alto2annosv3 stiil](https://glenrobson.github.io/iiif_stuff/alto2annotations/alto2annosv3.xsl).
- Kasuta [lehel](https://glenrobson.github.io/iiif_stuff/alto2annotations/) olevat juhist faili protsessimisks
- Ja väike kommentaar Glenilt:
  _For the alto2annosv3.xsl I would check this line: https://github.com/glenrobson/iiif_stuff/blob/ce335833444de9866cf9a7f17b1292c02bf1dac6/alto2annotations/alto2annosv3.xsl#L3 which specifies which version of alto you are using. If you are getting no results its likely you are using 4 rather than 3. Note your manifest is version 2 so I would stick with the annotationListNoArt.xsl as that generates version 2 annotations.
Regarding the different image sizes that is a common issue. For the noArt xslt you can pass in xRatio and yRatio to convert the alto coordinates to the image coordinates._

Kui sul on rohkem kui üks fail:
- [Laadi alla Pythoni skript](https://github.com/Digital-Livonia/python-scripts/blob/main/alto2anno.py) mis võimaldab teisendada terve kausta sisu
- Muuda skriptis muutujaid vastavalt vajadusele

### 3.3 IIIF annotatsioonide ja kujutiste ühendamine
- Veendu, et iga ALTO XML failiga oleks seotud vastav kujutis ja annotatsioonide JSON fail.
- Failide nimed peavad olema identsed, nagu eelnevalt näidatud, et neid oleks lihtne omavahel siduda ja töödelda.

## 4. Failide üleslaadimine Directusesse

### 4.1 Failide üleslaadimine
- Annotatsioone ei saa lisada kõikidele kirjetele. Veendu, et antud kirje tüüb toetab annotasioone.
- Kui sul on rohkem kui 50 faili, tuleb need jagada mitmeks üleslaadimisprotsessiks.
  > Loodetavasti see ajutine nähtus

Failide järjekord Directuses pole oluline. Kuvmiseks ja annotatsioonide loomisel sorteeritakse failid alfabeetiliselt. 
> **Pane tähele:** Algsete pildifailide nimetamisel on oluline arvestada sellega, et alfabeetilisel järjestamisel oleks failide järjekord (leheküljelisus) õige.

![Screenshot 2025-01-28 at 14 09 27](https://github.com/user-attachments/assets/56089ba4-d789-4b0a-96cd-729bcc666860)


## 5. Kujutiste ja annotatsioonide kuvamine
Kui failid on üles laaditud ja seostatavad, saad neid kasutada dokumendis, et kuvada kujutisi koos vastavate IIIF annotatsioonidega.
[Siin näide](https://dl.tlu.ee/source-editions/tallinna-rae-parandiloend/20?miradorPage=9).
![Screenshot 2025-01-28 at 14 12 25](https://github.com/user-attachments/assets/c3e14a9f-5698-4e41-9836-3ef3d2995328)
