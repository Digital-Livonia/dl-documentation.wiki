## New (recommended) workflow: automatic conversion in Directus

Running the XSLT/Python script by hand (the Manual method section below) still exists as a fallback, but for regular use there's now a button inside Directus that does the whole process (convert + upload + link + search indexing) automatically.

### 1. Export ALTO XML from Transkribus

- Open the document/collection in Transkribus.
- Use the **Export** function and choose **ALTO XML** as the output format (not PAGE XML).
- Download the resulting file(s) — usually one ALTO XML file per page, as a zip archive for the whole document.

### 2. Upload the ALTO files to the record in Directus

- Open the record (e.g. in the `magistraat` collection) in the Directus admin interface.
- Upload the ALTO-XML files from Transkribus to the record's **`ALTO-XML files`** field (not `files` or `annotations` — those are separate).
  <img width="756" height="361" alt="Screenshot 2026-08-31 at 06 59 26" src="https://github.com/user-attachments/assets/1303afcb-03c7-4cf3-bd99-6271f3360b10" />

- **Filenames matter**: each ALTO-XML file's name must exactly match the name of the page image it belongs to (e.g. image `0001_001.jpg` ↔ ALTO `0001_001.xml`). This is the same requirement as the manual method below — the system matches annotations to images by filename.

### 3. Click the "Annotator: run alto2anno" button

- The record view (action bar/sidebar) has a button **"Annotator: run alto2anno"**.

  <img width="294" height="414" alt="Screenshot 2026-08-31 at 07 23 41" src="https://github.com/user-attachments/assets/c87a1cb8-b741-4646-9680-1767d82060f2" />

- Click it. This runs a Directus Flow that:
  1. Reads all `alto_files` from the record.
  2. Sends them to the conversion service (produces IIIF annotation JSON files).
  3. Uploads the resulting files back to Directus.
  4. **Links** them to the record's `annotations` field — **the previous annotation files are only unlinked, never deleted** (for safety, since dev and prod share the same file storage).
  5. Automatically re-indexes the text for search (`/iiif/search/...`).

Clicking the button is **synchronous** — the browser waits until all pages have been processed (can take a while for records with many pages).

### 4. Check the result

- Open the record's IIIF manifest in Mirador and click on an annotation — a colored highlight box should appear on the image.
- Try a search: `https://db.dl.tlu.ee/iiif/search/magistraat/{id}?q=some-word-from-the-text`.

### 5. If the collection isn't set up yet

The button/automation requires that Directus's `IIIF_settings` collection has the field names `alto_files` and `annotation_files` configured for that collection. The technical details and setup (Directus Flows, service, tokens) are documented in the [`Digital-Livonia/alto2anno`](https://github.com/Digital-Livonia/alto2anno) repository, in `service/FLOWS.md`.

---

## Manual method (fallback / other environments)

The section below describes the manual XSLT/Python script conversion — useful if the automation above isn't available yet for your environment/collection, or if the conversion needs to happen outside Directus.

## What are ALTO XML files and IIIF annotations?
ALTO (Analyzed Layout and Text Object) XML files contain the text content and layout data of scanned documents. IIIF (International Image Interoperability Framework) annotations allow documents to be displayed and their text presented according to the IIIF standard.

This section covers the process of creating IIIF annotations from ALTO XML files, using existing tools and procedures.

## File structure and naming
Since this involves managing documents and their metadata, it's important that filenames are consistent so they can be linked correctly.

**Example filenames**:
- Image: `tla0230_001_0000ae2_00001_t.jpg`
- ALTO XML file: `tla0230_001_0000ae2_00001_t.xml`
- IIIF annotations JSON file: `tla0230_001_0000ae2_00001_t.json`

All files must share the same name so they can be correctly linked and processed.

## Processing ALTO XML files and creating IIIF annotations
Let's start with processing ALTO XML files to create IIIF annotations.

### 1. Converting ALTO files to IIIF annotations
- Download the [ALTO2IIIF annotations stylesheet](https://glenrobson.github.io/iiif_stuff/alto2annotations/annotationListNoArt.xsl).
- Use the instructions on [the page](https://glenrobson.github.io/iiif_stuff/alto2annotations/) to process the file

If you're using version 3 annotations:
- Download the [alto2annosv3 stylesheet](https://glenrobson.github.io/iiif_stuff/alto2annotations/alto2annosv3.xsl).
- Use the instructions on [the page](https://glenrobson.github.io/iiif_stuff/alto2annotations/) to process the file
- And a small comment from Glen:
  _For the alto2annosv3.xsl I would check this line: https://github.com/glenrobson/iiif_stuff/blob/ce335833444de9866cf9a7f17b1292c02bf1dac6/alto2annotations/alto2annosv3.xsl#L3 which specifies which version of alto you are using. If you are getting no results its likely you are using 4 rather than 3. Note your manifest is version 2 so I would stick with the annotationListNoArt.xsl as that generates version 2 annotations.
Regarding the different image sizes that is a common issue. For the noArt xslt you can pass in xRatio and yRatio to convert the alto coordinates to the image coordinates._

If you have more than one file:
- [Download the Python script](https://github.com/Digital-Livonia/python-scripts/blob/main/alto2anno.py) which lets you convert the contents of a whole folder
- Adjust the variables in the script as needed

### 2. Linking IIIF annotations with images
- Make sure each ALTO XML file has a corresponding image and annotations JSON file.
- Filenames must be identical, as shown earlier, so they're easy to link and process together.

## Uploading files to Directus

### 1. Uploading the files
- Annotations can't be added to every record. Make sure the record type supports annotations.
- If you have more than 50 files, you'll need to split them into multiple upload batches.
  > Hopefully this is a temporary limitation

The order of files in Directus doesn't matter. For display and annotation creation, files are sorted alphabetically.
> **Note:** When naming the original image files, make sure their alphabetical order matches the correct page order.

![Screenshot 2025-01-28 at 14 09 27](https://github.com/user-attachments/assets/56089ba4-d789-4b0a-96cd-729bcc666860)


## Displaying images and annotations
Once the files are uploaded and linked, you can use them in the document to display images together with their corresponding IIIF annotations.
[Example here](https://dl.tlu.ee/source-editions/tallinna-rae-parandiloend/20?miradorPage=9).
![Screenshot 2025-01-28 at 14 12 25](https://github.com/user-attachments/assets/c3e14a9f-5698-4e41-9836-3ef3d2995328)