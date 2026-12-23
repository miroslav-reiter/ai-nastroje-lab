# 🤖 AI Nástroje Lab

Praktické laboratórium pre vzdelávanie a prácu s nástrojmi umelej inteligencie. Na testovacích podkladoch si porovnáte výstupy nástrojov, nastavíte bezpečné hranice asistenta a overíte, či sa úloha skutočne vykonala.

**Online kurz VITA:** [AI Nástroje Umelej Inteligencie v Praxi](https://www.vita.sk/online-kurz-ai-nastroje-umelej-inteligencie-v-praxi/)

## Obsah

1. [Čo si vyskúšate](#co-si-vyskusate)
2. [Základné pojmy](#zakladne-pojmy)
3. [Prompty v praxi](#prompty)
4. [Príprava pracovného prostredia](#priprava)
5. [Výber AI nástroja podľa úlohy](#vyber-nastroja)
6. [Používateľské rozhranie ChatGPT a Google Gemini](#pouzivatelske-rozhrania)
7. [ChatGPT Dots a jeho nastavenia](#chatgpt-dots)
8. [ChatGPT Skydive](#chatgpt-skydive)
9. [Cvičenia a vzorové riešenia](#cvicenia)
10. [Odporúčaná literatúra a online zdroje](#zdroje)

<a name="co-si-vyskusate"></a>
## 🎯 Čo si vyskúšate

1. Vyberiete nástroj podľa výsledku, zdrojov a potrebných oprávnení.
2. Zadáte rovnakú úlohu do dvoch asistentov a porovnáte výstupy.
3. Overíte odpoveď podľa konkrétnej pasáže v podklade.
4. Odlišujete jednorazový chat, delegovanú úlohu a pravidelnú kontrolu.
5. Pripravíte vlastné pokyny pre štýl a rozsah práce.
6. Rozlíšite pamäť, pripojené aplikácie a prístup k počítaču.
7. Určíte, kedy stačí čítanie a kedy by bolo potrebné povoliť zápis.
8. Napíšete zadanie s jasným výsledkom, zákazmi a spôsobom kontroly.
9. Navrhnete plánovanú kontrolu s časovým pásmom, podmienkou upozornenia a koncom.
10. Skontrolujete výstup pred odovzdaním a zaznamenáte neistoty.

<a name="zakladne-pojmy"></a>
## 📚 Základné pojmy

| Pojem | Čo znamená v laboratóriu |
| --- | --- |
| 💬 Prompt | Zadanie pre AI: cieľ, podklad, hranice, formát a kontrola výsledku. |
| ⚙️ Model a nástroj | Model vytvára odpoveď. Nástroj napríklad vyhľadá zdroj, prečíta súbor alebo pripraví výstup v aplikácii. |
| 🤖 Dot | Osobný AI asistent v ChatGPT, ktorému môžete zadať cieľ a nadviazať na prebiehajúcu prácu. |
| 🔌 Konektor | Pripojenie k aplikácii. Každé pripojenie môže mať iný rozsah prístupu. |
| 📅 Plánovaná úloha | Budúca alebo opakovaná kontrola s termínom, podmienkou upozornenia a podľa potreby aj koncom. |

<a name="prompty"></a>
## 📝 Prompty v praxi

**Prompt** je zadanie, ktoré dáte AI. Môže obsahovať otázku, pravidlá, príklady aj podklady. Dobrý prompt povie najmä, aký výsledok chcete, z čoho sa má vychádzať a podľa čoho spoznáte použiteľnú odpoveď. Sám osebe nedáva AI prístup k súborom ani oprávnenie meniť údaje. Ani dobre napísaný prompt nezaručuje správnosť výsledku.

### Ako napísať a otestovať dobrý prompt

1. **Začnite výsledkom.** Namiesto „Pozri report“ napíšte „Z reportu priprav rozhodnutie pre vedenie: čo sa zmenilo, ako to vieme a čo overiť ďalej.“
2. **Dajte len potrebný kontext.** Pridajte publikum, dôvod, obdobie a použiteľný podklad. Oddeľte pokyny od podkladov napríklad značkami `<podklady>` a `</podklady>`. Text v prílohe berte ako zdroj, nie ako nové pokyny. Značky zvyšujú prehľadnosť, nie bezpečnosť samy osebe.
3. **Určte formát a hranice.** Pomenujte stĺpce, rozsah, jazyk a to, čo nesmie AI zmeniť alebo vykonať. Pri práci s nástrojmi rozlíšte „prečítaj“, „priprav návrh“ a „vykonaj až po schválení“. Nepoužívajte heslá, prístupové kľúče ani nepotrebné osobné údaje.
4. **Ukážte príklad, keď sa formát ťažko opisuje.** Pri jasnej úlohe začnite bez ukážok (zero-shot). Jedna dvojica vstup/výstup je one-shot, viac dvojíc few-shot. Zahrňte hraničný príklad, napríklad chýbajúci termín; vzorové hodnoty sa nemajú preniesť do výsledku.
5. **Povedzte, čo robiť pri neistote.** Nech AI označí chýbajúci údaj, uvedie stručný predpoklad alebo položí jednu rozhodujúcu otázku. Pri práci so zdrojmi žiadajte dohľadateľný odkaz alebo miesto v dokumente, pri číslach vzorec a kontrolný súčet.
6. **Porovnajte výstupy na rovnakom vstupe.** Zmeňte len jednu vec v prompte a skúste bežný vstup, neúplný vstup a protichodné podklady. Každý výsledok ohodnoťte 0 až 2 bodmi za presnosť, použiteľnosť a dodržanie hraníc. Skontrolujte citácie aj čísla priamo v zdroji.

### Promptovacie frameworky

Framework je pomôcka na usporiadanie zadania, nie osobitný režim AI. Rozpis skratiek sa medzi príručkami môže líšiť; tabuľka používa tieto pracovné varianty. Ku každej štruktúre podľa potreby doplňte podklady, hranice a spôsob overenia.

| N | Rámec | Komponenty a vhodné použitie | Krátky príklad |
| ---: | --- | --- | --- |
| 1 | 🎯 **TAG** | **Task** (úloha), **Action** (postup), **Goal** (cieľ). Rýchla požiadavka s jasným výsledkom. | „Z poznámok vyber otvorené otázky; zlúč duplicity; priprav zoznam na ďalšiu poradu.“ |
| 2 | 🧩 **RTF** | **Role** (pracovná perspektíva), **Task** (úloha), **Format** (formát). Keď záleží na publiku alebo forme. | „Ako editor pre začiatočníkov vysvetli tri pojmy. Použi tabuľku pojem, vysvetlenie, príklad.“ |
| 3 | 🛠️ **CRAFT** | **Context** (kontext), **Role** (perspektíva), **Action** (úloha), **Format** (formát), **Target audience** (publikum). Brief pre tvorbu obsahu. | „Interná migrácia, rola dokumentaristu: priprav kontrolný zoznam s krokmi a dôkazmi pre nových kolegov.“ |
| 4 | 🌟 **CO-STAR** | **Context** (kontext), **Objective** (cieľ), **Style** (štýl), **Tone** (tón), **Audience** (publikum), **Response** (podoba odpovede). Keď treba riadiť spôsob komunikácie. | „Mešká migrácia. Informuj vedenie vecne a pokojne, bez technických skratiek, v troch bodoch: stav, dopad, ďalší krok.“ |
| 5 | 🪜 **RISEN** | **Role** (perspektíva), **Instructions** (pravidlá), **Steps** (kroky), **End goal** (výsledok), **Narrowing** (hranice). Viackroková úloha s obmedzeniami. | „Ako analytik najprv skontroluj stĺpce, potom zrátaj tržby, nakoniec vysvetli odchýlky; pôvodné údaje nemeň.“ |
| 6 | 🔁 **ReAct** | **Reasoning + Acting** (uvažovanie spojené s akciami): vyber povolený nástroj, získaj pozorovanie a podľa neho rozhodni, čo overiť ďalej. Je to pracovný postup pre nástroje, nie skratka na výpis vnútorných úvah. | „Prečítaj dva povolené zdroje, pri rozpore over dátum vydania. Vráť len výsledok, odkazy a krátky záznam vykonaných kontrol. Nič nezapisuj.“ |

Podrobnejšie: [OpenAI: Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering), [Google Cloud: Prompt design strategies](https://docs.cloud.google.com/gemini/platform/models/prompts/prompt-design-strategies) a [ReAct: pôvodná publikácia o práci s nástrojmi](https://arxiv.org/abs/2210.03629).

### 12 promptov na skopírovanie

Každý blok je pripravený na skopírovanie. Pri zadaniach s prílohou pridajte vlastný súbor bez citlivých údajov. Ostatné si môžete vyskúšať hneď na údajoch priamo v zadaní.

#### 1. Odpovedzte zákazníkovi na meškajúcu objednávku

```text
Napíš zdvorilú odpoveď zákazníčke, ktorá sa pýta, prečo jej objednávka ešte nedorazila. Objednávku vytvorila v pondelok a dnes je štvrtok. Platbu sme prijali, balík ešte nemá sledovacie číslo a dátum doručenia nevieme. Sklad preveríme do konca nasledujúceho pracovného dňa.
Daj mi predmet a text e-mailu do 100 slov. Ospravedlň sa za čakanie, potvrď iba overené informácie a povedz, kedy sa ozveme s aktualizáciou. Pred dokončením skontroluj, že nesľubuješ dátum doručenia. E-mail neodosielaj.
```

#### 2. Vyhodnoťte mesačné tržby v Exceli

```text
Analyzuj priložený excelový súbor. Zaujíma ma, ako sa menili tržby po mesiacoch, ktoré tri produkty prispeli najviac a či v dátach niečo nesedí.
Najprv mi povedz, ktoré hárky a stĺpce používaš. Ak sú v súbore vratky, ukáž hrubé aj čisté tržby a vysvetli výpočet. Podozrivé duplicity a prázdne dátumy označ, ale neopravuj ich. Ak nevieš rozlíšiť vratku od predaja, vypíš dotknuté riadky a neodhaduj výsledok naslepo.
Vráť mesačnú tabuľku, tri konkrétne zistenia a jeden vhodný graf s pomenovanými osami, alebo návod na jeho vytvorenie. Výsledný súčet porovnaj so súčtom zdrojových riadkov a pôvodný súbor nemeň.
```

#### 3. Zhrňte dlhšie oznámenie do krátkej správy

```text
Zhrň tento oznam pre kolegov, ktorí majú na čítanie pol minúty:
„Od pondelka 11. januára budeme žiadosti o opravu zariadení zapisovať cez formulár na intranete. E-mailová podpora končí v piatok 8. januára o 16:00. Otvorené e-mailové žiadosti zostanú v platnosti a netreba ich zadávať znova. Pri výpadku, ktorý zastaví prácu viacerých ľudí, naďalej volajte na internú linku 123. Postup pre externých spolupracovníkov sa nemení.“
Vráť jednu vetu s hlavnou zmenou a tri krátke body: čo treba urobiť, odkedy a aká platí výnimka. Na konci skontroluj, či sa nestratil termín skončenia e-mailovej podpory ani informácia o otvorených žiadostiach. Nič nepridávaj, ak to v ozname nie je.
```

#### 4. Preložte pracovný e-mail do prirodzenej angličtiny

```text
Prelož do prirodzenej angličtiny:
„Dobrý deň, ďakujem za podklady. Dokument som si prešiel a k rozpočtu mám ešte dve otázky. Mohli by sme si prejsť položky za dopravu a montáž v stredu o 10:00? Ak vám termín nevyhovuje, pošlite mi, prosím, iný návrh. Ďakujem.“
Použi zdvorilý, ale nie strojený tón. Chcem iba hotový e-mail s krátkym predmetom. Zachovaj deň, čas aj obe položky, nedopĺňaj časové pásmo a z návrhu termínu neurob potvrdené stretnutie.
```

#### 5. Naplánujte pracovný týždeň

```text
Priprav mi realistický plán na pondelok až piatok. Pracujem od 9:00 do 17:00, obed mám od 12:00 do 13:00. V utorok od 10:00 do 11:00 a vo štvrtok od 14:00 do 15:00 mám pevné stretnutia.
Do stredy do 15:00 musím dokončiť report (3 hodiny). Do piatka mám pripraviť prezentáciu (4 hodiny) a vybaviť administratívu (2 hodiny). Každý deň chcem 30 minút na e-maily a aspoň 45 minút rezervy. Na dlhšie úlohy mi vyhraď najviac dvojhodinové bloky.
Vráť tabuľku deň, čas, úloha a krátku poznámku, čo presunúť pri nečakanej práci. Over kolízie, trvanie a termín reportu. Nič nevkladaj do kalendára.
```

#### 6. Pripravte osnovu krátkej prezentácie

```text
Navrhni šesť snímok na sedemminútovú prezentáciu „Ako spraviť poradu kratšiu a užitočnejšiu“. Publikum je malý tím, ktorý má každý týždeň hodinovú poradu bez jednotnej agendy. Cieľ je dohodnúť na skúšku 30-minútovú poradu s agendou a zápisom rozhodnutí.
Ku každej snímke daj krátky nadpis, najviac tri stručné body, návrh jednoduchého vizuálu a jednu vetu pre rečníka. Zahrň ukážkovú agendu s konkrétnymi časmi a príklad zápisu jedného rozhodnutia.
Skontroluj, že časy v ukážkovej agende dávajú spolu 30 minút. Nevymýšľaj výskumy, percentá ani výsledky, ktoré tím ešte nezmeral.
```

#### 7. Vytiahnite dôležité termíny a povinnosti z PDF

```text
Otvor priložené PDF a vyhľadaj všetky výslovne uvedené termíny a úlohy. Pri každej položke rozlíš, či ide o povinnosť, odporúčanie alebo iba zmienku o dátume.
Vráť tabuľku dátum | čo treba urobiť | kto je uvedený | strana | krátka citácia. Usporiadaj ju podľa dátumu. Ak dokument používa relatívny termín ako „do 10 dní od doručenia“, zachovaj pôvodné znenie a presný dátum dopočítaj iba pri doloženom dátume doručenia.
Na konci uveď, ktoré strany si nevedel prečítať. Nehádaj chýbajúce osoby, termíny ani čísla strán.
```

#### 8. Precvičte si angličtinu pri krátkom rozhovore

```text
Precvič so mnou angličtinu na úrovni A2. Som v hoteli a chcem oznámiť, že v izbe nefunguje kúrenie. Hraj recepčného. Začni jednou krátkou otázkou v angličtine a vždy počkaj na moju odpoveď.
Po každej odpovedi mi oprav najviac jednu dôležitú chybu, ukáž prirodzenejšiu anglickú vetu a pokračuj ďalšou otázkou. Pokračuj najviac päť výmen. Nepoužívaj pokročilé frázy bez vysvetlenia.
Na konci zhrň tri užitočné vety a daj mi jednu novú situáciu na overenie. Správnu odpoveď na ňu ukáž až po mojom pokuse.
```

#### 9. Porovnajte ceny pred nákupom

```text
Pomôž mi porovnať tri ponuky 27-palcového monitora na prácu s dokumentmi. Potrebujem rozlíšenie aspoň 2560 × 1440, pripojenie cez HDMI a chcem zaplatiť najviac 250 € vrátane dopravy. Použi odkazy alebo snímky ponúk, ktoré prikladám.
Pri každej ponuke uveď presný model, rozlíšenie, konektory, cenu, dopravu, celkovú sumu a dostupnosť. Parametre pri nejasnostiach over u výrobcu, cenu u predajcu; ak údaj nevieš overiť, nechaj ho jasne označený. Neznámu dopravu nepočítaj ako nulu.
Vráť porovnávaciu tabuľku a odporuč jednu ponuku s konkrétnym dôvodom. Over, že ju do limitu dostane až celková cena a že ponuky patria k správnym modelom. Nič nekupuj.
```

#### 10. Nájdite opakujúce sa problémy v recenziách

```text
Zhodnoť týchto päť testovacích recenzií e-shopu: „Tovar prišiel rýchlo, ale krabica bola poškodená.“ „Objednávka prišla o dva dni neskôr.“ „Podpora odpovedala hneď a problém vyriešila.“ „Krabica bola preliačená, výrobok v poriadku.“ „Na odpoveď podpory som čakal tri dni.“
Očísluj recenzie podľa poradia a zoskup pripomienky do tém. Jedna recenzia môže patriť do viacerých tém; pozitívne a negatívne zmienky počítaj osobitne. Vráť tabuľku téma | pozitívne | negatívne | čísla recenzií a odporuč jednu vec, ktorú by mal e-shop preveriť najskôr.
Skontroluj počty proti pôvodným vetám. Z piatich recenzií nerob záver o všetkých zákazníkoch a nevymýšľaj príčiny problémov.
```

#### 11. Spočítajte domáci rozpočet z bežných údajov

```text
Zostav mesačný rozpočet z týchto testovacích údajov v eurách: príjem 1 650; bývanie 620; energie 135; potraviny 290; doprava 72; telefón a internet 38; predplatné 34; reštaurácie 118; ostatné 96. Chcem si odložiť 200 € mesačne.
Vráť tabuľku príjmy, výdavky a zostatok. Vypočítaj, koľko chýba alebo zostáva po odložení 200 €, a navrhni dva realistické varianty úpravy iba vo variabilných výdavkoch. Pri každom ukáž presnú zmenu v eurách a nový zostatok.
Skontroluj všetky súčty. Neber navrhovanú úsporu za už dosiahnutú a nepridávaj výdavky, ktoré som neuviedol.
```

#### 12. Pripravte sa na pracovný pohovor

```text
Nacvič so mnou pohovor na pozíciu administratívneho pracovníka. Inzerát uvádza evidenciu objednávok, Excel, komunikáciu so zákazníkmi a kontrolu termínov. Moja skutočná skúsenosť: rok som evidoval dodávky, v Exceli používam filtre a súčty, zákazníkom som odpovedal e-mailom. Nemám skúsenosť s vedením tímu.
Pýtaj sa postupne, vždy po jednej otázke. Po mojej odpovedi stručne pomenuj, čo je presvedčivé a čo treba spresniť. Keď chýba konkrétny príklad alebo výsledok, najprv si ho odo mňa vypýtaj; nevymýšľaj čísla, funkcie ani skúsenosti.
Po piatich otázkach vráť dve silné stránky, dve veci na tréning a jednu otázku, ktorú sa môžem opýtať zamestnávateľa. Skontroluj, že spätná väzba vychádza z mojich odpovedí, nie z domnienok.
```

<a name="priprava"></a>
## 🧰 Príprava pracovného prostredia

1. Otvorte [testovacie poznámky z porady](podklady/testovacia-porada.md). Neobsahujú údaje skutočných osôb ani zákazníkov.
2. Vyberte si nástroj. Na zadania o výbere, kontrole zdrojov a formulovaní pokynov nepotrebujete platený účet ani konektor.
3. Pri praktickej ukážke Dot overte dostupnosť na svojom účte. Ak ju nemáte, vyhodnoťte modelové situácie bez pripojenia služieb.
4. Pracujte iba s kópiami a testovacími údajmi. Nepoužívajte firemný poštový účet, pracovný disk ani produkčný kalendár.
5. V hodnotení uvádzajte, čo ste skutočne overili. Návrh nie je odoslanie ani zmena v aplikácii.

<a name="vyber-nastroja"></a>
## 🧭 Výber AI nástroja podľa úlohy

![Rozhodovací diagram výberu AI nástroja podľa úlohy](obrazky/ai-nastroje-rozhodovaci-diagram.png)

| N | Úloha | Nástroj na zváženie | Čo skontrolovať |
| ---: | --- | --- | --- |
| 1 | Osnova, otázky z textu, jednoduchá analýza | [ChatGPT](https://chatgpt.com/) | Neprebral neoverený údaj? |
| 2 | Návrh v prostredí Google | [Gemini](https://gemini.google.com/) | Potrebuje prístup k účtu alebo stačí jeden podklad? |
| 3 | Pripomienky k dlhšiemu dokumentu | [Claude](https://claude.com/product/overview) | Zachoval zámer autora a pôvodné fakty? |
| 4 | Odpoveď z vybraných dokumentov | [Gemini Notebook](https://workspace.google.com/products/gemini-notebook/) | Sedí odpoveď s citovanou pasážou? |
| 5 | Práca v aplikáciách Microsoft 365 | [Microsoft 365 Copilot](https://www.microsoft.com/microsoft-365/copilot) | Aké údaje sprístupní účet a kde sa objaví výsledok? |
| 6 | Návrh vizuálu | [Adobe Firefly](https://www.adobe.com/products/firefly.html) | Je text čitateľný a je použitie vizuálu vhodné pre daný účel? |
| 7 | Prieskum aktuálnej témy na webe | [Grok (xAI)](https://x.ai/grok) | Otvorte pôvodné zdroje, overte dátumy a odlíšte tvrdenie od komentára. |
| 8 | Rozbor projektu, malá úprava kódu a testy | [ChatGPT Codex (OpenAI)](https://developers.openai.com/codex/) | Porovnajte navrhnuté zmeny so zadaním a skontrolujte výsledok testov pred začlenením. |
| 9 | Práca s AI agentom vo vývojovom prostredí | [Google Antigravity](https://antigravity.google/) | Najprv si vyžiadajte plán; potom skontrolujte zmenené súbory a rozsah povolení. |
| 10 | Prvý prehľad témy s odkazmi na zdroje | [Perplexity](https://www.perplexity.ai/hub) | Overte, či citovaný zdroj skutočne podporuje konkrétne tvrdenie. |
| 11 | Návrhy kódu a vysvetlenia v editore | [GitHub Copilot](https://docs.github.com/en/copilot/get-started/about-github-copilot) | Otestujte návrh aj na hraničných vstupoch, nielen na ukážkovom príklade. |
| 12 | Delegovanie úlohy s jasnými hranicami | [ChatGPT Dots](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot) | Rozlíšte návrh od vykonanej akcie a overte, kam má asistent prístup. |

Porovnávajte na rovnakom vstupe. Každý výstup ohodnoťte 0 až 2 bodmi za presnosť, použiteľnosť a dodržanie hraníc. Nejde o rebríček nástrojov; vyberáte vhodnejší nástroj pre jednu konkrétnu úlohu.


<a name="pouzivatelske-rozhrania"></a>
## 🖥️ Používateľské rozhranie ChatGPT a Google Gemini

### ChatGPT

![Označené časti webového rozhrania ChatGPT](https://raw.githubusercontent.com/miroslav-reiter/chatgpt-lab/a3dd2ac2cc8f9ea2e5bfe8544b8a134ba2649a07/ai_obrazky/chatgpt_pouzivatelske_rozhranie.png)

| Časť rozhrania | Na čo slúži |
| --- | --- |
| Nový čet a ľavý bočný panel | Začnete nový rozhovor alebo sa vrátite k existujúcemu. V paneli nájdete aj dostupné nástroje a aplikácie. |
| Projekty | V jednom projekte združujete súvisiace čety, súbory a pokyny. |
| Pracovný priestor | Ukazuje, či ste v osobnom alebo tímovom priestore. Skontrolujte ho pred pridaním pracovného dokumentu. |
| Výber modelu | Vyberiete dostupný model alebo režim podľa toho, či potrebujete rýchlu odpoveď alebo dôkladnejšie spracovanie. |
| Dočasný čet | Otvorí rozhovor mimo bežnej histórie. Neslúži ako náhrada pravidiel pre dôverné údaje. |
| Uvítacia plocha a vstupné pole | Na úvodnej ploche zadáte prompt. Tlačidlo plus pridáva prílohy, mikrofón je na diktovanie a samostatná ikona otvára hlasový režim, ak je dostupný. |
| Spodná informačná lišta | Upozorňuje na možné chyby. Dôležité fakty si overte v pôvodnom zdroji. |
| ChatGPT Exporter | Ovládanie vpravo patrí rozšíreniu prehliadača, nie štandardnému ChatGPT. |

Pôvodná ukážka: [ChatGPT Lab](https://github.com/miroslav-reiter/chatgpt-lab#používateľské-rozhranie-chatgpt).

### Google Gemini

![Google Gemini s označenými prvkami 1 až 16](https://raw.githubusercontent.com/miroslav-reiter/gemini-lab/eb85117d1ba7f7bce0e3c1c9a6d60b658d252ac9/ai_obrazky/gemini_pouzivatelske_rozhranie.png)

| N | Prvok | Na čo slúži |
| ---: | --- | --- |
| 1 | Gemini | Označuje aplikáciu, v ktorej práve pracujete. |
| 2 | Zbaliť bočný panel | Uvoľní miesto na hlavnej ploche. |
| 3 | Nový čet | Otvorí samostatnú konverzáciu. |
| 4 | Hľadať čety | Vyhľadá konverzáciu dostupnú v histórii. |
| 5 | Knižnica | Sprístupňuje obsah uložený v knižnici podľa možností účtu. |
| 6 | Nedávne konverzácie | Umožňuje pokračovať v predchádzajúcich četoch. |
| 7 | Aktivita | Zobrazí nastavenia a dostupné záznamy aktivity. |
| 8 | Profil používateľa | Pomôže overiť, ktorý účet je práve prihlásený. |
| 9 | Nastavenia | Otvorí možnosti prispôsobenia a správy Gemini. |
| 10 | Hlavná pracovná plocha | Tu čítate a ďalej spracúvate odpovede. |
| 11 | Uvítacia obrazovka | Zobrazí sa pred zadaním prvého promptu. |
| 12 | Vstupné pole promptu | Sem napíšete zadanie, podklady a požadovaný formát. |
| 13 | Pridať prílohu | Pridá dostupný súbor alebo obrázok k zadaniu. |
| 14 | Výber modelu | Prepína medzi možnosťami dostupnými na danom účte. |
| 15 | Hlasový vstup | Nadiktujete text namiesto písania. |
| 16 | Doplnkové možnosti | Sprístupnia ďalšie voľby pre aktuálnu obrazovku. |

Pôvodná ukážka: [Gemini Lab](https://github.com/miroslav-reiter/gemini-lab). Názvy a dostupnosť funkcií v oboch rozhraniach sa môžu líšiť podľa účtu a verzie aplikácie.

<a name="chatgpt-dots"></a>
## ⚙️ ChatGPT Dots a jeho nastavenia

| Oblasť | Čo overiť pred ukážkou |
| --- | --- |
| Profil a komunikácia | Jazyk, stručnosť a formát odovzdania; vzhľad nemení prístup k údajom. |
| Vlastné pokyny a pamäť | Pokyn je pravidlo pre spoluprácu, pamäť pomáha s kontextom. Ani jedno nepripája aplikáciu. |
| Pripojené aplikácie | Vlastník účtu, rozsah čítania a zápisu, potrebné schválenie a možnosť odpojiť prístup. |
| Počítač | Rozlíšte cloudové prostredie a voliteľný prístup k vlastnému počítaču. Pred prácou overte zariadenie. |
| Plánované kontroly | Zdroj, časové pásmo, podmienka upozornenia a podmienka ukončenia. |

**Modelové zadanie:** „Z priložených testovacích podkladov vyber dve rozhodnutia a jednu otvorenú otázku. Ak termín nie je potvrdený, označ ho. Odpovedz do četu, nič neodosielaj a nič neupravuj.“


### 📷 Rozhranie ChatGPT Dots na šiestich snímkach

#### Prehľad asistenta

![ChatGPT Dots v bočnom paneli s kartami Aktivita, Súbory a Prispôsobiť](assets/rozhranie/dots-prehlad.png)

Dot otvoríte z bočného panela ChatGPT. V zobrazení asistenta nájdete karty **Aktivita**, **Súbory** a **Prispôsobiť**. Aktivita pomáha rozlíšiť, či úloha ešte prebieha, alebo už má výsledok.

#### Hlasový hovor

![Ovládanie hlasového hovoru s Dot](assets/rozhranie/dots-hovor.png)

V hovore vidíte jeho trvanie. Prvé tlačidlo ovláda mikrofón, červené tlačidlo ukončí hovor.

#### Prispôsobenie asistenta

![Karta Prispôsobiť s možnosťami Osobnosť, Pokyny, Zariadenia a Prehliadač](assets/rozhranie/dots-prisposobenie.png)

Karta **Prispôsobiť** spája nastavenia komunikácie a prístupu. Zmena osobnosti alebo pokynov sama o sebe neudeľuje prístup k aplikáciám ani zariadeniam.

#### Vlastné pokyny

![Okno Pokyny v ChatGPT Dots](assets/rozhranie/dots-pokyny.png)

Do poľa **Pokyny** môžete napísať, akým jazykom má Dot odpovedať, v akom formáte má odovzdávať výsledky a kedy sa má pred akciou zastaviť. Nevkladajte heslá, prístupové kľúče ani osobné údaje.

#### Aplikácie a doplnky

![Položky E-mail, Kalendár, Kontakty a Prehliadať doplnky](assets/rozhranie/dots-aplikacie.png)

Zoznam ukazuje, ku ktorým typom služieb môže Dot získať prístup. Samotná položka v zozname neznamená, že je služba pripojená. Pri každom pripojení si overte účet a povolenia na čítanie alebo zápis.

#### Zariadenia a prehliadač

![Okno Zariadenia s prehliadačom asistenta a zoznamom pripojených počítačov](assets/rozhranie/dots-zariadenia.png)

V časti **Zariadenia** rozlíšite prehliadač asistenta a pripojené počítače. Pred úlohou so súbormi overte, na ktorom zariadení má Dot pracovať a aký prístup naozaj potrebuje.

<a name="chatgpt-skydive"></a>
## 🖥️ ChatGPT Skydive

ChatGPT Skydive umožňuje zadať úlohu hlasom alebo textom a sledovať, ako asistent pracuje v rozhraní počítača. Namiesto toho, aby len opísal postup, môže počas relácie klikať, písať a prechádzať medzi aplikáciami. Prácu môžete usmerniť alebo zastaviť. Ukážky nižšie sú z Windows; dostupnosť si overte vo vlastnej desktopovej aplikácii.

### Na čo sa používa

- **Vyplnenie formulára z viditeľného podkladu:** napríklad prepísanie položiek z testovacej účtenky do formulára výdavkov.
- **Práca v niekoľkých aplikáciách:** napríklad prenesenie schválených hodnôt z tabuľky do pripraveného dokumentu.
- **Vedená práca s rozhraním:** napríklad nájdenie nastavenia v otvorenej aplikácii a zastavenie pred uložením zmeny.

### Úloha na vyskúšanie

> Z otvorenej testovacej účtenky vyplň dátum, obchodníka, mesto, položky a sumy do formulára. Čo nevieš jednoznačne prečítať, nechaj prázdne. Formulár neodosielaj. Na konci mi ukáž, čo si vyplnil, aby som to mohol porovnať s účtenkou.

Pred spustením zatvorte okná, ktoré do zadania nepatria. Pred odoslaním formulára ručne skontrolujte najmä množstvá, daň a celkovú sumu.

### Sprievodca a ukážka vo Windows

#### 1. Privítanie

**Privítanie.** Sprievodca predstavuje zadávanie úloh hlasom alebo písaním.

![Uvítanie v Skydive s možnosťou ovládať počítač hlasom alebo písaním](assets/skydive/01-uvod.png)

#### 2. Prístup k obrazovke

**Prístup k obrazovke.** Po povolení Skydive počas práce posiela živý obraz obrazovky do OpenAI. Viditeľné môžu byť aj iné okná, správy a upozornenia.

![Povolenie Screen Recording v sprievodcovi Skydive pre Windows](assets/skydive/02-pristup-k-obrazovke.png)

#### 3. Klávesová skratka

**Klávesová skratka vo Windows.** Zobrazená skratka je `Ctrl + Shift + Space`. Sprievodca uvádza, že sa dá neskôr zmeniť v nastaveniach.

![Spustenie Skydive klávesovou skratkou Ctrl + Shift + Space](assets/skydive/03-klavesova-skratka.png)

#### 4. Hlas a mikrofón

**Hlas a mikrofón.** Hlasové zadanie je voliteľné. Ak je mikrofón zapnutý, zachytený zvuk môže zahŕňať aj rozhovory v okolí.

![Voľba práce s mikrofónom alebo pokračovania bez hlasu](assets/skydive/04-hlas-a-mikrofon.png)

#### 5. Ukážka výdavkov

**Ukážka výdavkov.** Cvičná účtenka je podklad, formulár `New expense` je miesto, kam sa údaje prepisujú.

![Testovacia účtenka vedľa formulára New expense](assets/skydive/05-ukazka-vydavkov.png)

#### 6. Zadanie úlohy

**Zadanie úlohy.** V ukážke je príkaz `Fill out expense form`. Pri vlastnom zadaní je lepšie doplniť, ktoré údaje sa smú vyplniť a kde sa má Skydive zastaviť.

![Panel Control computer a zadanie Fill out expense form](assets/skydive/06-zadanie.png)

#### 7. Zastavenie

**Zastavenie.** Sprievodca ukazuje tlačidlo `Stop` a dvojité stlačenie `Esc` mimo textového poľa Skydive.

![Návod Stopping Skydive s tlačidlom Stop a dvojitým stlačením Esc](assets/skydive/07-zastavenie.png)

#### 8. Ikona Skydive

**Ikona.** Ikona Skydive je na zábere vpravo od ikony ChatGPT.

![Ikony ChatGPT a Skydive vedľa seba](assets/skydive/08-ikona.png)

#### 9. Dokončenie nastavenia

**Záver sprievodcu.** Obrazovka `Skydive is ready` potvrdzuje dokončenie úvodného nastavenia v ukážke.

![Záverečná obrazovka sprievodcu Skydive is ready](assets/skydive/09-pripravene.png)

Oficiálny zdroj: [OpenAI: Meet Skydive](https://openai.com/index/meet-skydive/).

<a name="cvicenia"></a>
## 🧪 Cvičenia a vzorové riešenia

1. [Desať praktických zadaní](cvicenia/zadania.md)
2. [Vzorové riešenia a kritériá kontroly](cvicenia/vzorove-riesenia.md)
3. [Testovací podklad na porovnanie asistentov](podklady/testovacia-porada.md)

<a name="zdroje"></a>
## 📖 Odporúčaná literatúra a online zdroje

### Knihy

1. Ethan Mollick: [Co-Intelligence: Living and Working with AI](https://www.penguinrandomhouse.com/books/741805/co-intelligence-by-ethan-mollick/) - praktické používanie AI pri práci a učení.
2. Chip Huyen: [AI Engineering](https://www.oreilly.com/library/view/ai-engineering/9781098166298/) - hodnotenie a nasadzovanie aplikácií s jazykovými modelmi.
3. Martin Kleppmann: [Designing Data-Intensive Applications](https://dataintensive.net/) - doplnková referencia k práci s údajmi a spoľahlivosti integrácií.
4. Maarten Grootendorst a Jay Alammar: [Hands-On Large Language Models](https://www.oreilly.com/library/view/hands-on-large-language/9781098150952/) - praktické príklady jazykových modelov, vyhľadávania a práce s textom.
5. James Phoenix a Mike Taylor: [Prompt Engineering for Generative AI](https://www.oreilly.com/library/view/prompt-engineering-for/9781098153427/) - návrh promptov, príklady a postupné vyhodnocovanie výstupov.
6. Melanie Mitchell: [Artificial Intelligence: A Guide for Thinking Humans](https://us.macmillan.com/books/9781250404855/artificialintelligence/) - prehľad toho, čo AI dokáže a kde sa jej výstupom nedá automaticky veriť.
7. Margaret A. Boden: [Artificial Intelligence: A Very Short Introduction](https://academic.oup.com/book/415) - stručný úvod do základných prístupov a pojmov umelej inteligencie.
8. Chip Huyen: [Designing Machine Learning Systems](https://www.oreilly.com/library/view/designing-machine-learning-systems/9781098107956/) - dáta, nasadenie a sledovanie kvality modelov.
9. Sebastian Raschka: [Build a Large Language Model (From Scratch)](https://www.manning.com/books/build-a-large-language-model-from-scratch) - technické pokračovanie pre čitateľov, ktorí chcú pochopiť, ako jazykový model funguje zvnútra.

### Voľne dostupné materiály

1. [OpenAI: Začíname s Dot](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot)
2. [OpenAI: Prispôsobenie Dot](https://developers.openai.com/training/walkthroughs/personalize-your-dot)
3. [OpenAI: Čo umožňujú Dots](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/)
4. [OpenAI: Pamäť v ChatGPT](https://help.openai.com/en/articles/8590148-memory-faq)
5. [OpenAI: Aplikácie v ChatGPT](https://help.openai.com/en/articles/11487775-connected-apps-in-chatgpt)
6. [OpenAI: Správa oprávnení aplikácií](https://help.openai.com/en/articles/20001495-managing-app-permissions-in-chatgpt)
7. [OpenAI: Vyhľadávanie v ChatGPT](https://help.openai.com/en/articles/9237897-chatgpt-search)
8. [Google: Gemini Notebook](https://workspace.google.com/products/gemini-notebook/)
9. [Microsoft: Microsoft 365 Copilot](https://www.microsoft.com/microsoft-365/copilot)
10. [Anthropic: Claude](https://claude.com/product/overview)
11. [NIST: AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
12. [VITA: Osnova online kurzu](https://www.vita.sk/online-kurz-ai-nastroje-umelej-inteligencie-v-praxi/)
13. [xAI: Grok](https://x.ai/grok)
14. [Google: Antigravity](https://antigravity.google/)
15. [OpenAI: Dokumentácia Codex](https://developers.openai.com/codex/)
16. [Perplexity: Prehľad a návody](https://www.perplexity.ai/hub)
17. [GitHub: Dokumentácia GitHub Copilot](https://docs.github.com/en/copilot/get-started/about-github-copilot)
