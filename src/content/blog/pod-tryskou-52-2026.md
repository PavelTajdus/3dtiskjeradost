---
title: "Pod tryskou 52/2026: vánoční ozdoba z vlastní fotky"
description: "iDither připraví barevnou ozdobu ze čtyř filamentů, ColorSlicer načte barvy z cizího 3MF a PrusaSlicer umí vypnout nepoužité extrudery. K tomu robotická ruka s klouby z TPU a svítidlo ze směsi plastu a použitých rohoží tatami."
pubDate: "2026-12-21T05:15:00+01:00"
heroImage: "/content/images/2026/12/pod-tryskou-52-2026-hero.webp"
tags: ["Newsletter"]
draft: false
---

Na stromeček si ještě můžete vytisknout kouličku s vlastní fotkou. Jen si na ni nechte dost času. [Autor iDitheru](https://www.reddit.com/r/prusa3d/comments/1yp1lqq/ornament_with_custom_photo_in_5_clicks_using_4/) počítá zhruba s **20 hodinami** tisku.

## Na fotku vám stačí čtyři barvy

![Vánoční ozdoba se žlutým závěsem a barevnou rodinnou fotkou v ukázce autora iDitheru](/content/images/2026/12/pod-tryskou-52-2026-ozdoba.webp)

*Ukázka autora iDitheru (GravyPoo).*

Do iDitheru nahrajete fotku, vyberete si jeden z pěti rámečků a stáhnete si 3MF například pro Prusu XL, CORE One s INDX nebo Snapmaker U1. Koulička má průměr 80 mm a fotku máte z obou stran. Což se u ozdoby, která se vám na stromečku otočí, docela hodí.

Na fotce je červená čepice. **Na tu přitom nepotřebujete červený filament.** U čtyřbarevné varianty tisknete azurovým, purpurovým, žlutým a bílým filamentem. V pětibarevné variantě přibude černá.

Autor teď přidal podporu PrusaSliceru 3.0. Fotku i výsledný soubor zpracuje prohlížeč přímo u vás v počítači.

[Ozdobu si připravíte v iDitheru](https://idither.com/ornament)

## ColorSlicer přenese barvy z Bambu Studia

Co když v PrusaSliceru 3.0 otevřete 3MF z Bambu Studia a místo barevného modelu máte všechno v jedné barvě? Znovu vybarvovat třeba oči na figurce by se mi fakt nechtělo.

PrintsNCode upravil PrusaSlicer a svou verzi pojmenoval **ColorSlicer**. Z projektů Bambu Studia nebo OrcaSliceru umí načíst barvy i nastavení tisku. Ve verzi 1.04 si pro nastavení z 3MF vytvoří vlastní tiskový profil a rovnou ho vybere. Váš původní profil zůstane beze změny. Přes **Compare presets** si oba profily porovnáte a zkopírujete jen to, co chcete.

**Otevřete 3MF jako nový projekt.** Když ho přidáte do projektu, ve kterém už nějaký model máte, ColorSlicer přiřadí barvy k nejbližším odstínům na vaší tiskárně. Nastavení tisku ale nepřevezme.

[ColorSlicer na GitHubu](https://github.com/PrintsNCode/ColorSlicer)

## PrusaSlicer 3.0 umí vypnout nepoužité hlavy

![V PrusaSliceru jsou u pětihlavé XL zapnuté první tři extrudery a poslední dva vypnuté](/content/images/2026/12/pod-tryskou-52-2026-xl.webp)

*Zdroj obrázku: Prusa Research.*

Když máte na XL pět hlav a na tisk potřebujete jen tři, nemusí se vám při barvení modelu nabízet i zbylé dvě.

V první betě PrusaSliceru 3.0.0 najdete u podložky volbu **Edit extruders**. Poslední dvě hlavy vypnete a v paletě vám zůstanou jen první tři barvy. Platí to pro konkrétní projekt a funguje to i s MMU.

[Změny v PrusaSliceru 3.0.0-beta1](https://github.com/prusa3d/PrusaSlicer/releases/tag/version_3.0.0-beta1)

## Robotická ruka z PLA a TPU zvedne i malinu

Robotickou ruku CRAFT navrhli výzkumníci z UC Irvine a University of Illinois Urbana-Champaign. [Klouby vytiskli z pružného TPU](https://news.uci.edu/2026/12/02/a-more-human-touch/) a články prstů, které nesou zátěž, z pevného PLA.

Ruku pohání **15 motorů**. Ani jeden z nich není v prstech, pohyb na ně přenášejí lanka.

Na stránce projektu najdete kromě ukázky s malinou i soubory pro tisk, seznam součástek a návod na sestavení.

[Projekt CRAFT Hand](https://craft-hand.github.io/)

## Svítidlo ze směsi plastu a starých rohoží tatami

![Rozsvícené svítidlo TABA připomíná svázaná stébla trávy](/content/images/2026/12/pod-tryskou-52-2026-taba.webp)

*Zdroj fotografie: studio HONOKA.*

Japonské studio HONOKA smíchalo materiál z použitých rohoží tatami s biologicky rozložitelným plastem. Už v roce 2023 z téhle směsi představilo v Miláně kolekci nábytku.

Stoličku CHIGUSA designéři poskládali z několika výtisků. Mě ale víc zaujalo svítidlo **TABA**. Ty jednotlivé prameny na fotce vznikly tak, že nechali materiál volně stékat z trysky velké tiskárny. Světlo prochází mezerami mezi prameny a samotný materiál ho rozptyluje.

[TATAMI ReFAB PROJECT od studia HONOKA](https://honoka-lab.jp/)
