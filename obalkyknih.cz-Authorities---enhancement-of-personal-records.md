# OBALKYKNIH.CZ API 3.0/3.1, IMPLEMENTACE AUTORIT PRO ALEPH OPAC 

**Charakteristika:** skript a návod, který umožní obohatit zobrazení osoby dle Národní autority v tzv. křížovém odkazu (cross-ref) OPACu nebo při prohlížení autoritní báze o fotografii, link na Wikipedii, příp. další.

Při zobrazení stránky autority/křížového odkazu se asynchronně zavolá API obálek knih na jejich aktuálním frontendu (viz popis běžné implementace obalkyknih.cz pro Aleph). Z odpovědi JSON se vyberou data a zobrazí na zadaném místě.

**Popis API**: https://github.com/cbvk/obalkyknih/wiki

**Předpoklad**y: soubor s adresou aktivního frontendu obalkyknih.cz obalkyknih-url v adresáři www_f_{lng} a jeho případná aktualizace skriptem pro check frontendu – více viz popis k implementaci pro biblio záznamy. (pokud máte pro obalkyknih.cz 3.x tak není třeba nic)

**Použité technologie**: javascript, JSON, XMLHttpRequest (u posledních dvou se předpokládá podpora prohlížeče – je ve všech aktuálních i docela dávnějších verzích IE, FF, Chrome, Opera, Opera mini i Safari). 

Související SW: 	ALEPH - testováno na ver. 22, předpokládá se ale kompatibilita zpět od verze 18

Autor: matyas.bajger@osu.cz, říjen 2016
Součásti:
Balíček ke stažení na http://aleph.osu.cz/obalky_dir/obalky_knih_3_aleph_autority.tar.gz
Obsahuje:
1.	Externí javascript (v samostatném souboru): _obalky_knih_auth.js_ - přidaný také zde na github
2.	Obrázky: 	-  logo obalkyknih.cz (_logo_obalkyknih.png_) – přidává se k portétu
      		- logo Wikipedie (_Wikipedia-logo-v2-cs.png_) – přidává se jako link na wikipedii 
(v obou případech lze samozřejmě použít jiné nebo žádné obrázky)

## Implementace
### 1.)	Stáhnout balíček a uložit soubory

Z adresy [http://aleph.osu.cz/obalky_dir/obalky_knih_3_aleph_autority.tar.gz](http://aleph.osu.cz/obalky_dir/obalky_knih_3_aleph_autority.tar.gz) stáhněte a rozbalte balíček s 3 soubory a umístěte je do adresáře: _$httpd_root/htdocs/obalky_dir/_   Pokud zvolíte jinou cestu, je nutno upravit volání externího skriptu (bod 4. níže) a načítaní obrázků v skriptu obalky_knih_auth.js

### 2.)	Označit na stránce identifikátor Národní autority (NA)
Pro křížové odkazy opac www šablona _accref-head_.

Základní tabulka s daty autority má atribut _id="table-accref-body"_

V prvním sloupci této tabulky musí být text "Ident. číslo" nebo "Control Nr." a druhý sloupec obsahovat (jen) identifikátor autority, jenž se použije pro volání API. Podle těchto údajů vybírá javascript identifikátor NA, pokud je jinde, je nutno html nebo skript upravit. 

### 2.) 	Přidat na stránku načtení aktuální URL API obalkyknih.
opac šablona: _accref-head_

Stejně jako u volání API obalkyknih.cz pro bibliogr. záznamy, přidejte na začátek body sekce (za tag "body") následující skript pro načtení proměnné s aktuální URL frontendu obalkyknih.cz:

    <script type="text/javascript">
    var obalkyKnih_domain=
    <include>obalkyknih-url
    ;
    </script>

### 3.)	Vložit do www stránky elementy pro zobrazování dat
Opac šablona _accref-tail_ (ta je asi nejvhodnější, dle libosti i jiná accref-*)

Pro obrázek/portrét osoby vložte na odpovídající místo:

    <div id="ob_portrait" style="display: none;"></div><!--pro portret osoby-->

Pro odkaz na Wikipedii pak:

    <div id="ob_wiki_link" style="display: none;"></div><!--pro linky na wikipedii-->

### 4.) 	Vložit načtení samostatného javascriptu a volání API

Opac šablona: _accref-tail_

Někde na konci body sekce vložte násl. řádky načítající externí skript a volající API pomocí XMLHttmlRequest. (potenciálně lze vložit i jako funkci do head sekce v accref-head a volat pomocí body atributu onload)

    <script type="text/javascript" src="/obalky_dir/obalky_knih_auth.js"></script>
    <script type="text/javascript">
       obalkyKnihAuth.ask();
    </script>

**Working example**
[http://aleph.osu.cz/F/?func=accref&acc_sequence=000090085](http://aleph.osu.cz/F/?func=accref&acc_sequence=000090085)

Příklad odpovědi API obalkyknih.cz – autorita osoby
     curl 'http://cache.obalkyknih.cz/api/auth/meta?auth_id=jk01083016&pretty=1'
(musí být voláno z IP registrované na obalkyknih.cz)

    [
     {
      "_id": "5803bdcc6d56c9733c153ee0",
      "cover_thumbnail_url": "http://cache.obalkyknih.cz/file/cover/1332406/thumbnail",
      "cover_icon_url": "http://cache.obalkyknih.cz/file/cover/1332406/icon",
      "orig_height": "383",
      "orig_width": "322",
      "auth_id": "jk01083016",
      "auth_year": "1820-1862",
      "backlink_url": "http://www.obalkyknih.cz/view_auth?auth_id=jk01083016",
      "cover_medium_url": "http://cache.obalkyknih.cz/file/cover/1332406/medium",
      "authinfo": {
      "auth_id": "jk01083016"
       },
      "links": [
       {
        "source_name": "Wikipedie",
        "link": "https://cs.wikipedia.org/wiki/Bo%C5%BEena_N%C4%9Bmcov%C3%A1",
        "title": "Wikipedie: BoĹľena NÄ›mcovĂˇ"
       },
       {
        "source_name": "Wikipedie",
        "link": "http://cs.wikipedia.org/wiki/BoĹľena_NÄ›mcovĂˇ",
        "title": "BoĹľena NÄ›mcovĂˇ"
       }
      ],
      "auth_name": "NÄ›mcovĂˇ, BoĹľena"
     }
   