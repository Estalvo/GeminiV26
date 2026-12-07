Gemini Confidence Rule:

FinalConfidence = 0.7 * EntryScore + 0.3 * LogicConfidence

FinalConfidence is immutable.
State penalties must never modify it.

All instruments must call:

ctx.ComputeFinalConfidence()

immediately after PositionContext creation.

## Kötelező Gemini deliverable-elnevezés és VPS tooling folyamat (2026-12-07)

**Elnevezés:** minden új Gemini fejlesztési, audit-, replay-, forenzikus és tooling deliverable neve tartalmazza az érintett instrument class-t közvetlenül a prioritás után: `PRIORITÁS_CLASS_FELADAT[_VERZIÓ][_UTC_DÁTUM]` (például `P0_CRYPTO_ENTRY_AUTHORITY_REGRESSION_V1_20261207.zip`). Class tokenek: `CRYPTO`, `FX`, `XAU` (XAUUSD/METAL feladat), `INDEX`, `GLOBAL` (class-független vagy több class-t érintő infrastruktúra); HCA/TM variáns jelölése a class után történhet, például `P0_FX_HCA_...`. Az adott feladat tényleges class-át kell használni. Ez a szabály a delivery ZIP-re, Python fájlra, PowerShell launcherre (RUN_ prefix megengedett), feladatspecifikus dokumentációra, OUTPUT alkönyvtárra és eredmény-ZIP-re egyaránt kötelező. Verzió és UTC dátum, ahol alkalmazható; egy futás eredménykönyvtárában legyen egyedi UTC run-azonosító. Nem írja felül az eredeti source fájlneveket, repository-relative .cs ZIP szabályt, Git authorityt vagy meglévő logneveket.

**VPS Python/audit/replay/tooling átadás — kötelező végponttól végpontig folyamat:**
1. Egy letölthető, ellenőrzött ZIP tartalmazza a futtatható toolt, .ps1 launchert és szükséges dokumentációt, GeminiDev-relative struktúrában (TOOLS, DOCS, README; INPUT csak szükség szerint). A Windows VPS root: `C:\Users\geminiadmin\Documents\GeminiDev\`; kötelező alkönyvtárak: DOCS, INPUT, OUTPUT, README, TOOLS.
2. Egyetlen teljes, bemásolható PowerShell parancs a Downloads könyvtárból automatikusan telepít/kibont a GeminiDev rootba (Python és PS a TOOLS alá), majd azonnal indítja a megfelelő .ps1 launchert. Ne kérjen kézi unzipet, másolást vagy több külön futtatási lépést. A telepítés ellenőrizze a csomagot és a futtatási előfeltételeket; ne írjon felül nem kapcsolódó fájlokat.
3. CPU-bound feldolgozás legfeljebb 8 párhuzamos worker process, az erőforrásokhoz és a feladathoz igazítva. Kötelező folyamatos, periodikus konzolos állapotjelzés: feldolgozott/összes fájl, százalékos előrehaladás, eltelt idő, feldolgozási sebesség, becsült hátralévő idő (ETA), találatok és feldolgozási hibák száma. A hosszú, egyetlen fájlt vagy archívumot feldolgozó szakaszokban is legyen heartbeat; ismeretlen érték ne legyen kitalált.
4. A `C:\Users\geminiadmin\Desktop\WEEKLY_LOGS\` read-only evidence. Minden eredmény (CSV, JSON, TXT, MD, ZIP, egyéb) ugyanazon `OUTPUT\PRIORITÁS_CLASS_FELADAT[_VERZIÓ]_<UTC_RUN_ID>\` alkönyvtárba kerüljön. Az OUTPUT gyökérbe közvetlenül eredményfájl nem kerülhet. A meglévő PC/Linux környezetspecifikus szabályok és read-only források változatlanok; az itt megadott útvonal a Windows VPS-re vonatkozik.
5. A futás végén automatikus eredmény-ZIP ugyanabba a feladatspecifikus OUTPUT alkönyvtárba (a ZIP önmagát nem tartalmazhatja); exit-code ellenőrzés és ZIP-integritás/CRC ellenőrzés, SHA256 rögzítése. A konzol írja ki az eredménycsomag teljes abszolút útvonalát, a futás státuszát és a hibaszámot. Hiányos input, részleges futás vagy integritási hiba nem minősíthető teljes sikernek. Sikertelen futásnál a diagnosztikai eredményeket is csomagolni kell, ha lehetséges, és a hibakódot meg kell őrizni.
6. Átadáskor csak a releváns eredmények, ellenőrzött ZIP-link, egyetlen bemásolható PowerShell parancs, az output helye és a valós validációs korlátok jelenjenek meg; belső kódot ne másolj a chatbe. A tooling ZIP nem production .cs delivery ZIP és nem helyettesíti a repository saját commit/release szabályait.

Ez munkafolyamat- és elnevezési szabály, nem trading policy vagy production behavior change.
