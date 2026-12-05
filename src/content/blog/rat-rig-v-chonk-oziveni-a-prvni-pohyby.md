---
title: "Rat Rig V-Chonk: oživení a první pohyby"
description: "V-Chonk už se hýbe. Na streamu jsem rozběhl Raspberry Pi 5, nastavil RatOS pro desku SKRat a poprvé najel do výchozí polohy na všech osách."
pubDate: "2026-12-03T12:00:00.000Z"
updatedDate: "2026-12-03T12:00:00.000Z"
heroImage: "/content/images/youtube/_1lsG_TvoFw.jpg"
tags: ["Youtube streamy", "Rat Rig", "V-Chonk", "Stavba 3D tiskárny"]
draft: false
---

Minule jsem na V-Chonku zapojoval motory a zkoušel napájení. Tentokrát jsem měl Raspberry Pi 5 a jako úspěch bych bral už to, kdyby se rozběhlo. Nakonec se rozhýbaly všechny osy a došlo i na homing. První tisk si nechám na příště.

> Celý stream si můžete pustit [na YouTube](https://www.youtube.com/watch?v=_1lsG_TvoFw).

---

## Napájení pro Raspberry Pi

Opláštění dole jsem dodělal ještě před streamem, ale pořád mi chybělo pár kabelů. Začal jsem napájením Raspberry Pi. Jeden z drátů byl tak tenký, že bych ho dal spíš k ventilátoru. Našel jsem silnější s konektorem, který jsem si kdysi dělal sám, a použil ho na napájení. Jeden kontakt jsem napoprvé špatně nakrimpoval, takže jsem ho před zapojením předělal.

Mezitím jsem nechal Codex zapsat obraz RatOS na kartu. Po zapnutí Raspberry svítilo, ale na síti se neukázalo. Chvíli jsem podezíral samotné Raspberry, přestože jsem ho vytáhl z funkční tiskárny. V Raspberry Pi Imageru jsem pak vybral přímo Pi 5, zapsal na kartu běžný systém a po dalším startu už se rozblikala i síť. První obraz byl pro jiné Raspberry.

## Klipper, RatOS a deska SKRat

Na funkční systém jsem nechal Claudea doinstalovat Klipper, Moonraker a Mainsail. Rozhraní běželo, ale Klipper zatím neměl nastavené připojení k řídicí desce. Při instalaci konfigurátoru RatOS se navíc musela opravit cesta k šabloně. Zatímco se to řešilo, mohl jsem se vrátit ke šroubování držáku ventilátorů a kabelům pod tiskárnou.

Firmware se na SKRat nahrál přes DFU. V průvodci RatOS jsem vybral V-Chonk, konfigurátor našel desku a já přeskočil kroky pro samostatnou desku tiskové hlavy, protože ji tam nemám. Tohle se mi na průvodci líbí. Proklikáte výbavu, kterou na tiskárně opravdu máte, a on podle toho poskládá konfiguraci. Pak už jsem se dostal do Mainsailu a mohl zkoušet jednotlivé věci.

## Ventilátory a ohřev podložky

Pod tiskárnu jsem chystal dva Sunony a čekal jsem, že to bude docela hukot. Při zkoušce chlazení hotendu jsem chvíli ani nepoznal, že se ventilátor točí. Když hotend vychladl, ventilátor se zase zastavil. U ofuku výtisku jsem pak zjistil, že fouká ven. Při dalším testu foukal tak silně, že bych ho při tisku stáhl.

Vyzkoušel jsem i ohřev podložky. Teplota rostla, takže jsem se mohl pustit do pohybů. Z toho jsem měl větší respekt. U motorových kabelů jsem předtím přehazoval kontakty a teprve teď jsem měl zjistit, kam se po povelu hlava a podložka skutečně vydají.

## Tři motory Z a obrácené směry

Hned první pokus o homing X skončil chybou u Z1. Konfigurace počítala s jedním driverem pro dva přední motory Z a druhým pro zadní. Já měl v tu chvíli všechny tři na jednom, takže Klipper čekal na driver, který tam nebyl. S Claudem jsme konfiguraci dočasně upravili podle zapojení. Pak se ukázalo, že osa Z jede opačným směrem. Po změně směru jsem ji zkusil krátkým pohybem a ověřil i to, že indukční sonda přepíná.

Při dalším pokusu o homing Z ujela hlava jinam, než jsem čekal. Zkusil jsem proto zvlášť krátký pohyb po X a po Y. Hlava jela doleva a dopředu, já přitom chtěl doprava a dozadu. Po otočení směrů obou motorů CoreXY už krátké pohyby seděly. Na X jsem pak ještě ladil homing bez koncového spínače. Při první zkoušce hlava popojela doleva a pak rychle dojela až k pravé straně rámu. Po doladění už osa X našla výchozí polohu v pohodě.

## Poprvé domů na všech osách

Nakonec jsem přidal další driver pro osu Z a vrátil se ke konfiguraci se dvěma drivery. Čekal jsem, že indukční sondě bude stačit holá hliníková podložka. Nakonec jsem na ni položil tiskový plát od Rat Rigu a znovu zkusil homing všech os. Tiskárna najela do výchozí polohy. Zkusil jsem to ještě jednou, abyste mi věřili.

Na Y se mi pořád nelíbilo, jak se hlava opírá na konci pojezdu. Osa Z se zase pohybovala rychleji, než bych si při prvním oživování přál. Do příště zbývá vyzkoušet extruder a dořešit spodní ventilátory. Konfigurátor mi při prvním spuštění ušetřil práci. RatOS jako celek mi pořád přijde zbytečně složitý. Myslel jsem si, že V-Chonk bude hotový za čtyři streamy. Už teď mi zabral víc vysílání než běžná stavba Voronu. Příště si něco vytiskneme.
