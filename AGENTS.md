# 3Dtiskjeradost.cz

Webový magazín v Astru na Cloudflare. Místně `npm run dev`, sestavení `npm run build`, nasazení `npm run deploy`. `README.md` je jen šablona Astra. Články připravuje skill Merkuru `clanky-3dtisk`.

## Kolik kontrol

Kolik se změna zkouší, reviduje a testuje, určuje jen skill PTstack (Pavel, 30. 12. 2026) a má přednost před jiným zněním v tomto repozitáři. V Merkuru je to skill `code-review`, stejný text je v `SKILL.md` v https://github.com/PavelTajdus/PTstack. Tento soubor k němu přidává jen fakta o projektu. Bez přístupu k němu platí:

- Vzhled, text a design: jedna rozumná verze, jeden pohled na změněné místo v běžící aplikaci, bez revize a nového testu, hotovo.
- Možná nevratná škoda (ztráta nebo přepsání dat, únik hesel, cizí přístup, špatné peníze, zpráva cizím lidem, nedostupný server): jedna revize agentem, který kód nepsal, potom nejvýš dvě kontroly oprav.
- Cokoli jiného v aplikaci, kterou lidé používají: jedna revize, jedna dávka oprav, konec. Nový web, hra, prototyp nebo interní nástroj: bez revize.
- Revize hledá jen nevratnou škodu a chyby, na které narazí běžný člověk při běžném používání, vždy s kroky, které je vyvolají. Styl, chybějící testy a souhra náhod nejsou nález.
- Nový test jen proti nevratné škodě nebo chybě, která už došla k uživateli. Test nikdy neoslabuj, aby prošel.
- Popis commitu má pár řádků: co, proč a jak se to vyzkoušelo.
- Nevratné je tu: adresy vydaných článků, vydané články a jejich obrázky.
