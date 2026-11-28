---
title: "Rat Rig V-Chonk: kabeláž motorů a zkouška napájení"
description: "Na Rat Rig V-Chonku jsem zapojil napájení, přeházel kontakty u motorových kabelů a dodělal konektory u hlavy. K oživení mi chybí Raspberry Pi."
pubDate: "2026-11-26T12:00:00.000Z"
updatedDate: "2026-11-26T12:00:00.000Z"
heroImage: "/content/images/youtube/xSAU6sIH4lQ.jpg"
tags: ["Youtube streamy", "Rat Rig", "V-Chonk", "Stavba 3D tiskárny"]
draft: false
---

Motorové kabely k V-Chonku dorazily, takže jsem se pustil do zapojování. Na streamu jsem vyzkoušel napájení, zapojoval motory a dodělal konektory od tiskové hlavy. Chtěl jsem tiskárnu poprvé rozhýbat. Během zapojování jsem zjistil, že mi pro ni chybí Raspberry Pi.

> Celý stream si můžete pustit [na YouTube](https://www.youtube.com/watch?v=xSAU6sIH4lQ).

---

## Motorové kabely konečně dorazily

[V minulém dílu](/blog/rat-rig-v-chonk-kabelaz-a-prvni-spusteni/) jsem skončil ve chvíli, kdy jsem zjistil, že mi chybí motorové kabely. Objednal jsem je na Allegru a dorazily ještě před streamem. Když už jsem je měl doma, zjistil jsem, že mi odešel multimetr. Vyměnil jsem mu baterku a pořídil nové měřicí šňůry. Ty staré už byly okousané od psa.

Multimetr jsem potřeboval hlavně kvůli motorům. Chtěl jsem si proměřit, které vodiče k sobě patří, než je připojím k desce. Předem jsem počítal s tím, že budu kabely zkracovat. Přebytky jsem kolem desky motat nechtěl.

## Přívod ke zdroji a první zkouška napájení

Nejdřív jsem se pustil do napájení. Zase jsem prošel kabely, které mi zbyly z jiných tiskáren. U některých jsem našel označení, u jiných jsem vytáhl šupleru a chvíli si dělal jasno v tom, na co se vlastně dívám.

Když jsem přívod připojil, zbývalo ho uchytit. Do tištěného dílu jsem nakonec vyvrtal otvor, protože jsem ho kvůli šroubku nechtěl tisknout znovu. Pak jsem se podle schématu pustil do přívodu k desce a k podložce. Zhruba v polovině streamu jsem napájení poprvé zapnul. Napájení naběhlo, tak jsem pokračoval k hlavě.

## Od hlavy vede víc kabelů, než si pamatuju

Začal jsem tím, co jsem dokázal hned poznat. Našel jsem termistory podložky a hotendu, přívod k topnému tělísku a kabel od motoru extruderu. U ventilátorů jsem chvíli tápal. Jeden chladí hotend a druhý fouká na výtisk. Při pohledu na už stažený svazek jsem si ale musel znovu vybavit, co jsem při prodlužování přehodil a kam který kabel vede.

Myslel jsem si, že jsem si zapojení vyfotil. Fotku jsem nenašel, takže jsem se vrátil ke schématu a postupoval po jednotlivých kabelech. U podložky jsem si při tom všiml, že na desce je pro ni samostatný napájecí vstup. K už nataženým kabelům jsem tak přidal ještě jeden přívod.

## Motory X a Y a tři motory na ose Z

Pak přišly na řadu objednané motorové kabely. Po proměření jsem zjistil, že musím přeházet kontakty. U prvního konektoru se jeden kontakt nechtěl pustit a čekala mě stejná práce i u dalších. U kabelů k X a Y jsem pak znovu zkontroloval, že jsou oba zapojené stejně.

U osy Z jsem se zasekl na tom, jak dostat tři motory na jeden driver. Vzpomněl jsem si, že jsem kdysi kupoval rozdvojky. Po posledním úklidu jsem nevěděl, jestli mi nějaká zůstala. Pustil jsem se tedy do spojení vodičů dvou motorů v jednom konektoru. Při prvním pokusu jsem poškodil konektor a musel ho udělat znovu. Jakmile jsem měl správné kleště v ruce, šlo to líp. Přebytky u motorů ještě musím někam schovat. Některé kabely jsem si nechal delší, protože se mi nechtělo znovu krimpovat koncovky.

## Poslední konektory a místo pro Raspberry Pi

Ke konci jsem dodělal konektory u sondy a ventilátorů. U ofuku tisku jsem se ještě vracel k barvám vodičů. Na prodloužení totiž nebyly stejné jako na původním kabelu. Když jsem poslední konektor zasunul, z tiskárny už netrčel žádný kabel, který bych nevěděl kam dát. Ještě musím ověřit napětí ventilátoru Sunon. Upřímně jsem nečekal, že se s kabeláží Rat Rigu takhle natrápím.

Během zapojování jsem našel v krabici staré Raspberry Pi, které mi pro tuhle stavbu nepomůže. Na konci jsem v dokumentaci našel i připojení pro Raspberry Pi a mám představu, kam se vejde. Až ho seženu, zkusím na V-Chonku rozběhnout RatOS a konečně rozhýbat motory.
