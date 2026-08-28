## 0. New (recommended) workflow: automatic conversion in Directus

Running the XSLT/Python script by hand (sections 1-5 below) still exists as a fallback, but for regular use there's now a button inside Directus that does the whole process (convert + upload + link + search indexing) automatically.

### 0.1 Export ALTO XML from Transkribus

- Open the document/collection in Transkribus.
- Use the **Export** function and choose **ALTO XML** as the output format (not PAGE XML).
- Download the resulting file(s) — usually one ALTO XML file per page, as a zip archive for the whole document.

### 0.2 Upload the ALTO files to the record in Directus

- Open the record (e.g. in the `magistraat` collection) in the Directus admin interface.
- Upload the ALTO XML files from Transkribus to the record's **`alto_files`** field (not `files` or `annotations` — those are separate).
- **Filenames matter**: each ALTO XML file's name must exactly match the name of the page image it belongs to (e.g. image `0001_001.jpg` ↔ ALTO `0001_001.xml`). This is the same requirement as the manual method below — the system matches annotations to images by filename.

### 0.3 Click the "Annotator: run alto2anno" button

- The record view (action bar/sidebar) has a button **"Annotator: run alto2anno"**.
- Click it. This runs a Directus Flow that:
  1. Reads all `alto_files` from the record.
  2. Sends them to the conversion service (produces IIIF annotation JSON files).
  3. Uploads the resulting files back to Directus.
  4. **Links** them to the record's `annotations` field — **the previous annotation files are only unlinked, never deleted** (for safety, since dev and prod share the same file storage).
  5. Automatically re-indexes the text for search (`/iiif/search/...`).

Clicking the button is **synchronous** — the browser waits until all pages have been processed (can take a while for records with many pages).

### 0.4 Check the result

- Open the record's IIIF manifest in Mirador and click on an annotation — a colored highlight box should appear on the image.
- Try a search: `https://db.dl.tlu.ee/iiif/search/magistraat/{id}?q=some-word-from-the-text`.

### 0.5 If the collection isn't set up yet

The button/automation requires that Directus's `IIIF_settings` collection has the field names `alto_files` and `annotation_files` configured for that collection. The technical details and setup (Directus Flows, service, tokens) are documented in the [`Digital-Livonia/alto2anno`](https://github.com/Digital-Livonia/alto2anno) repository, in `service/FLOWS.md`.

---

## Manual method (fallback / other environments)

The section below describes the manual XSLT/Python script conversion — useful if the automation above isn't available yet for your environment/collection, or if the conversion needs to happen outside Directus.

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
