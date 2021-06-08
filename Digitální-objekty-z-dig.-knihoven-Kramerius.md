API obalkyknih.cz nabízí od ca. roku 2018 v odpovědi informace od přístupnosti dig. objektu v dig. knihovnách Kramerius (srv. [Dokumentace API](https://docs.google.com/document/d/1b2iw31p5Izs0cHyDmErETQSp4KppBVm05BBCkiw67kI/) )

Verze 1.3 doplňuje jejich zobrazení v úplném i stručném zobrazení výsledků v OPAC.

## Full view (úplné obrazení)
Pokud opověď API obsahuje odkaz na dig. verzi volně dostupnou, zpřístupněnou jako DNNT (dílo nedostupné na trhu) nebo po dobu koronaviru v Covid knihovně, zobrazí se čtenáři odkaz či odkazy do knih.

Do externího skriptu [obalky_knih.js](https://github.com/osulib/aleph-obalkyknih.cz/blob/master/obalky_knih.js) doplněno zpracování objektu `dig_obj`. V kódu je označeno jako `//verze 1.3` a toto je doplněno zcela na konci skriptu. Část obsahující přístupnění Covid Národní digitální knihovny je na začátku a konci komentována jako `//koronavirus`

Dále je potřeba na stránku (např. souboru _full-set-tail_) vložit html element (např. div) s atributem id="ob_digobj", do něhož se odkaz(y) na dig. kopie vloží.

## Short view (stručné/tabulkové obrazení)
Informace o dostupné dig. kopii je zásadní, proto přidána i do stručného zobrazení. Na konec html/body je vložen javascript, který si z tabulky posbírá ISBN a další identifikátory. Složí je do objektu a jedním voláním zajistí odpověď API pro všechny zobrazené tituly.

 Zde zpřístupněný soubor [short_tail](https://github.com/osulib/aleph-obalkyknih.cz/blob/master/short-tail) obsahuje pouze toto doplnění. Lze vložit na libovolné míto v souboru.

Dále je nutno v `short-a-body` nastavit element, kde se zobrazí obálka
`<span id="obalka-$0600"></span>`
a dále místo kde se přidají linky na digitální obsahy  (např. v sloupci jednotek do příslušné buňky tabulky přidat): 
`<span id="digObj-$0600"></span>`


V tomto případě placheolder $0600 obsahuje ISBN apod., jinak zmeňte dle `www_tab_short.cze|eng` ( (číslo_řádku_v_tomto_souboru + 2) * 100 )

Jelikož řada dig. přístupných děl je starších a nemá ISBN, je vhodné do tohoto placeholdru (zde $0600) dostat i číslo České národní bibliografie (Marc pole 015), jine standardní číslo (pole 035) nebo EAN (pole 024 3, zejm. pro zvukové dokumenty). Postup:
a] do _tab_expand_ přidat řádky:
`WEB-BRIEF  fix_doc_do_file_08             web_brief_ean2isbn.fix`
`WEB-BRIEF  expand_doc_bib_isxn`

b] tento odkazovaný fix _./import/web_brief_ean2isbn.fix_ má podobu:
`!-!!!!!-!!-!-!!!-!!!-!!!!!-!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!-!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!`

`1 020## ##                 STOP-SCRIPT                    $$a = $$a`

`1 0243# ##                 COPY-FIELD                     020  ,L`

`1 020## ##                 STOP-SCRIPT                    $$a = $$a`

`1 022## ##                 COPY-FIELD                     020  ,L`

`1 020## ##                 STOP-SCRIPT                    $$a = $$a`

`1 015## ##                 COPY-FIELD                     020  ,L`

`1 020## ##                 STOP-SCRIPT                    $$a = $$a`

`1 035## ##                 COPY-FIELD                     020  ,L`


c] nastavení _web_tab_short.cze (.eng)_ pro placeholder $0600  (a výše zmíněnou expanzi expand_doc_bib_isxn )
`4 L Obálka                            00 00 0100 S              ## ISB`


_Poznámka: Zde využito jen pro zobrazení odkazu na dig. objekt. Nicméně je získána úplná odpovědi API obalkyknih.cz s dalšími informacemi, které lze na stránce využít (např. obálka)._