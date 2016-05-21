Oficiální zadání:
Studenti navrhnou a implementují desktopovou aplikaci v jazyce Java, která umožní prohledávat souborovou kartotéku v souboru ve formátu Open Document Spreadsheet. Soubor může obsahovat více tabulek, které jsou pojmenovány, a které obsahují strukturovaná data, vždy jeden záznam na jednom řádku v tabulce. 1. řádek dané tabulky obsahuje popis jednotlivých atributů, podle kterých lze vyhledávat. Ukázková data dodá zadavatel.


Vedoucí projektu:
- Mgr. Luděk Bártek, Ph.D., učo 2154

Tým:
- Ladislav Otoupal, učo 422520 - GUI
- Tomáš Ševců, učo 422519 - GUI
- Marek Abaffy, učo 422572 - backend
- Marek Urban, učo 422252 - backend

Zatím proběhli tři schůzky na kterých proběhlo seznámení s problémem po konzultaci s vedoucím projektu, rozdělení rolí a řešili jsme zatím dosažený pokrok ve vývoji aplikace.

Logika aplikace je plně funkční.

Na implementáciu aplikačného backendu, bola využitá knižnica [simple-odf](http://incubator.apache.org/odftoolkit/simple/) od Apache.

Gui aplikace bylo vytvořeno pomocí standardní knihovny jazyka java Swing. Většina prvků rozhraní včetně vyhledávání a zobrazování výsledků je funkční. Vyhledávání zatím není spouštěné ve vlastním vlákně a není funkční instantní vyhledávání.

Aktuální vývojová verze aplikace se nachází v develop branchi. 