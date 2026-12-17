---
title: "Pokec o 3D tisku: korekce motorů a input shaper na Rat Rigu"
description: "Na Rat Rigu jsem zkoušel, jestli na výtisku poznám zapnutou korekci motorů. U input shaperu jsem změnu slyšel už při tisku."
pubDate: "2026-12-15T12:00:00.000Z"
updatedDate: "2026-12-15T12:00:00.000Z"
heroImage: "/content/images/youtube/rS-6bFNW02M.jpg"
tags: ["Youtube streamy", "Pokec o 3D tisku", "Members only"]
draft: false
---

Na Rat Rigu mi po kalibraci klesly vibrace jednoho motoru o 77 % a druhého o 84 %. Tak jsem byl docela zvědavý, jestli na výtisku poznám, kde jsem měl korekci zapnutou. AI mi na to nachystala slepý test a ani mi neřekla, co budu tisknout.

> [Záznam Pokecu o 3D tisku 33/2026 najdete na YouTube](https://www.youtube.com/watch?v=rS-6bFNW02M). Stream je jen pro členy kanálu. [Přidat se můžete tady](https://www.youtube.com/channel/UCACAWyuYlpfH2Jn6HLhhGgw/join).

---

## Co dělá Phase Correction

Znáte ty jemné svislé proužky na stěnách výtisku? Na Rat Rigu V-Chonk jsem kvůli nim zkoušel [Phase Correction](https://github.com/tetsu97/klipper-phase-correction), kterou pro Klipper udělal Tetsu z české komunity kolem Voronů. Hrál jsem si s tím už před streamem.

Když tisknete rovnou stěnu, motor se otáčí a přitom vibruje. Tyhle vibrace se dají změřit a podle toho pak trošku upravit chod motoru. Do toho máte ještě input shaper. Tisková hlava něco váží a když s ní v rohu rychle změníte směr, tak se rozkmitá. Na stěně se vám za rohem udělají vlnky a ty se zase snažíte potlačit input shaperem.

## Co mi naměřil V-Chonk

Přiznám se, že dneska už mě stavba tiskárny moc nebaví. I u Voronu jsem rád, když ho konečně dostavím a můžu se vrtat v softwaru. U toho jsem schopný strávit spoustu času, aniž bych cokoliv vytiskl.

U input shaperu docela chápu, jak to funguje a co to měří. Pak mi z toho vypadne graf a vyhodnotit ho je pro mě trošku šamanismus. Na jedno video, kde to člověk vysvětloval, jsem se díval pořád dokola. Teď se na to ptám AI tak dlouho, dokud mi to nevysvětlí jako pětiletému děcku. K Rat Rigu má přístup po síti, pouští na něm příkazy a já hlídám, aby mi to někde nenabouralo.

Při měření korekce jezdila hlava šikmo, protože na CoreXY měříte každý motor zvlášť. A teď k těm procentům ze začátku. Když jsem se podíval na celkové vibrace tiskové hlavy, tak na X klesly o 12 % a na Y o 19 %. Pořád tam máte řemeny, ložiska a rám. Nejvíc motory vibrovaly kolem 50 mm/s.

## Osmihran z černého PLA

Na černém PLA by mělo být vidět všechno. Jenom jsem ho ještě potřeboval dostat do Orbiteru. Ten extruder má neskutečnou sílu, ale já se k němu za motorem pořádně nedostanu a zakládání a vytahování filamentu mě fakt nebaví. Tentokrát jsem si na mobilu pustil makro na zavedení filamentu a po chvíli už to tlačilo.

Celý G-code mi připravila AI. Až na podložce jsem viděl, že tiskneme osmihran s jednou stěnou. Začínali jsme na 35 mm/s, potom tiskárna zrychlila na 50 a nakonec na 80 mm/s. V průběhu tisku se pořád dokola vypínala a zapínala korekce motorů.

## Kde končí první pruh

Dole na výtisku byl jazýček, podle kterého jsem poznal, jak byl osmihran na podložce otočený. Na jedné hraně byla ještě svislá ryska. To byl šev. Kde se přepínala korekce, jsem z toho nevykoukal.

Prvních 8 mm se tisklo s vypnutou korekcí, druhý pruh se zapnutou. Ani když jsem věděl, kde se mám dívat, jsem ty dva pruhy od sebe nerozeznal. Pod světlem jsem trošku poznal, kde se měnila rychlost tisku.

Na kameře toho přitom vidíte podstatně víc než já, když to držím v ruce. Zkoušel jsem na to svítit shora i z boku skoro podél stěny. Nakonec jsem našel jedno místo, kde mi horní část připadala trošku vlnitější než spodní. Jestli tam zrovna byla zapnutá korekce, to nevím.

## Input shaper jsem slyšel už při tisku

Čekal jsem, že na druhý test dostanu takový ten domeček, abychom se mohli podívat i na šikmé stěny. Tentokrát tiskárna začala kreslit čtverec. Jela stovkou a v rozích to znělo, jako když vlak přejíždí přes kolej. Najednou se zvuk tiskárny úplně změnil. Pořád tiskla stovkou, ale ty nárazy v rozích zmizely.

Spodních 8 mm se tisklo bez input shaperu, od 8 do 16 mm s MZV a od 16 do 24 mm s EI. Na přední stěně bylo krásně vidět, kde se input shaper zapnul. Ještě tam nějaké vlnky zůstaly, ale ta stěna byla výrazně čistší. Na jedné z dalších stran vypadal dobře i spodek bez input shaperu.

## MZV nebo EI?

Zkoušel jsem najít rozdíl na prvním centimetru za rohem. Kroutil jsem s tím pod studiovým světlem a v jednu chvíli už jsem si říkal, že nahoře přece jenom něco vidím. Byl to můj stín.

Mezi MZV a EI jsem na tomhle výtisku žádný rozdíl nepoznal. Nové měření vyšlo skoro stejně jako to, co jsem už měl na tiskárně nastavené. Ještě bych si chtěl pohrát s pressure advance, protože se mi pořád nelíbí, jak se vlní pravá strana.

Příště bych rád vytáhl z police Voron 2.4 a zkusil na něm i tu korekci motorů. Jenom ho budu muset nejdřív oprášit.

[Členství na YouTube najdete tady](https://www.youtube.com/channel/UCACAWyuYlpfH2Jn6HLhhGgw/join).
