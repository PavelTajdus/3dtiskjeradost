---
title: "Rat Rig V-Chonk: retrakce, mokrý nylon a povolený motor"
description: "Na V-Chonku ladím retrakce PLA a PETG, zkouším starý nylon a měřím vibrace přes WobbleScope. Při měření nacházím špatně usazený motor."
pubDate: "2026-12-10T12:00:00Z"
updatedDate: "2026-12-10T12:00:00Z"
heroImage: "/content/images/youtube/1E_wuOY2DKE.jpg"
tags: ["Youtube streamy", "Rat Rig", "V-Chonk", "Klipper"]
draft: false
---

V-Chonk už se hýbe, takže jsem se pustil do retrakcí a prvních materiálových pokusů. PLA šlo docela snadno, starý nylon se mi špatně vytahoval z hotendu a u PETG jsem nakonec řešil hlavně teplotu. Ve druhé části jsem vyzkoušel WobbleScope na měření vibrací a objevil motor, který neseděl správně v držáku.

> Celý záznam streamu najdete na [YouTube](https://www.youtube.com/watch?v=1E_wuOY2DKE).

---

## PLA a retrakce za běhu

Na začátku jsem si připravil výměnu filamentu přes makra a pustil retrakční test v OrcaSliceru. Používal jsem profil odvozený od V-Minionu, protože jsem v OrcaSliceru profil V-Chonku neměl. Problém mi dělalo zavádění materiálu do Orbiteru. Několikrát jsem si myslel, že už jsem v hotendu, ale filament se dovnitř správně nedostal. Orbiter zrovna nemusím.

Po prvním retrakčním testu jsem přešel na dva jednoduché válečky přibližně deset centimetrů od sebe a zapnul firmware retrakce. Díky tomu jsem mohl jejich délku měnit během stejného tisku. Nejdřív jsem retrakci vypnul, abych viděl rozdíl, potom zkusil 0,2 mm. Na tomhle PLA stringování problém nebylo. Tisk navíc zpomaloval nastavený minimální čas vrstvy, takže jsem sáhl po jiném materiálu.

## Tři roky starý nylon

Měl jsem tu nylon, který asi tři roky ležel v sáčku se silikagelem. Zajímalo mě, co udělá při tisku. Při vytlačování začal prskat a bublat. Chvíli vypadal líp, ale při dalším proplachování bylo bublání zase výrazné.

Vybral jsem profil Generic PA a pustil jednoduchý test. Nylon se od podložky odlepil, takže jsem přidal lepidlo a zkusil tisk znovu. Během pokusu jsem zvyšoval i retrakci, jenže materiál dál prskal a vytékal. Tenhle pokus jsem nakonec zastavil. S nylonem jsem se dál nezabýval. Při následné výměně se mu navíc nechtělo z hotendu ven.

## PETG a čištění hotendu

Další na řadě bylo modré PETG od Devil Designu. S jejich PETG mám dobrou zkušenost, ale tentokrát po výměně materiálu začal extruder cvakat a filament nechtěl ven. Musel jsem znovu řešit i jeho správné zavedení. Podezíral jsem zbytek nylonu v hotendu, protože potíže přišly právě po tomhle pokusu.

Materiál se mi podařilo protlačit při vyšší teplotě a tisk jsem rozjel, jenže cvakání se vrátilo. Zastavil jsem ho a pustil se do čištění metodou cold pull. Při dalším protažení už filament vycházel normálně a na vytažené špičce jsem žádný nepořádek neviděl. Zkusil jsem tedy stejný model znovu a tentokrát už tisk pokračoval.

## U PETG pomohla nižší teplota

Při dalším testu jsem za běhu měnil délku retrakce. Prošel jsem několik hodnot včetně 0,5 mm a 1 mm. Po zvýšení na jeden milimetr bylo vláken mezi válečky dokonce víc, takže jsem se vrátil níž. Na jednom válečku se navíc postupně tvořil malý výstupek a kontroloval jsem i nastavení průtoku.

Pak jsem zjistil, že tam mám 250 °C, i když jsem chtěl 240 °C. Po snížení teploty stringování viditelně ustoupilo. Celou dobu jsem přitom hlídal retrakci a zároveň se bál, aby to znovu nezačalo cvakat. Na dokončeném modelu zůstal vidět výrazný šev, ale rozdíl po změně teploty byl znatelný.

## Měření vibrací přes WobbleScope

Po tisku jsem přešel k WobbleScope. Nejdřív jsem zkusil kontrolu akcelerometru a potom měření řemenů. Při prvním pokusu jsem si do měření zasahoval dotykem stolu, takže jsem ho zopakoval s rukama pryč. Tiskárna potom projížděla diagonální pohyby a v některých frekvencích bylo zesílení vibrací dobře slyšet.

Následoval vibrační profil podle rychlosti a input shaper. Líbí se mi, že vidím průběh a výsledky v grafickém prostředí. Něco takového bych chtěl mít běžně k dispozici u tiskárny. Zároveň při nastavování rychlostí potřebujete hlídat i průtok materiálu. Když vás omezí materiálový profil, skutečná rychlost může být jiná než hodnota, kterou jste zadali pro perimetry.

## Motor neseděl v držáku

Během měření jsem si všiml mezery mezi motorem a horní částí držáku. Motor nebyl správně dotažený. Zkusil jsem ho srovnat a měření zopakovat, přičemž se změnil i průběh grafů. Jenže z určitého úhlu byla mezera pořád vidět a další utahování se mi nelíbilo, protože jsem už dost tlačil do plastu.

Nakonec jsem vytahoval šrouby, porovnával je a řešil, jestli nenarážejí na doraz. Jeden jsem zkusil trošku zkrátit. Po opakovaném povolení a usazení motor nakonec seděl rovně. Ještě jsem upravil polohu řemeničky. Na konci už mi usazení připadalo dobré, ale chtěl jsem ho ještě zkontrolovat ze strany, na kterou jsem špatně viděl.

## Kontrola mechaniky a nové měření

Výsledné nastavení input shaperu jsem tentokrát neukládal. Po zásahu do motoru potřebuju nejdřív projít mechaniku, zkontrolovat šrouby a chod řemenů a potom celé měření zopakovat. Předchozí grafy vznikaly s jinak usazeným motorem.

V-Chonk mě pořád baví, i když se tenhle večer protáhl od retrakcí až k broušení šroubu. Na dalším streamu ho chci zase použít. Nejdřív ale dokončím kontrolu toho uložení motoru.
