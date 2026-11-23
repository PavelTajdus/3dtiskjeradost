---
title: "Pod tryskou 48/2026: PancakeSlicer vede trysku po křivce"
description: "PancakeSlicer tiskne zakřivené vrstvy, Quadro má čtyři hlavy na jedné ose a Polymaker míchá PETG s TPU. K tomu kreslení na A1 Mini a tištěné pomůcky z Alberty."
pubDate: "2026-11-23T05:15:00+01:00"
heroImage: "/content/images/2026/11/pod-tryskou-48-2026-hero.webp"
tags: ["Newsletter"]
draft: false
---

# Pod tryskou 48/2026: PancakeSlicer vede trysku po křivce

Když tisknete zaoblený kryt po rovných vrstvách, nahoře se objeví schody. PancakeSlicer nechá poslední vrstvy kopírovat povrch krytu. Na Formnextu mezitím Co Print ukázal čtyři tiskové hlavy na jedné ose a Polymaker přivezl směs PETG a TPU. A jestli máte A1 Mini, můžete ji nechat kreslit na papír.

---

## PancakeSlicer tiskne zakřivené horní vrstvy

Když tryska při tisku vrstvy jede po X a Y, může zároveň stoupat nebo klesat po Z. PancakeSlicer využívá tenhle pohyb, aby čára filamentu sledovala tvar povrchu. Třeba u vypouklé plochy vytiskne spodek normálně po rovinách a zakřiví až horní vrstvy. Právě na té vypouklé ploše pak ubude viditelných schodů.

![Schéma čtyř způsobů, jak PancakeSlicer skládá zakřivené a šikmé vrstvy](/content/images/2026/11/pod-tryskou-48-2026-pancake.webp)

*Schéma z dokumentace projektu PancakeSlicer, zmenšeno a převedeno do WebP.*

Zimeng Xiong postavil slicer na jádru OrcaSliceru. V prohlížeči si můžete prohlédnout čtyři způsoby skládání vrstev. Slicer si můžete spustit i na vlastním serveru. V neděli vyšla verze 0.5.5.

Kolik zakřivení si můžete dovolit, určuje i tvar tiskové hlavy. Druhá tryska na Bambu H2D omezuje prostor pro průjezd. U Prusy MINI podobně překáží sonda blízko špičky trysky. PancakeSlicer u podporovaných tiskáren porovnává dráhu s modelem hlavy. Před prvním pokusem si projděte náhled dráhy a tisk sledujte.

[PancakeSlicer na GitHubu](https://github.com/ZimengXiong/PancakeSlicer)

---

## Quadro má čtyři tiskové hlavy na jedné ose

Na Formnextu Co Print předváděl Quadro, tiskárnu s prostorem 300 × 300 × 300 mm. Na jedné kolejnici osy X má čtyři samostatně poháněné hlavy. Při změně barvy první hlava odjede do parkovací pozice a další už jede nad výtisk. Co Print uvádí, že samotné přepnutí zvládne zhruba za sekundu.

![Tiskárna Quadro se čtyřmi hlavami na jedné kolejnici a barevným výtiskem na podložce](/content/images/2026/11/pod-tryskou-48-2026-quadro.webp)

*Produktový snímek Co Print.*

Každá hlava má svůj filament, takže při střídání barev nemusíte z trysky vytlačovat zbytky předchozí barvy. V parkovací pozici dok zakryje špičku trysky, aby z ní nevytekl filament. Malá věž může pořád přijít ke slovu kvůli rozběhu toku. U vhodných modelů se dá stejný krok schovat do výplně.

Kampaň na Kickstarteru odstartovala 12. listopadu. Nejlevnější nabídka při startu byla 649 dolarů za tiskárnu. Na Quadru mě nejvíc zajímá, jak dlouho potrvá tisk drobného dvoubarevného písma, kde se hlavy střídají pořád dokola.

[Co Print Quadro](https://coprint3d.com/pages/quadro)

---

## Polymaker smíchal PETG a TPU

Polymaker na Formnextu ukázal G-Flex PETG. Je to směs PETG a TPU pro díly, které mají držet tvar a při ohnutí trošku pružit. Dává mi to smysl třeba u západky, která se musí při každém otevření prohnout, nebo u krytu, který občas spadne na zem.

Polymaker pro začátek uvádí trysku na 230 až 240 °C a PEI podložku na 70 °C. Má vlastní profily a uvádí kompatibilitu třeba s AMS, AMS 2 Pro a Creality CFS. Jako podpěry doporučuje stejný materiál nebo PLA.

Výrobce zkoušel rázovou houževnatost metodou Charpy bez vrubu. Zkušební vzorky se při těchto zkouškách nezlomily v orientaci XY ani Z. U západky bych si k tomu vytiskl malý vzorek a vyzkoušel ohyb přímo v tloušťce, kterou má mít hotový díl.

[G-Flex PETG od Polymakeru](https://polymaker.com/g-flex/)

---

## A1 Mini může kreslit podle SVG

Hansolox80 napsal A1 Mini Pen Plotter. Do programu načtete vektorový obrázek v SVG a dostanete G-code pro kreslení perem na Bambu Lab A1 Mini. Program umí plochy vyšrafovat a v náhledu ukáže i přejezdy, při kterých se pero zvedne z papíru.

![Simulace pohybu pera při kreslení kružnic v programu A1 Mini Pen Plotter](/content/images/2026/11/pod-tryskou-48-2026-plotter.webp)

*Snímek od A1 Mini Pen Plotter Engineering, © 2026. [Licence MIT](https://github.com/Hansolox80/a1-mini-pen-plotter/blob/main/LICENSE). Snímek je zmenšený a převedený do WebP.*

Tiskárna kreslí bez nahřívání trysky a podložky. Potřebujete držák pera a nastavit výšku, při které se hrot právě dotkne papíru. V náhledu si můžete projít celou kresbu ještě před exportem.

[A1 Mini Pen Plotter na GitHubu](https://github.com/Hansolox80/a1-mini-pen-plotter)

---

## Delší páčka ke kohoutku a držák na vozík

Studenti z University of Alberta v klubu Layer by Layer navrhují pomůcky podle toho, s čím lidé potřebují pomoct v každodenním životě. Jedním z projektů je prodloužení páčky ke kohoutku. Člověk na vozíku na ni dosáhne z místa, odkud se původní páčka ovládala těžko.

Klub dělal i držák na telefon a hrnek na vozík. Nástavec na kulatou dveřní kliku přidá páku, takže dveře otevřete i bez pevného sevření hlavice. Pomůcky klub rozdává zdarma.

[Layer by Layer o svých pomůckách](https://www.fieldlaw.com/idea/bridging-everyday-accessibility-gaps-through-personalized-assistive-devices)
