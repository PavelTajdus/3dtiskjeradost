---
title: "Pokec o 3D tisku: ladění V-Chonku, PCTG a čistý Klipper"
description: "V-Chonk už tiskne. Ladil jsem vyrovnání podložky, zvedal teplotu PCTG a místo RatOS nasadil čistý Klipper. Došlo i na nápad přestavět Prusu MINI."
pubDate: "2026-12-08T12:00:00.000Z"
updatedDate: "2026-12-08T12:00:00.000Z"
heroImage: "/content/images/youtube/MWYUj3xyBgw.jpg"
tags: ["Youtube streamy", "Pokec o 3D tisku", "Members only"]
draft: false
---

Rat Rig V-Chonk už tiskne a po tom nekonečném skládání mě konečně začalo bavit jeho ladění. V úterním Pokecu jsem ukázal úpravy vyrovnání podložky, zkoušel PCTG a prošel, co jsem na tiskárně změnil s AI. Na konci došlo i na nápad přestavět Prusu MINI na CoreXY.

> [Záznam Pokecu o 3D tisku 32/2026 najdete na YouTube](https://www.youtube.com/watch?v=MWYUj3xyBgw). Tenhle Pokec patří mezi členské streamy. [Přidat se můžete tady](https://www.youtube.com/channel/UCACAWyuYlpfH2Jn6HLhhGgw/join).

---

## Tři motory Z a rychlejší měření podložky

Přidal jsem CAN a na hlavní desce se tím uvolnil prostor pro třetí driver osy Z. Teď mám samostatné drivery pro X, Y a tři motory Z. Znamenalo to znovu překrimpovat kabely, ale funguje to a tiskárna si podložku vyrovná pomocí Z tilt. Sonda taky chodí, takže už jsme se mohli dívat na hotové vyrovnání.

S AI jsem ladil i měření povrchu podložky. Chtěl jsem ho co nejvíc přiblížit tomu, jak rychle měří Prusa. Zkracoval jsem dráhu zvedání sondy. Na rychlost měření Prusy jsem se úplně nedostal. Dostal jsem se ale docela daleko a sám bych si s tím takhle podrobně asi nehrál.

Po měření input shaperu mě překvapilo, jak pevná ta konstrukce je. Na tiskárnu s tolika tištěnými díly jsem čekal horší výsledek. Ještě jsem potřeboval dořešit uchycení kabelu do profilu a držák filamentu. Zatím jsem používal ložiskový držák s ložisky ze synova skatu, který dobře odvíjel i větší cívky.

## Winkle a hledání parametrů

Ukázal jsem taky PLA HD a PETG od Winkle. Jsou zabalené v sáčcích bez krabice. Jeden sáček už byl natržený, druhý pořád zavakuovaný. Měly QR kód i číslo šarže, což se mi líbilo.

Přes položku More Info jsem se ale dostal na e-shop a musel dál hledat konkrétní materiál. Čekal jsem přímý odkaz na produkt a jeho nastavení. Nakonec jsem stáhl PDF s tiskovými parametry, které bylo ve španělštině.

## Tisk z historie v Printerhive

Aby V-Chonk nezůstal stát, pustil jsem předchozí úlohu z tiskové historie v [Printerhive](https://printerhive.com/cs). Tiskárnu už tam mám přidanou, takže jsem nemusel znovu připravovat soubor ve sliceru.

Padl i dotaz, jestli se Printerhive dál vyvíjí. V době streamu jsme se soustředili hlavně na opravy chyb a zrychlování věcí, které nás dlouhodobě štvaly. Další nové funkce jsme chtěli na chvíli odložit. Mluvil jsem taky o plánovaném přepracování mobilního vzhledu, se kterým jsem nebyl spokojený.

## PCTG chtělo vyšší teplotu

Při tisku jsem zjistil, že mám nastavených 260 °C, a zvedl jsem teplotu na 270 °C. Při rychlosti, kterou se V-Chonk snažil jet, to pomohlo. Předtím se materiál natahoval a tisk nevypadal dobře. Po zvýšení teploty už to začínalo vypadat, jak má.

Přední kryt jsem při ladění tiskl asi patnáctkrát, zpočátku z PCTG od Spectrumu kvůli barvě Rat Rigu. S Rapidem a Orbiterem jsem dřív neměl dobré zkušenosti, ale na tomhle stroji už tiskly pěkně. Ještě jsem řešil zavádění a vytahování filamentu.

## RatOS vystřídal čistý Klipper

S RatOS jsem se nedokázal domluvit, takže jsem ho dal pryč. AI jsem zadal zazálohovat dosavadní hodnoty a nainstalovat čistý Klipper a Mainsail. Přibližně za půl hodiny byla tiskárna funkční. Tentokrát jsem konfiguraci řešil přes AI a až během streamu se díval, co v ní všechno je.

Byla tam makra pro zavádění a vytahování filamentu, autotune motorů a firmwarové retrakce. Motory jsem měřil teploměrem a měly kolem 45 °C. V OrcaSliceru jsem při hledání našel profil pro V-Minion, ale pro V-Chonk ne.

## Ladění mě baví víc než skládání

PCTG se pořád lepilo na hotend a na povrchu zůstávaly drobné nedostatky. Vyšší teplota tisku pomohla, ale ještě bylo co ladit. Právě tohle mě na 3D tisku vždycky bavilo. Postavit Vorona je fajn, ale pak si hrát s nastavením a dostávat z něj hezčí výtisky mě baví ještě víc.

Se stavebnicí V-Chonku jsem se dost natrápil. Když jsem ji kupoval, stála přes 500 eur, a stejně bylo potřeba vytisknout velké kryty. Po dokončení se mi ale ta tiskárna začala líbit. Chtěl jsem ji používat na běžné tisky z PLA a PETG. Pořád mě štvalo trefování tiskového plátu na podložku. Až tiskárnu přesunu do regálu, cívku dám na bok.

## Prusa MINI jako CoreXY?

Ke konci jsem začal hledat přestavbu Prusy MINI na CoreXY. Mám v ní Revo a chtěl bych zachovat co nejvíc dílů, hlavně tiskovou hlavu, podložku a displej. Rozebrat ji a nakonec použít jen desku mi nedává smysl. Několik projektů jsem našel, ale žádný jsem si během streamu nevybral.

## Klipper Phase Correction

Mluvil jsem taky o Klipper Phase Correction, které chci vyzkoušet na V-Chonku. Měl jsem připravené nějaké úpravy, ale ještě jsem je neotestoval ani neposlal do repozitáře. Na příštím členském streamu se na to chci podívat.

[Další členské streamy najdete po připojení ke kanálu.](https://www.youtube.com/channel/UCACAWyuYlpfH2Jn6HLhhGgw/join)
