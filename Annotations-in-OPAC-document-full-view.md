# ALEPH – obalkyknih.cz API 3.0/3.1 – zobrazení anotací knih/dokumentů - rozšíření

**Popis:** Rozšíření základních skriptů pro obohacení ALEPH OPACu, úplného zobrazení záznamu, o data z API obalkyknih.cz o zobrazení anotace. Anotace se přidá do nově nastaveného html elementu se specifickým id. Přidává se text anotace a také její zdroj, který je obsažen v odpovědi API obalkyknih.cz.
Požadavky: stejné jako u základních skriptů pro načítání API obalkyknih.cz, jež je potřeba mít implementovány.
Následující popis je jen rozšířením skriptu a nastavení pro volání API verze 1.0 a 1.1. dostupné na https://github.com/cbvk/obalkyknih/wiki nebo https://github.com/osulib/aleph-obalkyknih.cz/wiki

**Autor**: Matyáš F. Bajger, Ostravská univerzita, Univerzitní knihovna, matyas.bajger@osu.cz, 2016
**Licence**: GNU GPL

## Implementace

### 1. Doplnění skriptu obalkyknih.js
Obslužný samostatný skript obalkyknih.js, resp. obalky_knih_eng.js
a)	Na konec souboru doplňte následující řádky – metodu pro zobrazení anotací na stránce:

    obalkyKnih.showAnnotation = function(annotation, i) {
       var targetEl= document.querySelectorAll('#ob_annotation')[i];//tento html element <div id="ob_annotation"></div> umistete na stranku, kde ma byt zobrazena anotace
       if ( targetEl==null ) {console.error('Element pro umisteni anotace z obalkyknih.cz neexistuje!');return;}
       var obAnn = document.createTextNode( annotation );
       var br = document.createElement('br');
       targetEl.appendChild(obAnn);
       targetEl.appendChild(br);
       targetEl.style.display='';
       }

b)	Za zpracování PDF obsahu v API odpovědi, tj za řádky

            //obsah PDF
            if ( typeof obj.toc_pdf_url != 'undefined' ) { if (obj.toc_full_text!='') {
                var tocThumbnail = typeof obj.toc_thumbnail_url != 'undefined' ? obj.toc_thumbnail_url : '';
                tocThumbnail = tocThumbnail.replace(/http[^:]*:/,window.location.protocol); //ver 1.1
                obalkyKnih.showTOC( obj.toc_pdf_url, tocThumbnail, i );
                } }

doplňte zpracování API JSON odpovědi na anotaci, které mj. volá v bodě a) uvedenou metodu showAnnotation(), tj. nově přidané řádky:

                if ( typeof obj.annotation != 'undefined' ) { if ( obj.annotation.html != 'undefined') { if ( obj.annotation.html!='' ) {
                    var ann=obj.annotation.html;
                    if ( typeof obj.annotation.source != 'undefined') { if ( obj.annotation.source != '' ) {
                       ann = ann+' (zdroj: '+obj.annotation.source+')'; }}
                    obalkyKnih.showAnnotation( ann, i );
                    } } }
### 2. Úprava html OPAC šablon
Podobně, jako u zobrazení obálek nebo obsahů přidejte do souborů element, v němž budou zobrazeny anotace. Jedná se zpravidla o následující soubory: full-set-tail, direct-tail a myshelf-full-tail
Do těchto souborů doplňte na odpovídající místo (pod nebo vedle obálek apod.) element:
    
    <div id="ob_annotation" style="display: none; "></div>
Tento element lze upravit vhodným CSS, např. orámováním nebo přidáním hlavičky s textem „Anotace“

    <div id="ob_annotation" style="display: none; font-style: italic; padding: 0px 10px 10px 10px; font-size: 75%; text-align: justify; border: 1px solid #212063; border-radius: 6px; display: block;"><h3>Anotace</h3></div>


 
### Working Example
http://aleph.osu.cz/F/?func=direct&doc_number=000197884&local_base=OSU01&format=999

