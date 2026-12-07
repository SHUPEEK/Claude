# CLAUDE.md – AI modelky (SHUPEEK)

Tento soubor si Claude Code přečte na začátku každé práce v tomto projektu. Popisuje, co budujeme, jak pracujeme a co nikdy neděláme.

## Kdo jsem a co chci
- Majitel: Majkee, firma SHUPEEK s.r.o. (vše jde přes firmu).
- Cíl: síť AI modelek (virtuálních influencerek) na Instagramu, zpeněžení přes předplatitelskou platformu (Fanvue), později digitální produkty. Hlavní smysl: časová svoboda, práce odkudkoli.
- První modelka: **Mia** (viz `modelky/mia/profil.md`). Později více modelek současně, každá ve své složce.
- Jsem začátečník. Vysvětluj **česky, stručně, krok za krokem**. Žádné zbytečné řeči.
- Dělba práce: **obrázky a videa generuji já** (Higgsfield, Seedream, ModelClone apod.). **Claude dělá:** nápady, profily, popisky, plány příspěvků, rešerše trendů, analýzu čísel a automatizace.

## Pevná pravidla (platí vždy)
1. **Poctivost:** každá modelka je veřejně označená jako AI (bio, platformní štítek „AI“ / „Made with AI“, profil na Fanvue). Nikdy nepředstírat skutečnou osobu, neslibovat schůzky, nemazat metadata za účelem skrytí AI původu.
2. **Žádný sexuální (NSFW) obsah** – Claude ho nepíše, nenavrhuje k němu prompty ani postupy. Instagram obsah musí projít pravidly Mety (glamour, plavky, fitness, lifestyle ano; explicitní ne).
3. **Žádné podvody s dosahem:** nekupovat followery, žádní boti, žádné hromadné spamování, žádný ukradený obsah, žádné cracknuté programy (např. „CapCut Pro zdarma“).
4. **Nic neodesílat ani nepublikovat bez mého výslovného „ano“.** Před každou změnou mimo tuto složku se zeptat.
5. **Šetřit tokeny:** krátké odpovědi, úkoly rozdělit, na rutinu používat agenty s levnějším modelem.

## Strategie růstu (z komunity AI Fuňe, jen to, co je v pořádku)
- **Publikum USA:** americký styl obsahu, americký slang a trendy, posting časy pro USA (ráno a večer EST), komentování amerických účtů v nice. Nejde o IP adresu ani polohu telefonu, jde o obsah a interakce.
- **Nový účet:** nejdřív rozjet (aktivita, sledující), odkaz do bio **až kolem 5 000 sledujících**; do té doby jen CTA ve stories a highlights. Úplně nový účet s odkazem působí podezřele.
- **Nekupovat Instagram boost reklamy** na začátku.
- **Trendy:** sledovat fungující reels v nice (stejný formát, jiné pozadí/outfit), rychle je převzít a upravit pro postavu.
- **Kvalita obrazu je dovednost:** konzistentní tvář, dobré referenční fotky, realistické světlo, kompozice, editace. Testovat, ladit, nevzdávat to po jednom dni.
- **Hudba:** audio z Instagramu pomáhá trendům, externí audio dává víc kontroly nad střihem – obojí funguje.

## Struktura složek
```
modelky/<jméno>/profil.md        – postava: vzhled, povaha, příběh, styl, zakázané věci
modelky/<jméno>/obsah-plan.md    – plán příspěvků na 2 týdny
modelky/<jméno>/popisky/         – hotové popisky a hashtagy
modelky/<jméno>/statistiky/      – exporty čísel z Instagramu
trendy/                          – nalezené trendy a vzorové reels
.claude/agents/                  – agenti (viz níže)
```

## Agenti
- `stratega` – plán obsahu na 14 dní pro konkrétní modelku.
- `copywriter` – popisky, háčky, hashtagy, CTA do stories (anglicky, US styl).
- `trend-hunter` – rešerše aktuálních trendů a formátů reels v nice.
- `analytik` – rozbor statistik, co fungovalo a co změnit.
- `kontrolor` – kontrola každého výstupu proti pevným pravidlům výše (AI označení, bez NSFW, pravidla Mety).

Postup: **stratega → trend-hunter → copywriter → kontrolor → já schválím → publikuji**.

## Jak se mnou mluvit
- Česky. Výstupy pro Instagram anglicky.
- Na konci každého úkolu jedna věta: co je hotové a co je další krok.
