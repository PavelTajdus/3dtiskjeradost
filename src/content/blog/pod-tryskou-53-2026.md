---
title: "Pod tryskou 53/2026 aneb jak na Bambu Lab A1 uplést košík"
description: "FilaLoom proplétá přízi mezi vytištěnými sloupky. Kamera v P1S pozná, že se díl převrátil, robotovi Filamech můžete vyměnit brnění a Mainsail si pamatuje, kde jste skončili v konfiguraci. Vyšla i oprava Cury."
pubDate: "2026-12-28T05:15:00+01:00"
heroImage: "/content/images/2026/12/pod-tryskou-53-2026-hero.webp"
tags: ["Newsletter"]
draft: false
---

Když se podíváte na fotku té A1, tak vám na ní asi něco nebude sedět. Cívka je dole na podložce a ještě je na ní namotaná příze. Co s tím?

## FilaLoom proplétá přízi mezi sloupky z plastu

![Bambu Lab A1 s modrou cívkou příze na podložce, pletené košíky a ohebné vzorky](/content/images/2026/12/pod-tryskou-53-2026-filaloom.webp)

*Joram de Haas, Mehmet Ozdemir, Holly McQuillan a Zjenja Doubrovski, TU Delft. [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/), zmenšeno a převedeno do WebP.*

Třeba na ten košík vlevo nahoře si tiskárna vytiskne z filamentu sloupky. Tisková hlava si pak ze stojánku vezme jehlu s přízí, proplete ji mezi sloupky, vrátí ji zpátky a tiskne dál. A takhle pořád dokola.

Co se mi na tom líbí, je, že k tomu nepotřebujete žádnou další elektroniku. Vystačíte si s pohybem tiskárny. Akorát ten stojánek na podložce docela zavazí. Na A1 vám pro kombinaci tisku a tkaní zbude **54 % tiskového objemu**.

Kdybyste si to chtěli postavit, na GitHubu jsou STL, návod na sestavení a skripty pro Grasshopper, ve kterém si připravíte G-code.

[FilaLoom na GitHubu](https://github.com/johaas-ams/FilaLoom)

## Jak kamera pozná, že vám spadl jeden díl z osmi?

![Vlevo záběr z kamery P1S, vpravo zelený obrys figurky a bíle vyznačené podpěry podle G-codu](/content/images/2026/12/pod-tryskou-53-2026-kamera.webp)

*3d-print-monitor, © 2026 kdmukai, [licence MIT](https://github.com/kdmukAI-bot/3d-print-monitor/blob/HEAD/LICENSE).*

Pusťte si první ukázku na GitHubu. Tiskne se osm dílů, jeden tenký kolík se převrátí a přilepí se na vedlejší kužel. Za osm vteřin už je na záznamu červeně označené místo, kde měl kolík stát.

Program si z G-codu zjistí, co už má být vytištěné, a porovná to se snímkem z kamery v Bambu Lab P1S. Co mu zrovna zakrývá tisková hlava, to vynechá. Na tohle ani nepotřebuje umělou inteligenci.

Na kalibraci a pozastavení tisku potřebujete na P1S zapnout Developer Mode. Ten je dostupný jen v režimu LAN Only, takže přijdete o připojení ke cloudu Bambu Lab i k aplikaci Bambu Handy.

Kameru si napřed musíte zkalibrovat pomocí zkušebního výtisku. Pak vám program může při problému poslat fotku na Telegram a tisk pozastavit.

[3d-print-monitor na GitHubu](https://github.com/kdmukAI-bot/3d-print-monitor)

## Robotovi Filamech můžete vyměnit brnění

![Bílý kloubový robot Filamech FM-01 s klíčem na pravé ruce a nákresem jednotlivých dílů](/content/images/2026/12/pod-tryskou-53-2026-filamech.webp)

*Danilo Campos, Filamech FM-01 Maintenance. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), převedeno do WebP.*

Na tohohle opraváře si vytisknete 33 dílů. Podpěry už jsou součástí modelu, takže je ve sliceru zapínat nemusíte. Po tisku je odlomíte. Jednotlivé díly do sebe nacvaknete nebo je po zasunutí pootočíte. Lepidlo nepotřebujete.

S brněním má robot na výšku zhruba 14,5 cm. A jestli si chcete navrhnout vlastního, tak ta nejotravnější část práce, aby se vám všechny klouby hýbaly a zároveň to drželo pohromadě, už je hotová. Kostru necháte a vymodelujete si jenom vlastní brnění.

[Filamech od Danila Campose](https://github.com/daniloc/filamech)

## Mainsail si pamatuje, kde jste skončili v printer.cfg

Upravíte si něco na konci dlouhého konfiguráku, zavřete ho a vzápětí zjistíte, že tam potřebujete ještě něco dopsat. Kde to bylo?

Mainsail 2.20.0 vás při dalším otevření souboru ve stejné relaci vrátí na původní místo. Pamatuje si i označený text, a to pro každou tiskárnu a každý soubor zvlášť.

[Co přibylo v Mainsailu 2.20.0](https://github.com/mainsail-crew/mainsail/releases/tag/v2.20.0)

## Jestli používáte Curu, aktualizujte ji aspoň na 5.14.1

Stahujete si k modelům i celé projekty ve formátu 3MF? V Cuře až do verze 5.14.0 včetně stačilo otevřít upravený projekt a na počítači se vám mohl spustit cizí kód.

UltiMaker to opravil ve verzi **5.14.1**. A jestli vás štve, že vám Cura radí, ať zapnete podpěry, tak tuhle kontrolu už můžete vypnout.

[UltiMaker Cura 5.14.1](https://github.com/Ultimaker/Cura/releases/tag/5.14.1)
