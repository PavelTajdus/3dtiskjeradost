---
title: "Pod tryskou 49/2026: magnetický držák se ohne kolem trubky"
description: "Mag Pal se chytí na ocelové zábradlí, Strecs3D mění hustotu výplně podle namáhání a adventní vesnička má 515 tištěných dílů."
pubDate: "2026-11-30T05:15:00+01:00"
heroImage: "/content/images/2026/11/pod-tryskou-49-2026-hero.webp"
tags: ["Newsletter"]
draft: false
---

# Pod tryskou 49/2026: magnetický držák se ohne kolem trubky

Jak přichytíte malé světlo na kulaté ocelové zábradlí? Mag Pal má pružná ramena, takže si každá magnetická patka najde vlastní místo. Dál je tu program, který spočítá hustotu výplně podle namáhání, novinky v Marlinu a OctoPrintu a adventní vesnička z 515 tištěných dílů.

---

## Mag Pal se přizpůsobí ocelové trubce

AlmostAussie navrhl držák na fotopříslušenství s tuhým středem a pružnými rameny. Magnetické patky díky tomu dosednou i na zaoblený povrch. Tělo prototypu kombinuje PETG a TPU. Má lištu typu NATO a podle varianty šroub nebo závitovou vložku se stativovým závitem 1/4″-20.

Jestli potřebujete na chvíli přichytit malé světlo k ocelovému sloupku, stačí držák přiložit. Nemusíte se dostat na druhou stranu sloupku jako u objímky. Mag Pal vyhrál soutěž Printables a Kondor Blue má s autorem dál vyvíjet kovovou verzi.

[Mag Pal od AlmostAussieho](https://www.printables.com/model/1842592-mag-pal-the-missing-magnetic-link-in-your-kit) a [soutěž Printables](https://www.printables.com/contest/522-prototype-to-product-camera-accessories).

---

## Strecs3D zahušťuje výplň v namáhaných místech

U tištěného držáku často nejvíc trpí místo kolem šroubů. Ve Strecs3D zadáte, kde díl drží a jak na něj působí síla. Program spočítá rozložení napětí a podle něj rozdělí model na oblasti s různou hustotou výplně.

![Strecs3D zobrazuje barevné oblasti s různou hustotou výplně](/content/images/2026/11/pod-tryskou-49-2026-strecs.webp)

Výsledek uloží jako 3MF. Ten otevřete třeba v Bambu Studiu, PrusaSliceru nebo Cuře a připravíte tisk v programu, který už používáte.

[Strecs3D](https://strecs3d.xyz/) a [zdroj snímku a licence BSD 3-Clause](https://github.com/tomohiron907/Strecs3D).

---

## OctoPrint 2.0 přesunul připojení tiskárny do zásuvných modulů

Gina Häußge v OctoPrintu 2.0.0 přesunula komunikaci s tiskárnou do samostatných modulů. Sériové připojení zůstává součástí OctoPrintu. Vedle něj vývojáři připravují modul pro Klipper přes Moonraker a další pro místní připojení k tiskárnám Bambu Lab.

![Volba sériového připojení, Klipperu přes Moonraker a místní sítě Bambu Lab v OctoPrintu](/content/images/2026/11/pod-tryskou-49-2026-octoprint.webp)

OctoPrint taky umí zobrazit náhledy uložené v G-codu a v seznamu souborů pracuje s úložištěm tiskárny, pokud ho modul zpřístupní. Před aktualizací starší instalace OctoPrintu si zkontrolujte verzi Pythonu. Nová verze vyžaduje alespoň Python 3.9.

[Oznámení a snímek od Giny Häußge z OctoPrintu](https://octoprint.org/blog/2026/11/16/new-release-2.0.0/).

---

## Marlin 2.1.3 tlumí vibrace i v ose Z

Marlin 2.1.3 rozšiřuje Input Shaping z os X a Y také na osu Z. Přibyla podpora vícemateriálové jednotky Prusa MMU3 a v betě je nový způsob řízení pohybu FT Motion.

Jestli si Marlin kompilujete sami, webový Marlin Firmware Builder umí vzít vaše stávající konfigurační soubory a připravit sestavení i aktualizovanou konfiguraci. Ke stažení jsou i hotová sestavení pro ukázkové konfigurace.

[Marlin 2.1.3 a odkazy na sestavení](https://github.com/MarlinFirmware/Marlin/releases/tag/2.1.3).

---

## Rekadeck ukazuje učební kartičky na e-papíru

Rekadeck má tištěnou krabičku, černobílý displej a čtyři tlačítka. Kartičky bere ze služby Rekalyptus. Ukáže vám kartičku k opakování a tlačítky ohodnotíte, jak dobře jste odpověď znali. Výsledky synchronizuje přes Wi-Fi. Když jste bez připojení, uloží je a pošle později.

![Sestavený Rekadeck se čtyřmi tlačítky na ilustraci z montážního návodu](/content/images/2026/11/pod-tryskou-49-2026-rekadeck.webp)

Autor zveřejnil STL i STEP soubory, seznam součástek a montážní návod. Sklon displeje nebo tvar podstavce si můžete upravit přímo v původních modelech dílů.

[Rekadeck, montážní návod a licence MIT](https://github.com/Rekalyptus/rekadeck).

---

## Adventní vesnička z 515 dílů

Tiskař vystupující jako shdk85 postavil pro dcery dva domky a otáčivý stromek. Každá má vlastní klíč, který otevře jen její dveře. Uvnitř svítí kamínka a z komína vyleze mluvící skřítek.

Dlaždice ulice se k sobě přichytí magnety. Magnety jsou i v ozdobách na špičku stromku, aby čidla poznala, která je zrovna nahoře. Autor napočítal 515 vytištěných dílů. Tisk mu zabral kolem 240 hodin a spotřeboval devět kilo filamentu.

[Adventní vesnička v původním příspěvku autora](https://www.reddit.com/r/3Dprinting/comments/1y7ws5z/240_print_hours_9_kg_of_filament_and_515_parts/).
