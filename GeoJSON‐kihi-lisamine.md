1. **Loo ruumiandmed GIS-tarkvaras**  
   Kasuta mõnda GIS-i tarkvara, näiteks QGIS, et luua vajalikud ruumiandmeid.  

2. **Polügonkihi puhul jälgi topoloogilisi reegleid**  
   Kui lood polügone, jälgi, et kõik topoloogilised reeglid oleksid täidetud. See tähendab, et polügonid ei tohi kattuda ja nende piirid peaksid olema korrektselt seotud.

3. **Ekspordi andmed GeoJSON formaadis**  
   Salvesta loodud andmed GeoJSON formaadis. Veendu, et:

   - Kodeering on **UTF-8**.
   - Projektsioon on **EPSG:4326**. <- See oluline TopoJSONi puhul, **muidu jäta Eesti süsteemi EPSG:3301** 
   - Koordinaatide täpsus on **5** kohta pärast koma.
   - Kaardiprojekti -ja kihi projektsioon EPSG:3301

   `Pärast eksporti veendu, et faililaiend oleks .json, näiteks kiht.json`
4. **Kui on tegu polügonkihiga, millel on ühised piirid**, võib olla otstarbekas teisendada GeoJSON andmed TopoJSON-iks. TopoJSON aitab vähendada failisuurust ja säilitab ühised piirid täpsemalt. Selleks:

   1. **Aseta GeoJSON fail(id) vastavasse andmete kausta**  
      Lisa loodud GeoJSON-fail(id) käesoleva projekti andmekausta.
   2. **Käivita järgmine käsk**:
      ```
      npm run geo2topo -- --in=<sisend_fail(id)> --out=<väljund_fail>
      ```
      Näiteks 1558 poliitilise kihi loomiseks kasuta käsku:
      ```
      npm run geo2topo -- --in=data/basemap.geojson,data/basemap-borders.geojson --out=data/basemap.topojson
      ```

5. **Lae loodud GeoJSON või TopoJSON fail Directus keskkonda**  
   Lae loodud fail üles kas uue failina või olemasoleva faili uuena versioonina Directus keskkonda.


6. **Kui lisad uue kihi, loo uus kirje "Kihid" tabelis**  
   Uue kihi lisamisel loo uus rida kihtide tabelisse ja osuta selles vastava faili avalikule URL-ile.
   <img width="1180" alt="Screenshot 2024-11-25 at 10 19 52" src="https://github.com/user-attachments/assets/7e99dc18-5fa4-4cfd-8f6e-62cc345d63df">

## _Kihi_ lisamise ankeedi väljad

Kui täidad uue kihi lisamise ankeeti, pead täitma järgmised väljad:

- **Staatus**: vali `Avalik` kui oled valmis kihi avalustama
- **Grupp**: vali _infolayer_
- **Tüüp**: _geojson_ jaoks vali `Features`, _topojson_ jaoks `FeaturesVT`. FeaturesVT on kiht, mis teeb brauseris kaardiobjektidest vector-tile kihi. Ehk kui andmeid on palju, siis võiks seda kihti kasutada. Ka punktide puhul. Näiteks kui on vaja renderdada üle paari tuhande punkti.
- **Silt**: Kihi nimi, mis kuvatakse kaardil.
- **Tõlked (Silt)**: Kihi nime tõlked teistes keeltes, kui see on vajalik.
- **URL**: GeoJSON või TopoJSON faili URL.
- **Projektsioon**: Kihi projetsiooon (tundub et hetkel seda siiski kuskil ei kasutata kaardirakenduses, lihtsalt informatiivne).
- **Läbipaistvus**: Kihi läbipaistvuse tase, väärtus vahemikus 0 kuni 1.
- **Stiil**: Kihi stiili määratlused (näiteks värv, joone paksus jne). [Stiili formaat](https://openlayers.org/en/latest/apidoc/module-ol_style_flat.html) on kirjeldatud Openlayers'i poolt. Siin näide:
  ```
  {"fill-color":"#000000","stroke-color":"#000000","stroke-width":3}
  ```
![Screenshot 2024-11-25 at 12 22 50](https://github.com/user-attachments/assets/11adf2d2-ef08-49cc-8881-00d12c0c9e0c)

> **NB:** Kui stiil on vigane, võib kogu kaardirakendus "katki" minna. Näiteks kui värvikood on vigane, #000000 asemel #00000 (liiga lühike, peab olema 6 numbrit), või #00000001 (liiga pikk)

Lisaks saab määrata:
- **Maksmaalne suumi aste** - väärtus vahemikus 0(kogu maailm)-20 (maksimaalne suurendus)
- **Minimaalne suumi aste** - väärtus vahemikus 0(kogu maailm)-20 (maksimaalne suurendus)

## Mitmekeelsus
Kaardikihi sildile lisaks saab tõlkida ka silte geojsoni sees. Selleks peab GIS tablis olema vastavad väljad koos keelekoodiga. Näiteks `label_en` ja `label_et`. 
```
"text-value": [
        "match",
        ["!", ["get", "label_{locale}"]],
        true,
        ["get", "label"],
        ["get", "label_{locale}"]
      ],

```
Väärtus `{locale}` asendatakse kihi loomisel kehtiva keele tunnusega ning sellest saab veerg, mida kasutatakse kaardile sildi renderdamiseks. Antud näites, kui kaardiobjektil puudub tõlkeväli, siis väärtus võetakse `label` nimelisest veerust.

## Standardid jm juhendid
- [OpenLayers'i stiil](https://openlayers.org/en/latest/apidoc/module-ol_style_flat.html)
- [GeoJSON](https://datatracker.ietf.org/doc/html/rfc7946)
